# OOXMLProcessor

`OOXMLProcessor` optimizes Office Open XML (OOXML) and Open Packaging Conventions (OPC) documents — including Word, Excel, PowerPoint, Visio, Office themes, XPS, DWFx, and 3MF files. It extracts every regular file from the ZIP package so chisel's other processors can shrink the embedded XML, images, and media, then rewrites the ZIP container with Zopfli deflate compression and strips Office's `0xA220` growth-hint padding while preserving ZIP headers and entry order.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.docx`, `.docm`, `.dotm`, `.dotx`, `.xlsx`, `.xlsm`, `.xltm`, `.xltx`, `.xlsb`, `.xlam`, `.pptx`, `.pptm`, `.potm`, `.potx`, `.ppsm`, `.ppsx`, `.ppam`, `.sldx`, `.sldm`, `.thmx`, `.vsdx`, `.vsdm`, `.vssx`, `.vssm`, `.vstx`, `.vstm`, `.xps`, `.oxps`, `.dwfx`, `.3mf` | `application/vnd.openxmlformats-officedocument.wordprocessingml.document`, `application/vnd.openxmlformats-officedocument.wordprocessingml.template`, `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`, `application/vnd.openxmlformats-officedocument.spreadsheetml.template`, `application/vnd.openxmlformats-officedocument.presentationml.presentation`, `application/vnd.openxmlformats-officedocument.presentationml.template`, `application/vnd.ms-excel.sheet.binary.macroenabled.12`, `application/vnd.ms-excel.addin.macroenabled.12`, `application/vnd.ms-powerpoint.addin.macroenabled.12`, `application/vnd.ms-officetheme`, `application/vnd.ms-visio.drawing.macroenabled.12`, `application/vnd.ms-visio.stencil`, `application/vnd.ms-visio.stencil.macroenabled.12`, `application/vnd.ms-visio.template`, `application/vnd.ms-visio.template.macroenabled.12`, `application/vnd.ms-xpsdocument`, `application/oxps`, `model/vnd.dwfx+xps`, `application/vnd.ms-package.3dmanufacturing-3dmodel+xml` |

- `can_recompress()`: `false`
- `can_extract_contents()`: `true`
- `checks_own_rebuild()`: `true`
- Only `OOXMLProcessor` handles these formats. `.vsdx` is matched by extension only because its sniffed MIME type is shared with binary `.vsd` files (which are CFBF containers handled by [CfbfProcessor](CfbfProcessor)).

`OOXMLProcessor` shares its ZIP rewriting and signature detection utilities (`zip_rewriter.cpp` and `archive_manifest.cpp`) with [OdfProcessor](OdfProcessor) and [ArchiveProcessor](ArchiveProcessor).

## How it works

### Phase 1: Extraction (`prepare_extraction`)

1. **ZIP magic check**: reads the first 4 bytes of the input file and checks for `"PK\x03\x04"`. Encrypted Office documents are OLE/CFBF storages rather than ZIP archives; any file lacking the local ZIP header signature is logged at `Info` and skipped (`std::nullopt`).
2. **Header-preserving ZIP extraction (primary path)**: calls `read_zip_manifest()` ([`libchisel/src/utils/zip_rewriter.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/zip_rewriter.cpp)). Parses the End of Central Directory (and ZIP64 end/locator records if present), validates central directory records, local headers, and data descriptors against bounds and cross-header consistency, and records raw headers, offsets, physical order, and any trailing bytes. Every unencrypted stored or deflated regular file whose inflated bytes match its stored CRC-32 is extracted under `temp_dir` via `entry_extraction_path()` (sanitizing paths against directory traversal and falling back to `.chisel-<n>/entry<ext>` on collisions or overlong paths). Directories, symlinks, encrypted entries, entries using other compression methods, and entries failing CRC verification are not extracted and are kept verbatim.
3. **No `libarchive` fallback**: since 2.2.0 (commit [`53dbbe9`](https://github.com/Snesnopic/chisel/commit/53dbbe9)) a ZIP `read_zip_manifest()` declines is left as it is with a `Warning` (`"Zip layout chisel can't read (damaged, split or holding records it doesn't handle), left as is"`): `libarchive` rebuilt it from whatever entries it found, leaving out the rest, and the check compared the result with that same partial reading (see [ArchiveProcessor](ArchiveProcessor#damaged-and-unusual-input)).
4. **Recursive optimization (Phase 2)**: `ProcessorExecutor` recursively analyzes and optimizes every extracted part (such as XML documents via [XmlProcessor](XmlProcessor) and embedded images via [PngProcessor](PngProcessor), [ZopfliPngProcessor](ZopfliPngProcessor), [JpegProcessor](JpegProcessor), and others).

### Phase 3: Rebuilding (`finalize_extraction`)

1. **Primary path (`rewrite_zip`)**: calls `write_zip_manifest()` with `ZipWriteOptions{.deflate_stored = true, .keep_trailing = true}`:
   - Processes entries in physical order in `256 MiB` (`kBatchBytes`) batches, sorting each batch largest-first and compressing on `ThreadPool::parallel_for`.
   - Because `deflate_stored = true`, both originally deflated and originally stored regular files may be deflated (unless a file is a leading `"mimetype"` entry, which always stays stored).
   - For each non-empty deflatable entry: first compresses with `zlib` level `9` (`Z_DEFAULT_STRATEGY`, `memLevel = 9`, raw deflate). If `zlib` achieves `<= 90%` of the uncompressed size, also runs `libdeflate` level `12` and `ZopfliCompressor` (`ZopfliFormat::DEFLATE`, `options.iterations` below `200,000` bytes and `options.iterations_large` at or above) and keeps the smallest stream.
   - If the file's content did not change and the original stored/compressed bytes are already `<= best.size()`, the original compressed bytes are copied verbatim. For originally stored entries whose deflated result is not smaller, the entry stays stored.
   - Strips Microsoft Office's `0xA220` growth-hint extra field from local and central headers (`without_padding()`), updates only CRC, sizes, offsets, compression method (bumping version-needed-to-extract to `2.0` if switching from stored to deflated), data descriptors, and central/ZIP64 directory records, and copies all other header fields, inter-entry gaps, prefixes, archive comments, and trailing bytes verbatim. Preserves stored-entry power-of-two alignment if detected (`stored_alignment()`).
   - Runs `compare_zip_manifest()` before accepting the output.
2. **Cleanup**: removes `temp_dir` and returns the temporary rebuilt path. `ProcessorExecutor` replaces the original only if the rebuilt file is strictly smaller.

## What is preserved

- **Preserved identically**: every entry's raw filename bytes (or Info-ZIP Unicode path extra field `0x7075`), central and local entry order, DOS timestamps, flags, attributes, extra fields (except `0xA220` growth-hint padding and recalculated alignment fields), entry and archive comments, ZIP64 structures, data descriptor format, archive prefix and inter-entry gaps, trailing data after EOCD, non-extracted entries (directories, symlinks, encrypted or non-deflate entries), and the uncompressed bytes of untouched parts.
- **May change**: compressed payloads of parts (deflated with `zlib` 9, `libdeflate` 12, or Zopfli), stored entries converted to deflated (with version-needed-to-extract raised to `2.0` when needed), removal of `0xA220` growth-hint extra fields, updated CRCs/sizes/offsets, and optimized bytes of embedded parts modified in Phase 2.

## Metadata and `--no-meta`

`OOXMLProcessor` itself does not inspect `ProcessingOptions::preserve_metadata` or strip package metadata parts (such as `docProps/core.xml` or `docProps/app.xml`). However, `--no-meta` is passed down to the Phase 2 processors that optimize extracted parts inside the package (for example stripping EXIF/XMP from embedded images or comments from embedded XML).

## Verification

- `checks_own_rebuild()`: `true` (runs built-in verification before returning from `finalize_extraction()`):
  - **Primary path (`compare_zip_manifest`)**: re-parses the rebuilt ZIP with `read_layout()`, checks identical entry count, physical order, archive comment, masked local and central headers (ignoring `0xA220`, alignment fields, and rewritten size/CRC/offset/method/version fields), stored-entry alignment, and data descriptor format. Verifies verbatim-copied entries byte-for-byte against the source, inflates and byte-compares every rewritten entry against its file on disk with CRC-32 check, and finally opens and reads all entries through an independent `libarchive` pass (`zip:!mac-ext`). Any discrepancy removes the temporary file and throws `std::runtime_error`.
- `get_raw_checksum()`: returns `""`. `raw_equal()` is not overridden and is never called by `ProcessorExecutor` because `can_recompress()` is `false` (see [Verification](Verification)).

## Damaged and unusual input

- **Digitally signed (`is_signed()`)**: delegates to `archive_is_signed()`, which checks for `"PK\x03\x04"` magic, an APK Signature Scheme v2+ block, and signature entries including OPC `_xmlsignatures/*` and `package/services/digital-signature/*`, `META-INF/*.sf`/`.rsa`/`.dsa`/`.ec`/`cose.sig`/`sig-*`/`documentsignatures.xml`/`macrosignatures.xml`/`packagesignatures.xml`/`signatures.xml`, `appxsignature.p7x`, `appxblockmap.xml`, `.signature.p7s`, and `/_codesignature/`. Signed packages are skipped in Phase 1 with `SkipReason::Signed` unless `--break-signatures` is given.
- **Encrypted Office documents (OLE/CFBF) or non-ZIP files**: rejected by the `"PK\x03\x04"` magic probe, logged at `Info` (`"Not a zip package, skipped: ..."`), and left untouched (`SkipReason::NothingToDo`).
- **Per-entry CRC mismatch in `read_zip_manifest()`**: logs a `Warning` (`"Entry ... doesn't match its CRC, kept as it is"`), deletes the partial extracted file, and copies that entry verbatim during rebuild.
- **Corrupt or unreadable ZIP**: if `read_zip_manifest()` declines the layout, logs a `Warning` and returns `std::nullopt`, leaving the file untouched.
- **Damaged entries the rebuild check trips on**: when the rebuilt ZIP passes every header and data check but `libarchive` refuses it, and refuses the source too (entries copied as they were because they don't decode or don't match their CRC), `rewrite_zip()` throws `DamagedZip` and the file is logged as a `Warning` (`"Damaged zip (<libarchive's message>), left as is"`) and left untouched (since 2.2.0, commit [`53dbbe9`](https://github.com/Snesnopic/chisel/commit/53dbbe9); before, `[ERROR]`).
- **Split/multi-disk archives or central directory digital signatures**: `read_zip_manifest()` declines them (`std::nullopt`) and they are left as they are.

## Design choices

- **Custom header-preserving ZIP rewriter (`zip_rewriter.cpp`)**: `libarchive`'s ZIP writer drops extra fields, comments, raw filename bytes, and flags; rewriting ZIPs directly preserves OPC/Office headers verbatim while running `zlib` 9, `libdeflate` 12, and Zopfli in parallel and stripping Office's `0xA220` growth-hint padding (commit [`ed17f88`](https://github.com/Snesnopic/chisel/commit/ed17f88)).
- **Deflating stored entries (`deflate_stored = true`)**: unlike ODF or EPUB, OPC imposes no uncompressed-entry requirement, so deflating stored entries shrinks packages further (commit [`5b92b45`](https://github.com/Snesnopic/chisel/commit/5b92b45)).
- **90% threshold for `libdeflate` and Zopfli**: entries that `zlib` 9 shrinks by less than 10% (such as already-compressed embedded JPEGs or PNGs) gain very little from slower passes at a high CPU cost, so `libdeflate` 12 and Zopfli run only when `zlib` reaches `<= 90%` of the uncompressed size.
- **Skipping encrypted Office documents early**: password-protected `.docx`/`.xlsx`/`.pptx` files are wrapped in OLE/CFBF containers, so checking `"PK\x03\x04"` avoids passing them to the ZIP reader (commit [`2de42c7`](https://github.com/Snesnopic/chisel/commit/2de42c7)).
- **Extension-only matching for `.vsdx`**: Visio `.vsdx` shares its sniffed MIME type with legacy binary `.vsd` files, so `.vsdx` is declared only in `get_supported_extensions()` (commit [`c52fb5e`](https://github.com/Snesnopic/chisel/commit/c52fb5e)).
- **Stored-entry alignment evidence rule**: without a `0x1986`/`0xD935` extra field, accidental alignment in a `.docx` file caused a 15-byte growth until alignment preservation was gated on either a padding field or at least 16 bits of combined alignment evidence (`count * log2(alignment) >= 16`) (commit [`6b0a87d`](https://github.com/Snesnopic/chisel/commit/6b0a87d)).

## Measured results

No standalone size or timing measurements are documented for `OOXMLProcessor`.

## Limitations

- Password-protected (OLE-wrapped) Office documents are skipped rather than decrypted or recompressed.
- Individual ZIP entries that are encrypted or use compression methods other than Store (`0`) or Deflate (`8`) are copied verbatim without extracting or recompressing their contents.
- In the `zip_rewriter` path, entries whose sizes or offsets would overflow a non-ZIP64 32-bit header field (without pre-existing ZIP64 slots) fail `write_zip_manifest()` and abort the rebuild.

## Source

- Header: [`libchisel/include/ooxml_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/ooxml_processor.hpp)
- Implementation: [`libchisel/src/processors/ooxml_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/ooxml_processor.cpp)
- Shared ZIP rewriter: [`libchisel/include/zip_rewriter.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/zip_rewriter.hpp), [`libchisel/src/utils/zip_rewriter.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/zip_rewriter.cpp)
- Shared archive manifest and signature detection: [`libchisel/include/archive_manifest.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/archive_manifest.hpp), [`libchisel/src/utils/archive_manifest.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/archive_manifest.cpp)
