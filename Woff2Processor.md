# Woff2Processor

`Woff2Processor` recompresses WOFF 2.0 (`.woff2`) web fonts by decoding them to raw TrueType/OpenType (`sfnt`) font data via Google's `woff2` library and re-encoding them with Brotli at maximum quality (`11`), preserving the WOFF2 extended XML metadata block by default.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.woff2` | `font/woff2` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`
- **Relation to [WoffProcessor](WoffProcessor)**: `Woff2Processor` handles WOFF 2.0 (Brotli-compressed, transformed font tables via `libwoff2`), while [WoffProcessor](WoffProcessor) handles WOFF 1.0 (zlib-compressed per-table streams). The two classes share no code.

## How it works

1. **Decode (`decode_to_ttf`)**: reads the `.woff2` file into memory, queries the header's total size with `woff2::ComputeWOFF2FinalSize()`, and decodes the font tables with `woff2::ConvertWOFF2ToTTF()` into a `woff2::WOFF2StringOut` capped at that size, which grows with what decodes; the result is the bytes the decoder wrote.
2. **Extended metadata extraction (`extract_extended_metadata`)**: when `options.preserve_metadata` is `true`, inspects the 48-byte WOFF2 header at big-endian offsets `28` (`metaOffset`), `32` (`metaLength`), and `36` (`metaOrigLength`). If non-zero and within file bounds, decompresses the Brotli-encoded XML metadata block with `BrotliDecoderDecompress()` (since `ConvertWOFF2ToTTF()` does not expose WOFF2 metadata).
3. **Re-encode**: configures `woff2::WOFF2Params` with `brotli_quality = 11` and (when `preserve_metadata` is `true`) `params.extended_metadata`. Allocates a buffer sized by `woff2::MaxWOFF2CompressedSize()`, runs `woff2::ConvertTTFToWOFF2()`, and writes the resulting `.woff2` bytes to `output`.

## What is preserved

- **Preserved identically**: the decoded TTF/sfnt font binary (`ConvertWOFF2ToTTF()` output) and, when `preserve_metadata = true` and the block decodes cleanly, the WOFF2 extended XML metadata payload.
- **May change**: Brotli compression stream (re-encoded at quality `11`), WOFF2 table transforms chosen by `libwoff2`, and header lengths/offsets. Any WOFF2 private data block (`privOffset`/`privLength`) is not carried across re-encoding.

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**: extracts the WOFF2 extended XML metadata block (license, credits, description) from header offsets `28`–`39` via `BrotliDecoderDecompress()` and passes it to `woff2::ConvertTTFToWOFF2()` so `libwoff2` re-encodes it into the output.
- **With `--no-meta` (`preserve_metadata = false`)**: leaves `params.extended_metadata` empty, dropping the extended XML metadata block.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)` (called in Phase 2 when `--verify-checksums` is set): decodes both `.woff2` files to raw TTF/sfnt via `decode_to_ttf()` (`woff2::ConvertWOFF2ToTTF()`) and compares the resulting byte vectors (`ttf_a == ttf_b`). Extended metadata is not compared by `raw_equal()`.
- No separate post-write read-back is performed inside `recompress()`.

## Damaged and unusual input

- **Invalid or corrupt WOFF2 container** (since 2.2.0, commit [`ba02fa5`](https://github.com/Snesnopic/chisel/commit/ba02fa5)): `ComputeWOFF2FinalSize() == 0` or a `ConvertWOFF2ToTTF()` failure throws `DamagedWoff2`, which `recompress()` catches: a `Warning` (`"Damaged WOFF2 (invalid header)"` or `"(font data doesn't decode)"`) and the input copied unchanged. Before, both were `[ERROR]`: all 20 fuzzed WOFF2 files, which `woff2_decompress` 1.0.3 rejects as well.
- **Corrupt or out-of-bounds extended metadata**: `extract_extended_metadata()` returns an empty string silently, dropping the unreadable metadata block if re-encoding succeeds and produces a smaller file.
- **Header total size** (commit [`bd3cea3`](https://github.com/Snesnopic/chisel/commit/bd3cea3)): decoding goes into a `woff2::WOFF2StringOut` that grows with what really decodes, capped at the header's `totalSfntSize`, as `woff2_decompress` does, instead of a `totalSfntSize` buffer allocated up front. Before 2.2.0 a 20-byte file promising 3.5 GB made chisel allocate and clear it before failing. The decoded font is now exactly what the decoder wrote; on 40 real WOFF2 fonts the outputs are byte-identical to 2.1.0's.

## Design choices

- **Manual extended metadata extraction**: `woff2::ConvertWOFF2ToTTF()` only outputs `sfnt` font tables and drops WOFF2's XML metadata block; `extract_extended_metadata()` parses the WOFF2 header offsets directly and decompresses the block with `BrotliDecoderDecompress()` so `preserve_metadata = true` retains font licensing and attribution metadata (commit [`b107d3d`](https://github.com/Snesnopic/chisel/commit/b107d3d)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Does not preserve WOFF2 private data blocks (`privOffset`/`privLength` at header bytes `40`–`47`), because `ConvertTTFToWOFF2()` does not carry private data and `Woff2Processor` does not copy it.
- `raw_equal()` compares only the decoded TTF/sfnt bytes, not extended metadata.

## Source

- Header: [`libchisel/include/woff2_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/woff2_processor.hpp)
- Implementation: [`libchisel/src/processors/woff2_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/woff2_processor.cpp)
