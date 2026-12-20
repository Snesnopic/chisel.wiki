# PngProcessor

`PngProcessor` decodes PNG and animated PNG (APNG) images with `libpng`, chooses the most compact pixel representation that holds all frames without loss (indexed palette, grayscale, grayscale+alpha, RGB, or RGBA, non-interlaced), and re-encodes them at maximum `libpng` compression before handing the result to [ZopfliPngProcessor](ZopfliPngProcessor) in the PNG chain.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.png`, `.apng` | `image/png`, `image/apng` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`
- **Position in the chain**: stage 1 of 2 for `image/png` (and for `.png`/`.apng` when matched by extension), registered immediately before [ZopfliPngProcessor](ZopfliPngProcessor) in [`libchisel/src/utils/processor_registry.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/processor_registry.cpp). For the MIME type `image/apng`, `PngProcessor` is the only registered processor.

In the chain, `PngProcessor` performs the structural and color-type normalization (including full multi-frame APNG re-encoding), and `ZopfliPngProcessor` then applies Zopfli deflate compression to the result. When `PngProcessor` leaves a file unchanged because of a fixed pixel format, true 16-bit depth, or a color-bound ancillary chunk (`hIST`, `pCAL`), it copies the input forward so `ZopfliPngProcessor` can still recompress `IDAT`.

## How it works

1. **Structural check and tail split**: reads the file into memory, locates the end of `IEND` with `png::image_end()`, and runs `png::check_image()` (a full `libpng` read of every frame with `PNG_CRC_ERROR_QUIT` and `png_set_check_for_invalid_index(png, 1)`). Bytes after `IEND` are saved in `tail` and stripped from the working buffer.
2. **Preconditions**: copies the input unchanged and returns early if `options.keep_pixel_format` is set (for example, an image extracted from a PDF whose color type and bit depth are fixed by the container), if `png::carried_chunks()` flags an unknown unsafe-to-copy chunk (`blocked`), or if any preserved chunk is `color_bound` (`hIST`, `pCAL`), whose payload can't follow another color type or palette.
3. **Decode**: opens the file with `libpng` and calls `read_png_frames()`. When the source bit depth is 16, it decodes to big-endian RGBA16 and calls `narrow_to_8bit()`: if every 16-bit sample repeats its high byte (`hi == lo`), it narrows all frames to RGBA8; otherwise it leaves the file unchanged for `ZopfliPngProcessor`. For APNGs (`PNG_APNG_SUPPORTED`), it reads `acTL`, `first_frame_is_hidden`, and every frame's `fcTL` metadata and pixel data.
4. **Cross-frame pixel analysis**: scans every pixel of every frame to track whether all pixels are grayscale (`r == g == b`), whether all pixels are opaque (`a == 0xFF`), and whether the union of distinct RGBA colors across all frames fits in at most 256 entries.
5. **Color-type selection and encode**: writes a non-interlaced (`PNG_INTERLACE_NONE`) 8-bit PNG into memory with `libpng` configured to `compression_level = 9`, `compression_mem_level = 9`, `Z_DEFAULT_STRATEGY`, and `PNG_ALL_FILTERS`. It picks the first matching color type:
   - `PNG_COLOR_TYPE_PALETTE` (8-bit indexed `PLTE`, plus `tRNS` only when `!all_opaque`) if `<= 256` unique colors across all frames;
   - `PNG_COLOR_TYPE_GRAY` if `all_gray && all_opaque`;
   - `PNG_COLOR_TYPE_GA` if `all_gray`;
   - `PNG_COLOR_TYPE_RGB` if `all_opaque`;
   - `PNG_COLOR_TYPE_RGBA` otherwise.
   An ICC profile is made for gray or for color images, so with an RGB or gray `iCCP` the image stays on its source's side: an RGB image whose pixels are all gray isn't written as grayscale, and a gray one doesn't get a palette.
   For animated images, `acTL`, hidden-default-image flag, and every frame's `fcTL` parameters (`width`, `height`, `x_offset`, `y_offset`, `delay_num`, `delay_den`, `dispose_op`, `blend_op`) are written back.
6. **Reassembly**: `png::retype_chunks()` writes `bKGD` and `sBIT` again for the color type just chosen: the background as the same 16-bit color, at the output's depth or as a palette index (added as an unused entry if the palette lacks it and has room), and the significant bits limited to the new sample depth. If the new color type can't hold them, or doesn't suit an ICC profile that suited the source, the input is copied unchanged. `png::insert_chunks()` then inserts the other carried chunks verbatim into their original relative sections (before `PLTE`, between `PLTE` and `IDAT`/`fcTL`, and after `IDAT` before `IEND`), appends any saved `tail` bytes after `IEND`, and writes the output file.

## What is preserved

- **Preserved identically**: every decoded RGBA pixel of every static or APNG frame (including sub-frame offsets, delays, dispose/blend ops, loop count, and hidden default image), carried ancillary chunks in their original chunk section, and any trailing bytes after `IEND`.
- **May change**: color type (reduced to palette, grayscale, grayscale+alpha, or RGB), palette order and `tRNS` layout, interlacing (Adam7 interlaced inputs become non-interlaced), bit depth (16-bit samples that repeat their high byte narrow to 8-bit; sub-8-bit images become 8-bit before `ZopfliPngProcessor` can re-pack them), row filters, and `IDAT`/`fdAT` deflate streams. Apple's `iDOT` chunk is always dropped because its byte offsets into `IDAT` become stale after re-encoding.

## Metadata and `--no-meta`

Chunk retention is controlled by `png::carried_chunks()` ([`libchisel/src/utils/png_structure.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/png_structure.cpp)) with `keep_animation = false` (since `PngProcessor` re-encodes APNG frames itself):

- **Default (`preserve_metadata = true`)**:
  - Always kept: color and rendering chunks (`iCCP`, `sRGB`, `gAMA`, `cHRM`, `cICP`, `mDCV`, `cLLI`, `sTER`) and Android 9-patch chunks (`npTc`, `npLb`, `npOl`).
  - Kept verbatim: `tEXt`, `zTXt`, `iTXt`, `eXIf`, `tIME`, `pHYs`, `oFFs`, `sCAL`, `sPLT`, `gIFg`, `gIFx`, `dSIG`, `caBX`, plus any unknown chunk whose fourth character is lowercase (PNG's safe-to-copy bit `0x20`).
  - `bKGD` and `sBIT` are kept and rewritten for the output's color type (`retype_chunks()`).
  - `hIST` and `pCAL` are marked `color_bound`, causing `PngProcessor` to copy the file unchanged so `ZopfliPngProcessor` can optimize it without changing the color type.
  - `iDOT` is always dropped.
- **With `--no-meta` (`preserve_metadata = false`)**:
  - Still kept: `iCCP`, `sRGB`, `gAMA`, `cHRM`, `cICP`, `mDCV`, `cLLI`, `sTER`, `npTc`, `npLb`, `npOl`.
  - `eXIf`: passed through `jpeg::appearance_exif(data, false)`, which discards the chunk unless it contains an `Orientation` other than `1` or camera Adobe RGB markings (`ColorSpace == 2` or `0xFFFF` with DCF interoperability index `R03`); when present, writes a minimal reduced `eXIf` chunk.
  - `pHYs`: kept only when the 9-byte payload declares non-square pixels (`pixels_per_unit_x != pixels_per_unit_y`), otherwise dropped.
  - All other metadata chunks (`tEXt`, `zTXt`, `iTXt`, `tIME`, `oFFs`, `sCAL`, `sPLT`, `bKGD`, `sBIT`, `hIST`, `pCAL`, `gIFg`, `gIFx`, `dSIG`, `caBX`, unknown chunks) are dropped.

## Verification

- `raw_equal(a, b)`: decodes both files to big-endian RGBA16 via `libpng` (`read_png_frames(..., true)`), comparing canvas dimensions, animation flag, `num_plays`, `first_frame_hidden`, frame count, every frame's dimensions, `fcTL` fields, and RGBA16 pixel buffers, plus exact equality of `png::trailing_data()` after `IEND`.
- Because `PngProcessor` is `candidates[0]` in the PNG chain, `ProcessorExecutor` uses `PngProcessor::raw_equal()` to verify the combined output of `PngProcessor` + `ZopfliPngProcessor` unless `--no-verify-checksums` is given.
- `PngProcessor` does not perform a separate post-write read-back inside `recompress()`.

## Damaged and unusual input

- **Digitally signed (`is_signed()`)**: walks chunks from the PNG signature up to `IEND` and returns `true` if a `caBX` (C2PA Content Credentials) or `dSIG` (PNG digital signature) chunk is present. Skipped in Phase 1 with `SkipReason::Signed` unless `--break-signatures` is given.
- **Truncated, missing `IEND`, CRC mismatch, or undecodable frame**: `png::check_image()` reports `!readable`; `PngProcessor` logs a `Warning` (`"Damaged PNG data (...), left as is"`) and copies the input unchanged.
- **Out-of-range palette index**: `png::check_image()` checks `png_get_palette_max(png, info) >= palette_size`. Because decoders disagree on how to render invalid indices, `PngProcessor` logs a `Warning` (`"Palette index out of range, left as is"`) and copies the input unchanged.
- **Unknown unsafe-to-copy chunk**: an unrecognized chunk with an uppercase fourth letter sets `carried->blocked`; logged at `Debug` and copied unchanged.
- **True 16-bit images, `color_bound` chunks, or `keep_pixel_format`**: logged at `Debug` and copied unchanged so `ZopfliPngProcessor` can still recompress `IDAT` safely.

## Design choices

- **Shared chunk and validation helper (`png_structure.cpp`)**: both `PngProcessor` and `ZopfliPngProcessor` share `image_end`, `check_image`, `carried_chunks`, and `insert_chunks` so ancillary chunks, Android 9-patch chunks (`npTc`/`npLb`/`npOl`), trailing data, and `--no-meta` appearance rules behave identically across both stages (commits [`cdb1967`](https://github.com/Snesnopic/chisel/commit/cdb1967), [`af5a7a7`](https://github.com/Snesnopic/chisel/commit/af5a7a7), [`f372761`](https://github.com/Snesnopic/chisel/commit/f372761)).
- **Passing 16-bit and `color_bound` files through**: `PngProcessor` always outputs 8-bit pixels and picks its own color type, which would break 16-bit precision or `hIST` and `pCAL`, whose values are tied to the source's palette and samples. Passing them through unchanged lets `ZopfliPngProcessor` optimize their `IDAT` streams while keeping their original bit depth and color type.
- **Dropping `iDOT`**: Apple's proprietary `iDOT` chunk stores byte offsets into `IDAT` for parallel decoding; keeping it after re-encoding would leave stale offsets.
- **`bKGD` and `sBIT` don't pin the color type** (commit [`f73e7f6`](https://github.com/Snesnopic/chisel/commit/f73e7f6)): until then a file carrying either kept its source's color type, which on some images cost far more than the rest of the optimization gains.
- **Color type and ICC profile** (commit [`f73e7f6`](https://github.com/Snesnopic/chisel/commit/f73e7f6)): an all-gray RGB image with an RGB profile used to come out as grayscale with that profile, a pairing PNG forbids: libpng warns and ignores the profile.
- **APNG re-encoding in `PngProcessor`**: `ZopfliPngProcessor` relies on `ZopfliPNG` / `lodepng`, which does not re-encode `fdAT` animation frames; re-encoding APNG frames in `PngProcessor` allows palette/color-type optimization across all frames (commit [`343bd46`](https://github.com/Snesnopic/chisel/commit/343bd46)).

## Measured results

Rewriting `bKGD` and `sBIT` for the new color type (commit [`f73e7f6`](https://github.com/Snesnopic/chisel/commit/f73e7f6)), measured with [ZopfliPngProcessor](ZopfliPngProcessor) in the chain (`chsl`, 4 threads, 0 `[ERROR]`):

- 57 real PNGs: 79,802,446 -> 79,561,236 bytes (-0.30%). Only two files change, one of them from 264,810 to 168,480 bytes; every file without `bKGD`, `sBIT` or `iCCP` is byte-identical to before.
- PngSuite: 83,455 -> 81,570 bytes.
- A script independent of chisel checked pixels at 16 bits, background color, significant bits and the pairing of profile and color type.

## Limitations

- Always writes 8-bit output (`out_bit_depth = 8`), so it does not produce 1-, 2-, or 4-bit palette/grayscale outputs itself (that is left to [ZopfliPngProcessor](ZopfliPngProcessor) in the next stage of the chain).
- Leaves true 16-bit PNGs (where any sample has `high_byte != low_byte`) unchanged.
- Leaves images with `hIST` or `pCAL` chunks (when preserving metadata), unknown unsafe-to-copy chunks, or `keep_pixel_format = true` unchanged.

## Source

- Header: [`libchisel/include/png_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/png_processor.hpp)
- Implementation: [`libchisel/src/processors/png_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/png_processor.cpp)
- Shared PNG structure utility: [`libchisel/include/png_structure.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/png_structure.hpp), [`libchisel/src/utils/png_structure.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/png_structure.cpp)
- EXIF appearance filter: [`libchisel/include/jpeg_structure.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/jpeg_structure.hpp)
