# RdbProcessor

`RdbProcessor` is a pure container processor for RDB resource archives (identified by the 16-byte ASCII header `531E98204F8542F0`). It extracts every in-bounds, non-empty payload listed in the archive's UTF-16 index table so chisel's other processors can optimize the embedded files, then packs the payloads back sequentially and updates each entry's offset and size in the index.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.rdb` | `application/x-rdb` |

- `can_recompress()`: `false`
- `can_extract_contents()`: `true`
- Only `RdbProcessor` handles RDB archives.

## How it works

### Phase 1: Extraction (`prepare_extraction`)

1. **Header and bounds check**: reads the file into memory. Requires at least `0x24` bytes (the header ends with the 8-byte content size at `0x1C`) and the 16-byte magic `"531E98204F8542F0"` at offset `0`. Reads three little-endian fields:
   - `file_num` (`uint32_t` at `0x10`),
   - `index_offset` (`uint64_t` at `0x14`),
   - `index_size` (`uint64_t` at `0x1C`), computing `content_offset = index_offset + index_size`.
   If `index_offset < 0x24` (the index would start inside the header), `content_offset < index_offset` or `content_offset > data.size()`, logs a `Warning` (`"Damaged RDB (index offsets out of bounds), left as is"`) and returns `std::nullopt`.
2. **Index walk and extraction**: creates `temp_dir` (`"rdb"`) and scans `file_num` entries starting at `index_offset` up to `content_offset`:
   - Advances past each entry's NUL-terminated (`0x0000`) UTF-16 filename (stopping early if `p_index + 16 > content_offset`).
   - Reads little-endian `uint64_t` `file_offset` (absolute offset in file) and `file_size`.
   - When `file_size > 0 && file_offset <= data.size() && file_size <= data.size() - file_offset`, writes the raw bytes to `<format_index(i)>.bin` (zero-padded to at least 4 digits, e.g. `0000.bin`) inside `temp_dir` and records the path in `content.extracted_files`.

### Phase 2: Recursive optimization

`ProcessorExecutor` identifies each extracted `.bin` file by MIME sniffing (`MimeDetector`) and optimizes it with the matching processor.

### Phase 3: Reassembly (`finalize_extraction`)

1. **Copy header and index**: re-reads the original RDB file and copies bytes `[0, content_offset)` (header and UTF-16 index table) verbatim into the output buffer.
2. **Repack payloads and patch index**: walks the same `file_num` index entries using the identical extraction condition (`orig_size > 0 && orig_offset <= orig_data.size() && orig_size <= orig_data.size() - orig_offset`). For each extracted entry, verifies `extracted_idx < content.extracted_files.size()` (aborting with an `Error` if out of sync), reads the processed payload back from disk, writes the new 64-bit `current_write_offset` (starting at `content_offset`) and payload byte size into the index slot, and appends the payload bytes sequentially.
3. **Write and cleanup**: writes the rebuilt archive to a temporary `_final*.rdb` file, deletes `temp_dir`, and returns the temporary path. `ProcessorExecutor` replaces the original only if the rebuilt file is strictly smaller.

## What is preserved

- **Preserved identically**: the entire header (`[0, index_offset)`), all UTF-16 entry filenames and entry order in the index table, and any unextracted index slot's original offset and size fields.
- **May change**: payload contents (optimized by Phase 2 processors), each extracted entry's 64-bit offset and size in the index table, and payload layout (repacked contiguously from `content_offset`, removing any slack space or gaps between original payloads).

## Metadata and `--no-meta`

`RdbProcessor` ignores `ProcessingOptions::preserve_metadata` on the archive structure itself (filenames and header bytes are preserved verbatim). However, `--no-meta` applies to the extracted payload files optimized in Phase 2.

## Verification

- `get_raw_checksum()`: returns `""`. `raw_equal()` is not overridden and is never called by `ProcessorExecutor` because `can_recompress()` is `false` (see [Verification](Verification)).
- **Automatic rebuild check**: `checks_own_rebuild()` is `false`, so in Phase 3 `ProcessorExecutor` automatically runs `compare_reextraction()`, confirming that re-extracting every entry from the rebuilt `.rdb` file produces the exact same multiset of payload fingerprints.

## Damaged and unusual input

- **File shorter than `0x24` (36) bytes or wrong 16-byte magic**: silently returns `std::nullopt` (`SkipReason::NothingToDo`).
- **Out-of-bounds `content_offset` (or `uint64_t` wrap-around `content_offset < index_offset`)**: logs a `Warning` (`"Damaged RDB (index offsets out of bounds), left as is"`) and returns `std::nullopt`.
- **Index starting inside the 36-byte header** (`index_offset < 0x24`, since 2.2.0, commit [`b6a93a6`](https://github.com/Snesnopic/chisel/commit/b6a93a6)): the same `Warning`, file left as it is. Before, the header bytes were read as index entries and rewritten as such: the rebuilt file kept nothing of the original (a 44-byte file came out as 8 bytes) and, being smaller, replaced it; when it held nothing at all, the empty result was an `[ERROR]`. 29 of the 156 fuzzed RDB files went one of these two ways.
- **Zero-size or out-of-bounds individual entry**: skipped in both `prepare_extraction()` and `finalize_extraction()` (so indices stay aligned).
- **Index / extracted-file count mismatch during finalization**: logs an `Error`, cleans up `temp_dir`, and returns `{}` (commit [`8663f51`](https://github.com/Snesnopic/chisel/commit/8663f51)).
- **Write errors**: cleans up `temp_dir` (and any partial output) and throws `std::runtime_error`.
- **Cut header** (commit [`556f844`](https://github.com/Snesnopic/chisel/commit/556f844)): a file shorter than the 0x24-byte header, which ends with the 8-byte content size at 0x1C, isn't taken for an RDB; files of 0x21 to 0x23 bytes used to be read past their end. `finalize_extraction()` checks the header and the offsets again before rebuilding, in case the file changed in between.

## Design choices

- **Matching extraction and finalization skip conditions**: `finalize_extraction()` mirrors `prepare_extraction()`'s exact bounds and non-zero size check (`was_extracted`) and bounds-checks `extracted_idx` so malformed archives with out-of-bounds index entries cannot cause out-of-bounds vector access (commit [`8663f51`](https://github.com/Snesnopic/chisel/commit/8663f51)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Extracts all entries with a `.bin` extension (ignoring the UTF-16 filenames in the RDB index), so Phase 2 relies solely on content-based MIME sniffing (`MimeDetector`); embedded files whose formats depend on extension fallback are not recognized.
- Any unreferenced bytes or padding after `content_offset` that are not covered by an extracted index entry are omitted from the rebuilt file.
- Does not override `is_signed()`.

## Source

- Header: [`libchisel/include/rdb_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/rdb_processor.hpp)
- Implementation: [`libchisel/src/processors/rdb_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/rdb_processor.cpp)
- Endianness and index formatting helpers: [`libchisel/include/file_utils.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/file_utils.hpp)
