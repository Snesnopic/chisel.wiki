# MngProcessor

`MngProcessor` losslessly recompresses MNG (Multiple-image Network Graphics) and JNG (JPEG Network Graphics) files by re-encoding `IDAT` zlib streams with `Zopfli` and `JDAT`/`JDAA` JPEG streams with `mozjpeg` and `jpegultrascan`, while copying all other chunks and trailing data verbatim.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.mng`, `.jng` | `video/x-mng`, `image/x-jng` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`

`MngProcessor` shares `jpeg::transcode()` and `jpeg::decode_pixels()` ([`jpeg_transcode.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/jpeg_transcode.cpp)) with [JpegProcessor](JpegProcessor) for handling JNG `JDAT`/`JDAA` streams.

## How it works

1. **Datastream parsing (`parse()`)**:
   - Verifies the 8-byte signature (`\x8AMNG\r\n\x1A\n` for MNG or `\x8BJNG\r\n\x1A\n` for JNG) and walks PNG-style chunks (`length`, 4-byte `type`, `payload`, 4-byte CRC) up to the closing chunk (`MEND` for MNG, `IEND` for JNG; `IEND` chunks inside an MNG close embedded images rather than the MNG itself).
   - Merges consecutive chunks of the same stream type (`IDAT`, `JDAT`, or `JDAA`) into a single `Segment` run so streams split across multiple chunks are processed whole. Saves any bytes after the closing chunk in `tail`.
2. **Indexed `SAVE` check (`has_save_index()`)**: if any `SAVE` chunk has a non-empty payload (which can reference `SEEK` chunks by file offset), logs at `Debug` and copies the input unchanged.
3. **Per-stream recompression (`recompress_stream()`)**:
   - **`IDAT` runs**: concatenates the chunk payloads, inflates with `zlib` (`inflate_whole()`, requiring `Z_STREAM_END` with `avail_in == 0` and stream size `<= UINT32_MAX`), and recompresses with `ZopfliCompressor::compress(*raw, options.iterations, ZopfliFormat::ZLIB)`.
   - **`JDAT` and `JDAA` runs** (JPEG image and JPEG alpha data): concatenates the chunk payloads and runs `jpeg::transcode()` with `jpeg::ScanMode::AsSource` (preserving baseline vs progressive scan mode because `JHDR` declares it) and `MarkerPolicy{.keep_all = options.preserve_metadata, .keep_links = false}`. Rejects non-clean transcodes (`!clean`).
   - Replaces a run only if the recompressed stream is strictly smaller than the concatenated original stream; otherwise keeps the original chunk run verbatim (`segment.stored`).
4. **Reassembly**: writes the 8-byte signature, emits each recompressed stream split into chunks of at most `0x7FFFFFFF` bytes (`kMaxChunkData`) with recomputed `zlib` CRC-32 (`append_chunks()`), copies all non-stream and unimproved segments verbatim, and appends `tail` verbatim.

## What is preserved

- **Preserved identically**: 8-byte MNG/JNG signature, every non-stream chunk (exact bytes, lengths, and CRCs), trailing bytes after `MEND`/`IEND`, every inflated `IDAT` stream payload, and every `JDAT`/`JDAA` JPEG stream's DCT coefficients and scan type (baseline or progressive).
- **May change**: `IDAT` zlib deflate compression and chunk boundaries (merged runs are re-emitted as single chunks up to `2 GiB - 1`), `JDAT`/`JDAA` Huffman tables, progressive scan scripts (`mozjpeg`/`jpegultrascan`), chunk boundaries, and (with `--no-meta`) JPEG `APP`/`COM` markers inside `JDAT`/`JDAA` streams.

## Metadata and `--no-meta`

- **MNG/JNG chunks**: all non-stream container chunks (such as `tEXt`, `zTXt`, `iTXt`, `tIME`, `pHYs`, `gAMA`, `iCCP`) are copied verbatim in both modes.
- **Embedded JPEG streams (`JDAT`/`JDAA`)**:
  - **Default (`preserve_metadata = true`)**: passes `keep_all = true` to `jpeg::transcode()`, keeping all `APP0`–`APP15` and `COM` markers inside `JDAT`/`JDAA` streams (collapsing consecutive identical markers of the same type).
  - **With `--no-meta` (`preserve_metadata = false`)**: passes `keep_all = false` (`exif = std::nullopt`, `xmp = std::nullopt`) to `jpeg::transcode()`, dropping JPEG metadata markers inside `JDAT`/`JDAA` while keeping `ICC_PROFILE`, bare JFIF if originally present, and color-determining `APP14` Adobe markers.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: fast-paths byte-for-byte equality; otherwise parses both datastreams, checks identical `jng` flag, segment count, `tail` bytes, and per-segment type; compares non-stream segments verbatim (`stored`), `IDAT` runs by exact equality of `inflate_whole()`, and `JDAT`/`JDAA` runs by `mozjpeg` pixel decoding via `jpeg::decode_pixels()`.
- No separate post-write read-back is performed inside `recompress()` (beyond `jpeg::transcode()`'s `clean` check).

## Damaged and unusual input

- **Digitally signed**: `MngProcessor` does not override `is_signed()`.
- **Malformed or truncated MNG/JNG** (bad signature, truncated chunk, missing closing `MEND`/`IEND`): logs a `Warning` (`"Malformed MNG/JNG, leaving ... unchanged"`) and copies the input unchanged.
- **Non-empty `SAVE` chunk**: logs at `Debug` (`"SAVE chunk with an index, leaving ... unchanged"`) and copies the input unchanged.
- **Corrupt `IDAT` zlib stream or corrupt `JDAT`/`JDAA` JPEG stream**: `recompress_stream()` returns `std::nullopt`, leaving that chunk run's original bytes verbatim without failing the file.
- **File I/O error**: throws `std::runtime_error`.

## Design choices

- **Joining consecutive `IDAT`/`JDAT`/`JDAA` chunks**: streams split across multiple chunks must be concatenated before inflating or JPEG transcoding; earlier chunk-at-a-time processing dropped multi-chunk stream data (commit [`c29ce68`](https://github.com/Snesnopic/chisel/commit/c29ce68)).
- **Keeping MNG whole, skipping indexed `SAVE`, and tolerating corrupt JNG JPEG runs**: preserves MNG structure and `SEEK` offsets referenced by `SAVE` while letting malformed embedded JNG streams pass through unchanged instead of failing (commit [`c7029fd`](https://github.com/Snesnopic/chisel/commit/c7029fd)).
- **`ScanMode::AsSource` for `JDAT`/`JDAA`**: JNG's `JHDR` chunk explicitly declares whether the JPEG data is baseline or progressive, so `MngProcessor` keeps each stream's original scan type rather than switching between baseline and progressive.

## Measured results

No measurements are documented for this processor.

## Limitations

- Files containing a non-empty `SAVE` chunk are left unchanged.
- Does not strip MNG/JNG text or metadata chunks under `--no-meta` (only JPEG markers inside `JDAT`/`JDAA`).
- Recompresses `IDAT` zlib streams directly without changing PNG row filters, bit depth, or color type (unlike [PngProcessor](PngProcessor) / [ZopfliPngProcessor](ZopfliPngProcessor)), and does not recompress non-`IDAT`/`JDAT`/`JDAA` chunks.
- Does not detect digital signatures (`is_signed()`).

## Source

- Header: [`libchisel/include/mng_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/mng_processor.hpp)
- Implementation: [`libchisel/src/processors/mng_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/mng_processor.cpp)
- Shared JPEG transcoder: [`libchisel/include/jpeg_transcode.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/jpeg_transcode.hpp), [`libchisel/src/utils/jpeg_transcode.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/jpeg_transcode.cpp)
- Zopfli helper: [`libchisel/include/zopfli_compressor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/zopfli_compressor.hpp), [`libchisel/src/utils/zopfli_compressor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/zopfli_compressor.cpp)
- Dependencies: [zlib](https://zlib.net/), [Snesnopic/zopfli](https://github.com/Snesnopic/zopfli), [mozjpeg](https://github.com/mozilla/mozjpeg), `jpegultrascan`
