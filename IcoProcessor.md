# IcoProcessor

`IcoProcessor` is a pure container processor for Windows icon (`.ico`) and cursor (`.cur`) files. It extracts the PNG entries so chisel's PNG processors can shrink them, keeps every DIB (Device Independent Bitmap) entry byte for byte, and rebuilds the icon directory.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.ico`, `.cur` | `image/x-icon`, `image/vnd.microsoft.icon` |

- `can_recompress()`: `false`
- `can_extract_contents()`: `true` (pure container — see [Containers](Containers))

Extracted PNG entries are processed recursively by [PngProcessor](PngProcessor) and [ZopfliPngProcessor](ZopfliPngProcessor).

## How it works

1. **Phase 1 — Header and directory validation (`prepare_extraction()`)**:
   - Reads the input file and validates the 6-byte `ICONDIR` header (`reserved == 0`, `type == 1` for ICO or `2` for CUR, `count > 0`) and that the directory table (`6 + count * 16` bytes) fits in the file.
   - For each 16-byte directory entry, reads `bytes_in_res` (offset `+8`) and `image_offset` (offset `+12`), requiring `bytes_in_res > 0` and `[image_offset, image_offset + bytes_in_res]` within file bounds. Any failure logs a `Warning`, cleans up `temp_dir`, and returns `std::nullopt`.
2. **Entry classification and extraction**:
   - **PNG**: payloads `> 8` bytes starting with the 8-byte PNG signature (`89 50 4E 47 0D 0A 1A 0A`) are written verbatim as `<index>.png` and listed in `content.extracted_files`.
   - **Everything else** (DIB entries and anything unrecognized): the payload is kept in the entry's metadata (`raw_payload`) and nothing is extracted.
   - An icon with no PNG entry has nothing to optimize: `temp_dir` is removed and `std::nullopt` returned.
   - Stores the entry metadata vector in `content.extras`.
3. **Phase 3 — Reassembly (`finalize_extraction()`)**:
   - Re-reads `orig_data` and checks that the metadata has one record per directory entry and that there is one extracted file per PNG entry.
   - Copies the 6-byte header and reserves `count * 16` bytes for the directory table.
   - For each entry, in order: a PNG entry takes the bytes of its (optimized) extracted file, any other entry its `raw_payload`.
   - Copies each original 16-byte directory entry (preserving width, height, color count, planes / cursor X hotspot, and bpp / cursor Y hotspot), updates `bytes_in_res` and `image_offset`, appends the payload, writes the rebuilt file to a temp path, and cleans up `temp_dir`.

## What is preserved

- **Preserved identically**: 6-byte `ICONDIR` header (ICO vs CUR type and entry count), each 16-byte directory entry's visual/cursor fields (dimensions, color count, planes / X hotspot, bit depth / Y hotspot), entry order, every DIB entry byte for byte (color data, alpha, AND mask), and the decoded pixels of PNG entries.
- **May change**: entry byte sizes and offsets, and PNG entry encodings (optimized by [PngProcessor](PngProcessor) and [ZopfliPngProcessor](ZopfliPngProcessor)). Unreferenced slack bytes between original entry payloads are not carried over.

## Metadata and `--no-meta`

`IcoProcessor` itself ignores `ProcessingOptions::preserve_metadata` (directory entries and cursor hotspots are always kept). Extracted PNG entries are processed recursively by [PngProcessor](PngProcessor) and [ZopfliPngProcessor](ZopfliPngProcessor), which apply `--no-meta` to them.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal()`: inherits the base default; unreachable from Phase 2 because `can_recompress()` is `false` (see [Verification](Verification)).
- **Executor rebuild check**: `checks_own_rebuild()` is `false`, so `ProcessorExecutor` automatically runs `compare_reextraction()` in Phase 3, verifying that re-extracting the rebuilt ICO/CUR produces the exact same sorted multiset of PNG entry fingerprints (size, CRC32, FNV-1a).

## Damaged and unusual input

- **Digitally signed**: `IcoProcessor` does not override `is_signed()`.
- **Damaged header or directory**: files `< 6` bytes, `reserved != 0`, `type` not `1` or `2`, `count == 0`, truncated directory, or any entry with `bytes_in_res == 0` or extending past EOF log a `Warning` (`"Damaged ICO/CUR (...), left as is"`), remove `temp_dir`, and return `std::nullopt` (`SkipReason::NothingToDo`).
- **I/O error or a metadata/file count mismatch in `finalize_extraction()`**: throws `std::runtime_error`; `ProcessorExecutor` removes `temp_dir`.

## Design choices

- **DIB entries are never rewritten** (since 2.2.0, commit [`04779f9`](https://github.com/Snesnopic/chisel/commit/04779f9)): before, each DIB entry was unwrapped into a standalone BMP (halving the doubled `biHeight` and setting the AND mask aside, commits [`17f8d87`](https://github.com/Snesnopic/chisel/commit/17f8d87), [`2f0b139`](https://github.com/Snesnopic/chisel/commit/2f0b139)) and optimized by [BmpProcessor](BmpProcessor). In a 32-bit icon DIB the fourth byte of each pixel is the alpha channel, which a BMP leaves unused, so BmpProcessor rewrote such entries as 24-bit: icons lost their transparency (on a 32×32 icon from an installed app, the whole background turned black; 7 of 12 icons taken from installed apps were affected), and the rebuild check didn't notice, since the BMPs read back the same. 8-bit entries came back RLE-compressed, which icons can't hold, so the original was put back and the rebuild check then rejected the whole icon with an `[ERROR]`. A DIB can't shrink without one of those changes (uncompressed at the same depth it has a fixed size), so it now stays as it is.
- **Rejecting zero-entry headers (`count == 0`)**: some TGA files start with bytes that match a zero-entry `CUR` header (`00 00 02 00 00 00`); requiring `count > 0` prevents misdetected TGAs from being overwritten as empty icons (commit [`5ca162d`](https://github.com/Snesnopic/chisel/commit/5ca162d)). Since `qadmimes` [`11109d8`](https://github.com/Snesnopic/qadmimes/commit/11109d8) such TGAs aren't detected as icons in the first place.
- **Leaving damaged icons untouched with a `Warning`**: malformed icon headers return `std::nullopt` instead of throwing an error (commit [`3a7a1e1`](https://github.com/Snesnopic/chisel/commit/3a7a1e1)).

## Measured results

On 12 icons taken from installed apps and 4 generated ones, every DIB entry comes out byte-identical and every frame of the icons that shrink decodes identically (ImageMagick `compare -metric AE` 0, alpha included); icons with PNG entries shrink (for example 624 → 341 and 112537 → 106308 bytes), icons with DIB entries only are left as they are.

## Limitations

- Doesn't shrink DIB entries, AND masks or unrecognized entries.
- Does not detect digital signatures (`is_signed()`).

## Source

- Header: [`libchisel/include/ico_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/ico_processor.hpp)
- Implementation: [`libchisel/src/processors/ico_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/ico_processor.cpp)
