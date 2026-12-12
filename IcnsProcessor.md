# IcnsProcessor

`IcnsProcessor` is a pure container processor for Apple icon (`.icns`) files. It unpacks every icon block (identifying PNG and JPEG 2000 payloads for recursive optimization by chisel's image processors, while leaving legacy Apple RLE blocks and metadata blocks intact) and reassembles the container with updated block and file lengths.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.icns` | `image/x-icns` |

- `can_recompress()`: `false`
- `can_extract_contents()`: `true` (pure container — see [Containers](Containers))

Extracted `.png` blocks are processed recursively by [PngProcessor](PngProcessor) and [ZopfliPngProcessor](ZopfliPngProcessor), and `.jp2` blocks by [Jp2Processor](Jp2Processor).

## How it works

1. **Phase 1 — Header and block extraction (`prepare_extraction()`)**:
   - Reads the input file, checks size `>= 8`, verifies the 4-byte `"icns"` magic, and checks that the big-endian 32-bit `file_size` at offset `4` does not exceed `data.size()`. Returns `std::nullopt` on failure (logging a `Warning` for bad magic or truncation).
   - Walks blocks from offset `8` while `offset + 8 <= file_size`: reads the 4-byte big-endian `ostype` and 4-byte big-endian `block_size`, stopping if `block_size < 8 || offset + block_size > data.size()`.
   - Inspects each block payload (`block_size - 8` bytes) and assigns an extension:
     - `.png` when payload `>= 8` bytes and starts with the 8-byte PNG signature (`89 50 4E 47 0D 0A 1A 0A`);
     - `.jp2` when payload `>= 12` bytes and starts with the 12-byte RFC 3745 JP2 signature (`00 00 00 0C 6A 50 20 20 0D 0A 87 0A`);
     - `.bin` for all other payloads (such as Apple RLE ARGB blocks, masks, `TOC `, or `info` plists).
   - Writes each payload to `temp_dir / <index><ext>` and stores the vector of `ostype`s in `content.extras`.
2. **Phase 3 — Reassembly (`finalize_extraction()`)**:
   - Collects and sorts the regular files in `content.temp_dir` and checks that the count matches `ostypes.size()`.
   - Writes the 8-byte `"icns"` header, appends each block's original 4-byte `ostype`, updated big-endian `payload.size() + 8` length, and payload bytes, then patches the total big-endian `file_size` at offset `4`.
   - Writes the rebuilt `.icns` file to a temporary path and removes `temp_dir`.

## What is preserved

- **Preserved identically**: `"icns"` magic, block count, block order, every block's 4-byte `OSType`, all non-PNG/non-JP2 block payloads verbatim (`.bin`), and decoded image data of PNG and JPEG 2000 blocks.
- **May change**: individual block sizes, total file size in the 8-byte header, and the recompressed PNG and JP2 block payloads. Trailing bytes beyond `file_size` (or after a truncated block) are not copied.

## Metadata and `--no-meta`

`IcnsProcessor` itself ignores `ProcessingOptions::preserve_metadata` and keeps non-image blocks (such as `info` plists) verbatim. Extracted `.png` and `.jp2` blocks are processed by [PngProcessor](PngProcessor), [ZopfliPngProcessor](ZopfliPngProcessor), and [Jp2Processor](Jp2Processor), which apply `--no-meta` to those embedded images.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: implemented by parsing both files into `(ostype, payload)` blocks (`parse_icns_blocks()`), requiring matching block counts and `ostype`s, and comparing each pair of payloads as `stb_image`-decoded RGBA8 pixels when `stb_image` can decode both (falling back to raw byte equality for non-PNG payloads). Because `can_recompress()` is `false`, `ProcessorExecutor` never invokes `raw_equal()` in Phase 2 (see [Verification](Verification)).
- **Executor rebuild check**: `checks_own_rebuild()` is `false`, so `ProcessorExecutor` automatically runs `compare_reextraction()` in Phase 3, verifying that re-extracting the rebuilt ICNS produces the exact same sorted multiset of block fingerprints.

## Damaged and unusual input

- **Digitally signed**: `IcnsProcessor` does not override `is_signed()`.
- **Too small (`< 8` bytes), wrong magic, or truncated (`file_size > data.size()`)**: logs a `Warning` (for wrong magic or truncation) and returns `std::nullopt` (`SkipReason::NothingToDo`).
- **Invalid block size (`< 8` or past EOF)**: stops block extraction at that point.
- **File count mismatch**: throws `std::runtime_error` before rebuilding; `ProcessorExecutor` then removes the container's `temp_dir` (since commit [`9a96deb`](https://github.com/Snesnopic/chisel/commit/9a96deb); before, the extracted files stayed in the system temp folder).
- **Write error**: removes `temp_dir` and the partial output, then throws `std::runtime_error`.
- **Block sizes past the end of the file** (commit [`0b72d62`](https://github.com/Snesnopic/chisel/commit/0b72d62)): compared with the bytes left after the block's offset, since `offset + size` could wrap past the check on 32-bit builds.

## Design choices

- **Container extraction to existing image processors**: unpacks PNG and JP2 blocks rather than embedding icon-specific encoders, reusing chisel's PNG and JPEG 2000 pipelines (commit [`90ed971`](https://github.com/Snesnopic/chisel/commit/90ed971)).
- **Hybrid `raw_equal()` fallback**: decodes PNG blocks via `stb_image` and falls back to raw byte comparison for opaque Apple RLE and plist blocks (commit [`3f71eae`](https://github.com/Snesnopic/chisel/commit/3f71eae)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Does not recompress legacy Apple RLE-encoded icon blocks or 8-bit masks; only embedded PNG and RFC 3745 JP2 blocks are optimized.
- Non-PNG/non-JP2 blocks (including any `TOC ` table-of-contents block) are re-embedded verbatim without updating internal block-size fields if present.
- `raw_equal()` is never called by `ProcessorExecutor` because `can_recompress()` is `false`.
- Does not detect digital signatures (`is_signed()`).

## Source

- Header: [`libchisel/include/icns_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/icns_processor.hpp)
- Implementation: [`libchisel/src/processors/icns_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/icns_processor.cpp)
- Shared `stb` translation unit (used by `raw_equal()`): [`libchisel/src/utils/stb_image_impl.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/stb_image_impl.cpp)
