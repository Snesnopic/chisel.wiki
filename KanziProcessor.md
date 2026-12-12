# KanziProcessor

`KanziProcessor` is a pure stream container processor for Kanzi (`.knz`) compressed streams. It decompresses the stream via the vendored `kanzi-cpp` library (`Snesnopic/kanzi-cpp` fork) so chisel can recursively optimize the inner payload, then re-encodes the result at Kanzi's maximum compression level (`9`, with automatic block sizing and 64-bit block checksums).

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.knz` | `application/x-kanzi` |

- `can_recompress()`: `false`
- `can_extract_contents()`: `true`
- **Relation to other stream processors**: like [Bzip2Processor](Bzip2Processor), [LzmaProcessor](LzmaProcessor), [ZstdProcessor](ZstdProcessor), [Lz4Processor](Lz4Processor), and [BrotliProcessor](BrotliProcessor), `KanziProcessor` exposes the decompressed payload to chisel's recursive pipeline and recompresses it in Phase 3. Unlike those five processors, it always extracts to a fixed filename (`stream.raw`) rather than stripping `.knz` from the original filename, and uses file-to-file `kanzi::BlockDecompressor` / `kanzi::BlockCompressor` directly.

## How it works

1. **Decompress (`prepare_extraction`)**:
   - Creates a temporary directory (`make_temp_dir_for(input_path, "kanzi")`) and sets `content.format = ContainerFormat::Kanzi`.
   - Configures a `kanzi::Context` with `inputName = input_path`, `outputName = temp_dir / "stream.raw"`, `jobs = 1`, `overwrite = 1`, `verbosity = 0`, and runs `kanzi::BlockDecompressor::decompress()`.
   - Returns `stream.raw` in `content.extracted_files` so chisel runs `MimeDetector` and any matching child processor on the inner payload.
2. **Recompress (`finalize_extraction`)**:
   - Creates a temporary `.knz` path (`temp_name(content.original_path, "_tmp", ".knz")`).
   - Configures a `kanzi::Context` with `inputName = processed_bin`, `outputName = out_knz`, `level = 9` (which maps to Kanzi's `EXE+RLT+TEXT+UTF+DNA&TPAQX` preset), `autoBlock = 1`, `jobs = 1`, `overwrite = 1`, and `checksum = 64`.
   - Runs `kanzi::BlockCompressor::compress()`. If compression fails or throws, deletes the partial `out_knz` file and rethrows.
   - Cleans up `content.temp_dir` and returns `out_knz`.

## What is preserved

- **Preserved identically**: the uncompressed byte stream (subject to lossless optimization of the inner payload by child processors).
- **May change**: Kanzi transform chain and entropy coder (replaced by level `9`), block size (chosen by `autoBlock = 1`), and block checksum size (set to 64-bit).

## Metadata and `--no-meta`

`KanziProcessor` ignores `ProcessingOptions::preserve_metadata` (Kanzi `.knz` streams carry no file metadata). `ProcessingOptions::preserve_metadata` is still forwarded by `ProcessorExecutor` to any child processor running on `stream.raw`.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: implemented (decompresses both `.knz` files via `kanzi::BlockDecompressor` into temporary `stream.raw` files and compares the raw byte vectors), but unreachable from `ProcessorExecutor` because `can_recompress()` is `false` (see [Verification](Verification)).
- **Always-on rebuild verification**: because `checks_own_rebuild()` is `false`, `ProcessorExecutor` runs `compare_reextraction()` in Phase 3, re-extracting the rebuilt `.knz` file and confirming that `stream.raw`'s size, CRC32, and 64-bit FNV-1a fingerprint match what went into `finalize_extraction()`.

## Damaged and unusual input

- **Damaged stream**: a decompress status the stream itself causes (`ERR_INVALID_FILE`, `ERR_STREAM_VERSION`, `ERR_PROCESS_BLOCK`, `ERR_CRC_CHECK`, `ERR_INVALID_CODEC`, `ERR_BLOCK_SIZE`, `ERR_READ_FILE`, and `ERR_UNKNOWN`, which `BlockDecompressor` returns for an exception thrown while decoding blocks) is logged as a `Warning` (`"Damaged Kanzi stream (status N), left as is"`); other statuses (files that can't be opened or written) and exceptions as `Error`. Either way `prepare_extraction()` removes its `temp_dir` and returns `std::nullopt` (`SkipReason::NothingToDo`). Since 2.2.0 (commit [`76bac98`](https://github.com/Snesnopic/chisel/commit/76bac98)); before, every failure was an `[ERROR]` without the file's name and left its `temp_dir` behind.
- **Direct `recompress()` call**: throws `std::logic_error("KanziProcessor does not support direct recompression.")`.

## Design choices

- **Single-threaded Kanzi (`jobs = 1`)**: `KanziProcessor` runs both `BlockDecompressor` and `BlockCompressor` with `jobs = 1` because `ProcessorExecutor` already parallelizes across files on its `ThreadPool`.
- **Level 9 with `autoBlock` and 64-bit checksums**: forces Kanzi's highest built-in preset (`level = 9`) with automatic block sizing and 64-bit block checksums for stream integrity.
- **Vendored fork**: built against chisel's public `kanzi-cpp` submodule fork.

## Measured results

No measurements are documented for this processor.

## Limitations

- Always extracts the inner stream as `stream.raw` instead of stripping `.knz` from the original filename; inner files whose format can only be matched by extension fallback (and not by `MimeDetector` magic bytes) will not be recognized by downstream processors.
- Uses `jobs = 1` even when processing a single large `.knz` file alone.

## Source

- Header: [`libchisel/include/kanzi_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/kanzi_processor.hpp)
- Implementation: [`libchisel/src/processors/kanzi_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/kanzi_processor.cpp)
- Kanzi fork: [Snesnopic/kanzi-cpp](https://github.com/Snesnopic/kanzi-cpp)
