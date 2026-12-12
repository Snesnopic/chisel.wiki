# TiffProcessor

`TiffProcessor` losslessly recompresses TIFF and BigTIFF image strips (and Deflate-compressed tiles) with Adobe Deflate (`Compression = 8`) using `libdeflate` level `12` and `Zopfli`, while preserving the file's byte order, classic/BigTIFF layout, IFD hierarchy, and every non-encoding tag byte-for-byte.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.tif`, `.tiff` | `image/tiff`, `image/tiff-fx` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`

## How it works

`TiffProcessor::recompress()` delegates all parsing, recompression, reassembly, and read-back verification to `rewrite_tiff()` in [`libchisel/src/utils/tiff_rewriter.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/tiff_rewriter.cpp):

1. **Structure parse (`Parser::parse()`)**:
   - Validates classic TIFF (magic `42`) or BigTIFF (magic `43`, offset byte size `8`, constant `0`) in either little-endian (`"II"`) or big-endian (`"MM"`).
   - Walks the main IFD chain (checking for loops, max nesting depth `8`, max `100,000` IFDs total, and `1`–`65535` entries per IFD) and recursively parses sub-IFDs (`SubIFDs` `330`, `GlobalParametersIFD` `400`, `ExifIFD` `34665`, `GPSIFD` `34853`, `InteropIFD` `40965`, and IFD/IFD8 types `13`/`18`, rejecting sub-IFDs that themselves chain to another IFD).
   - Records strip/tile offsets and byte counts (`273`/`279` or `324`/`325`), `JPEGInterchangeFormat`/`Length` thumbnails (`513`/`514`), and the furthest referenced byte offset (`t.end`).
   - Refuses files containing tags whose binary values hold internal file offsets (`MakerNote` `37500`, `DNGPrivateData` `50740`, `FreeOffsets` `288`, `FreeByteCounts` `289`).
2. **Per-IFD eligibility and decode (`encode()`)**:
   - Opens the input with `libtiff` using `"rc"` (disabling strip chopping so large uncompressed strips are not split) with silent error/warning callbacks logged at `Debug`.
   - For each main-chain IFD, checks that no strip/tile is empty (sparse), `Compression` is `NONE` (`1`), `LZW` (`5`), `ADOBE_DEFLATE` (`8`), `DEFLATE` (`32946`), or `PACKBITS` (`32773`), `FillOrder` is `MSB2LSB` (`1`), `BitsPerSample` is `1`, `2`, `4`, `8`, `16`, `32`, or `64`, `Photometric == YCBCR` (if present) uses `1x1` subsampling, and — for tiled IFDs — the original compression is already `ADOBE_DEFLATE` or `DEFLATE`.
   - Decodes every strip or tile via `TIFFReadEncodedStrip()` / `TIFFReadEncodedTile()`.
3. **Predictor selection and Deflate recompression (`encode()`)**:
   - Enables horizontal differencing (`Predictor = 2`) as a candidate when `BitsPerSample` is `8`, `16`, or `32`, `SampleFormat` is `UINT` or `INT`, `Photometric != YCBCR`, and every decoded block is an exact multiple of `row_bytes`. Multi-byte samples are byte-swapped from host order back to the file's byte order.
   - **Pass 1 (predictor choice)**: compresses every block in parallel (`ThreadPool::parallel_for`) with `libdeflate` level `12` (`zlib` wrapper) for `Predictor = 1` and, when eligible, `Predictor = 2`; picks `Predictor = 2` if its total across the IFD is strictly smaller.
   - **Pass 2 (Deflate encode)**: for the winning predictor, compresses each block in parallel with both `libdeflate` level `12` and `ZopfliCompressor::compress(..., ZopfliFormat::ZLIB)` (`options.iterations` for blocks `< 200,000` bytes, `options.iterations_large` for `>= 200,000` bytes), keeping the smaller stream per block.
   - Keeps the re-encoded IFD only if its total strip/tile bytes are strictly smaller than the original IFD's total.
4. **Emit (`Emitter::emit()`)**:
   - If no IFD shrank and no metadata tags were dropped, leaves the file untouched.
   - Otherwise writes the original byte-order/classic-or-BigTIFF header, then emits each main-chain IFD: strips/tiles (recompressed or copied verbatim in `4 MiB` chunks, 2-byte aligned), `JPEGInterchangeFormat` thumbnail copied verbatim, sub-IFDs emitted recursively (sub-IFD image data is copied verbatim), out-of-line tag values (2-byte aligned), and the IFD entry table.
   - For re-encoded IFDs, sets `Compression` to `8` (`ADOBE_DEFLATE`), updates `Predictor` (inserting missing `Compression`/`Predictor` `SHORT` entries in sorted tag order when required), and updates offset/byte-count arrays (widening `SHORT` to `LONG` or `LONG8` if needed). Copies any trailing bytes past `t.end` verbatim.
5. **Mandatory read-back verification**: runs `tiff_internal::compare(input, output, /*with_tags=*/true, drop)` on the written file. If any difference is found, deletes `output`, marks `mismatch = true`, logs an `Error`, and copies the input unchanged.

## What is preserved

- **Preserved identically**: byte order (`II`/`MM`), classic TIFF vs BigTIFF format, IFD chain count and sub-IFD hierarchy, every decoded sample of every strip/tile across all IFDs, `JPEGInterchangeFormat` thumbnails, sub-IFD image data, every non-encoding IFD entry's exact tag, type, count, and value bytes (by default), and any trailing bytes past the furthest referenced structure offset.
- **May change**: `Compression` (set to `8`, Adobe Deflate), `Predictor` (`1` or `2`), compressed strip/tile streams and their offsets/byte counts (widening `SHORT` arrays to `LONG`/`LONG8` if needed), physical offsets of IFDs and out-of-line values (2-byte aligned), and (with `--no-meta`) the 11 dropped metadata tags.

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**: keeps every IFD entry (including EXIF, GPS, Interop, ICC profiles, XMP, IPTC, GeoTIFF, and custom private tags) byte-for-byte with relocated offsets.
- **With `--no-meta` (`preserve_metadata = false`)**: drops 11 metadata tags (`kMetadataTags`) when present: `271` (Make), `272` (Model), `305` (Software), `306` (DateTime), `315` (Artist), `316` (HostComputer), `700` (XMP), `33432` (Copyright), `33723` (IPTC), `34665` (ExifIFD), and `34853` (GPSIFD). All appearance-affecting and structural tags (ICC profiles, orientation, resolution, photometric, palettes, non-EXIF/GPS sub-IFDs) are preserved verbatim.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: calls `compare_tiff(a, b, /*with_tags=*/false)`, verifying identical byte order, BigTIFF flag, IFD count, strip/tile count, decoded strip/tile bytes via `libtiff` (falling back to stored strip/tile byte equality for IFDs `libtiff` cannot decode), `JPEGInterchangeFormat` thumbnails, and sub-IFD stored image data and thumbnails.
- **Internal read-back check (always on)**: `rewrite_tiff()` calls `tiff_internal::compare(input, output, /*with_tags=*/true, drop)`, additionally verifying that every non-encoding, non-dropped IFD entry (and sub-IFD entry) keeps the exact same tag, type, count, and raw bytes.

## Damaged and unusual input

- **Digitally signed (`is_signed()`)**: calls `c2pa::tiff_has_manifest()`, walking the main IFD chain (classic TIFF and BigTIFF) for C2PA tag `52545`. Skipped in Phase 1 with `SkipReason::Signed` unless `--break-signatures` is given.
- **Unparseable, truncated, or unsupported TIFF**: IFD loops, nesting `> 8`, `> 100,000` IFDs, unknown entry types, internal-offset tags (`MakerNote`, `DNGPrivateData`, `FreeOffsets`, `FreeByteCounts`), chained sub-IFDs, sparse strips/tiles, unsupported codecs, `LSB2MSB` fill order, subsampled YCbCr, non-Deflate tiles, or layout offset overflow cause `rewrite_tiff()` to return `written = false, mismatch = false`; `TiffProcessor` logs at `Debug` (`"TIFF left as it is: ..."`) and copies the input unchanged.
- **Read-back mismatch**: `rewrite_tiff()` removes `output` and returns `mismatch = true`; `TiffProcessor` logs an `Error` (`"rewritten TIFF differs, file left as it is: ..."`) and copies the input unchanged.

## Design choices

- **Structure-preserving raw IFD rewriter**: rewriting TIFFs through `libtiff`'s writer alters or drops private/unknown tags and previously forced 8-bit RGBA conversion; parsing and re-emitting the raw IFD tables preserves every non-encoding tag byte-for-byte while supporting 1–64-bit, CMYK, palette, and multi-IFD files (commits [`739062f`](https://github.com/Snesnopic/chisel/commit/739062f), [`23f1642`](https://github.com/Snesnopic/chisel/commit/23f1642), [`85a558f`](https://github.com/Snesnopic/chisel/commit/85a558f)).
- **Keeping non-Deflate tiles as is**: Apple's ImageIO decodes Deflate strips but not Deflate tiles, so tiled IFDs are recompressed only when they are already Deflate-compressed (code comment in `tiff_rewriter.cpp`).
- **Refusing `MakerNote`, `DNGPrivateData`, `FreeOffsets`, and `FreeByteCounts`**: their binary payloads embed raw file offsets that would become dangling when entries move.
- **Two-pass predictor search and `200,000`-byte Zopfli threshold**: evaluating `Predictor = 1` vs `2` with `libdeflate` level `12` first avoids running `Zopfli` twice per strip/tile; the `200,000`-byte split between `iterations` and `iterations_large` matches PDF streams.

## Measured results

No measurements are documented for this processor.

## Limitations

- Files containing `MakerNote` (`37500`), `DNGPrivateData` (`50740`), `FreeOffsets` (`288`), or `FreeByteCounts` (`289`) are left unchanged.
- Sub-IFD image data and `JPEGInterchangeFormat` thumbnails are copied verbatim rather than recompressed.
- Sparse IFDs, non-Deflate tiled IFDs, `LSB2MSB` fill order, subsampled YCbCr, floating-point predictor (`Predictor = 3`), and non-`NONE`/`LZW`/`PackBits`/`Deflate` codecs (such as JPEG, CCITT, JBIG, WebP, or Zstd) are not recompressed.
- Always outputs Adobe Deflate (`8`); does not try Zstd or other TIFF codecs.

## Source

- Header: [`libchisel/include/tiff_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/tiff_processor.hpp)
- Implementation: [`libchisel/src/processors/tiff_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/tiff_processor.cpp)
- TIFF rewriter and comparator: [`libchisel/include/tiff_rewriter.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/tiff_rewriter.hpp), [`libchisel/src/utils/tiff_rewriter.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/tiff_rewriter.cpp)
- C2PA TIFF detector: [`libchisel/include/c2pa_manifest.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/c2pa_manifest.hpp), [`libchisel/src/utils/c2pa_manifest.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/c2pa_manifest.cpp)
- Dependencies: [libtiff](https://libtiff.gitlab.io/libtiff/), [libdeflate](https://github.com/ebiggers/libdeflate), [Snesnopic/zopfli](https://github.com/Snesnopic/zopfli)
