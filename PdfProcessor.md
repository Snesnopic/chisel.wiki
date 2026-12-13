# PdfProcessor

`PdfProcessor` optimizes PDF files using [QPDF](https://github.com/Snesnopic/qpdf) (a structural PDF library) and [Zopfli](https://github.com/Snesnopic/zopfli) (a slow, thorough deflate encoder). It deduplicates identical stream objects, extracts embedded files, images, and XMP metadata for chisel's other processors to optimize, recompresses lossless and unfiltered streams with Zopfli, packs objects into object streams, and verifies the rebuilt PDF against the original.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.pdf` | `application/pdf` |

- `can_recompress()`: `false` (all PDF stream recompression runs in `finalize_extraction()`, after extracted assets have been optimized in Phase 2)
- `can_extract_contents()`: `true`
- `checks_own_rebuild()`: `true`
- Only `PdfProcessor` handles PDF files.

Because `PdfProcessor` is a pure [container](Containers), Phase 1 calls `prepare_extraction()` to extract embedded assets (such as JPEG, JPEG 2000, XML metadata, embedded attachments, and PNG-wrapped raw image streams), Phase 2 optimizes those assets with their respective processors ([JpegProcessor](JpegProcessor), [Jp2Processor](Jp2Processor), [XmlProcessor](XmlProcessor), [PngProcessor](PngProcessor) + [ZopfliPngProcessor](ZopfliPngProcessor), and others), and Phase 3 calls `finalize_extraction()` to reinject winners, re-deflate streams, write the new PDF, and verify it.

## How it works

### Phase 1: Extraction (`prepare_extraction`)

1. **Open and check encryption**: opens the PDF with `QPDF::processFile()`, redirecting QPDF warnings to `LogLevel::Warning` and errors to `LogLevel::Error`. If the file is encrypted with security handler version `>= 4` and any of its stream, string, or embedded-file crypt filters uses RC4 (`QPDF::e_rc4`), logs at `Info` and returns `std::nullopt` (leaving the file untouched because QPDF rewrites v4 RC4 crypt filters as AES).
2. **Duplicate object merging (`merge_duplicate_objects`)**: runs up to 32 deterministic passes over all stream objects (excluding `/ObjStm` and `/XRef`) and the dictionaries and arrays whose identity carries no meaning (see below). Each stream is keyed by its dictionary without `/Length`, its raw byte length, and a hash of its raw bytes, confirmed by byte-for-byte raw comparison. Indirect references to primitive values (integer, real, name, string, boolean, null) are compared by resolved value so separate indirect `/Length1`–`/Length3` objects do not hide identical font streams, while references to dictionaries, arrays, or streams keep their object numbers so distinct structural objects (such as two layers with the same name) are never merged. A mergeable dictionary or array is keyed by the same description of its contents. References across all objects and the trailer are redirected to the first copy, so each pass can make more objects equal (a font file, then its descriptor, its font, the font dictionary, the resources, a form using them); merged duplicates are skipped during extraction so Phase 2 does not process copies.
3. **Stream classification and extraction**: collects filenames from the `/EmbeddedFiles` tree (`QPDFEmbeddedFileDocumentHelper`) and walks every non-merged stream, decoding with `getStreamData(qpdf_dl_specialized)` (falling back to `getRawStreamData()` if undecodable). Every decodable stream's decoded size is added to `content.rebuild_cost`. Streams are extracted to `temp_dir` as `object_<id><ext>` when they match one of four cases:
   - **Whole-file image codecs** (single `/Filter`, even if undecodable by QPDF): `/DCTDecode` as `.jpg`, `/JPXDecode` as `.jp2`.
   - **XMP metadata** (decodable, `/Type /Metadata`): `.xml`.
   - **Embedded file attachments** (decodable, `/Type /EmbeddedFile`): original filename's extension from `/EmbeddedFiles`, or `.bin` if none.
   - **Raw image streams wrapped as PNG** (decodable, `/Subtype /Image`, single lossless filter among `/FlateDecode`, `/LZWDecode`, `/ASCII85Decode`, `/ASCIIHexDecode`): when the declared color space (`/DeviceGray`, `/DeviceRGB`, `/DeviceCMYK`, `/Indexed`, `/Separation`, `/CalGray`, `/CalRGB`, `/Lab`, `/ICCBased` via `/N`, `/DeviceN` via name count, or `/ImageMask true` as 1-bit gray) and `/BitsPerComponent` match a PNG layout (1-channel 1/2/4/8/16-bit, or 2–4-channel 8/16-bit) and the exact sample byte count lies between `64` bytes (`kMinSamples`) and `64 MiB` (`kMaxSamples`), wraps the samples as an unfiltered zlib-level-1 PNG (`object_<id>.png`) and records it in `content.fixed_pixel_format` so [PngProcessor](PngProcessor) and [ZopfliPngProcessor](ZopfliPngProcessor) keep the declared pixel layout (`keep_pixel_format = true`).

### Phase 3: Recompression and rebuild (`finalize_extraction`)

1. **QPDF Zopfli setup**: once per process (`enable_qpdf_zopfli_once`), if `Pl_Flate::zopfli_supported()`, sets `QPDF_ZOPFLI=force`, configures `Pl_Flate::setZopfliIterations(options.iterations)`, and installs a `ThreadPool::parallel_for` runner via `Pl_Flate::setZopfliRunner()` so QPDF's own generated object streams and cross-reference streams use Zopfli across pool workers.
2. **Re-open, PDF/A detection, and duplicate merge**: re-opens the source PDF with `QPDF`, detects PDF/A conformance (`pdfa_part()` scans the catalog's XMP stream for the `http://www.aiim.org/pdfa/ns/id/` namespace's `<prefix>:part` digit `1`–`9`), and runs the same deterministic `merge_duplicate_objects()` passes (logging at `Info` the merged streams, their raw bytes and the other merged objects).
3. **Batched parallel stream recompression**: queues non-merged streams in batches up to `256 MiB` (`kStreamBatchBytes`), sorts each batch largest-first, compresses streams on `ThreadPool::parallel_for` via `ZopfliCompressor` (`ZopfliFormat::ZLIB`, `blocksplitting = 1`), and applies winners on the QPDF-owning thread via `raw_stream_provider` (bypassing QPDF's own zlib). Iteration budgets follow ZopfliPNG's split (`ProcessingOptions::zopfli_iterations()`, 200,000 bytes: `options.iterations` below 200,000 bytes, `options.iterations_large` at or above):
   - **PNG-wrapped image streams (`Kind::Image`)**: compares up to three candidates by total cost (`stream bytes + serialized /DecodeParms length`) against the original stream and its `/DecodeParms`: (a) raw samples deflated directly with Zopfli (no `/DecodeParms`), (b) if the original stream was single-filter `/FlateDecode` with a dictionary `/DecodeParms`, the raw zlib stream inflated to preserve its existing predictor rows and re-deflated with Zopfli, and (c) if the Phase 2 PNG shrank below its initial size, its `IHDR`/`IDAT` are parsed, verified to keep the exact layout without interlacing, inflated, unfiltered (`pdf_image::unfilter()`), and byte-compared against the original samples before competing with `/DecodeParms << /Predictor 15 ... >>` (omitting PDF defaults `/Colors 1`, `/BitsPerComponent 8`, `/Columns 1`).
   - **Externally optimized extracted files (`Kind::Optimized` / `Kind::Unfiltered`)**: when the extracted file on disk shrank strictly below `original_size`, updates `/Params /Size` and `/Params /CheckSum` (MD5 via `QPDFCryptoProvider`) on `/EmbeddedFile` streams if those keys exist. Re-deflates with Zopfli if the stream used `/FlateDecode`; injects raw bytes for `/DCTDecode`/`/JPXDecode`; for unfiltered streams, tries Zopfli at full `options.iterations` and switches to `/FlateDecode` only if smaller.
   - **Plain lossless single-filter streams without `/DecodeParms` (`Kind::Plain`)**: `/FlateDecode`, `/LZWDecode`, `/ASCII85Decode`, or `/ASCIIHexDecode`. Re-deflates decoded bytes with Zopfli (`options.zopfli_iterations()`); kept only if strictly smaller than the raw stream, converting `/LZWDecode`, `/ASCII85Decode`, and `/ASCIIHexDecode` to `/FlateDecode`.
   - **Predicted `/FlateDecode` streams (`Kind::Predicted`)**: single-filter `/FlateDecode` with `/DecodeParms`. Inflates the raw zlib payload with `inflate_zlib()` (preserving predictor output) and re-deflates with Zopfli (`options.zopfli_iterations()`), keeping the original `/Filter` and `/DecodeParms` if strictly smaller.
   - **Unfiltered streams (`Kind::Unfiltered`)**: streams with no `/Filter` (or empty array), no `/DecodeParms`, not root metadata, and not `/Type /Metadata` in PDF/A. Compresses at full `options.iterations`; switches to `/FlateDecode` if smaller, otherwise leaves unfiltered with `setFilterOnWrite(false)`.
4. **Metadata and PDF/A handling**: if `options.preserve_metadata` is `false`, calls `strip_metadata(pdf, pdfa != 0)`. In PDF/A files, ensures non-root unfiltered `/Type /Metadata` streams stay unfiltered (`setFilterOnWrite(false)`).
5. **Write with `QPDFWriter`**: writes to a temporary `.refinalized*.pdf` file (guarded by `PartialFileGuard`) with:
   - `setLinearization(pdf.isLinearized())` (linearizes only if the input was linearized),
   - `setDeterministicID(!pdf.isEncrypted())` (content-derived file ID for unencrypted PDFs),
   - `setObjectStreamMode(pdfa == 1 ? qpdf_o_disable : qpdf_o_generate)`,
   - `setNewlineBeforeEndstream(true)` when `pdfa != 0`,
   - `setStreamDataMode(qpdf_s_compress)`,
   - `setObjectStreamRunner(...)` dispatching QPDF's object stream compression onto `ThreadPool::parallel_for` when `pool->size() > 1`.
   If `ThreadPool::stop_requested()` was set during `writer.write()`, throws `Interrupted` so incomplete Zopfli streams are discarded.
6. **Rebuild verification**: runs `compare_rebuild()` against the source file, deletes `temp_dir`, and returns the temporary PDF path. `ProcessorExecutor` keeps it only if it is strictly smaller than the original.

## What is preserved

- **Preserved identically**: document structure, page tree, annotations, form fields, outlines, optional content groups (layers), encryption (except skipped RC4 v4+ files), linearization status, PDF/A conformance constraints (no object streams in PDF/A-1, unfiltered XMP streams, EOL before `endstream`), decoded content of every untouched stream, and exact pixel samples of PNG-recompressed image streams.
- **May change**: object numbering and object stream / cross-reference stream packaging, duplicate stream objects collapsed into a single shared stream, stream filters (`/LZWDecode`, `/ASCII85Decode`, `/ASCIIHexDecode`, and unfiltered streams converted to `/FlateDecode`; image streams adopting PNG predictor `/Predictor 15` `/DecodeParms`), deflate bitstreams, embedded file `/Params /Size` and `/Params /CheckSum` (updated to match optimized attachments), and the file's `/ID` (derived deterministically from written content on unencrypted PDFs).

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**: trailer `/Info`, trailer `/Metadata`, and catalog `/Metadata` (XMP) are preserved. XMP streams (`/Type /Metadata`) are extracted as `.xml` and may be minified by [XmlProcessor](XmlProcessor) in Phase 2.
- **With `--no-meta` (`preserve_metadata = false`)**: `strip_metadata()` removes `/Info` and `/Metadata` from the trailer dictionary. It removes `/Metadata` from the document catalog (`/Root`) only when the file does not declare PDF/A conformance (`pdfa == 0`); for PDF/A files, the catalog XMP metadata stream is kept so the PDF/A conformance declaration remains intact.

## Verification

- `checks_own_rebuild()`: `true` (bypasses `ProcessorExecutor`'s generic `compare_reextraction()` in favor of two built-in checks):
  1. **Per-image PNG round-trip**: before accepting a PNG-filtered image stream in `pdf_image::smallest_encoding()`, `PdfProcessor` checks `IHDR` dimensions/bit depth/color type/non-interlacing, inflates `IDAT`, reverses the PNG row filters (`unfilter()`), and requires byte-for-byte equality with the original decoded samples.
  2. **Full document graph read-back (`compare_rebuild`)**: after `QPDFWriter::write()`, re-opens both the source and rebuilt PDFs with `QPDF` and walks every reachable object from `/Root` (and `/Info` unless stripped). Verifies indirectness, object graph aliasing (allowing multiple source objects merged by `merge_duplicate_streams()` to map to the same target object), types, array lengths, primitive values, dictionary keys (excluding stream encoding keys `/Length`, `/Filter`, `/DecodeParms`, `/DL`, updated `/Params /Size` and `/Params /CheckSum` on injected streams, and stripped `/Metadata`), and decoded stream payloads (`getStreamData(qpdf_dl_specialized)` with raw fallback, or the injected file's bytes for externally optimized streams). Linearized rebuilds call `pushInheritedAttributesToPage()` on the source to match QPDF's linearization output, and `/Extensions`/`/ADBE` are normalized to direct objects as QPDF writes them. Any mismatch throws `std::runtime_error` and discards the output.
- `raw_equal()`: `ContainerProcessor`'s, never called by `ProcessorExecutor` since `can_recompress()` is `false` (see [Verification](Verification)).

## Damaged and unusual input

- **Digitally signed (`is_signed()`)**: checks whether the raw file contains `"/ByteRange"` (signature dictionaries cannot reside in object streams). Skipped in Phase 1 with `SkipReason::Signed` unless `--break-signatures` is passed.
- **Encrypted with RC4 crypt filters (`version >= 4`)**: logged at `Info` (`"RC4 crypt filters would become AES, left as is: ..."`) and returns `std::nullopt` from `prepare_extraction()`, leaving the file untouched (`SkipReason::NothingToDo`).
- **PDFs qpdf can't recover**: when `QPDF::processFile()` throws a `QPDFExc` with `qpdf_e_damaged_pdf` (for example no trailer dictionary to be found while reconstructing the cross-reference table), the file is logged as a `Warning` (`"Damaged PDF (<qpdf's message>), left as is"`) and left untouched (since 2.2.0, commit [`ca097c3`](https://github.com/Snesnopic/chisel/commit/ca097c3); before, an `[ERROR]` from the analysis phase).
- **User-password-protected PDFs and other qpdf failures**: `QPDF::processFile()` throws an exception out of `prepare_extraction()`, which `ProcessorExecutor` reports as `FileAnalyzeErrorEvent`. Non-fatal QPDF warnings are logged at `Warning`.
- **Trailer without `/Size`**: a damaged file whose cross-reference table qpdf has to rebuild may come out with a trailer lacking `/Size`, and `QPDFWriter` writes `/Size` only in place of the trailer's own key (`writeTrailer()` copies the trailer's keys, replacing the value of `/Size`), so the rebuilt PDF had none either and failed the read-back check (`"unable to find /Root dictionary"`), `[ERROR]`; `qpdf` itself writes such a file the same way. `finalize_extraction()` adds a placeholder `/Size` to the trailer before writing (since 2.2.0, commit [`ca097c3`](https://github.com/Snesnopic/chisel/commit/ca097c3)), which `QPDFWriter` fills in. On the fuzzing corpus this took 18 PDFs from `[ERROR]` to rewritten files that pass `--verify-checksums` with the same page count; a damaged file is rebuilt as qpdf reads it, as before for damaged PDFs whose trailer has `/Size` (a page whose font program was cut off renders with a substituted font instead of the broken glyphs MuPDF draws from the cut data).
- **Undecodable individual streams**: logged at `Debug` and kept as raw bytes; not converted to Flate unless extracted as `/DCTDecode` or `/JPXDecode`.
- **Mismatched PNG pipeline output**: if a Phase 2 PNG returns with altered layout or samples, `PdfProcessor` logs a `Warning` (`"... came back with another layout or other samples, not used"`) and ignores the PNG candidate.

## Design choices

- **Duplicate stream merging (`merge_duplicate_streams`)**: comparing indirect primitive references by value is required because pdfTeX emits separate indirect `/Length1`–`/Length3` objects for each embedded font stream; without resolving primitives, lecture slides made with pdfTeX gained `0.06`–`0.9%` instead of `25`–`80%`. Non-primitive indirect references keep their object identity so distinct annotations, form fields, structure elements, or same-named layers are never conflated (commit [`209411d`](https://github.com/Snesnopic/chisel/commit/209411d)).
- **Non-stream duplicates (`mergeable_object`)**: since commit [`c6495d9`](https://github.com/Snesnopic/chisel/commit/c6495d9), dictionaries and arrays merge too, but only those that can stand for any identical copy: dictionaries typed `/Font`, `/FontDescriptor`, `/Encoding` or `/ExtGState`, function and shading dictionaries, URI actions without `/Next`, untyped dictionaries without `/S` referred to only under `/Resources`, `/CIDSystemInfo`, `/BS`, `/Font`, `/ExtGState`, `/ColorSpace`, `/Pattern`, `/Shading`, `/XObject`, `/Encoding`, `/FontDescriptor` or `/DescendantFonts`, and arrays referred to only under `/Widths`, `/W`, `/W2`, `/ColorSpace`, `/Differences`, `/Matrix`, `/BBox`, `/FontBBox`, `/Decode`, `/Domain`, `/Range`, `/C0`, `/C1`, `/Bounds`, `/Encode`, `/DescendantFonts`, `/Coords` or `/Extend`. Pages, annotations, form fields, layers, structure elements, outline items, destinations and signatures stay distinct: a page tree can't list one page twice, merged fields would fill together. Two links sharing a URI action point to the same target; an editor changing one link's address may change the other's too. `compare_rebuild` accepts several source objects landing on one rebuilt object. A prototype of the same rules (qpdf JSON, 2026-12-13) gave -0.48% on six of the Drive sample's PDFs through chsl, `Consistency IMP` -2.96%: once its resources were merged, 227 more streams became identical.
- **PNG predictor search via the PNG pipeline**: routing raw image samples through `PngProcessor` + `ZopfliPngProcessor` with `keep_pixel_format = true` reuses ZopfliPNG's row-filter search to find smaller `/Predictor 15` encodings, while capping size at `64 MiB` avoids holding multiple uncompressed copies of giant images and requiring at least `64` bytes avoids `/DecodeParms` dictionary overhead exceeding savings (commit `3963414`).
- **Pre-compressing unfiltered and object streams on `ThreadPool`**: deflating unfiltered streams ahead of `QPDFWriter` avoids single-threaded compression inside QPDF (and avoids compressing them three times during linearization), while `setObjectStreamRunner` and `Pl_Flate::setZopfliRunner` parallelize QPDF's own object and xref streams (commits [`1ede876`](https://github.com/Snesnopic/chisel/commit/1ede876), [`a00b3c7`](https://github.com/Snesnopic/chisel/commit/a00b3c7), [`b188d25`](https://github.com/Snesnopic/chisel/commit/b188d25)).
- **Conditional linearization**: linearizing a non-linearized PDF adds hint tables and forces two write passes, so `setLinearization(pdf.isLinearized())` preserves linearization only when already present (commit [`7571e32`](https://github.com/Snesnopic/chisel/commit/7571e32)).
- **PDF/A conformance guards**: PDF/A-1 forbids PDF 1.5 object streams, and all PDF/A parts require unfiltered XMP metadata streams and a newline before `endstream` (commit [`8510c68`](https://github.com/Snesnopic/chisel/commit/8510c68)).
- **Process-wide `QPDF_ZOPFLI` initialization**: QPDF caches `QPDF_ZOPFLI` in a function-local static on first deflate use, so `enable_qpdf_zopfli_once()` configures it via `std::call_once` before the first `QPDFWriter::write()` (commit [`4409c95`](https://github.com/Snesnopic/chisel/commit/4409c95)).

## Measured results

From maintainer measurements (`chsl`, 4 threads, `--verify-checksums`, `0 [ERROR]`):

- **26 real-world PDFs (with duplicate stream merging, commit [`209411d`](https://github.com/Snesnopic/chisel/commit/209411d))**: `162,075,128` bytes -> `107,528,009` bytes (`-33.7%` total; one pdfTeX lecture-slide PDF shrank by `-79.8%`). Total run time dropped from `17 min` to `15 min` because merged duplicates are not extracted or recompressed. All `2,374` pages rendered identically (`mutool draw`, 30 dpi) with identical extracted text.
- **Parallel Zopfli on QPDF's xref stream (commit [`b188d25`](https://github.com/Snesnopic/chisel/commit/b188d25))**: the single-block `592 KB` xref stream of a 98,000-object PDF compressed in `1.8 s` instead of `3.9 s` with identical output.
- **Combined 14 PNGs + 18 MB PDF (Zopfli CPU speedups)**: user CPU dropped from `368 s` to `215 s` with MD5-identical outputs.

## Limitations

- Leaves PDFs using security handler version `>= 4` with RC4 crypt filters untouched.
- Does not deduplicate identical non-stream objects (dictionaries or arrays); only stream objects are merged.
- Does not recompress streams with multiple chained filters or specialized lossless filters outside `/FlateDecode`, `/LZWDecode`, `/ASCII85Decode`, and `/ASCIIHexDecode` (such as `/CCITTFaxDecode`, `/JBIG2Decode`, or `/RunLengthDecode`).
- Raw image streams smaller than `64` bytes, larger than `64 MiB`, with unsupported color spaces, or with sub-8-bit multi-channel layouts skip PNG row-filter search and use plain Zopfli Flate recompression only.
- `enable_qpdf_zopfli_once()` sets QPDF's internal Zopfli iteration count once per process from the first PDF's `ProcessingOptions::iterations`.

## Source

- Header: [`libchisel/include/pdf_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/pdf_processor.hpp)
- Implementation: [`libchisel/src/processors/pdf_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/pdf_processor.cpp)
- Zopfli wrapper: [`libchisel/include/zopfli_compressor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/zopfli_compressor.hpp), [`libchisel/src/utils/zopfli_compressor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/zopfli_compressor.cpp)
- Forks used: [Snesnopic/qpdf](https://github.com/Snesnopic/qpdf), [Snesnopic/zopfli](https://github.com/Snesnopic/zopfli)
