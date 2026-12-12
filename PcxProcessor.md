# PcxProcessor

`PcxProcessor` decodes single-page PCX/PCC images and multi-page DCX containers (up to 1024 pages) and re-encodes every scanline plane with canonical 63-byte PCX Run-Length Encoding (RLE), preserving 256-color VGA palettes per page.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.pcx`, `.dcx`, `.pcc` | `image/x-pcx`, `image/vnd.zbrush.pcx` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`

## How it works

1. **Format detection**: reads the first 4 little-endian bytes (`dcx_id`). If equal to `0x3ADE68B1`, handles the file as a multi-page **DCX** container (reading up to `1024` non-zero little-endian 32-bit page offsets until `0` and logging at `Info`); otherwise seeks back to offset `0` for a single **PCX** image.
2. **Decode (`decode_pcx()`)**:
   - Reads the packed 128-byte `PcxHeader`, validating `identifier == 0x0A`, `width = x_max - x_min + 1`, `height = y_max - y_min + 1`, `bpl = bytes_per_line`, and `planes = color_planes` (`width > 0`, `height > 0`, `planes > 0`, `bpl > 0`, `planes <= 4`, `width <= 32768`, `height <= 32768`).
   - Checks `bits_per_pixel` is 1, 2, 4 or 8 and `bpl` at least `(width × bits + 7) / 8` (the bytes holding a plane's row of pixels), and that `height × planes × bpl` is at most 32 times the bytes left (an RLE pair expands to at most 63). Then decodes the whole image as one RLE stream into `height × planes × bpl` bytes (`(b & 0xC0) == 0xC0` repeats the next byte `b & 0x3F` times; otherwise writes `b` literally), so a run may cross the end of a scanline, and clears the padding after each plane's row. Data that ends before the image is full is damage.
   - When `version == 5 && bits_per_pixel == 8 && color_planes == 1`, seeks to `page_end - 769` (or `EOF - 769` for single PCX) and checks for the `0x0C` palette marker; if present, reads the 768-byte 256-color VGA palette.
3. **Canonical RLE re-encode (`write_pcx_internal()`, `encode_pcx_rle()`)**:
   - Writes the 128-byte header (zeroing `filler` and setting `h_res = 72`, `v_res = 72` when `!options.preserve_metadata`).
   - For each row and plane, encodes the plane's `bpl` bytes with runs of up to `63` identical bytes: emits `(0xC0 | count)` followed by `value` when `count > 1 || value >= 0xC0`, otherwise the byte itself.
   - If a 768-byte VGA palette was loaded, writes `0x0C` followed by the palette bytes.
4. **DCX reassembly**: writes the `0x3ADE68B1` magic and a 1024-entry zeroed offset table, encodes every page sequentially while recording its output position, and seeks back to offset `4` to write the updated page offsets.

## What is preserved

- **Preserved identically**: 128-byte PCX header fields (version, encoding, bits per pixel, window coordinates, 16-color EGA palette, plane count, `bytes_per_line`, palette type, screen size), decoded pixel data (for 8-bit-per-plane images), per-page 768-byte VGA palettes, and DCX page count and order.
- **May change**: RLE scanline encoding (re-encoded with canonical 63-byte runs), padding bytes past `width` in each `bpl`-byte plane (zeroed), DCX page offsets (and header table padded to 1024 entries), and (with `--no-meta`) the 54-byte header `filler` and `h_res`/`v_res` DPI fields.

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**: preserves the entire 128-byte `PcxHeader` verbatim, including `h_res`, `v_res`, and the 54-byte `filler`.
- **With `--no-meta` (`preserve_metadata = false`)**: zeroes the 54-byte `header.filler` and resets `header.h_res = 72` and `header.v_res = 72`.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: decodes every page of both files (single PCX or multi-page DCX up to 1024 pages) with `decode_pcx()` and compares the vectors of `(pixels, palette)` pairs for exact equality.
- No separate post-write read-back is performed inside `recompress()`.

## Damaged and unusual input

- **Digitally signed**: `PcxProcessor` does not override `is_signed()`.
- **Header that can't describe a PCX image** (since 2.2.0, commit [`ba02fa5`](https://github.com/Snesnopic/chisel/commit/ba02fa5)): no `0x0A` identifier, `x_max < x_min` or `y_max < y_min`, no color planes, `bytes_per_line == 0`, or `bytes_per_line` shorter than a row's pixels throw `DamagedPcx`: a `Warning` and the input copied unchanged, for a whole DCX file too when one of its pages is damaged. Before, all of these were `[ERROR]`: 133 of the 504 fuzzed PCX and DCX files.
- **Layouts this processor doesn't write** (since 2.2.0, commit [`ba02fa5`](https://github.com/Snesnopic/chisel/commit/ba02fa5)): more than 4 planes, a side above 32768 pixels, or a bit depth other than 1, 2, 4 or 8 throw `UnsupportedPcx`: an `Info` line (`"PCX layout not supported (...), left as is"`) and the input copied unchanged.
- **Write failure**: throws `std::runtime_error` (`[ERROR]`).
- **Truncated image data, or a header promising more than the file holds** (`DamagedPcx`, commit [`02e9572`](https://github.com/Snesnopic/chisel/commit/02e9572)): logged as a `Warning` (`"Damaged PCX (...), left as is"`) and copied unchanged; a DCX with one damaged page is left whole. The header is checked before anything is allocated: an RLE pair expands to at most 63 bytes, so `height × planes × bytes_per_line` above 32 times the bytes left is damage. Before 2.2.0 decoding stopped where the data ended and the rest of the image kept the previous row's bytes.
- **Bits per pixel other than 1, 2, 4 or 8, or `bytes_per_line` shorter than a row's pixels**: rejected. Before 2.2.0 images with 1, 2 or 4 bits per pixel were read and written as one byte per pixel, past the end of the row buffers: heap overruns that crashed `chsl` about one run in three on ImageMagick's 1-bit and 16-color PCX files.

## Design choices

- **Canonical 63-byte RLE (`encode_pcx_rle()`)**: matches ImageMagick's PCX RLE strategy, coalescing runs up to the 63-byte per-packet limit (commit [`e1fa12c`](https://github.com/Snesnopic/chisel/commit/e1fa12c)).
- **Per-page `page_end` palette lookup in DCX**: locating each page's `0x0C` + 768-byte VGA palette relative to the next page's offset (`page_end - 769`) rather than `std::ios::end` prevents earlier DCX pages from picking up the last page's palette (commit [`c18bd5d`](https://github.com/Snesnopic/chisel/commit/c18bd5d)).
- **One RLE stream for the whole image** (commit [`02e9572`](https://github.com/Snesnopic/chisel/commit/02e9572)): decoded the way ImageMagick's reader does, so a run may cross the end of a scanline, as some encoders write them; the writer still encodes each plane's row on its own. The padding after each plane's row (the part of `bytes_per_line` beyond the pixels) is cleared, since it isn't image data.

## Measured results

No measurements are documented for this processor.

## Limitations

- `decode_pcx()` always decodes RLE, ignoring `header.encoding == 0` (uncompressed PCX, rare in practice).
- Rejects images wider or taller than `32768` pixels or with more than `4` color planes.
- DCX files are limited to `1024` pages and always write the full 4100-byte DCX header (4-byte magic + 1024 offset slots).
- `raw_equal()` catches and ignores decode exceptions per page, so two unreadable files would both produce empty page lists.
- Does not detect digital signatures (`is_signed()`).

## Source

- Header: [`libchisel/include/pcx_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/pcx_processor.hpp)
- Implementation: [`libchisel/src/processors/pcx_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/pcx_processor.cpp)
