# Damaged and skipped files

chisel separates problems caused by bad input files from failures in chisel itself, and assigns a typed `SkipReason` to every file left untouched.

## Damaged input policy

Damaged, truncated, or malformed input files are logged at `Warning` (or `Info` for unsupported format variants) and left as they are, never logged as `[ERROR]`. `[ERROR]` is reserved for chisel's own failures (I/O errors writing to disk, encoder crashes, rebuild verification mismatches, or internal exceptions).

How processors implement this policy:

- **Direct recompressors** (`can_recompress() == true`, such as PNG, MP3, JPEG, JPEG 2000, FLAC, gzip, WOFF, CHD, CSO/ZSO, ZArchive, WebP, BMP, and since 2.2.0 PNM, PCX, APE files whose header MACLib can't read, Ogg Theora files with no readable page, MP4 and ASF files whose boxes or objects don't fit, MP3 files with no audio frames, WavPack files libwavpack can't open, Matroska files whose attachments can't be written back and whose tracks chisel can't read, compiled Lua bytecode that doesn't parse, JPEG XL files the decoder rejects, STL files that don't parse, JPEGs libjpeg can't read, BMPs bmplib can't read, PCX headers that can't describe an image, CAB and AVI files whose structures don't fit, WOFF2 files the decoder rejects, TGA files stb_image can't decode, WOFF files with no WOFF header, RDB files whose index starts inside the header, Ogg Vorbis files OptiVorbis can't read, Ogg FLAC files libFLAC reports errors on, GIFs optigif finds no frame in, and `.gz` files with no gzip header): when an input fails validation or cannot be decoded cleanly, the processor logs a `Warning` and copies the input to the output path unchanged. Because the copy is not strictly smaller than the original, `ProcessorExecutor` discards it and emits `SkipReason::NoImprovement`, keeping the original file untouched.
- **Stream and container extractors** (`can_extract_contents() == true`, such as zstd, bzip2, xz/lzma, lz4, brotli, ICO, EML/MIME, and libarchive-backed archives in `archive_manifest.cpp`): `prepare_extraction()` validates and decodes the stream before creating (or leaves clean) any temporary directory, logs a `Warning` on a read or truncation error, and returns `std::nullopt`. Read errors from a damaged archive log a `Warning`, whereas a failure writing extracted bytes to disk remains an `[ERROR]`.
- **Container formats since 2.2.0** (commits [`53dbbe9`](https://github.com/Snesnopic/chisel/commit/53dbbe9), [`ca097c3`](https://github.com/Snesnopic/chisel/commit/ca097c3), [`76bac98`](https://github.com/Snesnopic/chisel/commit/76bac98)): a ZIP-backed file (ZIP, EPUB, JAR, CBZ, Office, OpenDocument...) whose layout chisel's ZIP reader declines is left as it is with a `Warning` instead of being rebuilt through `libarchive` from whatever entries it found, which replaced damaged files with partial or empty archives (see [ArchiveProcessor](ArchiveProcessor#damaged-and-unusual-input)); a rebuilt ZIP that only `libarchive` refuses, from a source it refuses too, is a `Warning` (`DamagedZip`); PDFs qpdf can't recover and damaged Kanzi streams are `Warning`s at analysis.
- **Since 2.3.0**: PDFs that need a password are `Info` instead of `[ERROR]` (commit [`0eff8bc`](https://github.com/Snesnopic/chisel/commit/0eff8bc)), and PDFs whose cross-reference table qpdf has to rebuild are left as they are, since the rebuilt one may lack pages (commit [`b93d9e4`](https://github.com/Snesnopic/chisel/commit/b93d9e4), see [PdfProcessor](PdfProcessor#damaged-and-unusual-input)). FLAC files with frames `STREAMINFO` doesn't describe count as damaged (commit [`fac9e59`](https://github.com/Snesnopic/chisel/commit/fac9e59)). Damaged compound files get a `Warning` that names the reason and the file (commit [`5f78cd3`](https://github.com/Snesnopic/chisel/commit/5f78cd3), see [CfbfProcessor](CfbfProcessor#damaged-and-unusual-input)).
- **Measured**: a sweep of the fuzzing corpora of 51 processors (22,114 files, renamed with their extension) went from 2,971 files ending in `[ERROR]` (2026-12-09, before this work) to none, every output byte-identical to before except files that were damaged: 26 RDB, 112 ZIP/OOXML/ODF and 3 Ogg FLAC files chisel used to replace with partial rebuilds and now leaves as they are, and 18 PDFs that failed with `[ERROR]` and are now rewritten (the trailer `/Size` fix, see [PdfProcessor](PdfProcessor#damaged-and-unusual-input)).
- **FLAC disambiguation**: when `flacoutcpp` fails on an input, `FlacoutProcessor` checks the input directly with `libFLAC` (`FLAC__stream_decoder_set_md5_checking(dec, true)`) to distinguish a damaged FLAC file (`Warning`, copied unchanged) from an encoder failure (`[ERROR]`).

## Every `SkipReason`

Defined in [`libchisel/include/events.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/events.hpp) and published on `FileAnalyzeSkippedEvent`, `FileProcessSkippedEvent`, and `ContainerFinalizeSkippedEvent`:

| `SkipReason` | Phase | When it happens |
| :--- | :--- | :--- |
| `Junk` | Phase 1 | Filename (case-insensitive) is `.ds_store`, `desktop.ini`, or begins with `._`. |
| `Empty` | Phase 1 | File size is `0` bytes. Nothing can shrink an empty file, and processors treat an empty output as a failure. |
| `Unsupported` | Phase 1 (or Phase 2 fallback) | Neither `ProcessorRegistry::find_by_mime()` nor `find_by_extension()` matches any registered processor. |
| `Signed` | Phase 1 | `ProcessingOptions::break_signatures` is `false` and at least one matching processor returns `true` from `is_signed()`. Logged as a `Warning`. |
| `NestingTooDeep` | Phase 1 | Container nesting `depth` exceeds `ProcessorExecutor::kMaxNestingDepth` (256). Logged as an `Error`. |
| `NothingToDo` | Phase 1 | Matching processor has `can_recompress() == false` and `prepare_extraction()` returned `std::nullopt` without throwing (for example a WAV file with no cover art, or a damaged stream container). |
| `NoImprovement` | Phase 2 | Recompression completed without error, but the output was not strictly smaller than the original (`new_size >= orig_size`). |
| `Interrupted` | Phase 2 & 3 | A stop was requested before the file or container finished, or while it was waiting in the pool queue (`report_unprocessed_files()`, `report_unfinished_containers()`). |
| `ReadOnly` | Phase 1 | Top-level input is being replaced in place (no output directory, not a dry run) and `replaceable_in_place()` returns `false` (unwritable file or parent folder, access control lists included). Logged as a `Warning`. |
| `ChangedDuringRun` | Phase 2 & 3 | Top-level input being replaced in place no longer matches the `(size, mtime)` recorded in `input_stamps_` at the start of Phase 1, either right before it would be replaced or after a failed integrity check. Logged as a `Warning`. |

## Digitally signed files and `--break-signatures`

In Phase 1 ([`libchisel/src/utils/processor_executor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/processor_executor.cpp)), unless `ProcessingOptions::break_signatures` is true (`--break-signatures` in `chsl`, `Chisel::breakSignatures(true)` in `libchisel`), the executor calls `is_signed(path)` on **every** processor matched for the file. If any returns `true`, the file is logged as a `Warning` (`"Digitally signed, left untouched"`) and skipped with `SkipReason::Signed`.

| Processor | What `is_signed()` detects |
| :--- | :--- |
| `PdfProcessor` | `/ByteRange` signature dictionary anywhere in the file. |
| `ArchiveProcessor`, `OOXMLProcessor`, `OdfProcessor` | APK Signature Scheme v2+ block (`"APK Sig Block 42"`), JAR/APK/XPI `META-INF/*.sf`/`.rsa`/`.dsa`/`.ec`/`cose.sig`/`sig-*`, ODF `META-INF/documentsignatures.xml`/`macrosignatures.xml`/`packagesignatures.xml`, EPUB `META-INF/signatures.xml`, APPX/MSIX `appxsignature.p7x` and `appxblockmap.xml` (counted as signed even without a signature because rewriting invalidates the block map), NuGet `.signature.p7s`, OPC `_xmlsignatures/*` and `package/services/digital-signature/*`, and Apple `_codesignature/*`. |
| `PeProcessor` | Non-empty PE Security / Certificate Table (`DataDirectory[4]`, Authenticode). |
| `CfbfProcessor` | UTF-16LE directory entry names `\x05DigitalSignature` (MSI/VBA Authenticode), `_xmlsignatures`, or `_signatures` (Office signatures). |
| `MimeProcessor` | `Content-Type:` header containing `multipart/signed` (S/MIME or PGP/MIME) or `pkcs7-mime` (S/MIME). DKIM headers are not treated as signatures. |
| `XmlProcessor` | XML Digital Signatures namespace (`http://www.w3.org/2000/09/xmldsig#`) or SVG C2PA manifest (`http://c2pa.org/manifest`). |
| `JpegProcessor` | C2PA manifest (JUMBF `APP11` segment starting with `"JP"` containing `"c2pa"`). |
| `PngProcessor` | C2PA manifest (`caBX` chunk) or PNG digital signature (`dSIG` chunk). |
| `WebpProcessor`, `AviProcessor`, `TagProcessor` | RIFF `C2PA` chunk (WebP, AVI, WAV). |
| `TiffProcessor` | C2PA TIFF tag `52545` in any main-chain IFD (TIFF and BigTIFF). |
| `JxlProcessor` | JPEG XL `jumb` box (or `brob`-wrapped `jumb`) carrying the C2PA manifest store UUID. |
| `MpegProcessor` | ID3v2 tag containing `"application/c2pa"` or `"application/x-c2pa-manifest-store"`. |
| `Mp4Processor` | Top-level ISOBMFF `uuid` box with the C2PA UUID (`D8FEC3D6-1B0E-483C-9297-5828877EC481`). |
| `OptigifProcessor` | GIF Application Extension `C2PA_GIF`. |

`CabProcessor` does not override `is_signed()`, but its `recompress()` skips (copies unchanged) cabinets whose `reserve_hdr` carries non-zero bytes (used by Authenticode-signed CABs).

## Empty and junk files

- **Empty files**: `ProcessorExecutor::analyze_path()` skips any 0-byte file immediately with `SkipReason::Empty`, before MIME detection or processor dispatch.
- **Junk files**: `is_junk()` matches `.ds_store`, `desktop.ini`, and names starting with `._` (case-insensitive). In `chsl`, `collect_input_files()` filters top-level junk files out before calling `ProcessorExecutor`; inside containers (or when using `libchisel` directly), `analyze_path()` catches them and emits `SkipReason::Junk`. `copy_unchanged_inputs()` also skips junk files when mirroring unchanged inputs to `-o`.
