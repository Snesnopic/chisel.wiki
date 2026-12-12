# Lz4Processor

`Lz4Processor` is a pure stream container processor for LZ4 frame (`.lz4`) files. It decompresses all concatenated LZ4 frames via `liblz4`'s framing API so chisel can recursively optimize the inner file (for example, a `.tar` inside `.tar.lz4`), then re-encodes the payload into a single LZ4 frame using LZ4HC (High Compression) at maximum level `12`.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.lz4` | `application/x-lz4` |

- `can_recompress()`: `false`
- `can_extract_contents()`: `true`
- **Relation to other stream processors**: follows the same pure-container decode-before-tempdir pattern as [Bzip2Processor](Bzip2Processor), [LzmaProcessor](LzmaProcessor), [ZstdProcessor](ZstdProcessor), and [BrotliProcessor](BrotliProcessor).

## How it works

1. **Decode (`prepare_extraction` -> `decode_lz4`)**:
   - Reads the entire input file into memory and creates an `LZ4F_dctx` decompression context (`LZ4F_createDecompressionContext(&dctx, LZ4F_VERSION)`).
   - Decompresses all concatenated LZ4 frames in 64 KiB (`64 * 1024`-byte) output chunks using `LZ4F_decompress()`, continuing across frame boundaries (`ret == 0`) until the entire input buffer is consumed.
   - Verifies that `ret == 0` at the end of input so a truncated frame is rejected. On any frame/data error or truncation, logs a `Warning` and returns `std::nullopt` without creating a temporary directory.
2. **Inner file naming**: creates a temporary directory (`make_temp_dir_for(input_path, "lz4")`). Strips `.lz4` if present to expose the inner extension, or falls back to `short_name(input_path) + ".dec"`. Writes the decompressed bytes to that file and returns it in `ExtractedContent` for recursive optimization.
3. **Re-encode (`finalize_extraction`)**:
   - Reads the (possibly optimized) inner file back into memory.
   - Initializes `LZ4F_preferences_t prefs = LZ4F_INIT_PREFERENCES` with `prefs.compressionLevel = 12` (maximum LZ4HC level). When `options.preserve_metadata` is `false`, explicitly sets `prefs.frameInfo.contentChecksumFlag = LZ4F_noContentChecksum` and `prefs.frameInfo.blockChecksumFlag = LZ4F_noBlockChecksum`.
   - Encodes the payload in one call with `LZ4F_compressFrame()` into a buffer sized by `LZ4F_compressFrameBound()`.
   - Writes the resulting `.lz4` file to a temporary output path and removes `content.temp_dir`.

## What is preserved

- **Preserved identically**: the concatenated uncompressed payload of all standard LZ4 frames (subject to lossless optimization of the inner file by child processors).
- **May change**: multi-frame LZ4 files are merged into a single frame; skippable LZ4 frames are dropped on recompression; block size, block linking mode, content size header, and frame/block checksum flags become `LZ4F_INIT_PREFERENCES` defaults at LZ4HC level `12`.

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**: uses `LZ4F_INIT_PREFERENCES` defaults with `compressionLevel = 12`.
- **With `--no-meta` (`preserve_metadata = false`)**: explicitly sets `frameInfo.contentChecksumFlag = LZ4F_noContentChecksum` and `frameInfo.blockChecksumFlag = LZ4F_noBlockChecksum` on `prefs`.
- `ProcessingOptions::preserve_metadata` is also forwarded by `ProcessorExecutor` to any child processor running on the extracted inner file.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: implemented (decodes both files with `decode_lz4()` and compares the raw byte vectors), but unreachable from `ProcessorExecutor` because `can_recompress()` is `false` (see [Verification](Verification)).
- **Always-on rebuild verification**: because `checks_own_rebuild()` is `false`, `ProcessorExecutor` runs `compare_reextraction()` in Phase 3, re-extracting the rebuilt `.lz4` file and checking that the inner file's size, CRC32, and 64-bit FNV-1a fingerprint match what went into `finalize_extraction()`.

## Damaged and unusual input

- **Corrupt frame, non-LZ4 input, or legacy LZ4 format (`lz4 -l`)**: `LZ4F_decompress()` returns an error code; unless it is `LZ4F_ERROR_allocation_failed` (which throws `std::runtime_error`), `decode_lz4()` records `LZ4F_getErrorName(ret)` and returns `std::nullopt`.
- **Truncated frame**: if the input ends while `ret != 0`, `decode_lz4()` returns `std::nullopt` with `"stream ends inside a frame"`.
- In both cases `prepare_extraction()` logs a `Warning` (`"Damaged lz4 stream (...), left as is"`) and returns `std::nullopt` (`SkipReason::NothingToDo`).

## Design choices

- **End-of-frame check (`ret == 0`)**: before commit [`5424ed2`](https://github.com/Snesnopic/chisel/commit/5424ed2), `decode_lz4()` did not check whether the last frame finished at EOF, so a truncated `.lz4` file could be replaced by an empty valid frame. Checking `ret != 0` catches truncation and leaves damaged files untouched.
- **Allocation errors vs stream errors**: `LZ4F_ERROR_allocation_failed` still throws `std::runtime_error` (an internal error), while all format and corruption errors from `LZ4F_decompress()` become damaged-stream `Warning`s (commit [`5424ed2`](https://github.com/Snesnopic/chisel/commit/5424ed2)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Holds the entire compressed and uncompressed stream in memory at once.
- Does not support the legacy LZ4 frame format (`lz4 -l`); legacy files trigger a damaged-stream `Warning` and are left untouched.
- Drops skippable LZ4 frames and collapses multi-frame files into a single frame.
- Extension stripping checks exact lowercase `.lz4`, falling back to `.dec` for uppercase `.LZ4` or other extensions.

## Source

- Header: [`libchisel/include/lz4_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/lz4_processor.hpp)
- Implementation: [`libchisel/src/processors/lz4_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/lz4_processor.cpp)
