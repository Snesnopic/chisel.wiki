# ZarchiveProcessor

`ZarchiveProcessor` recompresses ZArchive (`.wua` Wii U archives and `.zar`) files block by block by decoding each 64 KiB block and trying Zstandard levels `19` and `22` without the frame content-size header, keeping the smallest round-trip-verified result, then rebuilding the offset records, section offsets, and footer SHA-256 hash.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.wua`, `.zar` | `application/x-zarchive` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`
- **MIME detection and relation to [ZstdProcessor](ZstdProcessor)**: because a ZArchive normally starts with a raw zstd frame (`0x28 0xB5 0x2F 0xFD`), `qadmimes` classifies it as zstd and would send it to `ZstdProcessor`. `MimeDetector::detect()` ([`libchisel/src/utils/mime_detector.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/mime_detector.cpp)) intercepts every `.wua` file and every `.zar` file that opens with the zstd magic (`0x28 0xB5 0x2F 0xFD`) or ends with the ZArchive footer magic (`0x16 0x9F 0x52 0xD6`) as `application/x-zarchive` before consulting `qadmimes`.
- **Shared design**: follows the same 64 MiB batch streaming, per-block round-trip decode check, and post-write index read-back architecture as [ChdProcessor](ChdProcessor) and [CsoProcessor](CsoProcessor).

## How it works

Layout parsing and rebuilding follow ZArchive's `zarchivewriter.cpp`.

1. **Footer and offset record validation (`open_archive`)**:
   - Reads the 144-byte big-endian footer at EOF and checks `magic == 0x169f52d6`, `version == 0x61bf3a01` (v1), `total == file_size`, section bounds for all 6 sections (`kData`, `kRecords`, `kNames`, `kTree`, `kMetaDirectory`, `kMetaData`), and that `kRecords` size is a non-zero multiple of `40` bytes (`8`-byte base offset + `16` two-byte `length - 1` fields).
   - Requires the standard contiguous section layout (`kData` at `0`, `kRecords` at `align8(kData.size)`, then `kNames`, `kTree`, `kMetaDirectory`, `kMetaData` back-to-back ending at `size - 144`).
   - Parses every 40-byte offset record into per-block `(offset, length)` vectors and verifies that the records account for exactly `kData.size` and contain no extra trailing records.
2. **Streaming input hash and 64 MiB batching**:
   - Opens two streaming SHA-256 instances (`in_hash` and `out_hash`) backed by `qpdf`'s `QPDFCryptoProvider::getImpl()`.
   - Processes blocks in batches of `1024` blocks (`kBatch`, at most 64 MiB uncompressed per batch) in parallel on `ThreadPool::parallel_for()`, checking `ThreadPool::stop_requested()` between batches (`Interrupted`) and feeding every input chunk into `in_hash`.
3. **Per-block decode and candidate search (`recompress_block`)**:
   - **Decode (`decode_block`)**: a block whose stored length is `65536` (`kBlock`) is raw uncompressed data; any shorter block is decoded via `ZSTD_decompressDCtx()` and must yield exactly `65536` bytes (otherwise throws `Damaged`).
   - **Candidates (`encode_block`)**: encodes the 64 KiB block with `ZSTD_compress2()` at levels `19` and `22` with `ZSTD_c_contentSizeFlag = 0` (omitting the 2-byte content size in favor of a 1-byte window descriptor).
   - **Acceptance and round-trip check**: a candidate must be strictly smaller than the current best (starting at the block's original stored length) and must decode back to the exact 64 KiB block via `decode_block()`. If neither level beats the stored block, the original block bytes are copied verbatim.
4. **Input SHA-256 verification (`hash_matches`)**: after all data batches finish, hashes the remaining input sections (`kData.size` through EOF, with the 32-byte footer hash field at footer offset `96` zeroed) into `in_hash` and compares against `a.footer.hash`. On mismatch, closes the output, logs a `Warning`, and copies the input unchanged.
5. **Section rebuild, output SHA-256, and read-back check**:
   - Zero-pads the new data section to an 8-byte boundary (`align8`), rebuilds all 40-byte offset records from `newlen`, shifts footer offsets for `kNames`, `kTree`, `kMetaDirectory`, and `kMetaData` by the bytes saved, and copies those four sections verbatim (file-tree offsets count uncompressed bytes and do not change).
   - Sets `nf.total`, hashes the 144-byte footer with its 32-byte hash field zeroed into `out_hash`, writes the resulting SHA-256 digest into footer offset `96`, and writes the footer.
   - Logs any candidate round-trip failures as `[ERROR]`, then re-opens the written archive with `open_archive()` and verifies that `check.length == newlen` (throwing `std::runtime_error` on mismatch).

## What is preserved

- **Preserved identically**: every 64 KiB uncompressed block's bytes, block count and order, `kNames` (name table), `kTree` (file tree), `kMetaDirectory` and `kMetaData` sections byte-for-byte, archive `version` (`0x61bf3a01`), and `magic` (`0x169f52d6`).
- **May change**: compressed block bytes (zstd levels `19`/`22` with `contentSizeFlag = 0`), 0–7 bytes of 8-byte alignment padding after `kData`, `kRecords` offset records, footer section offsets and `total` file size, and the footer SHA-256 integrity hash.

## Metadata and `--no-meta`

`ZarchiveProcessor` ignores `ProcessingOptions::preserve_metadata`. Both `kMetaDirectory` and `kMetaData` sections (as well as `kNames` and `kTree`) are always copied verbatim regardless of `--no-meta`.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)` (called in Phase 2 when `--verify-checksums` is set):
  - For files that `open_archive()` cannot rewrite (unsupported version, empty, non-standard section layout, or damaged), falls back to streaming byte-for-byte comparison in 1 MiB chunks.
  - Otherwise verifies matching block count, matching section sizes and verbatim byte equality for `kNames`, `kTree`, `kMetaDirectory`, and `kMetaData`, and compares every 64 KiB block in parallel 1024-block batches (fast-pathing blocks with identical raw bytes, else decoding both with `decode_block()`).
  - Simultaneously computes SHA-256 over `b` and verifies `hash_matches(y, hash)` against `b`'s footer digest.
- **Internal read-back checks (always on)**: verifies the input archive's SHA-256 before finalizing, decodes back every zstd candidate block before accepting it, and re-parses the written output's footer and offset records with `open_archive()`.

## Damaged and unusual input

- **Unknown version (`!= 0x61bf3a01`)**, **no data blocks (`kRecords.size == 0`)**, **non-standard section layout** (sections not laid out back-to-back as ZArchive writes them), or **extra trailing offset records**: logged at `Info` and copied unchanged.
- **Not a ZArchive file** (`size <= 144` or wrong magic), **footer `total != file_size`**, **section out of range**, **bad offset records**, **truncated file**, **block that fails to decode to 64 KiB**, or **input SHA-256 mismatch**: throws internal `Damaged`, logged as a `Warning` (`"Damaged ZArchive (...), left as is"`), and copies the input unchanged.
- **Candidate fails round-trip decode**: discarded (block keeps its original bytes) and counted in `count.failures`, logged as an `Error` after all batches finish.

## Design choices

- **Omitting `contentSizeFlag` (`ZSTD_c_contentSizeFlag = 0`)**: every compressed block in ZArchive decodes to a fixed 64 KiB buffer (`ZSTD_decompress` in `ZArchiveReader` does not require the frame content size field), so disabling `contentSizeFlag` replaces the 2-byte content size with a 1-byte window descriptor, saving 1 byte per compressed block (commit [`a4550f4`](https://github.com/Snesnopic/chisel/commit/a4550f4)).
- **Trying both zstd level `19` and level `22`**: ultra level `22` is not strictly smaller than level `19` on every 64 KiB block; testing both and keeping the smaller avoids regressions while only replacing a block when a verified candidate beats its original length (commit [`a4550f4`](https://github.com/Snesnopic/chisel/commit/a4550f4)).
- **Checking input SHA-256 while streaming**: hashing input chunks during the block loop verifies the archive's integrity in a single pass with no extra read pass (commit [`a4550f4`](https://github.com/Snesnopic/chisel/commit/a4550f4)).
- **Reusing `qpdf`'s SHA-256 provider**: uses `QPDFCryptoProvider::getImpl()` (`SHA2_init(256)`) rather than adding a new cryptography dependency (commit [`a4550f4`](https://github.com/Snesnopic/chisel/commit/a4550f4)).
- **Early MIME routing in `MimeDetector`**: intercepts `.wua` and `.zar` before `qadmimes` so ZArchive files are not misclassified as standalone zstd streams for [ZstdProcessor](ZstdProcessor) (commit [`a4550f4`](https://github.com/Snesnopic/chisel/commit/a4550f4)).

## Measured results

Maintainer measurement using `chsl` (4 threads, `--verify-checksums`, commit [`a4550f4`](https://github.com/Snesnopic/chisel/commit/a4550f4)):

| Sample | Original size | Recompressed size | Reduction | Time |
| :--- | ---: | ---: | ---: | ---: |
| Wii U game in `.wua` format (653 files) | 2,818,845,862 bytes | 2,799,210,054 bytes | `-0.70%` | 1 min 48 s |

Verified with `ZArchiveReader` (ZArchive [`965b66c`](https://github.com/Exzap/ZArchive/commit/965b66c)) reading all 653 contained files with identical SHA-256 hashes, and independent footer SHA-256 verification.

## Limitations

- Only supports ZArchive v1 (`version == 0x61bf3a01`) whose 6 sections follow ZArchive's standard contiguous layout; archives with non-standard section ordering or extra offset records are left unchanged with `Info`.
- Does not extract and recompress the individual files stored inside the ZArchive (operates purely at the 64 KiB zstd block layer).
- Files with `.zar` extension whose first block is raw uncompressed data (not starting with the zstd magic) AND whose footer is corrupt (missing the footer magic) will not be routed to `ZarchiveProcessor` by `MimeDetector::is_zarchive()`, falling back to extension matching instead.

## Source

- Header: [`libchisel/include/zarchive_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/zarchive_processor.hpp)
- Implementation: [`libchisel/src/processors/zarchive_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/zarchive_processor.cpp)
- MIME routing: [`libchisel/src/utils/mime_detector.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/mime_detector.cpp)
