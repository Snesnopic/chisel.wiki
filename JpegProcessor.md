# JpegProcessor

`JpegProcessor` losslessly recompresses JPEG files by copying DCT coefficients directly without re-quantizing pixels, optimizing Huffman tables, and searching progressive and baseline scan layouts with `mozjpeg` and `jpegultrascan`. It also detects and preserves multi-picture (MPF) secondary images, gain maps, motion-photo videos, and IPTC metadata trailers.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.jpg`, `.jpeg`, `.jpe`, `.jif`, `.jfif`, `.jfi`, `.thm` | `image/jpeg`, `image/jpg` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`

`JpegProcessor` shares its transcoding helper ([`jpeg_transcode.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/jpeg_transcode.cpp)) with [MngProcessor](MngProcessor) (which uses it to recompress JNG `JDAT`/`JDAA` streams with `ScanMode::AsSource`), and its appearance-preserving EXIF builder (`jpeg::appearance_exif()` in [`jpeg_structure.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/jpeg_structure.cpp)) with [PngProcessor](PngProcessor), [ZopfliPngProcessor](ZopfliPngProcessor), and [WebpProcessor](WebpProcessor).

## How it works

1. **Read and scan mode**: reads the full file into memory and selects `jpeg::ScanMode::Smallest` when `options.jpeg_progressive` is `true` (default) or `jpeg::ScanMode::AsSource` when `--no-progressive` sets it to `false`.
2. **Layout parsing (`jpeg::parse_layout()`)**:
   - Walks JPEG markers and entropy-coded scans from `SOI` (`0xFFD8`) to the first `EOI` (`0xFFD9`) via `jpeg::first_image_end()`.
   - Searches header segments for an `APP2` `"MPF\0"` segment and its TIFF IFD tag `0xB002` (MP Entry table, 16 bytes per entry). Collects every non-zero-offset secondary JPEG after `primary_end` (verifying bounds, minimum 4-byte length, `0xFFD8` start, and non-overlap), sorted by start offset.
   - Walks stacked IPTC metadata trailers backwards from EOF (`jpeg::metadata_trailers_start()`): AFCP (`"AXS!"` big-endian or `"AXS*"` little-endian with validated 12-byte footer and directory), FotoStation (records ending in `\xA1\xB2\xC3\xD4`), and Photo Mechanic (`"cbipcbbl"`).
   - Splits bytes after the last image into trailing `body` and `trailers`, and parses primary XMP (`jpeg::parse_xmp_links()`) for legacy `GCamera:MicroVideoOffset` and `GContainer` items (`Item:Semantic`, `Item:Mime`, `Item:Length`) to determine whether end-relative appended media (such as a motion-photo video) or a `GainMap` item is present.
3. **Secondary MPF image transcoding (`rebuild()`)**:
   - Processes MPF secondary images before the primary image so their new sizes can be patched into MPF and XMP.
   - A secondary image is transcoded only when `!declares_gain_map || layout.images.size() == 1` and `jpeg::first_image_end(src) == src.size()`. It replaces the original secondary image only if `jpeg::transcode()` succeeds with `clean == true` and produces a strictly smaller buffer.
   - If the primary XMP declares a `GainMap` and the single secondary image changed size, `jpeg::set_item_length()` updates `Item:Length` for `"GainMap"`. If updating fails or the resulting XMP plus the 29-byte `kXmpId` header exceeds `65533` bytes (the single `APP1` payload limit), the secondary image is reverted to its original bytes.
4. **Lossless coefficient transcoding (`jpeg::transcode()`)**:
   - Reads quantized DCT coefficients in memory with `mozjpeg` (`jpeg_read_coefficients()`), saving all `APP0`–`APP15` and `COM` markers up to `0xFFFF` bytes each.
   - Marks `clean = (srcinfo.src->bytes_in_buffer == 0 && jsrcerr.pub.num_warnings == 0)`. When it isn't (since 2.2.0, commit [`ba02fa5`](https://github.com/Snesnopic/chisel/commit/ba02fa5)), or when `libjpeg` can't read the source at all, `transcode()` returns at once with `clean` unset and no output: every caller keeps such an image as it is, so nothing is encoded.
   - Evaluates up to three candidates depending on `ScanMode`, source scan type (`srcinfo.progressive_mode`), and `clean`:
     - **Candidate 0 (`mozjpeg` progressive)**: default `mozjpeg` compression profile (calling `jpeg_simple_progression()` if the source was already progressive). Runs when `mode == ScanMode::Smallest || srcinfo.progressive_mode`.
     - **Candidate 1 (baseline sequential)**: `JINT_COMPRESS_PROFILE = JCP_FASTEST` (single sequential scan). Runs when `mode == ScanMode::Smallest || !srcinfo.progressive_mode`.
     - **Candidate 2 (`jpegultrascan` progressive)**: runs `jpegultrascan::find_best_script()` with a `1 GiB` memory limit (`kScanSearchMemory`), sharing chisel's `ThreadPool::parallel_for` and `ThreadPool::stop_requested` when running on a pool worker, then writes the resulting script with `JCP_FASTEST` (skipping `mozjpeg`'s own scan search). Runs only when Candidate 0 is wanted; throws `Interrupted` on cancellation.
   - Every candidate enables `optimize_coding = TRUE` (optimal Huffman tables), sets `write_JFIF_header = !policy.keep_all && srcinfo.saw_JFIF_marker` and `write_Adobe_marker = FALSE`, and copies allowed markers in original order via `write_markers()` (dropping consecutive duplicate segments of the same marker type).
   - Picks the smallest candidate (breaking ties in order 0, 1, 2).
5. **Reassembly**:
   - If the primary image is not `clean`, logs a `Warning` and keeps the input unchanged.
   - Computes new secondary-image offsets while copying inter-image gaps verbatim, and patches the primary image's MPF entry table (`patch_mpf()`: shifts entry 0's size by `primary.size() - layout.primary_end` and writes each secondary image's new size and `start - idx->base` offset).
   - Appends inter-image gaps, secondary images, trailing `body` (dropped only when `!end_relative && jpeg::is_padding(body)`, i.e. all `0x00` or all `0xFF`), and `trailers` (kept when `preserve_metadata || end_relative`, shifting absolute 32-bit AFCP offsets via `jpeg::relocate_trailers()`).
6. **Malformed-structure fallback**:
   - If `parse_layout()` fails while `first_image_end()` succeeds (dangling or overlapping MPF entries), logs a `Warning` and copies the input unchanged.
   - If `first_image_end()` fails (malformed marker structure), passes the full file directly to `jpeg::transcode()` with `keep_links = false`, leaving the file unchanged with a `Warning` if `!clean`.

## What is preserved

- **Preserved identically**: every quantized DCT coefficient of the primary image and every MPF secondary image (no pixel decode/re-quantization), inter-image gap bytes, non-padding trailing bytes (including motion-photo videos at the same end-relative offsets), ICC color profiles, and color-determining `APP14` Adobe markers.
- **May change**: Huffman tables, scan layout between baseline and progressive (unless `--no-progressive` is set), progressive scan scripts, consecutive identical segments of the same `APP`/`COM` marker type (collapsed), pure `0x00` or `0xFF` trailing padding (removed when not part of end-relative media), MPF entry offsets/sizes, XMP `GainMap` `Item:Length`, AFCP absolute offsets, and (with `--no-meta`) stripped metadata markers and trailers.

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**: keeps all `APP0`–`APP15` and `COM` segments in their original order (deduplicating consecutive identical segments of the same marker type) and keeps stacked IPTC trailers (relocating AFCP offsets). XMP is rewritten only if a single `GainMap` secondary image shrank and needs an updated `Item:Length`.
- **With `--no-meta` (`preserve_metadata = false`)**:
  - Drops `COM`, non-essential `APP` segments, and IPTC trailers (trailers are still kept when `end_relative` is true so end-relative media offsets stay valid).
  - Always keeps `APP2` `"ICC_PROFILE\0"` segments.
  - Emits a bare JFIF header when the source had one (`srcinfo.saw_JFIF_marker`).
  - Keeps `APP14` `"Adobe"` when `adobe_decides_colors()` determines decoders need it for color space interpretation (non-grayscale images where `num_components != 3`, `Adobe_transform != 1`, or 3-component `'R'`/`'G'`/`'B'` component IDs without a JFIF header).
  - Replaces `APP1` `"Exif\0\0"` with the minimal EXIF built by `jpeg::appearance_exif(exif, apple_hdr)`: keeps only `Orientation` (`0x0112`, values 2–8), camera Adobe RGB markings (`ColorSpace` `0xA001 == 2`, or `0xFFFF` paired with DCF Interoperability Index `0x0001 == "R03\0"`), and — when an MPF secondary image carries Apple's gain-map URI (`urn:com:apple:photo:2020:aux:hdrgainmap`) — Apple's iOS maker note (`0x927C`) reduced to tags `0x0021` (`HDRHeadroom`) and `0x0030` (`HDRGain`). Preserves original TIFF byte order (`II`/`MM`) and `"Exif\0\0"` prefix; drops EXIF if none of those tags are present.
  - When `has_links` is true (MPF secondary images or kept trailing body), keeps `APP2` `"MPF\0"` and ISO gain-map segments (`"urn:iso:std:iso:ts:21496:-1\0"`), and rewrites XMP via `jpeg::reduce_xmp()` to keep only `hdrgm`, `GContainer`, `Item`, `GCamera:MotionPhoto*`/`MicroVideo*`, Apple `HDRGainMap`, and `apdi` properties (dropping XMP when nothing remains or `!has_links`). Secondary MPF images also keep link segments and run `reduce_xmp()`.

## Verification

- `raw_equal(a, b)`:
  - Decodes both primary images to interleaved 8-bit pixels via `mozjpeg` (`jpeg::decode_pixels()`) and checks width, height, channel count, and pixel equality.
  - Parses both layouts with `jpeg::parse_layout()` (if `a` fails `parse_layout()`, returns `!first_image_end(da) || da == db`).
  - Verifies equal secondary-image count, matching MPF entry indices, byte-for-byte equal inter-image gaps, and `mozjpeg`-decoded pixel equality for every secondary image.
  - Verifies byte-for-byte equality of `jpeg::trailing_content()` (excluding pure `0x00` or `0xFF` padding).
  - If `a`'s primary XMP declares `MicroVideoOffset` or a trailing non-`GainMap` container item with `length > 0`, verifies that the last `N` bytes of `a` and `b` match according to each file's own XMP.
- **Internal checks**: rejects non-clean `libjpeg` decodes (`bytes_in_buffer != 0` or `num_warnings != 0`) and invalid MPF patching (`patch_mpf() == false`) inside `recompress()`, falling back to copying the input unchanged.

## Damaged and unusual input

- **Digitally signed (`is_signed()`)**: scans header `APP11` (`0xEB`) segments for a payload starting with `"JP"` containing `"c2pa"` (C2PA JUMBF manifest). Skipped in Phase 1 with `SkipReason::Signed` unless `--break-signatures` is given.
- **Inconsistent MPF data**: dangling or overlapping MPF secondary entries (`parse_layout()` fails while `first_image_end()` succeeds) or failed `patch_mpf()` log a `Warning` (`"Inconsistent MPF data, leaving ... unchanged"`) and copy the input unchanged.
- **Damaged or truncated JPEG data (`!clean`)**: any `libjpeg` warning or unconsumed bytes inside the image span log a `Warning` (`"Damaged JPEG data, leaving ... unchanged"`), skip `jpegultrascan`, and copy the input unchanged.
- **Fatal `libjpeg` error**: the custom `error_exit` handler logs a `Warning` and longjmps out. Since 2.2.0 `transcode()` uses one jump target per side: an error reading the source (`Bogus Huffman table definition`, `two SOI markers`, `JPEG datastream contains no image`...) is a damaged file, handled as `!clean` above, while an error encoding still makes `recompress()` log an `Error` and throw `std::runtime_error("Libjpeg error")`. Before, both were `[ERROR]`, and so were sources with warnings whose coefficients the encoder then refused (`DCT coefficient out of range`), now never encoded: 337 of the 1040 fuzzed JPEGs went that way, none now.
- **Scan search exceeding memory limit or unable to optimize**: `jpegultrascan` returns a non-`Optimized` status, logged at `Debug`, and `transcode()` falls back to `mozjpeg` progressive and baseline candidates.
- **MPF image offsets** (commit [`7a8febe`](https://github.com/Snesnopic/chisel/commit/7a8febe)): the MP Index base and an image's offset are added in 64 bits, since the sum could wrap past the bounds check on 32-bit builds.

## Design choices

- **Baseline alongside progressive (`--no-progressive`)**: `transcode()` compares baseline against progressive by default because some JPEGs are smaller as sequential baseline (commit [`6fbabcf`](https://github.com/Snesnopic/chisel/commit/6fbabcf)). `--no-progressive` (`ProcessingOptions::jpeg_progressive = false`) selects `ScanMode::AsSource` so each JPEG keeps its original scan type (commit [`ca2ab36`](https://github.com/Snesnopic/chisel/commit/ca2ab36)); maintainer testing also observed that Apple's HDR decoder renders progressive JPEGs slightly differently from baseline with identical coefficients (diff `0.05`, vs `0` with `--no-progressive`).
- **Adding `jpegultrascan` with a `1 GiB` memory cap**: `jpegultrascan` finds smaller progressive scan scripts than `mozjpeg`'s default scan search while fitting within `mozjpeg`'s 64-scan limit (commits [`b087158`](https://github.com/Snesnopic/chisel/commit/b087158), [`12e4495`](https://github.com/Snesnopic/chisel/commit/12e4495)). Its `1 GiB` cap keeps large images from exhausting memory, falling back to `mozjpeg`'s scans.
- **No arithmetic coding**: excluded as a candidate because many JPEG decoders cannot read arithmetic-coded streams.
- **Preserving marker order and secondary payloads**: markers are written in their original order rather than grouped by type (commits [`73e3378`](https://github.com/Snesnopic/chisel/commit/73e3378), [`4779363`](https://github.com/Snesnopic/chisel/commit/4779363)), and secondary MPF images, gain maps, motion photos, and IPTC trailers are parsed and reattached instead of truncated at the first `EOI` (commit [`7d50696`](https://github.com/Snesnopic/chisel/commit/7d50696)).
- **Reduced EXIF under `--no-meta`**: `jpeg::appearance_exif()` keeps only tags that affect rendering (commit [`f372761`](https://github.com/Snesnopic/chisel/commit/f372761)). Because it omits tags the EXIF specification marks mandatory, `exiftool -validate` warns on the reduced segment, while ImageIO, ImageMagick, and `exiftool` read the orientation and DCF color space from it.
- **No `jpeg_finish_decompress()` after `jpeg_read_coefficients()`**: `transcode()` destroys the decompressor directly after coefficient copy instead of calling `jpeg_finish_decompress()` (commit [`fab7038`](https://github.com/Snesnopic/chisel/commit/fab7038)).

## Measured results

- **Single baseline JPEG (maintainer measurements)**: `155,006` bytes -> `117,284` bytes progressive (default) and `139,758` bytes staying baseline (`--no-progressive`), with identical decoded pixels.
- **Rotated JPEGs (`recurser/exif-orientation-examples`, Landscape/Portrait 0–8, MIT, `--no-meta --verify-checksums`, maintainer measurements)**: 6–7% smaller, orientations 2–8 preserved, orientations 0 and 1 dropped, `magick -auto-orient` renders identical (`AE 0`), 0 `[ERROR]`.

## Limitations

- Does not use JPEG arithmetic coding.
- When primary XMP declares a `GainMap` and the file has more than one MPF secondary image, secondary images are not re-encoded (`resizable = false`).
- If updating a `GainMap` `Item:Length` would push the XMP segment past `65533` bytes (the single `APP1` limit), the gain-map image is kept unchanged.
- MPF secondary images containing trailing bytes inside their own MPF span (`first_image_end(src) != src.size()`) are kept unchanged.
- Non-JPEG appended payloads (such as MP4 videos in motion photos) are copied verbatim and not extracted for separate recompression.

## Source

- Header: [`libchisel/include/jpeg_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/jpeg_processor.hpp)
- Implementation: [`libchisel/src/processors/jpeg_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/jpeg_processor.cpp)
- Lossless transcoder: [`libchisel/include/jpeg_transcode.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/jpeg_transcode.hpp), [`libchisel/src/utils/jpeg_transcode.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/jpeg_transcode.cpp)
- JPEG structure, MPF, XMP, and EXIF helper: [`libchisel/include/jpeg_structure.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/jpeg_structure.hpp), [`libchisel/src/utils/jpeg_structure.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/jpeg_structure.cpp)
- Dependencies: [mozjpeg](https://github.com/mozilla/mozjpeg), `jpegultrascan`, [pugixml](https://pugixml.org/)
