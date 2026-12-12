# BrotliProcessor

`BrotliProcessor` is a pure stream container processor for Brotli (`.br`) files. It decompresses the Brotli stream so chisel can recursively optimize the inner file (for example, a web asset or `.tar` inside `.tar.br`), then re-encodes the payload with `libbrotlienc` at maximum quality (`11`) and maximum standard window size (`lgwin = 24`, 16 MiB).

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.br` | `application/x-brotli`, `application/brotli` |

- `can_recompress()`: `false`
- `can_extract_contents()`: `true`
- **Relation to other stream processors**: follows the same pure-container decode-before-tempdir pattern as [Bzip2Processor](Bzip2Processor), [LzmaProcessor](LzmaProcessor), [ZstdProcessor](ZstdProcessor), and [Lz4Processor](Lz4Processor).

## How it works

1. **Decode (`prepare_extraction` -> `decode_brotli`)**:
   - Reads the entire input file into memory and creates a `BrotliDecoderState` (`BrotliDecoderCreateInstance()`).
   - Decompresses the stream in 64 KiB (`65536`-byte) output chunks via `BrotliDecoderDecompressStream()` while `result == BROTLI_DECODER_RESULT_NEEDS_MORE_OUTPUT`.
   - Checks that decoding ends with `BROTLI_DECODER_RESULT_SUCCESS` and `available_in == 0` (Brotli does not support concatenated streams, so leftover input indicates trailing data and `BROTLI_DECODER_RESULT_NEEDS_MORE_INPUT` indicates truncation). On any stream error, truncation, or trailing data, logs a `Warning` and returns `std::nullopt` without creating a temporary directory.
2. **Inner file naming**: creates a temporary directory (`make_temp_dir_for(input_path, "brotli")`). Strips `.br` if present so the inner extension is visible to `MimeDetector` and extension fallback, or falls back to `short_name(input_path) + ".dec"`. Writes the decompressed bytes to that file and returns it in `ExtractedContent` for recursive optimization.
3. **Re-encode (`finalize_extraction`)**:
   - Reads the (possibly optimized) inner file back into memory.
   - Compresses it in one call with `BrotliEncoderCompress(11, 24, BROTLI_DEFAULT_MODE, raw_data.size(), raw_data.data(), &out_size, output_data.data())` (quality `11`, `lgwin = 24`, generic mode `BROTLI_DEFAULT_MODE`), into a buffer sized by `BrotliEncoderMaxCompressedSize()`.
   - Writes the resulting `.br` stream to a temporary output file and removes `content.temp_dir`.

## What is preserved

- **Preserved identically**: the uncompressed payload (subject to lossless optimization of the inner file by child processors).
- **May change**: Brotli quality, window size (`lgwin = 24`), encoding mode (`BROTLI_DEFAULT_MODE`), and internal metablock layout (including any Brotli metadata metablocks, which are not preserved as separate blocks).

## Metadata and `--no-meta`

`BrotliProcessor` ignores `ProcessingOptions::preserve_metadata`. `ProcessingOptions::preserve_metadata` is still forwarded by `ProcessorExecutor` to any child processor running on the extracted inner file.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: implemented (decodes both files with `decode_brotli()` and compares the raw byte vectors), but unreachable from `ProcessorExecutor` because `can_recompress()` is `false` (see [Verification](Verification)).
- **Always-on rebuild verification**: because `checks_own_rebuild()` is `false`, `ProcessorExecutor` runs `compare_reextraction()` in Phase 3, re-extracting the rebuilt `.br` file and confirming that the inner file's size, CRC32, and 64-bit FNV-1a fingerprint match what went into `finalize_extraction()`.

## Damaged and unusual input

- **Corrupt Brotli stream**: when `BrotliDecoderDecompressStream()` returns `BROTLI_DECODER_RESULT_ERROR`, error codes `<= BROTLI_DECODER_ERROR_INVALID_ARGUMENTS` (invalid arguments, allocation failures, unreachable states) throw `std::runtime_error`; all stream-level error codes return `std::nullopt` with `BrotliDecoderErrorString(code)`.
- **Truncated stream (`BROTLI_DECODER_RESULT_NEEDS_MORE_INPUT`)** or **trailing bytes after stream end (`available_in > 0` after `BROTLI_DECODER_RESULT_SUCCESS`)**: `decode_brotli()` returns `std::nullopt` (`"stream ends early"` or `"data after the end of the stream"`).
- In all damaged/truncated/trailing cases, `prepare_extraction()` logs a `Warning` (`"Damaged brotli stream (...), left as is"`) and returns `std::nullopt` (`SkipReason::NothingToDo`).

## Design choices

- **Rejecting trailing bytes and truncation**: Brotli has no stream concatenation specification, so leftover bytes after `BROTLI_DECODER_RESULT_SUCCESS` or `NEEDS_MORE_INPUT` at EOF indicate a malformed or truncated file and are left untouched with a `Warning` rather than silently truncated (commits [`bc7a624`](https://github.com/Snesnopic/chisel/commit/bc7a624), [`5424ed2`](https://github.com/Snesnopic/chisel/commit/5424ed2)).
- **Separating internal errors from bad inputs**: checking `code <= BROTLI_DECODER_ERROR_INVALID_ARGUMENTS` keeps allocation and API failures as `[ERROR]` while routing stream format errors to `Warning` (commit [`5424ed2`](https://github.com/Snesnopic/chisel/commit/5424ed2)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Holds the entire compressed and uncompressed stream in memory at once.
- Always encodes with `BROTLI_DEFAULT_MODE` rather than trying `BROTLI_MODE_TEXT` or `BROTLI_MODE_FONT`.
- Does not use large-window Brotli (`lgwin > 24`, non-RFC 7932); standard RFC 7932 maximum `lgwin = 24` is used.
- Extension stripping checks exact lowercase `.br`, falling back to `.dec` for uppercase `.BR` or other extensions.

## Source

- Header: [`libchisel/include/brotli_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/brotli_processor.hpp)
- Implementation: [`libchisel/src/processors/brotli_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/brotli_processor.cpp)
