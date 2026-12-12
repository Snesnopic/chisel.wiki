# WebpProcessor

`WebpProcessor` recompresses lossless static and lossless animated WebP images using `libwebp` at its maximum lossless preset (`9`), while leaving lossy WebP images and animations containing any lossy frame untouched. For animated WebP, it lets `WebPAnimEncoder` minimize per-frame sub-rectangles, dispose, and blend parameters losslessly.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.webp` | `image/webp`, `image/x-webp` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`

`WebpProcessor` shares `jpeg::appearance_exif()` ([`jpeg_structure.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/jpeg_structure.cpp)) with [JpegProcessor](JpegProcessor), [PngProcessor](PngProcessor), and [ZopfliPngProcessor](ZopfliPngProcessor) for `--no-meta` EXIF filtering, and `c2pa::riff_has_manifest()` ([`c2pa_manifest.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/c2pa_manifest.cpp)) with `AviProcessor` and `TagProcessor`.

## How it works

1. **Read and feature detection**: reads the entire file into memory and inspects it with `WebPGetFeatures()`.
2. **Lossless and container checks**:
   - **Animated (`features.has_animation`)**: walks every frame with `WebPDemux()` and checks `WebPGetFeatures()` on each fragment (`all_frames_lossless()`). If any frame has `format != 2` (not lossless), logs at `Info` and copies the input unchanged.
   - **Static**: if `features.format != 2` (not lossless), logs at `Info` and copies the input unchanged.
   - **RIFF chunk walk (`source_chunks()`)**: validates the `"RIFF"`/`"WEBP"` header and walks top-level chunks up to `min(file_size, 8 + riff_size)` without calling `libwebp`'s muxer, recording the first `ICCP`, `EXIF`, and `XMP ` chunks. If a chunk header is truncated or its size runs past the end of the container, logs a `Warning` and copies the input unchanged.
3. **Static lossless recompression (`recompress_static()`)**:
   - Decodes to 8-bit RGBA with `WebPDecodeRGBA()`.
   - Configures `libwebp` with `WebPConfigLosslessPreset(&config, 9)` (maximum lossless compression effort).
   - Imports the RGBA buffer into a `WebPPicture` with `use_argb = 1` (preventing YUV chroma subsampling) and encodes with `WebPEncode()` into a `WebPMemoryWriter`.
   - Wraps the encoded bitstream in `WebPMuxCreate(&output_image, 1)`, attaches metadata chunks with `copy_webp_metadata()`, calls `WebPMuxAssemble()`, and writes the output file.
4. **Animated lossless recompression (`recompress_animated()`)**:
   - Reads per-frame durations from the container via `WebPDemux()` (because `WebPAnimDecoder` only exposes cumulative timestamps).
   - Decodes fully composited RGBA8 frames via `WebPAnimDecoder` (`MODE_RGBA`) and reads canvas dimensions, `bgcolor`, and `loop_count` from `WebPAnimInfo`.
   - Initializes `WebPAnimEncoder` with the original `bgcolor` and `loop_count`, `minimize_size = 1` (letting `libwebp` choose minimal per-frame bounding boxes, dispose, and blend operations), and `allow_mixed = 0` (keeping every frame strictly lossless).
   - Encodes each frame with `WebPConfigLosslessPreset(&config, 9)` and `use_argb = 1`, advancing the cumulative timestamp `ts` by each frame's duration, then adds a final `nullptr` frame at the final `ts` to close out the last frame's duration.
   - Calls `WebPAnimEncoderAssemble()`, attaches metadata chunks via `WebPMux` and `copy_webp_metadata()`, calls `WebPMuxAssemble()`, and writes the output file.

## What is preserved

- **Preserved identically**: every decoded RGBA8 pixel for static images; canvas dimensions, background color, loop count, per-frame durations/timestamps, and every fully composited RGBA8 frame for animations; the first `ICCP` color profile chunk; and (by default) the first `EXIF` and `XMP ` chunks.
- **May change**: VP8L lossless bitstream encoding, animated frame sub-rectangles and dispose/blend operations (`minimize_size = 1`), RIFF/VP8X chunk layout, and (with `--no-meta`) `EXIF` and `XMP ` chunks. Unrecognized custom RIFF chunks and duplicate `ICCP`/`EXIF`/`XMP ` chunks are not copied.

## Metadata and `--no-meta`

Chunk extraction is performed by `source_chunks()` (which captures the first `ICCP`, `EXIF`, and `XMP ` chunk) and re-attached by `copy_webp_metadata()`:

- **Default (`preserve_metadata = true`)**: copies `EXIF`, `XMP `, and `ICCP` verbatim via `WebPMuxSetChunk()`.
- **With `--no-meta` (`preserve_metadata = false`)**:
  - Always keeps `ICCP`.
  - Drops `XMP `.
  - Filters `EXIF` through `jpeg::appearance_exif(data, false)`, keeping only non-default `Orientation` (`2`–`8`) or camera Adobe RGB markings (`ColorSpace == 2` or `0xFFFF` with DCF interoperability index `R03`), and drops `EXIF` when none are present.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: reads both files, checks `WebPGetFeatures()` and equal `has_animation` flags:
  - **Static**: decodes both to RGBA8 via `WebPDecodeRGBAInto()` and compares width, height, and pixel buffers.
  - **Animated (`animated_frames_equal()`)**: decodes both via `WebPAnimDecoder` (`MODE_RGBA`) and compares `canvas_width`, `canvas_height`, `loop_count`, `frame_count`, and every frame's cumulative timestamp and composited RGBA8 pixel buffer.
- No separate post-write read-back is performed inside `recompress()`.

## Damaged and unusual input

- **Digitally signed (`is_signed()`)**: calls `c2pa::riff_has_manifest()`, which walks top-level RIFF chunks looking for a `"C2PA"` chunk. Skipped in Phase 1 with `SkipReason::Signed` unless `--break-signatures` is given.
- **Lossy WebP or animation with any lossy frame**: logged at `Info` (`"Input is lossy webp, skipping recompression"` or `"Animated webp has one or more lossy frames, skipping recompression"`) and copied unchanged.
- **Malformed RIFF container**: if `source_chunks()` finds a bad RIFF/WEBP header or a chunk extending past the container end, logs a `Warning` (`"Malformed WebP container, leaving ... unchanged"`) and copies the input unchanged.
- **Unreadable bitstream (`WebPGetFeatures()` failure) or decode/encode/mux error**: logs an `Error` and throws `std::runtime_error`.

## Design choices

- **Custom RIFF chunk walker instead of `libwebp`'s muxer for reading**: `WebPMuxCreate()` refuses some decodable real-world lossless WebP files whose `VP8X` header declares an ICC profile that is not actually present. Walking the RIFF chunks directly in `source_chunks()` avoids rejecting those files while still catching truncated chunks as a `Warning` (commit [`f372761`](https://github.com/Snesnopic/chisel/commit/f372761)).
- **Strict lossless enforcement**: `picture.use_argb = 1` prevents `libwebp` from converting RGBA pixels to chroma-subsampled YUV, and `allow_mixed = 0` prevents `WebPAnimEncoder` from introducing lossy frames into lossless animations (commit [`4ac1475`](https://github.com/Snesnopic/chisel/commit/4ac1475)).
- **Keeping appearance data without metadata**: `ICCP` is preserved unconditionally and `EXIF` is reduced via `jpeg::appearance_exif()` under `--no-meta` so color management and orientation survive metadata stripping (commit [`f372761`](https://github.com/Snesnopic/chisel/commit/f372761)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Lossy WebP images and animated WebP files with even one lossy frame are left unchanged.
- Only the first `ICCP`, `EXIF`, and `XMP ` chunks are carried over; other non-standard RIFF chunks or duplicate metadata chunks are dropped on re-muxing.
- Corrupt files rejected by `WebPGetFeatures()` throw an error rather than logging a warning and copying unchanged.

## Source

- Header: [`libchisel/include/webp_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/webp_processor.hpp)
- Implementation: [`libchisel/src/processors/webp_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/webp_processor.cpp)
- EXIF appearance filter: [`libchisel/include/jpeg_structure.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/jpeg_structure.hpp), [`libchisel/src/utils/jpeg_structure.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/jpeg_structure.cpp)
- C2PA RIFF detector: [`libchisel/include/c2pa_manifest.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/c2pa_manifest.hpp), [`libchisel/src/utils/c2pa_manifest.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/c2pa_manifest.cpp)
- Dependency: [libwebp](https://chromium.googlesource.com/webm/libwebp)
