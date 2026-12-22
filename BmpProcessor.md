# BmpProcessor

`BmpProcessor` losslessly recompresses Windows and OS/2 BMP/DIB images using `bmplib`, applying RLE4, RLE8, or 1-bit Modified Huffman 1D compression to palette-indexed images while preserving 64-bit layout and embedded ICC color profiles.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.bmp`, `.dib` | `image/bmp`, `image/x-ms-bmp` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`

## How it works

1. **Open and parse header (`bmplib`)**: opens `input` with `chisel::open_file()` (for Unicode paths on Windows), creates a `bmpread_new()` handle, and calls `bmpread_load_info()`. If the input is an OS/2 Bitmap Array (`BMP_RESULT_ARRAY`), logs a `Warning` and copies the file unchanged; any other non-OK result leaves the file as it is too (see "Damaged and unusual input").
2. **Read properties, palette, ICC profile, and resolution**:
   - Reads `width`, `height`, `channels`, `bits` via `bmpread_dimensions()` and checks `bmpread_is_64bit()`.
   - Checks `num_colors = bmpread_num_palette_colors()`. If `num_colors > 0` (indexed image), loads the palette via `bmpread_load_palette()` and sets `channels = 1`, `bits = 8` (8-bit palette indices).
   - Always checks `bmpread_iccprofile_size()`. When `> 0`, loads the profile with `bmpread_load_iccprofile()`; if loading fails, logs a `Warning` and copies the input unchanged rather than dropping the profile.
   - When `options.preserve_metadata` is `true`, reads `xdpi` and `ydpi` via `bmpread_resolution_xdpi()` and `bmpread_resolution_ydpi()`.
3. **Decode pixels**: allocates `bmpread_buffersize()` bytes and decodes the image via `bmpread_load_image()`.
4. **Configure writer and encode**:
   - Opens `output` with `bmpwrite_new()`, sets dimensions (`bmpwrite_set_dimensions()`), calls `bmpwrite_set_64bit()` when `is_64bit` is true, attaches DPI when `options.preserve_metadata && (xdpi > 0 || ydpi > 0)`, and attaches the ICC profile whenever one was loaded.
   - **Indexed images (`num_colors > 0`)**: sets the palette (`bmpwrite_set_palette()`). For `num_colors <= 2` (1-bit / 2-color), calls `bmpwrite_allow_huffman()` and `bmpwrite_set_huffman_img_fg_idx(out.h, 1)` to allow Modified Huffman 1D compression. Calls `bmpwrite_set_rle(out.h, BMP_RLE_AUTO)` so `bmplib` automatically chooses among RLE8, RLE4, Huffman 1D (when allowed), or uncompressed.
   - **Non-indexed RGB/RGBA images**: writes uncompressed RGB/RGBA (`RLE24` is not enabled).
   - **Channels of more than 8 bits** (bitfield BMPs such as 10/10/10/2, 11/11/10 or a 9-bit green in 16 bits; since 2.2.0, commit [`3696303`](https://github.com/Snesnopic/chisel/commit/3696303)): `bmplib`'s writer uses 8 bits per channel unless told otherwise, so the bits per channel the source declares (`bmpread_info_channel_bits()`) are passed to `bmpwrite_set_output_bits()`. `bmplib` reads such channels into a 16- or 32-bit buffer, so every value scales up and comes back to the same number of bits exactly.
   - Calls `bmpwrite_save_image()` to write the output file.

## What is preserved

- **Preserved identically**: decoded pixel values, color palette entries (for indexed images), 64-bit BMP format (when present), embedded ICC color profile (always), and (by default) X/Y DPI resolution.
- **May change**: DIB header layout (a V5 header comes out as V4: an `sRGB` color space is written as `LCS_WINDOWS_COLOR_SPACE`, which means the same, and V5's rendering intent is gone), compression encoding of indexed images (uncompressed, RLE4, RLE8, or 1-bit Modified Huffman 1D), and (with `--no-meta`) X/Y DPI resolution.

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**: preserves both the embedded ICC color profile and the X/Y DPI resolution (`xdpi`, `ydpi`).
- **With `--no-meta` (`preserve_metadata = false`)**: still preserves the embedded ICC color profile (because it affects how colors render), but omits X/Y DPI resolution.

## Verification

- `raw_equal(a, b)`: opens both files with `bmplib`, loads the color palette via `bmpread_load_palette()` whenever `bmpread_num_palette_colors() > 0` (`num_colors * 4` bytes), decodes the pixel buffer via `bmpread_load_image()`, and checks exact equality of both pixel buffers and palette buffers.
- No separate post-write read-back is performed inside `recompress()`.

## Damaged and unusual input

- **Digitally signed**: `BmpProcessor` does not override `is_signed()`.
- **OS/2 Bitmap Array (`BMP_RESULT_ARRAY`)**: logs a `Warning` (`"Input is a Bitmap Array (BA), skipping recompression."`) and copies the input unchanged.
- **Unreadable ICC profile**: if `bmpread_iccprofile_size() > 0` but `bmpread_load_iccprofile()` fails, logs a `Warning` (`"Unreadable ICC profile, leaving ... unchanged"`) and copies the input unchanged.
- **What `bmplib` can't read** (since 2.2.0, commit [`ba02fa5`](https://github.com/Snesnopic/chisel/commit/ba02fa5); `bmpread_load_info()`, `bmpread_load_palette()` or `bmpread_load_image()` failing): the input is copied unchanged. Embedded PNG (`BMP_RESULT_PNG`) or JPEG (`BMP_RESULT_JPEG`) data is valid but unsupported: an `Info` line (`"BMP holding PNG data, left as is"`). A header claiming more pixels than bmplib's limit (`BMP_RESULT_INSANE`, 500 MB, `INSANITY_LIMIT`): a `Warning` saying so. Anything else (truncated, invalid pixel data, RLE running past the image, impossible dimensions or palette sizes): a `Warning` (`"Damaged BMP (<bmp_errmsg()>), left as is: <path>"`). Before, all of these logged an `Error` and threw `std::runtime_error`: 231 of the 436 fuzzed BMPs did.
- **Write errors**: still an `Error` and `std::runtime_error`.
- **Channels of more than 8 bits, before 2.2.0** (fixed in commit [`3696303`](https://github.com/Snesnopic/chisel/commit/3696303)): written at 8 bits per channel; `--verify-checksums` caught it, so the BMP Suite's `rgb32-111110`, `rgb32-7187`, `rgba32-1010102`, `rgba32-61754` and `rgba32-81284` ended in `[ERROR]` (`INTEGRITY CHECK FAILED`) with the original kept, and without the check they would have lost their low bits. Now they keep their depths: the three `rgba32` files and `rgba16-1924` come out 16 bytes smaller with every channel value identical (checked with a decoder of their bitfields written apart from `bmplib`, and ImageMagick renders them identically), the two `rgb32` files gain nothing and stay as they are; of the 309 BMPs of the Drive sample and the 436 of the fuzzing corpus, only those four outputs change.
- **32-bit `BI_RGB` images whose unused byte holds alpha**: for BMP the fourth byte of a 32-bit `BI_RGB` pixel is unused, so `bmplib` reads such an image as RGB and the output is 24-bit; Chrome and Firefox, though, read that byte as alpha unless it is all `0`. A 32-bit `BI_RGB` file whose fourth byte isn't all `0` or all `255` (the two cases that show opaque) is copied unchanged with an `Info` line (`"32-bit BMP whose unused byte holds alpha, kept as it is"`); before 2.2.0 it came out 24-bit and its transparency was lost (commit [`4c54e0f`](https://github.com/Snesnopic/chisel/commit/4c54e0f)).

## Design choices

- **Not enabling `RLE24` for true-color BMPs**: `RLE24`'s compression code (`4`) collides with `BI_JPEG`, causing mainstream readers to misinterpret or reject RLE24 BMPs; non-indexed RGB/RGBA images are therefore written uncompressed (commit [`fab409d`](https://github.com/Snesnopic/chisel/commit/fab409d), code comment).
- **Comparing palettes and indices explicitly in `raw_equal()`**: `bmplib`'s auto-expansion to RGB(A) reports different channel counts depending on whether an indexed source was RLE-compressed, so `raw_equal()` loads palettes via `bmpread_load_palette()` just like `recompress()` to avoid false negatives (commit [`fab409d`](https://github.com/Snesnopic/chisel/commit/fab409d)).
- **Keeping ICC profiles under `--no-meta`**: ICC profiles are preserved even without metadata, and files whose profile cannot be read are left untouched instead of silently losing color management (commit [`f372761`](https://github.com/Snesnopic/chisel/commit/f372761)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Non-indexed RGB/RGBA BMPs are written uncompressed (because `RLE24` is disabled for compatibility), so they only shrink when the input contained redundant header or padding bytes.
- OS/2 Bitmap Arrays (`BA`) and BMPs containing embedded PNG or JPEG streams are not recompressed.
- Does not detect digital signatures (`is_signed()`).

## Source

- Header: [`libchisel/include/bmp_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/bmp_processor.hpp)
- Implementation: [`libchisel/src/processors/bmp_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/bmp_processor.cpp)
- Dependency: [Snesnopic/bmplib](https://github.com/Snesnopic/bmplib)
