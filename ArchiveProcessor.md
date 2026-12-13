# ArchiveProcessor

`ArchiveProcessor` is a pure container processor that unpacks general-purpose archives (ZIP-based packages, TAR, 7z, ISO 9660, CPIO, and `ar`), feeds every extracted regular file recursively through chisel's [Processing pipeline](Processing-pipeline), and rebuilds the archive with tighter compression while preserving headers, entry order, and structural requirements such as stored-entry alignment and Rainmeter skin footers.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.zip`, `.tar`, `.tgz`, `.iso`, `.cpio`, `.jar`, `.xpi`, `.apk`, `.cbz`, `.cbt`, `.epub`, `.a`, `.ar`, `.lib`, `.7z`, `.cb7`, `.air`, `.bsz`, `.gallery`, `.gallerycollection`, `.galleryitem`, `.grs`, `.ipa`, `.ipsw`, `.ita`, `.itz`, `.nbk`, `.notebook`, `.oex`, `.osk`, `.pk3`, `.stz`, `.vlt`, `.wba`, `.wsz`, `.xap`, `.xl`, `.xmz`, `.kmz`, `.vsix`, `.nupkg`, `.appx`, `.bar`, `.rmskin`, `.zipx`, `.deb`, `.ipk`, `.ora`, `.kra`, `.ggb`, `.aab`, `.ear`, `.war` | `application/zip`, `application/x-7z-compressed`, `application/x-zip-compressed`, `application/x-tar`, `application/x-iso9660-image`, `application/x-cpio`, `application/java-archive`, `application/x-xpinstall`, `application/vnd.android.package-archive`, `application/vnd.comicbook+zip`, `application/vnd.comicbook+tar`, `application/epub+zip`, `application/x-archive`, `image/openraster`, `application/vnd.google-earth.kmz`, `application/x-krita`, `application/vnd.geogebra.file` |

- `can_recompress()`: `false`
- `can_extract_contents()`: `true`
- `checks_own_rebuild()`: `true`
- **Overlap and shared code**:
  - `.tgz` is also declared by [GzProcessor](GzProcessor). In practice, valid `.tgz` files sniff as `application/gzip` and go to `GzProcessor` (since `ArchiveProcessor` does not declare `application/gzip`). Only if MIME detection fails to match any registered processor does extension fallback return `[ArchiveProcessor, GzProcessor]`, in which case `ArchiveProcessor` is first in [`libchisel/src/utils/processor_registry.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/processor_registry.cpp) and handles extraction.
  - `ArchiveProcessor` shares its ZIP rewriting (`zip_rewriter.cpp`), `libarchive` manifest handling (`archive_manifest.cpp`), and package signature detection (`archive_is_signed()`) with [OOXMLProcessor](OOXMLProcessor) and [OdfProcessor](OdfProcessor). Unlike `OOXMLProcessor` (which sets `deflate_stored = true`), `ArchiveProcessor` leaves `deflate_stored = false` so stored ZIP entries stay stored.

## How it works

### Phase 1: Format detection and extraction (`prepare_extraction`)

1. **Format classification (`detect_format`)**: detects the file's MIME type via `MimeDetector::detect()`, maps it through `mime_to_format` ([`libchisel/include/file_type.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/file_type.hpp)), and falls back to `parse_container_format()` on the lowercase extension if needed. If the result is `ContainerFormat::Unknown`, logs a `Warning`, cleans up the temp directory, and returns `std::nullopt`.
2. **ZIP fast path (`read_zip_manifest`)**: for ZIP-backed formats (`Epub`, `Zip`, `Cbz`, `Jar`, `Xpi`, `Ora`, `Dwfx`, `Xps`, `Apk`), tries the custom ZIP/ZIP64 parser in [`libchisel/src/utils/zip_rewriter.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/zip_rewriter.cpp):
   - Scans the last `22 + 65535 + 4096` bytes for an End of Central Directory (EOCD) record, resolves optional ZIP64 locator/end records, validates that the archive is single-disk (`disk == 0`, `cd_disk == 0`, `on_disk == total`), and verifies every central directory record against its local header, bounds, and optional data descriptor.
   - Extracts only unencrypted, regular-file entries using method `0` (stored) or `8` (deflate) whose inflated bytes match the entry's CRC32. Directories, symlinks, non-regular Unix modes, encrypted entries, unsupported compression methods, and CRC-mismatched entries are left unextracted and marked for verbatim copy during rebuild.
   - Safe paths under the temp directory are resolved via `entry_extraction_path()`, which uses UTF-8 (`0x800` flag), Unicode Path extra field (`0x7075`), or CP437 conversion for naming, sanitizes directory traversal, and falls back to `.chisel-<n>/entry<ext>` if a path collides, is unsafe, or exceeds platform length limits (255 bytes per component; 200 characters total on Windows).
   - Extracted paths are returned in physical file order so chisel processes every child recursively (see [Containers](Containers)).
3. **General `libarchive` path (`read_archive_manifest`)**: for non-ZIP formats (TAR, 7z, ISO 9660, CPIO, `ar`, compressed TARs) opens the archive via `libarchive` with all filters and formats enabled (`hdrcharset=UTF-8`). Regular non-hardlink entries are extracted to disk (preserving sparse holes via `seekp` and `resize_file`), while directories, symlinks, hardlinks, and special files are recorded in `ArchiveManifest` without creating them on disk.

### Phase 3: Rebuilding (`finalize_extraction`)

4. **ZIP rebuild (`rewrite_zip`)**: when `extras` holds a `ZipManifest`:
   - Checks whether the source file ends with a 16-byte Rainmeter skin footer (`uint64_t` ZIP size + 1-byte flags + `"RMSKIN\0"`). If present, sets `keep_trailing = false` so the stale footer is not copied verbatim.
   - Computes required stored-entry alignment (`stored_alignment()`): finds the largest power of two up to `32768` bytes dividing every non-empty stored entry's data offset, keeping alignments `>= 4` only when a padding extra field (`0x1986` for USDZ or `0xD935` for `zipalign`/`apksigner`) is present on at least one stored entry, or when `stored_count * log2(alignment) >= 16`. Individual entries with a `0xD935` field declaring a larger power-of-two alignment (such as page-aligned native libraries) keep that larger alignment (`entry_alignment()`).
   - Processes entries in **256 MiB batches** (`kBatchBytes`) in parallel on `ThreadPool`, sorted largest-first within each batch:
     - Stored entries (since `deflate_stored = false`) and empty entries are kept stored; if content is unchanged, the original bytes are copied verbatim.
     - Deflated entries are compressed first with `zlib` level `9` (`memLevel = 9`, `Z_DEFAULT_STRATEGY`). Only if `zlib` achieves `<= 90%` of the uncompressed size (`best.size() * 100 <= content.size() * 90`) does chisel also run `libdeflate` level `12` and `ZopfliCompressor` (`ZopfliFormat::DEFLATE`, using `options.iterations` below `200,000` bytes and `options.iterations_large` at or above `200,000` bytes), keeping the smallest output. If an entry's content is unchanged and the original compressed bytes are already smaller or equal, the original compressed bytes are copied verbatim.
   - Strips Office growth-hint extra fields (`0xA220`), updates CRCs, sizes, offsets, data descriptors, and ZIP64 fields, pads stored entries' local headers via `align_local()` (minimum 6 bytes for `0xD935`, 4 bytes for `0x1986`) to preserve alignment, copies prefixes/gaps/trailing bytes, and rewrites the central directory and EOCD/ZIP64 records.
   - Runs `compare_zip_manifest()` before returning; if a `.rmskin` footer was detected, appends an updated 16-byte footer with the new ZIP size and original flags byte.
5. **`libarchive` rebuild (`create_with_libarchive`)**: when `extras` holds an `ArchiveManifest`, configures a `libarchive` writer for `content.format`:
   - **ZIP**: none. Before 2.2.0 a ZIP that `read_zip_manifest()` declined was rewritten here (deflate level 9, a leading stored `mimetype` without extra fields); since commit [`53dbbe9`](https://github.com/Snesnopic/chisel/commit/53dbbe9) such a file is left as it is, and the ZIP writing code was removed after 2.2.0 (commit [`64f88de`](https://github.com/Snesnopic/chisel/commit/64f88de)).
   - **TAR / CBT**: keeps the source TAR variant (`USTAR`, `PAX_INTERCHANGE`, or `GNUTAR`), defaulting to `pax_restricted`.
   - **Compressed TARs** (when `content.format` resolves to `GZip`, `BZip2`, `Xz`, or `Zstd`): keeps the TAR variant and adds the corresponding filter (`gzip` level `9`, `bzip2` level `9`, `xz` level `9`, or `zstd` level `22`).
   - **7z**: `LZMA2`, `compression-level=9`.
   - **ISO 9660**: `joliet=1`, `rockridge=1`, `pad=0`.
   - **CPIO**: preserves `POSIX`, `BIN_LE`, `SVR4_NOCRC`, or `PWB`, defaulting to standard CPIO.
   - **`ar`**: preserves GNU/SysV (`ARCHIVE_FORMAT_AR_GNU` -> `ar_svr4`, as in `.deb` and GNU static libraries) versus BSD (`ar_bsd`).
   - Verifies the archive via `compare_archive_manifest()`. (`.rmskin` packages are zips, so their footer is only handled on the ZIP path.)

## What is preserved

- **ZIP path (`zip_rewriter`)**:
  - **Preserved identically**: raw entry names (byte-for-byte), general-purpose flags, DOS timestamps, external attributes, entry comments, archive comment, all extra fields except `0xA220` growth hints and rewritten alignment padding (`0x1986`/`0xD935`), physical entry order, central directory order, data descriptor presence/signature/width, prefixes before the first local header, inter-entry gaps, trailing bytes after EOCD (or an updated `.rmskin` footer), non-extractable entries (encrypted, non-deflate methods, symlinks, directories, CRC-mismatched entries) byte-for-byte, and stored-entry alignment.
  - **May change**: compressed payload bytes of deflated entries, sizes/CRCs/offsets of entries whose content was optimized by child processors, `0xA220` growth-hint removal, and alignment padding field sizes.
- **`libarchive` path (`archive_manifest`)**:
  - **Preserved identically**: entry order, entry pathnames, types (regular files, directories, symlinks, hardlinks, special files), link targets, permissions, timestamps, ownership, and TAR/CPIO/`ar` dialect.
  - **May change**: container-level compression streams (7z LZMA2 level 9, TAR filter compression), sparse-file layout (cleared via `archive_entry_sparse_clear()` when writing back), and ISO 9660 padding (`pad=0`).

## Metadata and `--no-meta`

`ArchiveProcessor` itself does not strip archive-level metadata (timestamps, permissions, comments, extra fields) when `--no-meta` is passed. However, `ProcessingOptions::preserve_metadata` is forwarded by `ProcessorExecutor` to the child processors running on extracted files inside the archive.

## Verification

- `raw_equal()`: `ContainerProcessor`'s, never called by `ProcessorExecutor` since `can_recompress()` is `false` (see [Verification](Verification)).
- **Always-on rebuild verification (`checks_own_rebuild() == true`)**:
  - **ZIP path (`compare_zip_manifest`)**: re-parses the rebuilt ZIP with `read_layout()`, verifies identical entry count, archive comment, entry order, data descriptors, masked central and local headers (ignoring only fields a rewrite may update, `0xA220`, and alignment padding), stored-entry alignment, byte-for-byte equality of verbatim entries, full inflate + byte-by-byte + CRC32 equality of every extracted entry against its file on disk, and independently reads all entries (and inflates them when all entries are plain stored/deflate) through `libarchive` (`zip:!mac-ext`).
  - **`libarchive` path (`compare_archive_manifest`)**: re-opens the rebuilt archive via `libarchive` and checks entry-by-entry that pathname, file type, symlink/hardlink targets, and decompressed bytes match the manifest and extracted files in exact order.
  - Any mismatch deletes the temporary archive and throws `std::runtime_error`, leaving the original file untouched.

## Damaged and unusual input

- **Digitally signed (`is_signed()`)**: `archive_is_signed()` checks ZIP files (starting with `PK\x03\x04`) for an APK Signature Scheme v2+ block (`"APK Sig Block 42"` immediately before the central directory) or any entry matching:
  - `META-INF/*.sf`, `*.rsa`, `*.dsa`, `*.ec`, `cose.sig`, `sig-*` (JAR/APK/XPI),
  - `META-INF/documentsignatures.xml`, `macrosignatures.xml`, `packagesignatures.xml` (ODF),
  - `META-INF/signatures.xml` (EPUB),
  - `appxsignature.p7x`, `appxblockmap.xml` (APPX/MSIX — treated as signed even when unsigned because rewriting invalidates the block map),
  - `.signature.p7s` (NuGet),
  - `_xmlsignatures/*`, `package/services/digital-signature/*` (OPC),
  - `*/_codesignature/*` (Apple code signatures).
  Skipped in Phase 1 with `SkipReason::Signed` unless `--break-signatures` is set (see [Damaged and skipped files](Damaged-and-skipped-files)).
- **ZIP layout chisel can't read**: if `read_zip_manifest()` declines a ZIP (split/multi-disk archive, inconsistent local/central headers, overlapping ranges, out-of-bounds offsets, digital signature record inside the central directory, no end record), it is logged as a `Warning` (`"Zip layout chisel can't read (damaged, split or holding records it doesn't handle), left as is"`) and left untouched (since 2.2.0, commit [`53dbbe9`](https://github.com/Snesnopic/chisel/commit/53dbbe9)). Before, `ArchiveProcessor`, [OOXMLProcessor](OOXMLProcessor) and [OdfProcessor](OdfProcessor) fell back to `libarchive`, which rebuilt the file from whatever entries it found, leaving out the rest, and the rebuild check compared it with that same partial reading: of the fuzzing corpora's ZIP, OOXML and ODF files 1,569 took the fallback and 113 were replaced (2.1.0 does the same, checked on the two below), a damaged 92 KB `.xlsx` with an unreadable central directory by an empty 22-byte zip, a damaged 59 KB `.odp` with no end record by 1.5 KB. On the Drive sample (every ZIP-backed format) one file took it, an HTML page named `.odp`.
- **ZIP the rebuild check fails on because of its source**: when the rebuilt ZIP passes every header and data check but `libarchive` refuses it, and `libarchive` refuses the source too (entries copied as they were because they don't decode or don't match their CRC), `rewrite_zip()` throws `DamagedZip` and the file is logged as a `Warning` (`"Damaged zip (<libarchive's message>), left as is"`) and left untouched (since 2.2.0, commit [`53dbbe9`](https://github.com/Snesnopic/chisel/commit/53dbbe9); before, `[ERROR]`).
- **Unreadable or damaged non-ZIP archive**: if `libarchive` cannot open the archive or encounters any read error or header warning (`r != ARCHIVE_OK`, e.g., unconvertible name/owner), it logs a `Warning` and returns `std::nullopt` (left untouched, `SkipReason::NothingToDo`).
- **Single corrupt entry in a valid ZIP**: if an individual entry fails CRC verification during `read_zip_manifest()`, chisel removes the partial extracted file, logs a `Warning`, and copies that entry's original bytes verbatim during rebuild.
- **Entry outgrowing 32-bit ZIP header fields**: if an entry lacks ZIP64 slots and a rewritten offset or size exceeds `0xFFFFFFFF`, or alignment padding exceeds the 16-bit extra field limit, `write_zip_manifest()` logs an `Error`, removes the partial output, and throws.

## Design choices

- **Custom ZIP rewriter instead of `libarchive` for ZIPs**: `libarchive`'s ZIP writer cannot preserve original local/central headers, raw non-UTF-8 entry names, extra fields, prefixes, gaps, or archive comments, and only supports `zlib`. Rewriting ZIPs in `zip_rewriter.cpp` preserves the exact archive structure while applying `libdeflate` level 12 and Zopfli in parallel (commit [`ed17f88`](https://github.com/Snesnopic/chisel/commit/ed17f88)).
- **90% threshold before slow deflate passes**: running `libdeflate` 12 and Zopfli only when `zlib` level 9 shrinks an entry to `<= 90%` of its uncompressed size skips already-compressed entries (such as JPEGs in `.cbz` comic books), where slow passes gain around 0.3% at many times the runtime cost (`zip_rewriter.cpp`).
- **Stored-entry alignment preservation**: formats such as USDZ (`0x1986`, 64-byte alignment) and `zipalign`/`apksigner` packages (`0xD935`, 4-byte or page-aligned native libraries) break if stored entry offsets shift. Requiring either an explicit padding field or `count * log2(alignment) >= 16` bits avoids falsely adding padding to archives whose entries lined up by chance (commit [`6b0a87d`](https://github.com/Snesnopic/chisel/commit/6b0a87d)).
- **APPX/MSIX always treated as signed**: `appxblockmap.xml` contains block hashes of every entry; even unsigned APPX/MSIX packages fail to install if rewritten without regenerating the block map (commit [`ffc82a2`](https://github.com/Snesnopic/chisel/commit/ffc82a2)).
- **Hardened ZIP parser**: all offset/length checks use subtraction rather than addition to prevent 64-bit integer overflow on forged headers, and local headers must match central directory fields before rewriting (commit [`243e0aa`](https://github.com/Snesnopic/chisel/commit/243e0aa)).
- **Manifest-driven `libarchive` rebuilds**: recording every non-regular entry (symlinks, hardlinks, directories, special files) in `ArchiveManifest` instead of creating them on disk preserves archive structure across platforms without symlink/permission issues on Windows or case-insensitive filesystems (commit [`b6e9c98`](https://github.com/Snesnopic/chisel/commit/b6e9c98)).

## Measured results

No standalone size or timing benchmarks are documented for `ArchiveProcessor` across a general archive corpus. From maintainer measurements:

- **Stored-entry alignment (commit [`6b0a87d`](https://github.com/Snesnopic/chisel/commit/6b0a87d))**: a rewritten USDZ passes `usdchecker --arkit -t`, `0xD935` page alignment is preserved, and 18 real ZIP files produce byte-identical output compared to before the alignment logic was added.
- **Krita (`.kra`) and GeoGebra (`.ggb`) support (commit [`7ba3183`](https://github.com/Snesnopic/chisel/commit/7ba3183))**: verified on a synthetic sample, shrinking from 271,570 to 76,742 bytes with the leading `mimetype` entry kept first and stored (no real-world `.kra`/`.ggb` files measured).

## Limitations

- Does not support writing RAR or WIM archives (`application/x-ms-wim` is commented out in `get_supported_mime_types()` because `libarchive` cannot write WIM).
- Split / multi-disk ZIP archives are not rewritten by `zip_rewriter`.
- ZIP entries encrypted or compressed with methods other than Store (`0`) or Deflate (`8`) (such as Deflate64, BZIP2, LZMA, or Zstd inside `.zipx`) are copied verbatim rather than extracted or recompressed.
- Stored ZIP entries are never converted to Deflate by `ArchiveProcessor` (`deflate_stored = false`).
- On `libarchive` read-back, any `ARCHIVE_WARN` while reading headers aborts extraction so metadata that could not convert cleanly is not silently altered.

## Source

- Header: [`libchisel/include/archive_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/archive_processor.hpp)
- Implementation: [`libchisel/src/processors/archive_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/archive_processor.cpp)
- ZIP rewriter: [`libchisel/include/zip_rewriter.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/zip_rewriter.hpp), [`libchisel/src/utils/zip_rewriter.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/zip_rewriter.cpp)
- `libarchive` manifest and signature helper: [`libchisel/include/archive_manifest.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/archive_manifest.hpp), [`libchisel/src/utils/archive_manifest.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/archive_manifest.cpp)
- Format tables: [`libchisel/include/file_type.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/file_type.hpp)
- Zopfli wrapper: [`libchisel/include/zopfli_compressor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/zopfli_compressor.hpp), [`libchisel/src/utils/zopfli_compressor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/zopfli_compressor.cpp)
