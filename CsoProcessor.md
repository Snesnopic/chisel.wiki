# CsoProcessor

`CsoProcessor` recompresses CSO v1, CSO v2 (`"CISO"`), and ZSO (`"ZISO"`) compressed optical disc images block by block using `libdeflate` level `12`, Zopfli (a slow and thorough deflate encoder), and `LZ4HC` at maximum level, keeping each block's codec in CSO v2 and preserving the header, block size, index alignment shift, and any bytes before the first block or after the last.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.cso`, `.zso` | `application/x-compressed-iso` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`
- **Detection**: `qadmimes` has no CSO/ZSO rule, so `.cso` and `.zso` files are matched via the extension fallback in `ProcessorRegistry`. `CsoProcessor` is the only processor registered for these formats.
- **Shared infrastructure**: uses `ZopfliCompressor` ([`libchisel/src/utils/zopfli_compressor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/zopfli_compressor.cpp)) for deflate candidates and follows the same 64 MiB batch streaming + round-trip verification design as [ChdProcessor](ChdProcessor) and [ZarchiveProcessor](ZarchiveProcessor).

## How it works

Block layout and codec flag rules follow `maxcso`'s `input.cpp` and `README_CSO.md`.

1. **Header and index validation (`open_image`)**:
   - Reads the 24-byte header (`magic`, header size, 64-bit `total` uncompressed size, 32-bit `block` size, `version`, `shift` index alignment).
   - Accepts `"CISO"` with version `<= 2` (v1 or v2) and `"ZISO"` with version `<= 1`. Validates `0 < block <= 16 MiB` (`1u << 24`), `shift <= 31`, and `total > 0`.
   - Reads all `blocks + 1` 32-bit little-endian index entries (where `pos(i) = (index[i] & ~0x80000000u) << shift`) and checks monotonicity (`pos(i + 1) >= pos(i)`) and bounds (`pos(0) >= 24 + 4 * (blocks + 1)`, `pos(blocks) <= file_size`).
   - Determines each block's compression method:
     - **CSO v1**: high bit (`0x80000000`) set -> stored, clear -> raw deflate.
     - **ZSO**: high bit set -> stored, clear -> LZ4.
     - **CSO v2**: `slot >= block` -> stored; otherwise high bit set -> LZ4, clear -> raw deflate.
2. **Batch streaming and parallelism**:
   - Copies `[0, pos(0))` (header, placeholder index, and any pre-block gap) to the output file.
   - Processes blocks in **64 MiB batches** (`max(1, (64 << 20) / block)`) in parallel on `ThreadPool::parallel_for()`, checking `ThreadPool::stop_requested()` between batches (`Interrupted`) so multi-gigabyte disc images do not sit completely in memory.
3. **Per-block decode and candidate search (`recompress_block`)**:
   - **Padded partial LZ4 guard**: if a block is LZ4, `shift > 0`, and `needed(i) < block` (typically a final partial block), returns immediately so the slot is copied verbatim (partial LZ4 decode cannot distinguish compressed bytes from trailing alignment padding).
   - **Decode (`decode_block`)**: stored blocks take `min(slot, block)` bytes; deflate blocks decode via `libdeflate_deflate_decompress()`; LZ4 blocks decode via `LZ4_decompress_safe()` (`shift == 0`) or `LZ4_decompress_safe_partial()` (`shift > 0`). Any decode failure or output shorter than `needed(i)` throws `Damaged`.
   - **Candidate codecs**:
     - **Deflate** (CSO v1, and CSO v2 when the block is not LZ4): runs `libdeflate` level `12` (`libdeflate12`). Runs `ZopfliCompressor::compress(content, options.iterations, ZopfliFormat::DEFLATE)` on every originally compressed block, and on a stored block only when `libdeflate` beat deflate's uncompressed stored-block size (`d.size() < n + 5 * max(1, (n + 65534) / 65535)`).
     - **LZ4** (ZSO, and CSO v2 when the block is not deflate): runs `LZ4_compress_HC()` at `LZ4HC_CLEVEL_MAX` (`12`) when `shift == 0 || content.size() == block`.
   - **Acceptance and round-trip check**: a candidate is considered only if its aligned size `padded(c.size())` is strictly smaller than `min(slot, block)` (strictly smaller than the existing slot and strictly smaller than a full block so CSO v2 readers treat it as compressed). Every candidate is zero-padded to its aligned slot size and decoded back through `decode_block()`; it is accepted only if it matches `content` byte-for-byte.
   - **Write**: winning blocks are zero-padded to `(1 << shift)` alignment and written with their new index flag (`kFlag` only for CSO v2 LZ4). Unchanged blocks are copied verbatim from the input, original padding and index flag included.
4. **Tail copy, index rewrite, and read-back check**:
   - Writes the sentinel entry `newindex[blocks]` (preserving its original high flag bit), copies any trailing bytes `[pos(blocks), file_size)` verbatim, seeks back to offset `24`, and writes the updated index table.
   - Logs any candidate round-trip failures as `[ERROR]`, then re-opens the output file via `open_image()` to verify that the 24-byte header and every index entry match `newindex` (throwing `std::runtime_error` on any mismatch).

## What is preserved

- **Preserved identically**: all 24 header bytes (magic, header size, uncompressed size, block size, version, index shift), any bytes between the index table and `pos(0)`, any bytes after `pos(blocks)`, block order, each CSO v2 compressed block's codec (deflate stays deflate, LZ4 stays LZ4), original slot bytes/padding/flags of every unchanged block, and every decoded block's content (including any trailing padding inside the final block beyond `total`).
- **May change**: compressed bytes and aligned slot lengths of rewritten blocks, index offsets (and index flags when a stored block becomes compressed), and trailing zero padding of rewritten aligned slots.

## Metadata and `--no-meta`

`CsoProcessor` ignores `ProcessingOptions::preserve_metadata`. CSO and ZSO headers carry no optional metadata fields, and all header, gap, and trailing bytes are preserved regardless of `--no-meta`.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)` (called in Phase 2 when `--verify-checksums` is set):
  - For files that `open_image()` cannot rewrite (unsupported version, empty, or damaged), falls back to streaming byte-for-byte comparison in 1 MiB chunks.
  - Otherwise verifies exact equality of the 24-byte header, the pre-block gap `[index_end, pos(0))`, and trailing bytes `[pos(blocks), size)`.
  - Compares all blocks in parallel 64 MiB batches: fast-paths unchanged slots where slot length, high flag bit, and raw bytes are identical; otherwise decodes both blocks with `decode_block()` and checks byte-for-byte equality.
- **Internal read-back checks (always on)**: every candidate block is zero-padded and decoded back before replacing the original slot, and the written file's header and full index table are re-parsed by `open_image()` at the end of `recompress()`.

## Damaged and unusual input

- **Unknown CSO version (`> 2`), unknown ZSO version (`> 1`), or empty image (`total == 0`)**: logged at `Info` and copied unchanged.
- **Not a CSO/ZSO file** (`size < 24` or wrong magic), **bad block size** (`0` or `> 16 MiB`), **bad index shift** (`> 31`), **truncated file or index**, **non-monotonic or out-of-bounds index**, or **block that fails to decode**: throws internal `Damaged`, logged as a `Warning` (`"Damaged CSO (...), left as is"`), and copies the input unchanged.
- **Candidate fails round-trip decode**: discarded (block keeps its original slot bytes) and counted in `count.failures`, logged as an `Error` after all batches finish.
- **Corrupt deflate block that still decodes**: CSO has no per-block checksum, so if a corrupted deflate block decodes without error, chisel preserves whatever bytes a reader would decode from it.

## Design choices

- **Preserving each CSO v2 block's codec**: in CSO v2, LZ4 is often chosen over deflate for decoding speed on hardware/emulators; `CsoProcessor` keeps deflate blocks as deflate and LZ4 blocks as LZ4, allowing only stored blocks to switch to whichever codec compresses best (commit [`a4550f4`](https://github.com/Snesnopic/chisel/commit/a4550f4)).
- **Gating Zopfli on stored blocks**: across sampled PSP images, Zopfli shrank only `0.4%` of stored blocks by a few bytes; running Zopfli on a stored block only when `libdeflate` level 12 did not emit an uncompressed deflate block keeps `43%` of those savings at `0.2%` of the Zopfli runs (avoiding `8`–`16` extra minutes for ~`17 KB` on a ~1.2 GB image) (commit [`a4550f4`](https://github.com/Snesnopic/chisel/commit/a4550f4)).
- **Zero-padded slot verification**: checking candidates after zero-padding them to `(1 << shift)` matches how real CSO/ZSO readers pass the entire padded slot between `pos(i)` and `pos(i + 1)` to their decompressor (commit [`a4550f4`](https://github.com/Snesnopic/chisel/commit/a4550f4)).
- **Skipping padded partial LZ4 blocks**: when `shift > 0` and `needed(i) < block`, `LZ4_decompress_safe_partial()` cannot separate the real block end from zero alignment padding, so those blocks are left untouched (commit [`a4550f4`](https://github.com/Snesnopic/chisel/commit/a4550f4)).

## Measured results

Maintainer measurements using `chsl` (4 threads, `--verify-checksums`, commit [`a4550f4`](https://github.com/Snesnopic/chisel/commit/a4550f4)), with `maxcso 1.13.0 --crc` unchanged and decompressed ISOs SHA-256-identical:

| Sample | Original size | Recompressed size | Reduction | Time |
| :--- | ---: | ---: | ---: | ---: |
| PSP disc image (`ciso` level 9) | 291,616,928 bytes | 287,900,938 bytes | `-1.27%` | 7 min |
| Large PSP disc image | 1,229,409,532 bytes | 1,226,415,442 bytes | `-0.24%` | 6.5 min |
| 24 MB CSO v1 created by `maxcso` | 24 MB | — | 171 bytes saved | — |
| `maxcso` LZ4 blocks | — | — | 1.2 KB saved | — |

Variants verified through `maxcso`: CSO v1, CSO v2, CSO v2 with LZ4 blocks, 16 KiB blocks (v1, v2, ZSO), ZSO, and an index shift of `2`.

## Limitations

- Does not support CSO versions above `2` or ZSO versions above `1` (left unchanged with `Info`).
- Leaves padded partial LZ4 blocks (`shift > 0` and `needed(i) < block`) untouched.
- Does not convert CSO v2 LZ4 blocks to deflate (preserves each compressed block's original codec).
- Uses `options.iterations` for every Zopfli block (does not switch to `options.iterations_large`).
- Images already built by `maxcso` (which uses zlib + 7-Zip deflate) typically yield minimal further savings.

## Source

- Header: [`libchisel/include/cso_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/cso_processor.hpp)
- Implementation: [`libchisel/src/processors/cso_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/cso_processor.cpp)
- Zopfli wrapper: [`libchisel/include/zopfli_compressor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/zopfli_compressor.hpp), [`libchisel/src/utils/zopfli_compressor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/zopfli_compressor.cpp)
