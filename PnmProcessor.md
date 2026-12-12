# PnmProcessor

`PnmProcessor` rewrites Netpbm images (`P1`–`P6`: PBM, PGM, PPM, PNM) in their compact binary form with a minimal header: bitmaps as raw `P4`, grayscale and RGB images with 8-bit samples as raw `P5`/`P6`. It shrinks ASCII Netpbm files and strips header comments and redundant whitespace.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.ppm`, `.pgm`, `.pnm`, `.pbm` | `image/x-portable-anymap`, `image/x-portable-pixmap`, `image/x-portable-graymap`, `image/x-portable-bitmap` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`

## How it works

1. **Samples that don't fit 8 bits**: `pnm_sample_format()` reads the header of a `P2`/`P3`/`P5`/`P6` file. A maxval above 255, or a binary file with a maxval below 255, is copied unchanged with an `Info` line, since the output always has maxval 255: a wider maxval would lose precision, and stb_image reads binary samples below 255 without scaling them.
2. **Probe and decode** (`pnm_kind()` reads the digit after the `P`):
   - **`P5`/`P6`**: opened with `chisel::open_file()` and read by `stbi_info_from_file()` and `stbi_load_from_file()` with 1 or 3 channels. Only files starting `P5`/`P6` go to stb_image, which also reads TGA, BMP, PSD and other formats that would otherwise be rewritten as PNM.
   - **`P1`–`P4`**: the built-in `decode_ascii_or_bitmap_pnm()` reads width and height (both above 0) and, for `P2`/`P3`, a maxval from 1 to 65535, skipping whitespace and `#` comments. Before allocating, it checks that the bytes left can hold the raster the header promises: at least a character per `P1` pixel, a packed row per `P4` line, a digit and a separator per `P2`/`P3` sample.
     - **`P1` (ASCII bitmap)**: one `0`/`1` character per pixel, with or without whitespace between them (netpbm writes none).
     - **`P4` (binary bitmap)**: exactly one whitespace byte after the height, then `(width + 7) / 8` MSB-first packed bytes per row; a raster starting with `0x20` or `0x0A` is pixels, not spacing.
     - **`P2` (ASCII grayscale) and `P3` (ASCII RGB)**: whitespace-separated decimal samples, each at most maxval, scaled to `0`–`255` via `(sample * 255 + maxval / 2) / maxval` when maxval isn't 255 (exact for every maxval below 255).
   - Anything not starting `P1`–`P6` is damage (see below).
3. **Encode**: bitmaps (`P1`/`P4`) are written as `"P4\n<width> <height>\n"` and rows of packed bits padded to a byte; everything else as `"P5\n<width> <height>\n255\n"` (1 channel) or `"P6\n<width> <height>\n255\n"` (3 channels) and the raw interleaved 8-bit samples.

A `P4` input gives a `P4` output of the same size apart from comments and whitespace, so it is usually left as it is by `ProcessorExecutor`'s strictly-smaller rule.

## What is preserved

- **Preserved identically**: width, height, channel count (`1` for grayscale and bitmaps, `3` for RGB), bitmaps as bitmaps, 8-bit sample values for maxval 255, and every file whose samples don't fit 8 bits (copied as it is).
- **May change**: the Netpbm variant (ASCII `P1`/`P2`/`P3` become binary `P4`/`P5`/`P6`), header whitespace and `#` comments (always removed), and the maxval of plain files below 255 (written as 255, samples scaled exactly).

## Metadata and `--no-meta`

`PnmProcessor` ignores `ProcessingOptions::preserve_metadata`. Netpbm `#` header comments are always dropped when writing the minimal header.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: decodes both files, through `stbi_load_from_file(..., 0)` when the file starts `P5`/`P6` and through `decode_ascii_or_bitmap_pnm()` otherwise (bitmaps as 8-bit gray, `0` black and `255` white), and compares width, height, channel count and the pixel buffers for exact equality. A file that doesn't decode compares as different.
- No separate post-write read-back is performed inside `recompress()`.

## Damaged and unusual input

- **Digitally signed**: `PnmProcessor` does not override `is_signed()`.
- **Damaged files** (`DamagedPnm`, commit [`fd22810`](https://github.com/Snesnopic/chisel/commit/fd22810)): a header that doesn't parse, a non-positive dimension, a maxval outside 1–65535, a sample above maxval, a raster shorter than the header promises, a `P4` header without its whitespace byte, `P5`/`P6` data stb_image can't decode, or a file not starting `P1`–`P6` give a `Warning` (`"Damaged PNM (...), left as is"`) and an unchanged copy. Before 2.2.0 they failed with `[ERROR]`, and a file of a few dozen bytes promising a huge image made chisel allocate gigabytes (2.1 to 2.7 GB) first.
- **16-bit samples**: before 2.2.0 images with a maxval above 255 came out with 8-bit samples and different pixels, which `--verify-checksums` didn't catch because both files went through the same 8-bit decode.
- **I/O errors** (input or output can't be opened or written) throw `std::runtime_error`.

## Design choices

- **Built-in `P1`–`P4` parser alongside `stb_image`**: `stb_image` only supports binary `P5` and `P6`, so a manual parser was added to handle ASCII `P1`/`P2`/`P3` and binary `P4` images as well as `.pbm` files (commit [`fc0c7f9`](https://github.com/Snesnopic/chisel/commit/fc0c7f9)).
- **Bitmaps stay bitmaps** (commit [`fd22810`](https://github.com/Snesnopic/chisel/commit/fd22810)): `P1` and `P4` are written as `P4`, not as the 8-bit `P5` of earlier versions, which turned a `.pbm` into a graymap. Netpbm-style `P1` files (no whitespace between bits) and `P4` files whose raster starts with a whitespace byte both failed with `[ERROR]` before 2.2.0. netpbm's plain PBM of a 157×93 image: 14890 → 1870 bytes, byte-identical to netpbm's own raw PBM.
- **Files whose samples don't fit 8 bits are copied, not converted**: writing a wider maxval or a 16-bit raster would be another encoder; the copy keeps them lossless.

## Measured results

On a set made with netpbm 10.86 from one 157×93 image (`P1`–`P6`, maxval 15, 255 and 65535): `P1` 14890 → 1870, `P2` 55972 → 14615, `P3` 160575 → 43817, plain `P2` with maxval 15 30136 → 14615 bytes, every output pixel-identical to its original (ImageMagick `compare -metric AE` 0); the 16-bit and maxval-15 binary files are left as they are.

## Limitations

- Doesn't write `P2`/`P3`-only features back (maxval below 255 in plain files becomes 255), doesn't support `P7` (PAM) or alpha channels, and doesn't recompress 16-bit images.
- Always strips `#` header comments regardless of `preserve_metadata`.
- Does not detect digital signatures (`is_signed()`).

## Source

- Header: [`libchisel/include/pnm_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/pnm_processor.hpp)
- Implementation: [`libchisel/src/processors/pnm_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/pnm_processor.cpp)
- Shared `stb` translation unit: [`libchisel/src/utils/stb_image_impl.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/stb_image_impl.cpp)
- Dependency: [Snesnopic/stb](https://github.com/Snesnopic/stb)
