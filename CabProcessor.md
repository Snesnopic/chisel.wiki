# CabProcessor

`CabProcessor` directly recompresses Microsoft Cabinet (`.cab`, `.xsn`) archives that use MSZIP compression by decoding each MSZIP `CFDATA` block and re-encoding its raw DEFLATE stream with `libdeflate` at level `12`, while stripping empty `RESERVE` header extensions and updating cabinet offsets.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.cab`, `.xsn` | `application/vnd.ms-cab-compressed`, `application/x-cab` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`
- **No extraction**: `CabProcessor` recompresses cabinet blocks directly, without extracting the contained files into chisel's recursive pipeline.

## How it works

1. **Header parsing and safety checks**:
   - Reads the entire file into memory and parses the 36-byte `CFHEADER`, verifying the `"MSCF"` signature (a file that isn't `"MSCF"` is left as it is with an `Info` line, one that is but is shorter than the header with a `Warning`).
   - If `flags & 0x0004` (`RESERVE_PRESENT`) is set, reads the 4-byte `CFHEADER_EXTENDED` (`cbCFHeader`, `cbCFFolder`, `cbCFData`) and `cbCFHeader` bytes of header reserve data.
   - Calls `is_safe_to_recompress()`: skips the file (logs `Info` and copies input unchanged) if the cabinet is multi-volume (`PREV_CABINET 0x0001` or `NEXT_CABINET 0x0002`), has per-folder or per-data reserved bytes (`cbCFFolder != 0 || cbCFData != 0`), or has any non-zero byte in `reserve_hdr` (used by Authenticode-signed CABs).
2. **Folder and file table read**: reads all `cFolders` `CFFOLDER` records and extracts the `CFFILE` table verbatim from `coffFiles` up to the earliest non-zero `coffCabStart` (or EOF).
3. **Per-folder block recompression**:
   - Allocates a `libdeflate` compressor at level `12` (`kCabDeflateLevel`).
   - For each folder:
     - **Stored (`0x0000`)**, **Quantum (`0x0002`)**, **LZX (`0x0003`)**, or any other non-MSZIP compression type: reads each `CFDATA` block's compressed payload and `cbUncomp` and keeps the payload verbatim.
     - **MSZIP (`0x0001`)**: for each `CFDATA` block, verifies the 2-byte `"CK"` magic, decompresses the remaining bytes independently with `libdeflate_deflate_decompress()` (checking that the output length matches `cbUncomp`), and re-encodes with `libdeflate_deflate_compress()` at level `12` prefixed with `"CK"`. Sets `any_improvement = true` if any block becomes strictly smaller than its original payload.
4. **Early exit and rebuild**:
   - If `any_improvement` is `false`, logs at `Debug` and copies the input unchanged.
   - Otherwise recalculates `coffFiles = sizeof(CfHeader) + cFolders * sizeof(CfFolder)`, each folder's `coffCabStart`, and `cbCabinet`, clears `RESERVE_PRESENT` (`0x0004`) in `CFHEADER.flags` (dropping the empty header reserve block), writes `CFHEADER`, `CFFOLDER`s, the verbatim `CFFILE` table, and all `CFDATA` blocks with `csum = 0` ("checksum omitted").

## What is preserved

- **Preserved identically**: the `CFFILE` table (file names, dates, times, attributes, uncompressed sizes, and folder offsets), folder count and order, folder compression types, `setID`, `iCabinet`, CAB version fields, non-MSZIP folder payloads (stored, Quantum, LZX), and every MSZIP block's decompressed bytes and `cbUncomp`.
- **May change**: MSZIP `CFDATA` DEFLATE bitstreams and `cbData` lengths, `CFHEADER.cbCabinet`, `CFHEADER.coffFiles`, `CFFOLDER.coffCabStart`, `CFHEADER.flags` (empty `RESERVE_PRESENT` bit and all-zero `reserve_hdr` bytes are stripped), and `CFDATA.csum` (always written as `0` for every block in the rebuilt cabinet).

## Metadata and `--no-meta`

`CabProcessor` ignores `ProcessingOptions::preserve_metadata`. All `CFFILE` metadata (filenames, timestamps, attributes) is always copied verbatim.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)` (called in Phase 2 when `--verify-checksums` is set): calls `decode_cab_payload()` on both files, which reads all folders in order, decompresses every MSZIP `CFDATA` block via `mszip_decompress()` (checking `"CK"` magic and `cbUncomp`), appends non-MSZIP `CFDATA` block payloads verbatim, and compares the resulting concatenated byte buffers.
- No separate post-write read-back is performed inside `recompress()`.

## Damaged and unusual input

- **Signed, multi-volume, or per-folder/per-data reserved CABs**: `CabProcessor` does not override `is_signed()`, so signed CABs are not filtered in Phase 1; instead, `is_safe_to_recompress()` detects non-zero bytes in `reserve_hdr` (Authenticode signing space), `PREV_CABINET`/`NEXT_CABINET`, or non-zero `cbCFFolder`/`cbCFData`, logs at `Info` (`"Skipping ...: multi-volume, signed, or extended CAB"`), and copies the input unchanged (see [Damaged and skipped files](Damaged-and-skipped-files)).
- **Non-MSCF files (e.g., InstallShield `.cab`)** (since 2.2.0, commit [`ba02fa5`](https://github.com/Snesnopic/chisel/commit/ba02fa5)): an `Info` line (`"Not a Microsoft cabinet (MSCF), left as is"`) and the input copied unchanged.
- **Truncated headers or blocks, a `coffFiles` offset out of range, an MSZIP block without its `"CK"` signature** (since 2.2.0, commit [`ba02fa5`](https://github.com/Snesnopic/chisel/commit/ba02fa5)): `DamagedCab`, a `Warning` (`"Damaged CAB (<reason>), left as is"`) and the input copied unchanged. Before, these were `[ERROR]`: 126 of the 231 fuzzed cabinets. The bounds checks compare a size with the bytes left instead of adding it to the position.
- **A DEFLATE stream that doesn't decode, or a `cbUncomp` size mismatch**: still `std::runtime_error` (`[ERROR]`). MSZIP keeps a 32 KiB history from one block to the next within a folder, and `mszip_decompress()` decodes each block alone, so a cabinet whose blocks refer back to earlier ones would fail here without being damaged. Cabinets made by gcab (blocks independent) are read and rewritten correctly (a 183,383-byte two-file cabinet became 165,389 bytes, `cabextract -t` clean, contents identical); cabinets made by Windows' `makecab` haven't been tried, and the sample corpus holds only a 272-byte one.

## Design choices

- **Skipping non-zero `reserve_hdr` and stripping empty `RESERVE`**: Authenticode signatures for `.cab` files live in or are referenced through the reserved header area; non-zero reserve bytes cause the file to be left untouched, while all-zero reserve space is dropped when the cabinet is rebuilt.
- **Omitting `CFDATA` checksums (`csum = 0`)**: the CAB specification allows `csum = 0` to mean "checksum omitted", avoiding recomputing CAB's custom checksum while staying valid for standard CAB decoders.
- **Direct block recompression instead of container extraction**: `CabProcessor` only re-encodes MSZIP DEFLATE blocks rather than extracting and rebuilding individual files inside the cabinet, leaving Quantum/LZX folders and file metadata untouched.

## Measured results

No measurements are documented for this processor.

## Limitations

- Does not extract files inside the cabinet for recursive optimization by other processors.
- Only recompresses MSZIP (`0x0001`) folders; Quantum (`0x0002`), LZX (`0x0003`), and stored (`0x0000`) folders are copied as-is.
- Does not use Zopfli on MSZIP blocks (uses `libdeflate` level `12` only), and writes the newly compressed payload for every MSZIP block even if an individual block grew slightly (provided at least one block shrank and the total file is smaller).
- Decompresses each MSZIP `CFDATA` block independently without carrying a 32 KiB sliding-window history from the previous block; MSZIP blocks that depend on cross-block dictionary history will fail `libdeflate_deflate_decompress()` and throw.
- Does not override `is_signed()`, so `--break-signatures` has no effect on signed CABs (they are always skipped by `is_safe_to_recompress()`).
- Reads `CfHeader`, `CfHeaderExt`, `CfFolder`, and `CfData` directly via packed structs, assuming a little-endian host.

## Source

- Header: [`libchisel/include/cab_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/cab_processor.hpp)
- Implementation: [`libchisel/src/processors/cab_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/cab_processor.cpp)
