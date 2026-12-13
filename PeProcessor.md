# PeProcessor

`PeProcessor` is a pure container processor for Windows Portable Executable (PE32 and PE32+) binaries (`.exe`, `.dll`, `.ocx`, `.scr`, `.cpl`, `.sys`, `.drv`, `.bpl`, `.icl`, `.rll`, `.vbx`). It walks the PE resource directory (`.rsrc`), extracts leaf resource payloads (such as embedded PNG, JPEG, GIF, BMP, XML, or binary resources) into chisel's recursive pipeline, and compacts shrunk resources back into the `.rsrc` section while updating section headers, RVAs, `SizeOfImage`, and the PE checksum.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.exe`, `.dll`, `.ocx`, `.scr`, `.cpl`, `.sys`, `.drv`, `.bpl`, `.icl`, `.rll`, `.vbx` | `application/x-msdownload`, `application/vnd.microsoft.portable-executable` |

- `can_recompress()`: `false`
- `can_extract_contents()`: `true`
- **Extracted resources**: dispatched recursively to whatever processors match their content (such as image or XML processors).

## How it works

### Phase 1: Resource extraction (`prepare_extraction`)

1. **PE header validation (`parse_layout`)**:
   - Reads the entire file into memory and validates the DOS header (`"MZ"`, size `>= 0x40`), `e_lfanew` (`0x3C`), `"PE"` signature, optional header magic (`0x10B` for PE32 or `0x20B` for PE32+), non-zero `SectionAlignment` and `FileAlignment`, `NumberOfRvaAndSizes` (clamped to `16`), and section table bounds.
   - Reads `DataDirectory[2]` (Resource Directory) and resolves its `VirtualAddress` to a file offset using `rva_to_offset()` (matching RVAs against `[VirtualAddress, VirtualAddress + max(VirtualSize, SizeOfRawData))`). Returns `std::nullopt` if the PE has no resource directory.
2. **Resource tree traversal (`traverse_rsrc`)**:
   - Recursively walks `ImageResourceDirectory` nodes up to a maximum depth of `10`, visiting every directory and data entry once (a `visited` set of 64-bit file offsets), so a tree that points back at itself can't loop.
   - At `depth == 0`, skips top-level resource types `12` (`RT_GROUP_CURSOR`) and `14` (`RT_GROUP_ICON`) because they are small index tables referencing separate `RT_CURSOR`/`RT_ICON` entries whose leading bytes mimic standalone `.ico`/`.cur` headers.
   - Collects all leaf `ImageResourceDataEntry` records (`OffsetToData`, `Size`, `CodePage`, `Reserved`) together with their absolute file offsets.
3. **Extraction**:
   - For each leaf entry whose resolved file range lies within the file, writes its payload to `<temp_dir>/<index>_<name><ext>`, picking `.png` (`89 'P'`), `.jpg` (`FF D8`), `.gif` (`'G' 'I'`), or `.bmp` (`'B' 'M'`) when `Size > 4`, or `.bin` otherwise.
   - Keeps `used_entries` in lockstep with `content.extracted_files` in `content.extras`.

### Phase 3: Compaction and header patching (`finalize_extraction`)

4. **Change check**: reads each extracted file back, adopting the optimized bytes only if `!opt_data.empty() && opt_data.size() <= original_size`. If no resource shrank (`!any_shrunk`), cleans up `content.temp_dir` via an RAII guard and returns an empty path (leaving the PE untouched).
5. **Layout validation (`can_compact`)**: sorts payloads by ascending original RVA and checks whether the `.rsrc` section can be compacted safely:
   - The `.rsrc` section is located via `find_section_by_rva(layout, rsrc_dir_info.VirtualAddress)`.
   - Every resource payload lies within `[rsrc_virtual_address, rsrc_virtual_address + VirtualSize)` with no overlaps.
   - `round_up(old_data_end_raw, file_alignment) == rsrc_raw_offset + rsrc_raw_size` (no unaccounted trailing bytes inside `.rsrc`).
   - None of the `ImageResourceDataEntry` structs live inside the payload region being compacted (as some packers interleave them).
6. **Compaction (`can_compact == true`)**:
   - Packs payloads sequentially starting at `payloads.front().original_offset`, preserving 4-byte alignment (`round_up(write_cursor_rva, 4)`) for any entry whose original RVA was 4-byte aligned, and updates each `ImageResourceDataEntry`'s `OffsetToData` and `Size`.
   - Zeroes the trailing `FileAlignment` padding inside `.rsrc`.
   - Computes `virtual_saved` (change in `SectionAlignment`-rounded `.rsrc` virtual size) and `raw_saved` (`old_rsrc_end_raw - new_data_end_raw_aligned`).
   - Updates `.rsrc`'s `SizeOfRawData` and `VirtualSize`, subtracts `virtual_saved` from `VirtualAddress` of sections after `.rsrc`, and subtracts `raw_saved` from `PointerToRawData` of sections physically after `.rsrc`.
   - Subtracts `virtual_saved` from `VirtualAddress` of any `DataDirectory` entry at or after `rsrc_virtual_address + new_virtual_size_rounded`, shrinks `DataDirectory[2].Size` when smaller, and subtracts `virtual_saved` from `SizeOfImage` (optional header offset `56`).
   - Erases `[new_data_end_raw_aligned, old_rsrc_end_raw)` from the buffer, shifting later sections and trailing overlays back.
7. **Fallback (`can_compact == false`)**: for non-standard or packed resource layouts, overwrites each shrunk resource in place at its original RVA and updates its `ImageResourceDataEntry::Size` without changing the total file size.
8. **Signature clear and PE checksum**: if modified, zeroes `DataDirectory[4]` (Authenticode security directory) and writes the recomputed 16-bit ones-complement PE checksum (skipping `CheckSum` at optional header offset `64`, plus final file size) back to optional header offset `64`, then writes the temporary output file.

## What is preserved

- **Preserved identically**: all non-resource PE sections, code, imports/exports, resource directory tree structure, resource IDs/names/code pages, skipped `RT_GROUP_ICON`/`RT_GROUP_CURSOR` entries, 4-byte alignment of originally 4-byte-aligned resources, trailing overlay data (shifted intact when `.rsrc` compacts), and every unoptimized resource byte-for-byte.
- **May change**: shrunk resource payloads, resource RVAs and sizes inside `ImageResourceDataEntry`, `.rsrc` `VirtualSize`/`SizeOfRawData`, `VirtualAddress`/`PointerToRawData` of subsequent sections, `DataDirectory` RVAs after `.rsrc`, `DataDirectory[2].Size`, `SizeOfImage`, PE `CheckSum`, and (if `--break-signatures` was used on a signed binary) `DataDirectory[4]` cleared to zero.

## Metadata and `--no-meta`

`PeProcessor` ignores `ProcessingOptions::preserve_metadata` at the PE container level (PE headers, timestamps, and version resources are left intact). `ProcessingOptions::preserve_metadata` is forwarded by `ProcessorExecutor` to child processors optimizing extracted resources (such as PNG/JPEG images).

## Verification

- `raw_equal()`: `ContainerProcessor`'s, never called by `ProcessorExecutor` since `can_recompress()` is `false` (see [Verification](Verification)).
- **Always-on rebuild verification**: because `checks_own_rebuild()` is `false`, `ProcessorExecutor` runs `compare_reextraction()` in Phase 3, re-extracting every resource from the rebuilt PE file and verifying that the sorted multiset of fingerprints (size, CRC32, 64-bit FNV-1a) matches the resources written in.

## Damaged and unusual input

- **Digitally signed (`is_signed()`)**: reads up to 1 MiB (`1 << 20` bytes) of the file, parses `PeLayout`, and returns `true` when `num_data_dir > 4` and `DataDirectory[4]` (Authenticode certificate table) has both non-zero `VirtualAddress` and non-zero `Size`. Skipped in Phase 1 with `SkipReason::Signed` unless `--break-signatures` is given (see [Damaged and skipped files](Damaged-and-skipped-files)).
- **Invalid PE headers, missing resource directory, or zero extractable resources**: `prepare_extraction()` returns `std::nullopt` (`SkipReason::NothingToDo`).
- **Circular resource directories**: stopped at `depth > 10` in `traverse_rsrc()`, and each directory or data entry is visited once (see below).
- **Non-standard or packed `.rsrc` layouts** (overlapping resources, interleaved `ImageResourceDataEntry` structs, or unaccounted trailing bytes in `.rsrc`): skips compaction and falls back to in-place overwrite, which does not reduce total file size so `ProcessorExecutor` discards the temp file and keeps the original untouched.
- **Resource tree loops and wrapping offsets** (commit [`f775468`](https://github.com/Snesnopic/chisel/commit/f775468)): offsets are computed in 64 bits and every directory and data entry is visited once (`visited`), since a directory pointing back at an ancestor, or offsets wrapping past the bounds checks, made chisel loop (over 30 s on a fuzzed file under the sanitizer build, 1.4 s after the fix).

## Design choices

- **Skipping `RT_GROUP_ICON` (`14`) and `RT_GROUP_CURSOR` (`12`)**: their leading bytes resemble standalone ICO/CUR headers, which caused `qadmimes` to misroute them to `IcoProcessor` where they failed validation; skipping them at `depth == 0` avoids false errors while still extracting the actual `RT_ICON` / `RT_CURSOR` image resources (commit [`1b0ceea`](https://github.com/Snesnopic/chisel/commit/1b0ceea)).
- **Lockstep `used_entries` tracking**: skipping out-of-bounds resources from both `extracted_files` and `used_entries` keeps indices aligned between `prepare_extraction()` and `finalize_extraction()`.
- **Strict compaction preconditions**: mirrors Leanify's `IsRSRCValid` checks so packed or obfuscated executables are never corrupted by section compaction.
- **Clearing `DataDirectory[4]` and updating `CheckSum` on edit**: when `--break-signatures` allows editing a signed PE, zeroing the security directory prevents OS warnings about a corrupted Authenticode signature, and updating the PE `CheckSum` keeps drivers and checksum-checked binaries valid.
- **RAII temp directory cleanup**: guarantees `content.temp_dir` is deleted even when `finalize_extraction()` returns early or throws (commit [`56ee332`](https://github.com/Snesnopic/chisel/commit/56ee332)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Does not compress executable code or non-resource sections (only `.rsrc` leaf resources).
- When `.rsrc` fails compaction checks (e.g., packed binaries or extra data inside `.rsrc`), the in-place fallback produces the same file size as the original, so `ProcessorExecutor`'s strictly-smaller check leaves the file unchanged.
- If `DataDirectory[4]` (Authenticode) is zeroed when `--break-signatures` is used, any trailing certificate bytes past the last section are not truncated from the file.
- `is_signed()` reads only the first 1 MiB of the file; a PE whose headers/section table extend beyond 1 MiB would not be parsed by `is_signed()`.
- Uses `#pragma pack(push, 1)` structs read via `memcpy`, assuming a little-endian host.

## Source

- Header: [`libchisel/include/pe_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/pe_processor.hpp)
- Implementation: [`libchisel/src/processors/pe_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/pe_processor.cpp)
