# PsdProcessor

`PsdProcessor` is a mixed processor for Adobe Photoshop documents (`.psd` and Large Document Format `.psb`): it directly repacks PackBits RLE (run-length encoded) layer and composite channels with an optimal dynamic-programming encoder, and also acts as a container to extract embedded JPEG thumbnails and smart-object files so chisel's other processors can optimize and reinsert them.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.psd`, `.psb` | `image/vnd.adobe.photoshop`, `image/x-photoshop` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `true` (mixed processor — see [Processing pipeline](Processing-pipeline) and [Containers](Containers))

Extracted thumbnails and smart objects are handed recursively to chisel's matching processors (such as [JpegProcessor](JpegProcessor), [PngProcessor](PngProcessor) + [ZopfliPngProcessor](ZopfliPngProcessor), [TiffProcessor](TiffProcessor), [OptigifProcessor](OptigifProcessor), `PdfProcessor`, `XmlProcessor`, or recursively `PsdProcessor` for nested PSD/PSB smart objects).

## How it works

1. **Document parsing (`psd_format::parse()`)**:
   - Validates the `"8BPS"` signature and version `1` (PSD: 4-byte section/channel lengths, 2-byte RLE row counts) or `2` (PSB: 8-byte section/channel lengths, 4-byte RLE row counts).
   - Parses the 26-byte header, color mode data, `8BIM` image resources (recording resource IDs, even-padded Pascal names, and payloads), the layer and mask section (layer records, up to `56` channels per layer, mask and real-mask rectangles), the global layer mask, and additional layer information blocks (`8BIM`/`8B64`). For PSB additional blocks, tries the spec-preferred 8-byte length on 21 known big-length keys (`Alph`, `FELS`, `FEid`, `FMsk`, `FXid`, `LMsk`, `Layr`, `Lr16`, `Lr32`, `Mt16`, `Mt32`, `Mtrn`, `PxSD`, `artd`, `cinf`, `extd`, `extn`, `lnk2`, `lnk3`, `lnkE`, `pths`) and falls back to the alternate 4/8-byte length when needed to land on the next signature or section end.
   - Inside additional blocks, parses `Lr16`/`Lr32`/`Layr` as `LayerInfo`, and `lnk2`/`lnk3`/`lnkD` as `LinkedFile` items (`liFD` versions `1`–`8`, supporting both direct payloads and open descriptors).
2. **Phase 1 — Extraction (`prepare_extraction()`)**:
   - Scans image resources for JPEG thumbnails (ID `1033` Photoshop 4 or ID `1036` Photoshop 5+, format `1` JFIF, payload after the 28-byte thumbnail header starting with `\xFF\xD8\xFF`).
   - Scans `lnk2`/`lnk3`/`lnkD` `liFD` entries for embedded smart-object files whose magic matches `.psd`/`.psb` (`"8BPS"`), `.png` (`"\x89PNG"`), `.jpg` (`"\xFF\xD8\xFF"`), `.pdf` (`"%PDF"`), `.gif` (`"GIF8"`), `.tif` (`"II*\0"` or `"MM\0*"`), or `.svg` (`"<?xml"` or `"<svg"`).
   - Writes each discovered asset to `temp_dir / embedded_<index><ext>` and records its original byte size and `std::hash<std::string_view>` digest in `content.extras`.
3. **Phase 2 — Optimal PackBits repacking (`recompress()`)**:
   - Calls `rebuild(*data, *psd, {.repack = true})`.
   - Re-encodes every PackBits RLE channel (compression type `1`) in main `layer_info`, in `Lr16`/`Lr32`/`Layr` blocks, and in the final composite image section.
   - For each scanline, decodes the existing PackBits stream (`unpack_row()`, requiring exact `row_bytes` output) and computes the shortest possible PackBits representation via `O(n)` dynamic programming with a monotone deque (`pack_row()`: literal runs of 1–128 bytes cost `1 + len`, repeat runs of 2–128 bytes cost `2` bytes).
   - For layer channels, tests the mask rectangle (channel `-2`) or real-mask rectangle (channel `-3`) before `layer.rect`, accepting a rectangle only if its row byte counts consume `channel.length - 2` bytes exactly.
   - Replaces a channel or composite image only when the repacked stream is strictly smaller; updates channel, block, and section lengths while preserving each section/block's original 1-, 2-, or 4-byte alignment (`padding_for()`). Non-RLE channels (raw `0`, ZIP `2`, ZIP+prediction `3`) and all other bytes are copied verbatim.
4. **Phase 3 — Reinsertion (`finalize_extraction()`)**:
   - Re-parses `content.original_path` (which `ProcessorExecutor` updates to Phase 2's repacked output when Phase 2 shrank the file) and checks that every asset's count, size, and hash still match what was extracted.
   - Collects every extracted asset that is non-empty and strictly smaller than its original size, cleans up `temp_dir`, and calls `rebuild(*data, *psd, edits)`.
   - Updates thumbnail resource lengths, the 28-byte thumbnail header's `sizebytes` field (at offset `20`), even-byte resource padding, `liFD` 8-byte file sizes, 8-byte item lengths, 4-byte item padding, and enclosing block/section lengths, writing the rebuilt document to a temp file (or returning an empty path if no embedded asset shrank).

## What is preserved

- **Preserved identically**: header, color mode data, all non-thumbnail image resources, layer metadata, blend modes, masks, non-RLE channels, every decoded byte of every RLE layer and composite channel, unmodified additional layer blocks, unmodified smart-object metadata, and any trailing bytes after the composite RLE stream.
- **May change**: PackBits RLE byte streams of RLE channels and the composite image, section/block/channel lengths and alignment padding, and the contents of shrunk JPEG thumbnails and smart-object files.

## Metadata and `--no-meta`

`PsdProcessor` itself ignores `ProcessingOptions::preserve_metadata` and never strips Photoshop image resources (such as EXIF, XMP, IPTC, ICC profiles, guides, or paths) or layer metadata. However, extracted thumbnails and smart-object files are processed recursively by their own format processors, which apply `--no-meta` to those embedded files.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: fast-paths byte-for-byte equality; otherwise parses both files and checks `rebuild(a, {.repack = true}) == rebuild(b, {.repack = true})`. Because `pack_row()` is deterministic, any two documents with identical structure and identical decoded RLE channel bytes produce identical canonical outputs.
- **Container rebuild checks**: `finalize_extraction()` verifies every asset's count, size, and hash before reinserting; `ProcessorExecutor` additionally runs `compare_reextraction()` (because `checks_own_rebuild()` is `false`) to verify that re-extracting the rebuilt file yields the exact same multiset of asset fingerprints.

## Damaged and unusual input

- **Digitally signed**: `PsdProcessor` does not override `is_signed()`.
- **Unsupported or unparseable PSD/PSB layout**: in `recompress()`, logs at `Debug` (`"Unsupported document layout, left as is"`) and copies the input unchanged; in `prepare_extraction()`, extracts no assets.
- **Malformed RLE channel or composite**: `repack_rows()` returns `std::nullopt`, and that channel is copied verbatim.
- **Embedded assets changed between Phase 1 and Phase 3**: `finalize_extraction()` logs a `Warning` (`"Embedded files changed since extraction in ..."`) and returns an empty path.
- **File I/O error**: `recompress()` throws `std::runtime_error`; `finalize_extraction()` logs an `Error`, removes any partial temp file, and returns an empty path.

## Design choices

- **Optimal dynamic-programming PackBits encoder**: Photoshop's own PackBits encoder is greedy; solving shortest-path PackBits per row shrinks RLE channels without changing their compression type, keeping full compatibility with every PSD/PSB reader (commit [`dc63f22`](https://github.com/Snesnopic/chisel/commit/dc63f22)).
- **Tolerant PSB block-length parsing**: PSB writers disagree on whether certain additional layer keys use 4-byte or 8-byte lengths; trying the spec-preferred size first and accepting the alternate size when it aligns with the next `8BIM`/`8B64` signature avoids failing on real PSB files.
- **Mixed container + direct recompression**: lets Phase 2 optimize RLE channels while Phase 3 reinserts shrunk thumbnails and smart objects onto Phase 2's output.

## Measured results

No measurements are documented for this processor.

## Limitations

- Only recompresses channels already stored as PackBits RLE (compression type `1`); does not convert uncompressed (`0`) channels to RLE or recompress ZIP (`2`/`3`) channels.
- Only extracts smart-object files whose magic matches PSD, PSB, PNG, JPEG, PDF, GIF, TIFF, or XML/SVG.
- `prepare_extraction()` returns a non-null `ExtractedContent` even when zero assets are extracted (causing Phase 3 to run and immediately return an empty path).
- Does not detect digital signatures or C2PA manifests (`is_signed()`).

## Source

- Header: [`libchisel/include/psd_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/psd_processor.hpp)
- Implementation: [`libchisel/src/processors/psd_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/psd_processor.cpp)
