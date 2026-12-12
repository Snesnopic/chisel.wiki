# Bzip2Processor

`Bzip2Processor` is a pure stream container processor for `.bz2` files. It decompresses all concatenated bzip2 streams via `libbz2` (`bzlib`) so chisel can recursively optimize the inner file (for example, a `.tar` archive inside a `.tar.bz2`), then re-encodes the result into a single bzip2 stream at maximum block size (`9`, i.e., 900 KB blocks).

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.bz2` | `application/x-bzip2` |

- `can_recompress()`: `false`
- `can_extract_contents()`: `true`
- **Relation to other stream processors**: follows the same pure-container pattern (validate and decode before creating a temp directory, strip the outer extension to expose the inner format, re-encode in Phase 3) as [LzmaProcessor](LzmaProcessor), [ZstdProcessor](ZstdProcessor), [Lz4Processor](Lz4Processor), and [BrotliProcessor](BrotliProcessor).

## How it works

1. **Decode (`prepare_extraction` -> `decode_bzip2`)**:
   - Reads the full input file into memory.
   - Loops over all concatenated bzip2 streams until the end of the buffer, initializing a fresh `bz_stream` with `BZ2_bzDecompressInit(&strm, 0, 0)` after each `BZ_STREAM_END` (since `bzlib` decodes only one stream per session).
   - Feeds input in pieces of at most `UINT_MAX` bytes per call (matching `bzlib`'s `unsigned int avail_in`) and collects output in 64 KiB (`65536`-byte) chunks.
   - If the stream fails to decode cleanly to its end, logs a `Warning` and returns `std::nullopt` without creating a temporary directory.
2. **Inner file naming**: creates a temporary directory (`make_temp_dir_for(input_path, "bzip2")`). Strips the `.bz2` extension if present (so e.g. `archive.tar.bz2` becomes `archive.tar` for downstream detection); otherwise uses `short_name(input_path) + ".dec"`. Writes the decompressed bytes to that file and returns it in `ExtractedContent` for recursive processing.
3. **Re-encode (`finalize_extraction`)**:
   - Reads the (potentially optimized) inner file back into memory.
   - Initializes `bz_stream` with `BZ2_bzCompressInit(&strm, 9, 0, 0)` (`blockSize100k = 9`, `verbosity = 0`, `workFactor = 0` default).
   - Feeds input in pieces of at most `UINT_MAX` bytes, issuing `BZ_RUN` while more than `UINT_MAX` bytes remain and `BZ_FINISH` for the final piece, collecting output in 64 KiB chunks until `BZ_STREAM_END`.
   - Writes the resulting `.bz2` stream to a temporary output file and removes `content.temp_dir`.

## What is preserved

- **Preserved identically**: the concatenated uncompressed payload (subject to lossless optimization of the inner file by child processors).
- **May change**: multi-stream bzip2 files are collapsed into a single bzip2 stream; block size becomes `9` (900 KB) regardless of the original block size (`1`–`9`).

## Metadata and `--no-meta`

`Bzip2Processor` ignores `ProcessingOptions::preserve_metadata` (the bzip2 stream format carries no file metadata). `ProcessingOptions::preserve_metadata` still applies to any child processor that runs on the extracted inner file.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: implemented (decodes all concatenated bzip2 streams of both files with `decode_bzip2()` and compares the raw byte vectors), but unreachable from `ProcessorExecutor` because `can_recompress()` is `false` (see [Verification](Verification)).
- **Always-on rebuild verification**: because `checks_own_rebuild()` is `false`, `ProcessorExecutor` automatically runs `compare_reextraction()` in Phase 3, re-extracting the rebuilt `.bz2` file and confirming that the inner file's size, CRC32, and 64-bit FNV-1a fingerprint match what went into `finalize_extraction()`.

## Damaged and unusual input

- **Corrupt data (`BZ_DATA_ERROR`)**, **non-bzip2 input (`BZ_DATA_ERROR_MAGIC` on the first stream)**, **trailing garbage after the last stream (`BZ_DATA_ERROR_MAGIC` after the first stream)**, or **truncated stream** (`ret == BZ_OK` when all input has been consumed and output buffer still has room): `decode_bzip2()` returns `std::nullopt` with a descriptive reason; `prepare_extraction()` logs a `Warning` (`"Damaged bzip2 stream (...), left as is"`) and returns `std::nullopt` (`SkipReason::NothingToDo`).
- **Other `bzlib` error codes** (such as memory errors): throws `std::runtime_error`.
- **Streams larger than 4 GiB**: input is fed in `UINT_MAX`-sized chunks during both decoding and encoding to avoid 32-bit `avail_in` truncation.

## Design choices

- **Manual concatenated-stream loop**: `bzlib` stops at the first `BZ_STREAM_END`, so `decode_bzip2()` re-initializes `bz_stream` until the entire input buffer is consumed, matching `bzip2`/`bunzip2` behavior on concatenated streams (commit [`181c9a0`](https://github.com/Snesnopic/chisel/commit/181c9a0)).
- **Explicit EOF check and `UINT_MAX` chunking**: prior to commit [`5424ed2`](https://github.com/Snesnopic/chisel/commit/5424ed2), a truncated `.bz2` hung indefinitely (`BZ_OK` with no progress), and inputs exceeding 4 GiB truncated `avail_in` to `size mod 2^32`. Checking `ret == BZ_OK && pos == compressed.size() && strm.avail_out > 0` terminates truncated streams cleanly with a `Warning`, and chunking at `UINT_MAX` (with `BZ_RUN` before the last stretch and `BZ_FINISH` on the last) handles >4 GiB buffers safely.

## Measured results

No measurements are documented for this processor.

## Limitations

- Holds the entire compressed and uncompressed stream in memory at once.
- Collapses multi-stream (e.g., `pbzip2`-created) bzip2 files into a single stream, removing parallel-decode stream boundaries if the rebuilt file is smaller.
- Extension stripping only checks exact lowercase `.bz2` (`inner_name.extension() == ".bz2"`), falling back to `.dec` for uppercase `.BZ2` or other extensions.

## Source

- Header: [`libchisel/include/bzip2_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/bzip2_processor.hpp)
- Implementation: [`libchisel/src/processors/bzip2_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/bzip2_processor.cpp)
