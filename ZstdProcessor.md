# ZstdProcessor

`ZstdProcessor` is a pure stream container processor for Zstandard (`.zst`) files. It decompresses all concatenated zstd frames so chisel can recursively optimize the inner file (such as a `.tar` inside `.tar.zst`), then re-encodes the payload into a single zstd frame at maximum compression level `22`.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.zst` | `application/zstd`, `application/x-zstd` |

- `can_recompress()`: `false`
- `can_extract_contents()`: `true`
- **Interaction with [ZarchiveProcessor](ZarchiveProcessor)**: ZArchive files (`.wua` and `.zar`) begin with a raw zstd frame (`0x28 0xB5 0x2F 0xFD`), so `qadmimes` classifies them as zstd. `MimeDetector::detect()` ([`libchisel/src/utils/mime_detector.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/mime_detector.cpp)) intercepts `.wua` files and `.zar` files starting with zstd magic or ending with the ZArchive footer magic (`0x16 0x9F 0x52 0xD6`) as `application/x-zarchive`, routing them to `ZarchiveProcessor` instead of `ZstdProcessor`.
- **Relation to other stream processors**: shares the same pure-container decode-before-tempdir pattern as [Bzip2Processor](Bzip2Processor), [LzmaProcessor](LzmaProcessor), [Lz4Processor](Lz4Processor), and [BrotliProcessor](BrotliProcessor).

## How it works

1. **Decode (`prepare_extraction` -> `decode_zstd`)**:
   - Reads the full input file into memory and initializes a `ZSTD_DStream` (`ZSTD_createDStream()` / `ZSTD_initDStream()`).
   - Streams the entire input through `ZSTD_decompressStream()` using an output buffer of `ZSTD_DStreamOutSize()` bytes, decoding all concatenated frames (including skippable frames, which produce 0 output bytes).
   - Verifies that `last_result == 0` once all input bytes have been consumed so a stream ending mid-frame is rejected. On any zstd error or truncated frame, logs a `Warning` and returns `std::nullopt` without creating a temporary directory.
2. **Inner file naming**: creates a temporary directory (`make_temp_dir_for(input_path, "zstd")`). Strips `.zst` if present to expose any inner extension (e.g. `.tar`), or falls back to `short_name(input_path) + ".dec"`. Writes the decompressed bytes and returns the path in `ExtractedContent` for recursive optimization.
3. **Re-encode (`finalize_extraction`)**:
   - Reads the (possibly optimized) inner file back into memory.
   - Compresses it in one call with `ZSTD_compress(dst, ZSTD_compressBound(size), src, size, 22)` (ultra compression level `22`).
   - Writes the resulting `.zst` frame to a temporary file and removes `content.temp_dir`.

## What is preserved

- **Preserved identically**: the concatenated uncompressed payload of all frames (after any lossless optimization of the inner file).
- **May change**: multi-frame zstd files (such as seekable zstd archives) are merged into a single frame; skippable zstd frames (carrying user metadata or seek tables) are dropped on recompression; compression level becomes `22` (which uses a larger window than default levels).

## Metadata and `--no-meta`

`ZstdProcessor` ignores `ProcessingOptions::preserve_metadata`. Any skippable frames in the input are dropped regardless of `--no-meta`, while `ProcessingOptions::preserve_metadata` is still forwarded to any child processor running on the extracted inner file.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: implemented (decodes both files with `decode_zstd()` and compares the raw byte vectors), but unreachable from `ProcessorExecutor` because `can_recompress()` is `false` (see [Verification](Verification)).
- **Always-on rebuild verification**: because `checks_own_rebuild()` is `false`, `ProcessorExecutor` runs `compare_reextraction()` in Phase 3, re-extracting the rebuilt `.zst` file and verifying that the inner file's size, CRC32, and 64-bit FNV-1a fingerprint match what went into `finalize_extraction()`.

## Damaged and unusual input

- **Corrupt frame, unsupported dictionary, or non-zstd bytes**: `ZSTD_isError(last_result)` returns `true`; `decode_zstd()` records `ZSTD_getErrorName(last_result)` and returns `std::nullopt`.
- **Truncated frame**: if the input ends while `last_result != 0`, `decode_zstd()` returns `std::nullopt` with `"stream ends inside a frame"`.
- In both cases `prepare_extraction()` logs a `Warning` (`"Damaged zstd stream (...), left as is"`) and returns `std::nullopt` (`SkipReason::NothingToDo`).

## Design choices

- **End-of-frame check (`last_result == 0`)**: before commit [`5424ed2`](https://github.com/Snesnopic/chisel/commit/5424ed2), `decode_zstd()` did not verify that the final frame finished at EOF, so a truncated `.zst` could be rewritten as a shorter valid stream with lost tail data. Checking `last_result != 0` catches truncation and leaves damaged files untouched.
- **Routing ZArchive ahead of `ZstdProcessor`**: because `.wua`/`.zar` files start with a valid zstd frame, `qadmimes` sniffed them as zstd and `ZstdProcessor` failed on the non-zstd trailing sections; adding the `is_zarchive()` check in `MimeDetector::detect()` resolved the collision (commit [`a4550f4`](https://github.com/Snesnopic/chisel/commit/a4550f4)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Holds the entire compressed and uncompressed stream in memory at once.
- Drops skippable zstd frames (such as seekable zstd jump tables) and merges multi-frame files into a single frame.
- Cannot decode dictionary-compressed zstd streams (returns a damaged-stream `Warning`).
- Extension stripping checks exact lowercase `.zst`, falling back to `.dec` for uppercase `.ZST` or other extensions.

## Source

- Header: [`libchisel/include/zstd_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/zstd_processor.hpp)
- Implementation: [`libchisel/src/processors/zstd_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/zstd_processor.cpp)
- ZArchive MIME routing: [`libchisel/src/utils/mime_detector.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/mime_detector.cpp)
