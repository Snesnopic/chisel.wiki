# TgaProcessor

`TgaProcessor` decodes Truevision TGA images with `stb_image` and re-encodes them with Run-Length Encoding (RLE) via `stb_image_write`, carrying over any TGA 2.0 developer and extension area trailer with updated footer offsets when preserving metadata.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.tga`, `.targa`, `.icb`, `.vda`, `.vst` | `image/tga`, `image/x-tga` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`
- **Shared extension**: `.vst` is also a Visio stencil's extension, declared by [CfbfProcessor](CfbfProcessor); Visio files are compound files with a signature, so they go there by MIME type.

## How it works

1. **Decode**: opens `input` with `chisel::open_file()` (Unicode path support on Windows) and decodes via `stbi_load_from_file(in_file, &width, &height, &channels, 0)`, keeping the image's decoded channel count.
2. **RLE encode**: opens `output` with `chisel::open_file()`, acquires a function-local `static std::mutex` (`stb_tga_mtx`), sets `stbi_write_tga_with_rle = 1`, and writes the RLE-compressed TGA via `stbi_write_tga_to_func()` using a `FILE*` write callback (`stbi_write_callback`).
3. **TGA 2.0 trailer reattachment (`extract_tga_trailer()`)**:
   - Runs only when `options.preserve_metadata` is `true`.
   - Reads the last `26` bytes of `input` and checks for the `"TRUEVISION-XFILE."` signature at bytes `8`–`24`.
   - Reads the little-endian 32-bit `ext_area_offset` (bytes `0`–`3`) and `dev_area_offset` (bytes `4`–`7`). If at least one is non-zero and `blob_start = min_nonzero(ext_off, dev_off) < file_size - 26`, copies `[blob_start, file_size - 26)` verbatim onto the end of `output` and writes a new 26-byte footer with both offsets shifted by `new_blob_start - blob_start`, followed by `"TRUEVISION-XFILE.\0"`.
4. **Flush check**: calls `std::fflush()` and checks `std::ferror()`, throwing `std::runtime_error` on any write failure.

## What is preserved

- **Preserved identically**: width, height, channel count, decoded 8-bit pixel values, and (by default) the raw TGA 2.0 developer and extension area bytes with updated footer offsets.
- **May change**: pixel encoding (always written as RLE), pixel representation (color-mapped or 15/16-bit inputs decoded to 8-bit channels by `stb_image` are written as 8-bit-per-channel grayscale/RGB/RGBA), TGA header image-ID field and origin flags (rewritten by `stb_image_write`), and (with `--no-meta`) the TGA 2.0 developer/extension area and footer are dropped.

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**: preserves the TGA 2.0 developer and extension area region (author, comments, gamma, etc.) and rewrites the 26-byte TGA 2.0 footer with adjusted offsets. TGA 1.0 header image-ID fields are not preserved by `stb_image_write`.
- **With `--no-meta` (`preserve_metadata = false`)**: omits the TGA 2.0 developer/extension area and 26-byte footer.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: decodes both files to 4-channel `RGBA8` via `stbi_load_from_file(..., 4)` (`decode_tga_rgba8()`) and compares width, height, channel count, and RGBA8 pixel buffers.
- No separate post-write read-back is performed inside `recompress()`.

## Damaged and unusual input

- **Digitally signed**: `TgaProcessor` does not override `is_signed()`.
- **Missing or invalid TGA 2.0 footer**: if the file is shorter than `26` bytes, lacks `"TRUEVISION-XFILE."`, has both offsets `0`, or has `blob_start >= file_size - 26`, `extract_tga_trailer()` returns `std::nullopt` and no trailer is appended.
- **Uncompressed true-color TGAs without an image ID**: they start with `00 00 02 00`, the Windows cursor signature, so before 2.2.0 `qadmimes` detected them as `image/x-icon` and `IcoProcessor` left them as they were with a warning ("Damaged ICO/CUR"): the most common TGA layout was never optimized. `qadmimes` [`11109d8`](https://github.com/Snesnopic/qadmimes/commit/11109d8) takes an ICO/CUR only when it lists at least one image stored past its directory; a 800×600 TGA with flat colors now goes from 1440018 to 21936 bytes, pixel-identical.
- **TGA stb_image can't decode** (since 2.2.0, commit [`ba02fa5`](https://github.com/Snesnopic/chisel/commit/ba02fa5)): a `Warning` with `stbi_failure_reason()` (`"Damaged TGA (unknown image type), left as is"`) and the input copied unchanged. Before, an `Error` and `std::runtime_error`: 9 of the 158 fuzzed TGA files. Running out of memory while decoding (`outofmem`) is still an `Error`.
- **I/O failure**: logs an `Error` and throws `std::runtime_error`.

## Design choices

- **Mutex around `stbi_write_tga_with_rle`**: `stb_image_write` configures TGA RLE via a global variable; guarding it with `stb_tga_mtx` prevents data races when multiple threads compress TGAs concurrently (commit [`1f55d7a`](https://github.com/Snesnopic/chisel/commit/1f55d7a)).
- **Callback-based writing via `chisel::open_file()`**: avoids `stbi_write_tga`'s narrow `const char*` filename API so Unicode file paths work on Windows (commit [`aebea0c`](https://github.com/Snesnopic/chisel/commit/aebea0c)).
- **Manual TGA 2.0 trailer carry-over**: `stb_image_write` does not emit TGA 2.0 footers or extension/developer areas, so `extract_tga_trailer()` copies them from the input and shifts the footer's two offsets (commit [`837ec8f`](https://github.com/Snesnopic/chisel/commit/837ec8f)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Concurrent TGA recompressions are serialized behind `stb_tga_mtx`.
- `stb_image` decodes palette-indexed and 15/16-bit TGAs to 8-bit channels, so those variants may grow when re-encoded as 8-bit-per-channel RLE (and are then discarded by the executor's strictly-smaller rule); TGA header image-ID fields are not carried over.
- Shifts only the 26-byte footer's `ext_area_offset` and `dev_area_offset`, not internal absolute file offsets inside a developer directory or extension area (such as postage-stamp or scan-line table offsets).
- Does not detect digital signatures (`is_signed()`).

## Source

- Header: [`libchisel/include/tga_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/tga_processor.hpp)
- Implementation: [`libchisel/src/processors/tga_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/tga_processor.cpp)
- Shared `stb` translation unit: [`libchisel/src/utils/stb_image_impl.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/stb_image_impl.cpp)
- Dependency: [Snesnopic/stb](https://github.com/Snesnopic/stb)
