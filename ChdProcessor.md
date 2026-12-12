# ChdProcessor

`ChdProcessor` recompresses MAME CHD (Compressed Hunks of Data) v5 disc and disk images hunk by hunk, trying harder encoder settings across the codecs already declared in the file's header (`lzma`, `zlib`, `flac`, `cdlz`, `cdzl`, `cdfl`) and keeping each hunk's smallest verified result. It also packs the v5 hunk map more tightly when uncompressed hunks are present.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.chd` | `application/x-mame-chd` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`
- **Detection**: `qadmimes` has no CHD rule, so `.chd` files are matched via the extension fallback in `ProcessorRegistry`. Only `ChdProcessor` handles CHD.

## How it works

The CHD v5 layout, Huffman trees, CD sector ECC (error-correcting code), and codec framing follow MAME's CHD v5 specification (`chd.cpp`, `huffman.cpp`, `cdrom.cpp`, `chdcodec.cpp`, `flac.cpp`).

1. **Header and map validation (`open_image`)**:
   - Checks the 124-byte header magic (`"MComprHD"`) and requires version `5`.
   - Reads `hunkbytes`, `unitbytes`, `logical` size, the 4 codec slots (`lzma`, `zlib`, `huff`, `flac`, `cdlz`, `cdzl`, `cdfl`, or unknown `kOther`), `mapoffset`, and the metadata chain.
   - Decompresses the v5 Huffman-coded hunk map (`parse_map`) and verifies the map CRC16, bounds (`firstoffs >= 124`, `data_end == mapoffset`, map ends at EOF), `self` hunk references, and that all metadata precedes `firstoffs`.
2. **Batch streaming and parallelism**: copies the header and metadata `[0, firstoffs)` verbatim to the output, then processes hunks in **64 MiB batches** (`max(1, (64 << 20) / hunkbytes)`) using `ThreadPool::parallel_for` so multi-gigabyte images never sit completely in memory. Each batch checks `ThreadPool::stop_requested()` and throws `Interrupted` if stopped.
3. **Per-hunk decoding and CRC check (`recompress_hunk`)**:
   - `self` and `parent` hunk references (`type > 4`) and hunks using unsupported codecs (`zstd`, `cdzs`, `avhu`, etc.) are copied verbatim without decoding.
   - Supported hunks (`lzma`, `zlib`, `huff`, `flac`, `cdlz`, `cdzl`, `cdfl`, and uncompressed `kTypeNone`) are decoded to their raw bytes:
     - `lzma`: raw LZMA1 via `liblzma`'s `LZMA_FILTER_LZMA1EXT` (`lc=3`, `lp=0`, `pb=2`, no end marker, dictionary from `LzmaEncProps_Normalize`'s `reduceSize` rule).
     - `zlib`: raw deflate via `libdeflate`.
     - `huff`: port of MAME's 8-bit canonical Huffman decoder with its 24-symbol RLE tree.
     - `flac`: `libFLAC` behind a synthesized 42-byte `STREAMINFO` (44.1 kHz, 16-bit stereo, block size derived from `hunkbytes`), preceded by an `'L'` or `'B'` byte-order byte.
     - `cdlz` / `cdzl`: splits 2448-byte CD frames into 2352-byte sectors + 96-byte subcode, decodes the ECC bitmap, base (`lzma` or `zlib`), and deflate-compressed subcode.
     - `cdfl`: decodes big-endian FLAC frames (block size derived from sector bytes) followed immediately by deflate-compressed subcode where the FLAC frames end.
   - Reassembles CD frames (regenerating the 12-byte sync header and P/Q parity via `Ecc` where flagged) and verifies `crc16` against the map entry.
4. **Candidate search** (only across codecs already listed in the file's 4 header codec slots; `huff` is never tried as a candidate):
   - **Non-CD images**:
     - `lzma`: `liblzma` preset `9 | LZMA_PRESET_EXTREME` (`LZMA_MODE_NORMAL`, `LZMA_MF_BT4`, `lc=3`, `lp=0`, `pb=2`) at nice lengths `16`, `32`, `64`, `128`, and `273`; smallest wins.
     - `zlib`: `libdeflate` level `12`, plus `ZopfliCompressor` (`options.iterations` raw deflate) when the hunk was already `zlib` or `libdeflate`'s size is `< 1.06 * best_so_far`.
     - `flac`: tries both little-endian (`'L'`) and big-endian (`'B'`) at `libFLAC` level `8` with `max_lpc_order = 12`, `qlp_coeff_precision = 0`, `do_qlp_coeff_prec_search = true`, `do_exhaustive_model_search = true`, residual partition orders `0..8`, `apodization = "subdivide_tukey(3)"`, and `streamable_subset = false`. To avoid wasted work on non-audio hunks, deep FLAC runs only if the hunk was already `flac` or a quick level-5 pre-check comes within `< 1.06 * best_so_far`.
   - **CD images** (`cdlz`, `cdzl`, `cdfl`):
     - Subcode: compressed with `ZopfliCompressor` (`options.iterations`), keeping the original subcode bytes if smaller or equal, with `libdeflate` level `12` fallback.
     - Raw CD sectors (`cdfl` or uncompressed hunks) have regenerable sync headers and P/Q ECC zeroed (`clear_ecc()`) before trying `cdlz` and `cdzl`.
     - `cdlz` uses `lzma_best()` (nice `16/32/64/128/273`), `cdzl` uses `deflate_best()` (libdeflate 12 + 6% Zopfli rule), and `cdfl` runs only when no ECC was dropped (`zero_map` is all zero) and either the hunk was `cdfl` or a level-5 pre-check comes within `6%` of the current best base cost.
   - Every candidate is decoded back and byte-compared before it can beat the hunk's original stored bytes. A hunk keeps its original bytes unless a verified candidate is strictly smaller.
5. **Map rebuild and verification**: writes the new hunks sequentially, encodes the v5 map (`encode_map()`, computing `lengthbits` from codec hunks alone since uncompressed hunks never read `lengthbits`), updates the 8-byte `mapoffset` at header offset `40`, and re-parses the written file with `open_image()` to verify every map `type`, `length`, `offset`, and `crc`.

## What is preserved

- **Preserved identically**: all 124 header bytes except `mapoffset` (offsets 40–47), the 4-slot codec list, `hunkbytes`, `unitbytes`, logical size, SHA-1 hashes, all metadata blocks, every `self` and `parent` hunk reference, every hunk's CRC16, unsupported-codec hunks, and every decoded hunk's bytes (including regenerated CD sync headers, ECC, and subcode).
- **May change**: each recompressed hunk's chosen codec slot (among codecs already in the header), compressed hunk bytes and offsets, `mapoffset`, and the compressed v5 map bytes (including a smaller `lengthbits` when uncompressed hunks were the longest entries).

## Metadata and `--no-meta`

`ChdProcessor` ignores `ProcessingOptions::preserve_metadata`. All CHD metadata blocks are copied verbatim regardless of `--no-meta`.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`:
  - For files that `open_image()` cannot rewrite (non-v5, damaged, or unsupported layout), falls back to streaming byte-for-byte comparison.
  - Otherwise checks exact equality of the 124-byte header with `mapoffset` (bytes 40–47) zeroed, `map.firstoffs`, `map.crc`, all metadata bytes `[124, firstoffs)`, and all `self`/`parent` hunk types and offsets.
  - Decodes every hunk of both files in parallel 64 MiB batches (regenerating CD sync headers and ECC where flagged; comparing unsupported-codec hunks raw) and verifies both decoded byte equality and `crc16` match against `b`'s map.
- **Internal read-back checks (always on)**: every candidate hunk is round-trip decoded before being accepted, and the written output's map is re-parsed at the end of `recompress()` (throwing an exception on any mismatch).

## Damaged and unusual input

- **Not v5**, **data after hunks or map**, **metadata located after the hunks**, or **no header codec chisel handles**: logged at `Info` and copied unchanged.
- **Not a CHD file** (too small or wrong magic), **bad hunk/unit/logical size**, **CD hunk size not a multiple of 2448**, **truncated or corrupt map**, **map CRC mismatch**, **hunks overlapping the map**, **out-of-range `self` hunk reference**, **corrupt metadata chain**, **undecodable hunk**, or **hunk CRC16 mismatch**: throws internal `Damaged`, logged as a `Warning` (`"Damaged CHD (...), left as is"`), and copies the input unchanged.
- **Candidate fails round-trip decode**: discarded (hunk keeps its original bytes) and logged as an `Error` after all batches finish.

## Design choices

- **Keeping the header's codec list**: chisel only picks among the 4 codecs already declared in the file's header, ensuring `chdman` and `libchdr` read the output with the exact same decoder requirements.
- **No `huff` candidate**: `huff` is decoded (so `huff` hunks can switch to a smaller codec listed in the header), but never tried as a candidate because `chdman` already ran the same Huffman encoder.
- **6% pre-checks for Zopfli and deep FLAC**: Zopfli and exhaustive `libFLAC` are slow on hunks where they cannot win; gating them behind `libdeflate 12` / `libFLAC` level 5 within 6% of the current best avoids spending time on hunks dominated by another codec.
- **`lengthbits` sized from codec hunks only**: `chdman` includes uncompressed hunks when computing `lengthbits`, even though the v5 map decoder never reads `lengthbits` for `kTypeNone` entries. Computing `lengthbits` from compressed hunks alone saved 52 KB on a PS2 DVD image.

## Measured results

Maintainer measurements using `chsl` (4 threads, `--verify-checksums`), with every output verified by `chdman 0.289` (`verify`) and `libchdr` ([`72db197`](https://github.com/rtissera/libchdr/commit/72db197)):

| Sample | Original size | Recompressed size | Reduction | Time |
| :--- | ---: | ---: | ---: | ---: |
| PS1 CD image | 307,388,422 bytes | 299,726,906 bytes | -2.49% | 6.3 min |
| PS2 DVD image (`lzma`/`zlib`/`huff`/`flac`) | 1,301,529,347 bytes | 1,297,152,152 bytes | -0.34% | 11.7 min |
| `chdman` CD audio disc | — | — | -0.17% | — |

On the PS2 DVD image, sizing `lengthbits` from codec hunks alone accounted for 52 KB of savings in the hunk map.

## Limitations

- Only CHD **v5** images are recompressed; v1–v4 images are left unchanged.
- Files with metadata placed after the hunks or extra data after the hunks or map are left unchanged.
- Hunks encoded with `zstd`, `cdzs`, or `avhu` (or any codec outside `lzma`, `zlib`, `huff`, `flac`, `cdlz`, `cdzl`, `cdfl`) are copied verbatim rather than recompressed.
- Does not add codecs that were not already listed in the input's header.

## Source

- Header: [`libchisel/include/chd_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/chd_processor.hpp)
- Implementation: [`libchisel/src/processors/chd_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/chd_processor.cpp)
- Zopfli helper: [`libchisel/include/zopfli_compressor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/zopfli_compressor.hpp)
