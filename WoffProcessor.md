# WoffProcessor

`WoffProcessor` recompresses WOFF 1.0 (`.woff`) web fonts table by table in parallel using `zlib` level `9` and Zopfli (a slow and thorough deflate encoder), keeping whichever zlib stream is smaller than the table's original stored bytes. When preserving metadata, it also recompresses the zlib-compressed XML metadata block with the same encoders and copies any private data block verbatim.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.woff` | `font/woff`, `application/font-woff` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`
- **Relation to [Woff2Processor](Woff2Processor)**: `WoffProcessor` handles WOFF 1.0 (per-table zlib streams, parsed directly in chisel using `zlib` and `ZopfliCompressor`), whereas [Woff2Processor](Woff2Processor) handles WOFF 2.0 (Brotli via `libwoff2`).

## How it works

1. **Header and directory parsing**:
   - Reads the file into memory and checks for the 44-byte WOFF header, the big-endian `'wOFF'` (`0x774F4646`) signature, and room for all `numTables` 20-byte table directory entries.
   - Reads each table entry (`tag`, `offset`, `compLength`, `origLength`, `origChecksum`). If any table's `[offset, offset + compLength)` exceeds the file size or `compLength > origLength`, logs a `Warning` and copies the original file unchanged.
2. **Parallel per-table recompression (`best_zlib`)**:
   - Runs across all tables in parallel on `ThreadPool::parallel_for()`.
   - For each table: if `compLength < origLength`, inflates the table via `zlib` `uncompress()` verifying the output length equals `origLength`; otherwise treats the stored bytes as uncompressed raw table data.
   - Compresses the raw table data with `zlib` (`deflateInit(&strm, Z_BEST_COMPRESSION)`, level `9`) and with `ZopfliCompressor::compress(raw, iterations, ZopfliFormat::ZLIB)` (`options.iterations` when `raw.size() < 200,000` bytes, `options.iterations_large` at or above `200,000` bytes), keeping the smaller of the two.
   - Replaces the table's stored bytes only if the new zlib stream is strictly smaller than the original stored bytes (`z.size() < t.bytes.size()`); otherwise keeps the original bytes unchanged (whether originally compressed or uncompressed).
3. **Table assembly**: writes the 44-byte header, updated 20-byte table directory entries (updated `offset` and `compLength`, original `tag`, `origLength`, and `origChecksum`), and each table padded with zero bytes to a 4-byte boundary (`align4()`).
4. **Extended metadata and private data**:
   - **When `options.preserve_metadata` is `true`**:
     - If `orig_meta_offset != 0 && orig_meta_length != 0` and in bounds, inflates the XML metadata block to `orig_meta_orig_length`, runs `best_zlib()`, keeps the new stream only if strictly smaller (falling back to the original bytes verbatim if inflation fails), appends it, and updates header bytes `24`–`35` (`metaOffset`, `metaLength`, `metaOrigLength`).
     - If `orig_priv_offset != 0 && orig_priv_length != 0` and in bounds, zero-pads to a 4-byte boundary (`align4()`), copies the uncompressed private data verbatim, and updates header bytes `36`–`43` (`privOffset`, `privLength`).
   - **When `options.preserve_metadata` is `false`**: zeroes `metaOffset`, `metaLength`, `metaOrigLength`, `privOffset`, and `privLength` in the header, omitting both blocks.
5. **Finalize header**: writes the final file size to header offset `8` (`length`) and writes the output buffer (removing any partial output file on exception).

## What is preserved

- **Preserved identically**: all 44-byte WOFF header fields other than `length` and metadata/private offsets/lengths (flavor, `numTables`, `totalSfntSize`, major/minor version), every table's `tag`, `origLength`, `origChecksum`, order, and decompressed bytes, and (with `preserve_metadata = true`) the decompressed XML metadata and verbatim private data block.
- **May change**: per-table and metadata zlib bitstreams (`compLength` and `offset`), 4-byte padding between blocks, and the total file `length` field.

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**: preserves both the extended XML metadata block (recompressed with `zlib` 9 / Zopfli if strictly smaller, or kept verbatim if it does not inflate) and the private data block (copied verbatim on a 4-byte boundary).
- **With `--no-meta` (`preserve_metadata = false`)**: drops both the extended XML metadata block and the private data block, zeroing their 5 header fields (`metaOffset`, `metaLength`, `metaOrigLength`, `privOffset`, `privLength`).

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)` (called in Phase 2 when `--verify-checksums` is set): checks header size (`>= 44`), matching `numTables`, and for every table entry in order verifies identical `tag`, `origLength`, and decompressed (or uncompressed) table bytes. If both files carry valid, inflatable metadata blocks, also verifies that the inflated metadata bytes match.
- No separate post-write read-back is performed inside `recompress()`.

## Damaged and unusual input

- **Out-of-bounds table (`offset + comp_len > data.size()`), invalid length (`comp_len > orig_len`), or table that fails to inflate / size mismatch**: logs a `Warning` (`"Damaged WOFF (...), left as is"`) and copies the original input unchanged to `output_path`.
- **Uninflatable metadata block (when `preserve_metadata = true`)**: caught silently and copied verbatim rather than failing the font.
- **File `< 44` bytes, wrong signature (not `'wOFF'`), or truncated table directory (`< 44 + num_tables * 20` bytes)** (since 2.2.0, commit [`ba02fa5`](https://github.com/Snesnopic/chisel/commit/ba02fa5)): a `Warning` (`"Damaged WOFF (no WOFF header)"` or `"(table directory runs past the end)"`) and the input copied unchanged, as for tables out of bounds. Before, `recompress()` returned without writing `output_path`, and the empty stage output was an `[ERROR]` (`Pipeline failed`): 10 of the 23 fuzzed WOFF files.
- **Sizes beyond what zlib can produce** (commit [`213f09f`](https://github.com/Snesnopic/chisel/commit/213f09f)): `inflate_zlib()` refuses an expected size more than about 1032 times the compressed one (deflate's maximum expansion) instead of allocating it, and the table is reported damaged. Before 2.2.0 a small file promising a huge table made chisel allocate it (1.9 GB on a fuzzed file).
- `raw_equal()` checks that the table directory and every table fit each file, since a damaged file is copied as it is and may be compared afterwards.

## Design choices

- **Per-table Zopfli with `zlib` 9 fallback and keep-original guard**: WOFF 1.0 tables are independent RFC 1950 zlib streams, so compressing them in parallel with `ZopfliCompressor` (`ZopfliFormat::ZLIB`) and `zlib` level `9`, while keeping the original bytes whenever neither beats them, guarantees no table grows (commit [`d23c0b3`](https://github.com/Snesnopic/chisel/commit/d23c0b3)).
- **200,000-byte Zopfli iteration split**: matches the cutoff used by `zip_rewriter.cpp` and `GzProcessor` (`options.iterations` below 200,000 bytes, `options.iterations_large` at or above 200,000 bytes).
- **Recompressing XML metadata too**: WOFF 1.0 stores extended metadata as a zlib stream, so passing it through `best_zlib()` shrinks metadata-carrying fonts even when `preserve_metadata = true` (commit [`d23c0b3`](https://github.com/Snesnopic/chisel/commit/d23c0b3)).

## Measured results

From maintainer measurements (commit [`d23c0b3`](https://github.com/Snesnopic/chisel/commit/d23c0b3)):

- **23 real-world WOFF 1.0 fonts**: `-1.12%` total size reduction (compared to `-0.59%` with `zlib` level `9` alone before Zopfli was added), with identical FreeType renders and identical decoded tables and metadata.

## Limitations

- Does not optimize the underlying OpenType/TrueType `sfnt` table contents themselves (only their zlib compression and optional WOFF metadata/private blocks).
- Loads the entire WOFF file and recompressed tables into memory at once.

## Source

- Header: [`libchisel/include/woff_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/woff_processor.hpp)
- Implementation: [`libchisel/src/processors/woff_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/woff_processor.cpp)
- Zopfli wrapper: [`libchisel/include/zopfli_compressor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/zopfli_compressor.hpp), [`libchisel/src/utils/zopfli_compressor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/zopfli_compressor.cpp)
