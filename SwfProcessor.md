# SwfProcessor

`SwfProcessor` losslessly recompresses Adobe Flash SWF files — both uncompressed (`FWS`) and zlib-compressed (`CWS`) — by inflating the payload (for `CWS`) and re-encoding it as a `CWS` RFC 1950 zlib stream with Zopfli, a slow and thorough deflate encoder.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.swf` | `application/x-shockwave-flash` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`

`SwfProcessor` runs only in Phase 2 of the [Processing pipeline](Processing-pipeline).

## How it works

1. **Header parsing**: reads the entire file into memory. Verifies at least 8 bytes and bytes `1..2 == "WS"`, then reads `magic[0]` (`'F'`, `'C'`, or `'Z'`), the 1-byte SWF `version` (`data[3]`), and the 4-byte little-endian `uncompressed_file_size` (`data[4..7]`).
2. **Payload extraction**:
   - `FWS` (uncompressed): copies bytes `8..end` as `uncompressed_payload`.
   - `CWS` (zlib-compressed): computes `expected_size = uncompressed_file_size > 8 ? uncompressed_file_size - 8 : 0` and inflates bytes `8..end` via `zlib`'s `uncompress()` (`inflate_swf()`), resizing the output buffer to the inflated length.
   - `ZWS` (LZMA-compressed): logs a `Warning` (`"lzma swf (ZWS) not supported, skipping"`) and returns without writing `output_path`.
3. **Zopfli zlib compression**: compresses `uncompressed_payload` via `ZopfliCompressor::compress(..., ZopfliFormat::ZLIB)` (`ZopfliZlibCompress` with `blocksplitting = 1`, integrated with `ThreadPool::parallel_for_c` and `stop_requested_c`):
   - Uses `options.iterations` (default `15`) when `uncompressed_payload.size() < 200000` (`kLargeSwfPayloadThreshold`).
   - Uses `options.iterations_large` (default `5`) when `uncompressed_payload.size() >= 200000`.
4. **Output assembly**: writes an 8-byte `CWS` header (`"CWS"`, original `version` byte, little-endian `uint32_t(uncompressed_payload.size() + 8)`) followed by `compressed_payload`. On `Interrupted` or any exception, removes any partial `output_path` and rethrows.

## What is preserved

- **Preserved identically**: the SWF `version` byte and the entire uncompressed SWF payload (frame size, frame rate, tags, ActionScript bytecode, metadata, and embedded assets) byte-for-byte.
- **May change**: the container compression flag (`FWS` inputs are rewritten as `CWS`), the header's uncompressed file length field (recomputed as `uncompressed_payload.size() + 8`), and the zlib compressed stream bytes.

## Metadata and `--no-meta`

`SwfProcessor` ignores `ProcessingOptions::preserve_metadata`. The uncompressed SWF payload (including any SWF metadata tags) is kept verbatim regardless of `--no-meta`.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: reads both files into memory, requires both to be at least 8 bytes with identical `version` bytes (`data[3]`), and compares their uncompressed payloads byte-for-byte (`FWS` bytes from offset `8`, or `CWS` inflated via `inflate_swf()` with `declared_size > 8 ? declared_size - 8 : 0`). Returns `false` on `ZWS`, unknown signatures, or any exception (see [Verification](Verification)).
- No separate post-write read-back is performed inside `recompress()`.

## Damaged and unusual input

`SwfProcessor` does not override `is_signed()`.

- **Files shorter than 8 bytes, invalid signature (bytes `1..2 != "WS"`), `ZWS` (LZMA-compressed SWF), or unknown first magic byte**: logs a `Warning` (for invalid signature or `ZWS`) and returns without writing `output_path`. Because `output_path` is empty/absent, `ProcessorExecutor` treats stage 0 as failed (`FileProcessErrorEvent("Pipeline failed")`) and leaves the original file untouched.
- **Corrupt `CWS` zlib stream**: `inflate_swf()` throws `"zlib decompression failed"`, which `recompress()` catches, removes any partial output, logs an `Error`, and rethrows (Phase 2 error).

## Design choices

- **Zopfli over plain zlib**: switched from standard `zlib` to `ZopfliCompressor` in commit [`6ee4898`](https://github.com/Snesnopic/chisel/commit/6ee4898), using the same `200,000`-byte threshold (`kLargeSwfPayloadThreshold`) as `PdfProcessor` to switch between `options.iterations` and `options.iterations_large`.
- **Guarding `declared_size <= 8` underflow**: added in commit [`7ac53d9`](https://github.com/Snesnopic/chisel/commit/7ac53d9) so malformed `CWS` headers whose 32-bit uncompressed length is `<= 8` do not underflow when subtracting the 8-byte header size.
- **Skipping `ZWS` (LZMA SWF)**: left unsupported to avoid the separate LZMA SWF header/framing setup.

## Measured results

No measurements are documented for this processor.

## Limitations

- Does not support LZMA-compressed SWF (`ZWS`) files; returning without writing output causes `ProcessorExecutor` to report a pipeline failure rather than a clean skip.
- Does not parse or optimize embedded images, audio, or fonts inside SWF tags (`can_extract_contents()` is `false`).
- Converts `FWS` files to `CWS` while keeping the original `version` byte unchanged (even if `version < 6`, before zlib compression was introduced in SWF 6).

## Source

- Header: [`libchisel/include/swf_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/swf_processor.hpp)
- Implementation: [`libchisel/src/processors/swf_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/swf_processor.cpp)
- Shared Zopfli wrapper: [`libchisel/include/zopfli_compressor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/zopfli_compressor.hpp), [`libchisel/src/utils/zopfli_compressor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/zopfli_compressor.cpp)
- External libraries: [Snesnopic/zopfli](https://github.com/Snesnopic/zopfli), [madler/zlib](https://github.com/madler/zlib)
