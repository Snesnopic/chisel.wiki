# GftProcessor

`GftProcessor` is a pure container processor for `.gft` files carrying an embedded image payload behind a `"TGF"` header. It extracts the payload after the header so chisel's image processors can optimize it, then prepends the original header back onto the shrunken payload.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.gft` | `application/x-gft` |

- `can_recompress()`: `false`
- `can_extract_contents()`: `true` (pure container — see [Containers](Containers))
- **Detection**: GFT has no standard MIME type, so `.gft` files match via the extension fallback in `ProcessorRegistry` ([`libchisel/src/utils/processor_registry.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/processor_registry.cpp)). `GftProcessor` is the only processor for GFT.

Extracted image payloads are processed recursively by chisel's matching image processors (such as [PngProcessor](PngProcessor) + [ZopfliPngProcessor](ZopfliPngProcessor), [JpegProcessor](JpegProcessor), or [OptigifProcessor](OptigifProcessor)).

## How it works

1. **Phase 1 — Header validation and extraction (`prepare_extraction()`)**:
   - Reads the input file, checks minimum size `0x14` (`20` bytes), and checks the 8-byte magic `"TGF\0\0\0\0\0"` (`54 47 46 00 00 00 00 00`). Returns `std::nullopt` if the magic does not match or the file is too short.
   - Reads the little-endian 32-bit `header_size` at offset `0x10`. If `data.size() <= header_size`, logs a `Warning` and returns `std::nullopt`.
   - Extracts `[header_size, data.size())` to `temp_dir / inner_image<ext>`, guessing the extension from the first payload bytes (`.png` for `89 'P'`, `.jpg` for `FF D8`, `.gif` for `"GIF"`, otherwise `.bin`), and stores `header_size` in `content.extras`.
2. **Phase 3 — Reassembly (`finalize_extraction()`)**:
   - Re-reads the original file and the optimized `inner_image` file.
   - Writes the original `[0, header_size)` bytes verbatim followed by the optimized payload to a temp `.gft` file, and removes `temp_dir`.

## What is preserved

- **Preserved identically**: the entire `[0, header_size)` GFT header verbatim, and the decoded image data of the embedded payload.
- **May change**: the embedded payload bytes (recompressed by the matching image processor) and the total file size.

## Metadata and `--no-meta`

`GftProcessor` itself ignores `ProcessingOptions::preserve_metadata` and copies the GFT header verbatim. The extracted inner image is processed by its own processor, which applies `--no-meta` to that embedded image.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal()`: inherits the base default; unreachable from Phase 2 because `can_recompress()` is `false` (see [Verification](Verification)).
- **Executor rebuild check**: `checks_own_rebuild()` is `false`, so `ProcessorExecutor` automatically runs `compare_reextraction()` in Phase 3, verifying that re-extracting the rebuilt GFT yields the exact same payload fingerprint (size, CRC32, FNV-1a).

## Damaged and unusual input

- **Digitally signed**: `GftProcessor` does not override `is_signed()`.
- **Too short (`< 0x14` bytes) or non-matching magic**: returns `std::nullopt` silently (`SkipReason::NothingToDo`).
- **Truncated or empty payload (`data.size() <= header_size`)**: logs a `Warning` (`"gft file is truncated or empty"`) and returns `std::nullopt`.
- **I/O error during extraction or finalization**: cleans up `temp_dir` (and removes any partial output on finalization failure) and throws `std::runtime_error`.

## Design choices

- **Pure container wrapper**: isolates the opaque `"TGF"` header from the embedded image payload so chisel's existing PNG, JPEG, and GIF processors handle the recompression without duplicating image codec logic (commit [`faa0085`](https://github.com/Snesnopic/chisel/commit/faa0085)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Copies `[0, header_size)` verbatim without updating any payload-length or checksum fields that a GFT header variant might store.
- Only recognizes `.png`, `.jpg`, and `.gif` payload signatures when naming the extracted file; other embedded formats are named `.bin` and depend on MIME detection in Phase 1.
- Does not detect digital signatures (`is_signed()`).

## Source

- Header: [`libchisel/include/gft_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/gft_processor.hpp)
- Implementation: [`libchisel/src/processors/gft_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/gft_processor.cpp)
