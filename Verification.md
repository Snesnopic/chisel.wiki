# Verification

chisel provides two layers of output verification: opt-in raw content comparison via `--verify-checksums` (`raw_equal()`), and automatic read-back checks performed unconditionally by the executor on rebuilt containers and by several processors internally.

## `--verify-checksums`, `get_raw_checksum()`, and `raw_equal()`

Every `IProcessor` defines two integrity methods in [`libchisel/include/processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/processor.hpp):

- `get_raw_checksum(path)`: returns a format-specific checksum string. In practice, almost every processor returns `""` (only `FlacoutProcessor` returns the 32-character hex MD5 from FLAC's `STREAMINFO` block) and overrides `raw_equal()` directly instead.
- `raw_equal(a, b)`: compares two files at the decoded or structural level. The base implementation compares `get_raw_checksum(a) == get_raw_checksum(b)`.

When `ProcessingOptions::verify_checksums` is true (`--verify-checksums` in `chsl`, `Chisel::verifyChecksums(true)` in `libchisel`):

- `ProcessorExecutor` calls `candidates[0]->raw_equal(file, last_tmp)` **only** inside Phase 2's recompression dispatch, and only when the output is strictly smaller than the original (`libchisel/src/utils/processor_executor.cpp`).
- If `raw_equal()` returns `false`, the temporary output is deleted and `FileProcessErrorEvent("INTEGRITY CHECK FAILED: Data corruption detected")` is published; the original file is kept.
- For pure containers (`can_recompress() == false`), `ProcessorExecutor` never calls `raw_equal()` — even if the class implements it.

## Automatic read-back checks (always enabled)

Independently of `--verify-checksums`, chisel performs unconditional read-back checks before letting modified files replace originals:

- **Executor container read-back (`compare_reextraction`)**: in Phase 3 (`finalize_container()` in [`libchisel/src/utils/processor_executor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/processor_executor.cpp)), for every container whose processor returns `checks_own_rebuild() == false`, the executor hashes every extracted child file going into `finalize_extraction()` (`Fingerprint`: size, zlib CRC32, and 64-bit FNV-1a), then re-runs `prepare_extraction()` on the rebuilt container and verifies that the sorted multiset of fingerprints coming back matches identically. On mismatch, it logs an `[ERROR]`, discards the rebuilt container, and emits `ContainerFinalizeErrorEvent`.
- **Processors with `checks_own_rebuild() == true`**:
  - `ArchiveProcessor`, `OOXMLProcessor`, `OdfProcessor`: ZIP rebuilds run `compare_zip_manifest()` (`zip_rewriter.cpp`), which re-parses headers, alignment, comments, and CRCs, inflates and byte-compares every entry, and independently reads all entries through `libarchive`. Non-ZIP rebuilds run `compare_archive_manifest()` (`archive_manifest.cpp`) through `libarchive`.
  - `PdfProcessor`: every PNG-recompressed image stream is round-trip inflated and unfiltered against its raw samples, and the full written PDF is reopened in `QPDF` by `compare_rebuild()` to verify the object graph and every stream's decoded content.
- **Internal read-back inside direct recompressors**:
  - `TiffProcessor`: `rewrite_tiff()` runs `tiff_internal::compare(input, output, /*with_tags=*/true)` verifying every IFD's decoded/stored image data and every preserved tag byte-for-byte.
  - `MkvProcessor`: calls `raw_equal()` (`compare_mkv_tracks()`, which also validates `SeekHead` and `Cues` indices) after both `mkclean_optimize_ex()` in `recompress()` and cover reinsertion in `finalize_extraction()`.
  - `ChdProcessor`: decodes back every candidate hunk (`lzma`, `deflate`, `flac`) before accepting it and re-parses the written v5 map at the end of `recompress()`, asserting identical types, lengths, offsets, and CRCs.
  - `CsoProcessor`: decodes back every zero-padded candidate block slot and re-parses the written header and index table at the end of `recompress()`.
  - `ZarchiveProcessor`: decodes back every zstd candidate block and re-parses the written archive's offset records at the end of `recompress()`.
  - `CfbfProcessor`: on Windows, re-opens source and output with `StgOpenStorage` and checks root and child `clsid`, `ctime`, `mtime`, and stream sizes (`verifyIdentical`).

## Per-processor verification table

All 57 registered processors (in `ProcessorRegistry` order):

| Processor | Phase 2 `raw_equal()` called? | What `raw_equal()` compares (or why none) | Internal / rebuild check |
| :--- | :--- | :--- | :--- |
| [WavPackProcessor](WavPackProcessor) | Yes | Decodes both files to `int32_t` PCM via `libwavpack` (including `.wvc`) and compares sample rate, channels, bit depth, and PCM; raw byte equality for standalone `.wvc`. | Executor `compare_reextraction` on cover rebuild |
| [ApeProcessor](ApeProcessor) | Yes | Decodes both files to `int32_t` PCM via `MACLib` (with CRC check) and compares sample rate, channels, bit depth, and PCM. | Executor `compare_reextraction` on cover rebuild |
| [JpegProcessor](JpegProcessor) | Yes | Decodes primary image and every MPF secondary image to pixels via `mozjpeg`, plus compares MPF indices, inter-image gaps, non-padding trailing bytes, and XMP end-relative media. | Clean decode & MPF patch validation |
| [PngProcessor](PngProcessor) | Yes | Decodes all frames (including APNG) to RGBA16 via `libpng`, comparing canvas size, animation flags/loop count, per-frame `fcTL` metadata and pixels, plus bytes after `IEND`. | Input pre-check via `png::check_image` |
| [ZopfliPngProcessor](ZopfliPngProcessor) | Yes (as stage 2; stage 0 `PngProcessor::raw_equal` runs in the chain) | Decodes single image to RGBA16 via `libpng` and compares dimensions, pixels, and bytes after `IEND`. | Input pre-check via `png::check_image` |
| [WebpProcessor](WebpProcessor) | Yes | Static: decodes to RGBA8 via `libwebp` and compares dimensions and pixels. Animated: decodes composited RGBA8 frames via `WebPAnimDecoder` and compares canvas size, loop count, frame count, timestamps, and pixels. | None |
| [TgaProcessor](TgaProcessor) | Yes | Decodes both files to RGBA8 via `stb_image` and compares dimensions, channels, and pixels. | None |
| [TiffProcessor](TiffProcessor) | Yes | Compares byte order, BigTIFF flag, IFD count, and per-IFD decoded strip/tile data via `libtiff` (stored bytes fallback), thumbnails, and sub-IFD data (`compare_tiff`). | Full data + tag read-back in `rewrite_tiff()` |
| [JxlProcessor](JxlProcessor) | Yes | Decodes both files to RGBA8 via `libjxl` and compares dimensions and pixels. | None |
| [PdfProcessor](PdfProcessor) | No (`can_recompress() == false`) | Implements `raw_equal()`: checks every unique decoded stream of `a` (excluding `/ObjStm`, `/XRef`) is present in `b` via `QPDF`. Unreachable from Phase 2. | `checks_own_rebuild() == true`: per-image PNG round-trip + full `QPDF` `compare_rebuild()` |
| [ArchiveProcessor](ArchiveProcessor) | No (`can_recompress() == false`) | None (inherits base default returning `true` on empty checksums). | `checks_own_rebuild() == true`: `compare_zip_manifest()` / `compare_archive_manifest()` |
| [OOXMLProcessor](OOXMLProcessor) | No (`can_recompress() == false`) | None (inherits base default). | `checks_own_rebuild() == true`: `compare_zip_manifest()` / `compare_archive_manifest()` |
| [OdfProcessor](OdfProcessor) | No (`can_recompress() == false`) | None (inherits base default). | `checks_own_rebuild() == true`: `compare_zip_manifest()` / `compare_archive_manifest()` |
| [SqliteProcessor](SqliteProcessor) | Yes | Opens both read-only (`immutable=1`), compares selected header fields, `PRAGMA integrity_check`, `sqlite_master` schema, and sorted table rows. | Input stamp & WAL header check in `recompress()` |
| [MseedProcessor](MseedProcessor) | Yes | Unpacks all traces via `libmseed` and compares trace IDs, segment metadata, and samples (exact for int/text; `1e-6f` for float; `1e-9` for double). | None |
| [MkvProcessor](MkvProcessor) | Yes | Parses EBML tracks and clusters (`compare_mkv_tracks`), comparing track UIDs, `CodecID`, `CodecPrivate` (inflated if zlib), frame counts, byte totals, frame and side-data CRC32+Adler32 digests, plus `SeekHead`/`Cues` validity on the output. | Calls `raw_equal()` in both `recompress()` and `finalize_extraction()`, plus executor `compare_reextraction` |
| [MpegProcessor](MpegProcessor) | Yes | Decodes both files to PCM via `mp3packercpp` and compares channels, sample rate, and samples. | Executor `compare_reextraction` on cover rebuild |
| [Mp4Processor](Mp4Processor) | Yes | Compares track count, per-track `stsz`/`stz2` sample counts, and byte-for-byte concatenated top-level `mdat` payloads. | Executor `compare_reextraction` on cover rebuild |
| [AsfProcessor](AsfProcessor) | Yes | Compares the top-level ASF Data Object (header + payload) byte-for-byte. | Executor `compare_reextraction` on cover rebuild |
| [AviProcessor](AviProcessor) | Yes | Compares the top-level `'movi'` LIST payload byte-for-byte. | Upfront `idx1` offset calibration |
| [TagProcessor](TagProcessor) | No (`can_recompress() == false`) | None (inherits base default). | Executor `compare_reextraction` on cover rebuild |
| [OggProcessor](OggProcessor) | Yes | Ogg-FLAC: `libFLAC` PCM comparison. Theora: `rehuff_theora::decode_digest()` + FNV-1a hashes of other streams. Opus: packet/granule comparison skipping comments (or byte-equal). Single-stream Vorbis: returns `true` (trusts OptiVorbis; no Vorbis decoder vendored); multiplexed Vorbis: byte-equal. Other codecs: `false`. | Executor `compare_reextraction` on cover rebuild |
| [BmpProcessor](BmpProcessor) | Yes | Decodes both files via `bmplib` and compares pixel buffers and palettes. | None |
| [PnmProcessor](PnmProcessor) | Yes | Decodes both files (`stb_image` for P5/P6, manual parser for P1–P4) and compares dimensions, channels, and 8-bit pixels. | None |
| [XmlProcessor](XmlProcessor) | Yes | Fast-paths byte equality; else parses both verbatim with `pugixml` and compares flattened node depths, types, names, values, and attributes in order. | Executor `compare_reextraction` on data-URI rebuild |
| [DataUriProcessor](DataUriProcessor) | No (`can_recompress() == false`) | None (inherits base default). | Executor `compare_reextraction` |
| [PsdProcessor](PsdProcessor) | Yes | Fast-paths byte equality; else parses both PSD/PSB files and compares deterministically repacked canonical forms. | Executor `compare_reextraction` on smart-object/thumbnail rebuild |
| [Woff2Processor](Woff2Processor) | Yes | Decodes both files to raw TTF/sfnt via `woff2` and compares resulting bytes. | None |
| [BrotliProcessor](BrotliProcessor) | No (`can_recompress() == false`) | Implements `raw_equal()`: decompresses both streams via Brotli and compares raw bytes. Unreachable from Phase 2. | Executor `compare_reextraction` |
| [CfbfProcessor](CfbfProcessor) | Yes (Windows only; `can_recompress()` is false elsewhere) | On Windows: opens via COM `StgOpenStorage` and recursively compares root/sub-storage CLSIDs and stream sizes/bytes (ignoring timestamps). Non-Windows: returns `true`. | Metadata/size `verifyIdentical()` in `optimizeCFBF()` |
| [LzmaProcessor](LzmaProcessor) | No (`can_recompress() == false`) | Implements `raw_equal()`: decodes both via `lzma_auto_decoder` (`LZMA_CONCATENATED`) and compares raw bytes. Unreachable from Phase 2. | Executor `compare_reextraction` |
| [ZstdProcessor](ZstdProcessor) | No (`can_recompress() == false`) | Implements `raw_equal()`: decodes all concatenated zstd frames and compares raw bytes. Unreachable from Phase 2. | Executor `compare_reextraction` |
| [Bzip2Processor](Bzip2Processor) | No (`can_recompress() == false`) | Implements `raw_equal()`: decodes all concatenated bzip2 streams and compares raw bytes. Unreachable from Phase 2. | Executor `compare_reextraction` |
| [IcoProcessor](IcoProcessor) | No (`can_recompress() == false`) | None (inherits base default). | Executor `compare_reextraction` |
| [SwfProcessor](SwfProcessor) | Yes | Checks matching SWF version byte and compares uncompressed payloads (`FWS` raw or `CWS` inflated via zlib). | None |
| [GftProcessor](GftProcessor) | No (`can_recompress() == false`) | None (inherits base default). | Executor `compare_reextraction` |
| [RdbProcessor](RdbProcessor) | No (`can_recompress() == false`) | None (inherits base default). | Executor `compare_reextraction` |
| [IcnsProcessor](IcnsProcessor) | No (`can_recompress() == false`) | Implements `raw_equal()`: parses ICNS blocks, compares `ostype` and RGBA pixels via `stb_image` (raw byte fallback). Unreachable from Phase 2. | Executor `compare_reextraction` |
| [WoffProcessor](WoffProcessor) | Yes | Compares table count, tags, original lengths, inflated table bytes, and (when both carry metadata) inflated metadata bytes. | None |
| [KanziProcessor](KanziProcessor) | No (`can_recompress() == false`) | Implements `raw_equal()`: decompresses both via `kanzi::BlockDecompressor` and compares raw bytes. Unreachable from Phase 2. | Executor `compare_reextraction` |
| [VcfProcessor](VcfProcessor) | No (`can_recompress() == false`) | Implements `raw_equal()`: raw byte equality (`read_file(a) == read_file(b)`). Unreachable from Phase 2. | Executor `compare_reextraction` |
| [PeProcessor](PeProcessor) | No (`can_recompress() == false`) | Implements `raw_equal()`: raw byte equality (`read_file(a) == read_file(b)`). Unreachable from Phase 2. | Executor `compare_reextraction` |
| [JsonProcessor](JsonProcessor) | Yes | Fast-paths byte equality; else parses both with `yyjson` (`YYJSON_READ_NUMBER_AS_RAW`), re-serializes minified, and compares bytes. | None |
| [Jp2Processor](Jp2Processor) | Yes | Decodes both via OpenJPEG (`OPJ_DPARAMETERS_IGNORE_PCLR_CMAP_CDEF_FLAG`) and compares image area, component geometry/precision/signedness, and `OPJ_INT32` samples. | None |
| [MngProcessor](MngProcessor) | Yes | Compares MNG/JNG flag, trailing bytes, non-stream chunks byte-for-byte, inflated `IDAT` payloads, and `mozjpeg`-decoded `JDAT`/`JDAA` pixels. | None |
| [PcxProcessor](PcxProcessor) | Yes | Decodes all PCX (or multi-page DCX) pages and compares pixel buffers and palettes. | None |
| [MimeProcessor](MimeProcessor) | No (`can_recompress() == false`) | Implements `raw_equal()`: parses both into text and canonical-Base64-decoded binary chunks and compares them. Unreachable from Phase 2. | Executor `compare_reextraction` |
| [GzProcessor](GzProcessor) | Yes | Decompresses all concatenated gzip members via `libdeflate` (verifying each member's CRC32 and ISIZE) and compares payloads. | Input CRC32 + ISIZE check on decode |
| [Lz4Processor](Lz4Processor) | No (`can_recompress() == false`) | Implements `raw_equal()`: decodes all concatenated LZ4 frames and compares raw bytes. Unreachable from Phase 2. | Executor `compare_reextraction` |
| [LuaProcessor](LuaProcessor) | Yes | Strips debug info from both Lua 5.1/5.2/5.3 bytecode files and compares the stripped outputs (byte equality for non-bytecode). | None |
| [StlProcessor](StlProcessor) | Yes | Parses ASCII or binary STL triangles and compares count, exact float32 vertices, normals within `1e-5f`, and attribute bytes. | None |
| [CabProcessor](CabProcessor) | Yes | Decompresses MSZIP blocks via `libdeflate` (other folder types verbatim) and compares concatenated payloads. | None |
| [FlacoutProcessor](FlacoutProcessor) | Yes | `get_raw_checksum()` returns `STREAMINFO` MD5 hex. `raw_equal()` strips foreign ID3v2 tags, decodes both to `int32_t` PCM via `libFLAC`, and compares sample rate, channels, bit depth, and PCM. | Executor `compare_reextraction` on cover rebuild |
| [OptigifProcessor](OptigifProcessor) | Yes | Streams rendered RGBA frames via `stb_image`, merges consecutive identical frames by summing delays (`gif_animations_equal`), and compares dimensions, frame sequence, and summed delays. | None |
| [ChdProcessor](ChdProcessor) | Yes | Compares header (except `mapoffset`), metadata, `self`/`parent` references, and decodes every hunk in parallel (regenerating CD sync/ECC) checking decoded bytes and CRC16; byte-equal fallback for non-rewritable files. | Per-hunk round-trip decode + full written map read-back |
| [CsoProcessor](CsoProcessor) | Yes | Compares 24-byte header, pre-block gap, trailing bytes, and every block (fast-pathing unchanged slots, else decoding via libdeflate/LZ4); byte-equal fallback for non-rewritable files. | Per-block padded slot round-trip decode + written index read-back |
| [ZarchiveProcessor](ZarchiveProcessor) | Yes | Compares block count, names/file-tree/metadata bytes, every 64 KiB block (zstd or raw), and verifies the output's footer SHA-256; byte-equal fallback for non-rewritable files. | Input SHA-256 check + per-block zstd round-trip decode + offset-record read-back |
