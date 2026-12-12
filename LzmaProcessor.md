# LzmaProcessor

`LzmaProcessor` is a pure stream container processor for `.xz` and legacy `.lzma` files. It decompresses the stream with `liblzma` so chisel can recursively optimize the inner file (such as a `.tar` inside `.tar.xz`), then re-encodes in the original container format at preset `9 | LZMA_PRESET_EXTREME` — for `.xz`, also running a fast sampled trial across BCJ (Branch/Call/Jump) executable filters and testing the original file's own filter chain in parallel to keep the smallest valid output.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.xz`, `.lzma` | `application/x-xz`, `application/x-lzma` |

- `can_recompress()`: `false`
- `can_extract_contents()`: `true`
- **Relation to other stream processors**: follows the same pure-container decode-before-tempdir pattern as [Bzip2Processor](Bzip2Processor), [ZstdProcessor](ZstdProcessor), [Lz4Processor](Lz4Processor), and [BrotliProcessor](BrotliProcessor).

## How it works

1. **Decode (`prepare_extraction` -> `decode_lzma`)**:
   - Reads the full input file into memory and initializes `lzma_auto_decoder(&strm, UINT64_MAX, LZMA_CONCATENATED)`, which accepts both `.xz` (including concatenated multi-stream `.xz` files) and legacy `.lzma` streams.
   - Decodes in 64 KiB (`65536`-byte) chunks until `LZMA_STREAM_END`. If decoding fails with a format, options, data, or buffer error, logs a `Warning` and returns `std::nullopt` without creating a temporary directory.
2. **Inner file naming**: creates a temporary directory (`make_temp_dir_for(input_path, "lzma")`). Strips `.xz` or `.lzma` if present (exposing e.g. `.tar`), or falls back to `short_name(input_path) + ".dec"`. Writes the decompressed bytes to that file and returns it in `ExtractedContent` for recursive optimization.
3. **Source inspection (`read_source` in `finalize_extraction`)**:
   - Reads the original file's header (not its extension) using `lzma_stream_header_decode()` and `lzma_block_header_decode()` to determine:
     - whether the source is `.xz` or legacy `.lzma` (`source.xz`),
     - the `.xz` integrity check type (`CRC32`, `CRC64`, `SHA-256`, or `NONE`; defaults to `LZMA_CHECK_CRC64` if unsupported),
     - any pre-LZMA2 filters declared in the first `.xz` block (such as Delta, RISC-V BCJ, or a BCJ filter with a custom start offset).
4. **Re-encode**:
   - **Legacy `.lzma` (`!source.xz`)**: encodes with `lzma_alone_encoder()` at preset `9 | LZMA_PRESET_EXTREME` (`9e`).
   - **`.xz` (`source.xz`)**:
     - **Fast BCJ filter trial (`predict_bcj`)**: takes the whole payload if `<= 2 MiB`, or else **32 pieces of 64 KiB** spread evenly across the payload at **16-byte-aligned** offsets (preserving instruction alignment across architectures). Encodes the sample in parallel on `ThreadPool` at preset `0` (`LZMA_CHECK_NONE`) with no filter and each of 7 BCJ filters in order: `X86`, `ARM`, `ARMTHUMB`, `POWERPC`, `IA64`, `SPARC`, `ARM64`. Returns the winning filter if it beats no filter (ties favor earlier entries, keeping `ARM64` last).
     - **Full-file candidate search at `9e`**: builds a candidate list containing (1) no filter + LZMA2, (2) the predicted BCJ filter + LZMA2 (if any), and (3) the input's own pre-LZMA2 filter chain + LZMA2 (if not already in the list). Encodes all candidates in parallel at preset `9 | LZMA_PRESET_EXTREME` with the original's check type and `lzma2.dict_size` clamped to `[LZMA_DICT_SIZE_MIN, raw.size()]` (never larger than the uncompressed data).
     - Logs every candidate's size at `Debug` (`"xz candidates: ..."`) and keeps the smallest output.
5. **Output**: writes the compressed bytes to a temporary file and removes `content.temp_dir`.

## What is preserved

- **Preserved identically**: the concatenated uncompressed payload (after any lossless optimization of the inner file), the container format (`.xz` vs legacy `.lzma`, detected from file magic rather than extension), and the `.xz` stream's integrity check type (`NONE`, `CRC32`, `CRC64`, or `SHA-256`).
- **May change**: multi-stream `.xz` files become a single `.xz` stream; the LZMA2 dictionary size is capped to the payload size; the `.xz` filter chain may switch to no filter or to a better-compressing BCJ filter (including `ARM64`); compression settings become preset `9e`.

## Metadata and `--no-meta`

`LzmaProcessor` ignores `ProcessingOptions::preserve_metadata` (`.xz` and `.lzma` streams carry no file metadata). `ProcessingOptions::preserve_metadata` still applies to any child processor that runs on the extracted inner file.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: implemented (decodes both files with `decode_lzma()` and compares the raw bytes), but unreachable from `ProcessorExecutor` because `can_recompress()` is `false` (see [Verification](Verification)).
- **Always-on rebuild verification**: because `checks_own_rebuild()` is `false`, `ProcessorExecutor` runs `compare_reextraction()` in Phase 3, re-extracting the rebuilt stream and checking that the inner file's size, CRC32, and 64-bit FNV-1a fingerprint match what went into `finalize_extraction()`.

## Damaged and unusual input

- **Not an xz/lzma stream (`LZMA_FORMAT_ERROR`)**, **unsupported options (`LZMA_OPTIONS_ERROR`)**, **corrupt data (`LZMA_DATA_ERROR`)**, or **truncated stream (`LZMA_BUF_ERROR`)**: `decode_lzma()` returns `std::nullopt` with a reason; `prepare_extraction()` logs a `Warning` (`"Damaged xz/lzma stream (...), left as is"`) and returns `std::nullopt` (`SkipReason::NothingToDo`).
- **Other `liblzma` errors** (such as memory allocation failures): throws `std::runtime_error`.
- **Empty `.xz` stream** (zero blocks, where the byte after the 12-byte stream header is `0`): `read_source()` detects `source.xz = true` and keeps the check type with an empty source filter list.

## Design choices

- **Detecting format from magic, not extension**: a `.xz` stream named `.lzma` used to be rewritten as a legacy `.lzma` file; reading the stream header directly preserves the real container format (commit [`b512ca8`](https://github.com/Snesnopic/chisel/commit/b512ca8)).
- **Preserving the `.xz` check type**: keeping `SHA-256` instead of silently downgrading to `CRC64` costs 24 bytes per stream but preserves the file's declared integrity check (commit [`b512ca8`](https://github.com/Snesnopic/chisel/commit/b512ca8)).
- **Capping the LZMA2 dictionary to the payload size**: clamping `dict_size` to `raw.size()` produces the same compressed size at `9e` while cutting decoder memory requirements (for example, 17 MiB instead of 65 MiB on a 16 MB executable) (commit [`b512ca8`](https://github.com/Snesnopic/chisel/commit/b512ca8)).
- **Sampled preset-0 BCJ trial**: running all 7 BCJ filters over the full file at preset `0` costs more than a full `9e` encode; sampling 32 × 64 KiB 16-byte-aligned pieces picks the same winner as full-file `9e` for roughly one-tenth the cost of a single `9e` run (commit [`b512ca8`](https://github.com/Snesnopic/chisel/commit/b512ca8)).
- **Filter compatibility ordering**: `ARM64` BCJ requires `xz >= 5.4` to decode (older distros such as Ubuntu 22.04 and RHEL 9 ship `5.2.5`), so it is placed last in `kBcjFilters` so an older filter wins any tie. `RISC-V` BCJ (requiring `xz >= 5.6`), `Delta`, and BCJ filters with custom start offsets are never added by the trial — they are only tried when the input's first block already used them (commit [`b512ca8`](https://github.com/Snesnopic/chisel/commit/b512ca8)).

## Measured results

Maintainer measurements (`chsl`, 3 threads, `--verify-checksums`, 0 `[ERROR]`, every output verified with `xz -t` and decoded byte-identically, commit [`b512ca8`](https://github.com/Snesnopic/chisel/commit/b512ca8)):

| Sample | Original size | Recompressed size | Notes |
| :--- | ---: | ---: | :--- |
| Windows executable (`.xz` at `-6`) | 5,434,640 bytes | 5,083,428 bytes | Previous `9e` alone gave 5,436,364 bytes (left unchanged) |
| ARM64-filtered macOS binary | 5,100,320 bytes | 5,069,108 bytes | — |
| x86-filtered binary | 5,086,848 bytes | 5,083,428 bytes | — |
| Unfiltered ARM64 macOS binary | 5,439,608 bytes | 5,069,104 bytes | `-6.8%` with ARM64 BCJ trial |
| Node darwin-arm64 `.tar.xz` | 25,435,528 bytes | 24,471,872 bytes | Previous `9e` alone: 25,416,252 bytes |
| Mixed-content tarball | 5,693,408 bytes | 5,342,372 bytes | 5,674,744 bytes without ARM64 BCJ |
| Delta-filtered tarball | 1,128,944 bytes | 626,600 bytes | 686,864 bytes without keeping input's filter chain |

On 5 tarballs where the sampled trial selected no filter, running ARM64 BCJ over the whole file at `9e` was verified to lose by `+0.02%` to `+0.34%`.

## Limitations

- Holds the entire compressed and uncompressed stream (plus all parallel `9e` candidate outputs) in memory at once.
- Adding the `ARM64` BCJ filter to an unfiltered input produces `.xz` files that require `xz >= 5.4` (`liblzma >= 5.4`) to decode.
- Multi-stream `.xz` files are collapsed into a single stream, and only the first block's filter chain is inspected by `read_source()`.
- Extension stripping checks exact lowercase `.xz` and `.lzma`, falling back to `.dec` for uppercase extensions.

## Source

- Header: [`libchisel/include/lzma_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/lzma_processor.hpp)
- Implementation: [`libchisel/src/processors/lzma_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/lzma_processor.cpp)
