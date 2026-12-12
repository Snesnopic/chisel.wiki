# OdfProcessor

`OdfProcessor` optimizes OpenDocument Format (ODF) files — Writer text documents, Calc spreadsheets, Impress presentations, Draw graphics, Math formulas, and Base databases. It extracts every regular file from the ODF ZIP package so chisel's other processors can shrink the embedded XML, images, and attachments, then rewrites the ZIP container with Zopfli deflate compression while keeping stored entries (including the mandatory uncompressed leading `mimetype` entry) intact.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.odt`, `.ods`, `.odp`, `.odg`, `.odf`, `.odb` | `application/vnd.oasis.opendocument.text`, `application/vnd.oasis.opendocument.spreadsheet`, `application/vnd.oasis.opendocument.presentation`, `application/vnd.oasis.opendocument.graphics`, `application/vnd.oasis.opendocument.formula`, `application/vnd.oasis.opendocument.database` |

- `can_recompress()`: `false`
- `can_extract_contents()`: `true`
- `checks_own_rebuild()`: `true`
- Only `OdfProcessor` handles ODF formats.

`OdfProcessor` shares its ZIP rewriting and signature detection utilities (`zip_rewriter.cpp` and `archive_manifest.cpp`) with [OOXMLProcessor](OOXMLProcessor) and [ArchiveProcessor](ArchiveProcessor).

## How it works

### Phase 1: Extraction (`prepare_extraction`)

1. **Header-preserving ZIP extraction (primary path)**: calls `read_zip_manifest()` ([`libchisel/src/utils/zip_rewriter.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/zip_rewriter.cpp)). Parses the End of Central Directory (and ZIP64 structures if present), verifies central directory records, local headers, and data descriptors, and extracts every unencrypted stored or deflated regular file whose inflated content matches its CRC-32 into `temp_dir` via `entry_extraction_path()`. Directories, symlinks, encrypted entries, non-store/non-deflate entries, and entries failing CRC verification are left unextracted and copied verbatim on rebuild.
2. **No `libarchive` fallback**: since 2.2.0 (commit [`53dbbe9`](https://github.com/Snesnopic/chisel/commit/53dbbe9)) a ZIP `read_zip_manifest()` declines is left as it is with a `Warning` (`"Zip layout chisel can't read (damaged, split or holding records it doesn't handle), left as is"`): `libarchive` rebuilt it from whatever entries it found, leaving out the rest, and the check compared the result with that same partial reading (see [ArchiveProcessor](ArchiveProcessor#damaged-and-unusual-input)).
3. **Recursive optimization (Phase 2)**: `ProcessorExecutor` recursively optimizes extracted files (such as `content.xml`, `styles.xml`, `meta.xml`, and `settings.xml` via [XmlProcessor](XmlProcessor), and embedded media via [PngProcessor](PngProcessor), [ZopfliPngProcessor](ZopfliPngProcessor), [JpegProcessor](JpegProcessor), and others).

### Phase 3: Rebuilding (`finalize_extraction`)

1. **Primary path (`rewrite_zip`)**: calls `write_zip_manifest()` with `ZipWriteOptions{.deflate_stored = false, .keep_trailing = true}`:
   - Processes entries in physical file order in `256 MiB` (`kBatchBytes`) batches, sorting each batch largest-first and compressing on `ThreadPool::parallel_for`.
   - Because `deflate_stored = false`, entries that were stored uncompressed in the input (such as the leading `mimetype` entry required by the ODF specification, or uncompressed media) remain stored; only entries that were originally deflated are recompressed.
   - For each non-empty deflated entry: first runs `zlib` level `9` (`Z_DEFAULT_STRATEGY`, `memLevel = 9`, raw deflate). When `zlib` reaches `<= 90%` of the uncompressed size, also runs `libdeflate` level `12` and `ZopfliCompressor` (`ZopfliFormat::DEFLATE`, `options.iterations` below `200,000` bytes and `options.iterations_large` at or above) and keeps the smallest result.
   - If an entry's content did not change and the original compressed bytes are already `<= best.size()`, the original compressed bytes are copied verbatim.
   - Preserves all local and central headers, raw filenames, extra fields (removing only `0xA220` growth-hint padding if present and recalculating alignment padding if detected), comments, gaps, prefixes, and trailing bytes, updating only CRCs, sizes, offsets, and directory records.
   - Verifies the written archive with `compare_zip_manifest()`.
2. **Cleanup**: removes `temp_dir` and returns the temporary rebuilt path. `ProcessorExecutor` replaces the original only if the rebuilt file is strictly smaller.

## What is preserved

- **Preserved identically**: every entry's raw filename bytes (and Info-ZIP Unicode path `0x7075`), entry order (keeping `mimetype` first and uncompressed with no extra fields), compression method of stored entries (stored stays stored), DOS timestamps, flags, attributes, extra fields (other than `0xA220` padding if present), comments, ZIP64 structures, data descriptors, prefixes, gaps, trailing bytes, non-extracted entries (directories, symlinks, encrypted entries), and uncompressed bytes of untouched files.
- **May change**: deflate bitstreams of deflated entries (recompressed with `zlib` 9, `libdeflate` 12, or Zopfli), CRCs/sizes/offsets, and the contents of embedded files optimized in Phase 2.

## Metadata and `--no-meta`

`OdfProcessor` itself does not inspect `ProcessingOptions::preserve_metadata` or drop ODF metadata files (such as `meta.xml`). However, `--no-meta` applies to Phase 2 processors optimizing extracted parts inside the document (such as embedded images or XML comments).

## Verification

- `checks_own_rebuild()`: `true` (runs built-in verification before returning from `finalize_extraction()`):
  - **Primary path (`compare_zip_manifest`)**: re-parses the rebuilt ZIP with `read_layout()`, verifies entry count, physical order, archive comment, masked local and central headers, stored-entry alignment, and data descriptors; compares verbatim-copied entries byte-for-byte against the source, inflates and byte-compares every rewritten entry against its extracted file with CRC-32 check, and runs an independent `libarchive` read pass (`zip:!mac-ext`). Any mismatch deletes the temporary file and throws `std::runtime_error`.
- `get_raw_checksum()`: returns `""`. `raw_equal()` is not overridden and is never called by `ProcessorExecutor` because `can_recompress()` is `false` (see [Verification](Verification)).

## Damaged and unusual input

- **Digitally signed (`is_signed()`)**: delegates to `archive_is_signed()`, which checks for ODF signature entries `META-INF/documentsignatures.xml`, `META-INF/macrosignatures.xml`, and `META-INF/packagesignatures.xml` (as well as other ZIP package signature conventions). Signed documents are skipped in Phase 1 with `SkipReason::Signed` unless `--break-signatures` is given.
- **Per-entry CRC mismatch in `read_zip_manifest()`**: logs a `Warning` (`"Entry ... doesn't match its CRC, kept as it is"`), deletes the partial extracted file, and copies that entry verbatim on rebuild.
- **Corrupt, non-ZIP, or unreadable files**: `read_zip_manifest()` returns `std::nullopt`; the file is logged as a `Warning` and left untouched (`SkipReason::NothingToDo`).
- **Damaged entries the rebuild check trips on**: when the rebuilt ZIP passes every header and data check but `libarchive` refuses it, and refuses the source too (entries copied as they were because they don't decode or don't match their CRC), `rewrite_zip()` throws `DamagedZip` and the file is logged as a `Warning` (`"Damaged zip (<libarchive's message>), left as is"`) and left untouched (since 2.2.0, commit [`53dbbe9`](https://github.com/Snesnopic/chisel/commit/53dbbe9); before, `[ERROR]`).

## Design choices

- **Preserving stored entries (`deflate_stored = false`)**: ODF requires the leading `mimetype` entry to be stored uncompressed at offset 30 without extra fields so tools can identify the document by magic bytes; unlike [OOXMLProcessor](OOXMLProcessor), `OdfProcessor` leaves stored entries uncompressed in both the `zip_rewriter` path and the `libarchive` fallback (commits [`32e733c`](https://github.com/Snesnopic/chisel/commit/32e733c), [`db319b8`](https://github.com/Snesnopic/chisel/commit/db319b8), [`ed17f88`](https://github.com/Snesnopic/chisel/commit/ed17f88)).
- **Header-preserving ZIP rewriter (`zip_rewriter.cpp`)**: preserves original ZIP headers, flags, and extra fields while applying parallel `zlib` 9 / `libdeflate` 12 / Zopfli recompression (commit [`ed17f88`](https://github.com/Snesnopic/chisel/commit/ed17f88)).
- **90% threshold for `libdeflate` and Zopfli**: avoids spending slow deflate passes on already-compressed embedded media (such as JPEGs or PNGs) that `zlib` 9 shrinks by less than 10%.

## Measured results

No standalone size or timing measurements are documented for `OdfProcessor`.

## Limitations

- Stored entries (not just `mimetype`) are never converted to deflated because `deflate_stored = false`.
- Encrypted entries (including password-protected ODF documents whose content parts are encrypted) and entries using compression methods other than Store (`0`) or Deflate (`8`) are copied verbatim without extracting or recompressing their payloads.
- In the `zip_rewriter` path, entries whose sizes or offsets would overflow a non-ZIP64 32-bit header field (without pre-existing ZIP64 slots) fail `write_zip_manifest()` and abort the rebuild.

## Source

- Header: [`libchisel/include/odf_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/odf_processor.hpp)
- Implementation: [`libchisel/src/processors/odf_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/odf_processor.cpp)
- Shared ZIP rewriter: [`libchisel/include/zip_rewriter.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/zip_rewriter.hpp), [`libchisel/src/utils/zip_rewriter.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/zip_rewriter.cpp)
- Shared archive manifest and signature detection: [`libchisel/include/archive_manifest.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/archive_manifest.hpp), [`libchisel/src/utils/archive_manifest.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/archive_manifest.cpp)
