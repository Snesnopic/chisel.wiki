# GzProcessor

`GzProcessor` recompresses gzip (RFC 1952) files directly member by member using `libdeflate` at maximum level (12) and, when `libdeflate` shrinks the payload by at least 10%, Zopfli (a slow and thorough deflate encoder), keeping whichever stream is smaller. Unlike the other single-stream compression processors ([Bzip2Processor](Bzip2Processor), [LzmaProcessor](LzmaProcessor), [ZstdProcessor](ZstdProcessor), [Lz4Processor](Lz4Processor), [BrotliProcessor](BrotliProcessor), [KanziProcessor](KanziProcessor)), `GzProcessor` does not extract inner files for recursive optimization.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.gz`, `.tgz`, `.svgz`, `.emz`, `.wmz` | `application/gzip`, `application/x-gzip` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`
- **Overlap and shared code**:
  - `.tgz` is also declared by [ArchiveProcessor](ArchiveProcessor), which is registered earlier in [`libchisel/src/utils/processor_registry.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/processor_registry.cpp). Because `ArchiveProcessor` does not declare `application/gzip`, valid `.tgz` files sniffed as `application/gzip` go exclusively to `GzProcessor`. Only if MIME detection fails to match any registered processor does extension fallback return `[ArchiveProcessor, GzProcessor]`.
  - Uses the shared `ZopfliCompressor` ([`libchisel/src/utils/zopfli_compressor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/zopfli_compressor.cpp)) and applies the same 90% threshold and 200,000-byte iteration cutoff used for ZIP entries in [ArchiveProcessor](ArchiveProcessor) (`zip_rewriter.cpp`).

## How it works

1. **Header validation**: reads the entire file into memory and verifies that it is at least 18 bytes long and begins with the gzip magic bytes `0x1F 0x8B` (otherwise a `Warning` and the input copied unchanged, since 2.2.0).
2. **Member loop and `FEXTRA` guard**: iterates through consecutive concatenated gzip members while at least 10 bytes remain and the next two bytes are `0x1F 0x8B`:
   - Before decoding each member, checks bit `0x04` (`FEXTRA`) in the `FLG` header byte. If any member has `FEXTRA` set (used by BGZF, `dictzip`, and similar indexed formats), logs an `Info` message, stops processing, and copies the original file unchanged.
   - Parses the 10-byte RFC 1952 header (`ID1`, `ID2`, `CM`, `FLG`, `MTIME`, `XFL`, `OS`) and optional `FNAME`, `FCOMMENT`, and `FHCRC` fields, requiring compression method `CM == 8` (DEFLATE).
3. **Decode and trailer check (`decompress_member`)**: decompresses the raw DEFLATE stream with `libdeflate_deflate_decompress_ex()` (starting with a 64 KiB output buffer and growing as `size * 2 + 65536` on `LIBDEFLATE_INSUFFICIENT_SPACE`) to obtain both the raw bytes and `actual_in`, the exact byte length of this member's DEFLATE stream. Immediately reads the 8-byte trailer (`CRC32`, `ISIZE`), verifies `libdeflate_crc32()` against `CRC32`, and checks `static_cast<uint32_t>(raw.size()) == ISIZE`.
4. **Recompress**:
   - Compresses the member's raw payload with `libdeflate_deflate_compress()` at level `12`.
   - If `libdeflate`'s output is `<= 90%` of the uncompressed size (`compressed.size() * 100 <= raw.size() * 90`), also runs `ZopfliCompressor::compress()` (`ZopfliFormat::DEFLATE`, `blocksplitting = 1`, using `options.iterations` for payloads `< 200,000` bytes and `options.iterations_large` for payloads `>= 200,000` bytes) and keeps Zopfli's output only if it is strictly smaller than `libdeflate`'s.
5. **Member assembly and trailing data**: writes the 10-byte header (`XFL = 0x02`, original `OS`), optional `FNAME`/`FCOMMENT` when preserving metadata, the winning DEFLATE stream, and the original 8-byte `CRC32` + `ISIZE` trailer. After the last gzip member, appends any remaining trailing bytes (such as padding or appended data) verbatim.

## What is preserved

- **Preserved identically**: the uncompressed byte stream of every concatenated gzip member, member boundaries, each member's `OS` byte, `CRC32` and `ISIZE` trailer values, and any trailing bytes after the last member. With default settings (`preserve_metadata = true`), each member's `MTIME`, `FNAME`, and `FCOMMENT` are preserved.
- **May change**: each member's DEFLATE bitstream, `XFL` (always written as `0x02`, maximum compression), and `FHCRC` (always omitted, saving 2 bytes).

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**: preserves each member's `MTIME`, `FNAME`, `FCOMMENT`, and `OS` byte. Always drops `FHCRC` (the optional 2-byte header CRC16).
- **With `--no-meta` (`preserve_metadata = false`)**: sets `FLG = 0x00` (dropping `FNAME`, `FCOMMENT`, and `FHCRC`) and zeroes `MTIME` to `0`, while still preserving the original `OS` byte.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)` (called in Phase 2 when `--verify-checksums` is set): decompresses all concatenated gzip members of both files using `decompress_all()` (verifying each member's `CRC32` and `ISIZE` via `libdeflate`) and compares the concatenated uncompressed byte buffers. Note that trailing non-gzip bytes after the last member are not compared by `raw_equal()`.
- **Input verification during `recompress()`**: every member's decompressed payload is checked against its stored `CRC32` and `ISIZE` before recompression.

## Damaged and unusual input

- **Files with `FEXTRA` (BGZF, `dictzip`, etc.)**: detected before decoding the member; logged at `Info` (`"Skipping ...: gzip with an extra field (BGZF, dictzip...), whose block sizes and indexes recompression would break"`) and copied unchanged.
- **Damaged or truncated gzip data (`DamagedGzip`)**: unexpected EOF, fewer than 8 bytes remaining for stream + trailer, unsupported compression method (`CM != 8`), `libdeflate` decode failure, `CRC32` mismatch, or `ISIZE` mismatch are caught, logged as a `Warning` (`"Damaged gzip data (...), leaving ... unchanged"`), and copied unchanged.
- **Non-gzip input (`size < 18` or wrong magic)** (since 2.2.0, commit [`ba02fa5`](https://github.com/Snesnopic/chisel/commit/ba02fa5)): a `Warning` (`"Damaged gzip data (no gzip header), leaving <name> unchanged"`) and the input copied unchanged. Before, `std::runtime_error("GzProcessor: not a valid gzip file")`, an `[ERROR]`: 3 of the 322 fuzzed gzip files.
- **Trailing bytes after the last member**: preserved verbatim at the end of the output rather than treated as an error.

## Design choices

- **Skipping `FEXTRA` streams**: formats built on gzip such as BGZF (used in bioinformatics/htslib) and `dictzip` store compressed block sizes in `FEXTRA` so external index files can seek directly to byte offsets; recompressing the DEFLATE streams would invalidate those offsets (commit [`9a93bfa`](https://github.com/Snesnopic/chisel/commit/9a93bfa)).
- **Preserving trailing bytes**: some files carry zero padding or appended data after the final gzip member; copying remaining bytes verbatim avoids breaking such wrappers (commit [`972977b`](https://github.com/Snesnopic/chisel/commit/972977b)).
- **Conditional Zopfli with a 90% threshold**: mirroring `zip_rewriter.cpp`, Zopfli runs only when `libdeflate` level 12 shrinks a member to `<= 90%` of its raw size, and uses `iterations_large` from `200,000` bytes up. On already-compressed or binary payloads (such as binary tarballs), Zopfli often produces larger output than `libdeflate` level 12 at much higher runtime cost, so comparing both and keeping the smaller avoids regressions (commit [`b9634dc`](https://github.com/Snesnopic/chisel/commit/b9634dc)).
- **Always omitting `FHCRC`**: `process_member()` omits the optional 2-byte header CRC16 even when `preserve_metadata` is true, noting in code comments that it is rarely used and costs 2 bytes per member.

## Measured results

Maintainer measurements comparing `GzProcessor` with conditional Zopfli against `libdeflate` level 12 alone (`chsl`, 4 threads, `--no-meta --verify-checksums`, commit [`b9634dc`](https://github.com/Snesnopic/chisel/commit/b9634dc)):

| Sample | Change vs `libdeflate` 12 alone | Notes |
| :--- | :--- | :--- |
| 770 KB text file | `165,628 -> 165,039` bytes (`-0.36%`) | Zopfli wins |
| Small source tarballs | `-0.23%` and `-1.4%` | Zopfli wins |
| Text-heavy package tarballs | `-0.07%` to `-0.10%` | Zopfli wins |
| Binary package tarballs | `0%` | `libdeflate` 12 wins (e.g., `361,140` vs Zopfli `362,479` bytes) |
| 11-file set (34.6 MB total) | `-0.056%` in `34 s` | Combined run |
| 71 MB binary package tarball (107 MB uncompressed tar) | `0%` (`33 s` vs `~8 s` with `libdeflate` alone) | Zopfli loses to `libdeflate` 12 |

## Limitations

- Does not extract the inner payload (for example, a `.tar` inside `.tar.gz`/`.tgz` or an `.svg` inside `.svgz`), so inner files are not recursively optimized by other processors.
- Loads the entire input file, decompressed member payload, and output buffer in memory at once.
- Leaves any gzip file containing an `FEXTRA` header field unchanged.
- `raw_equal()` ignores non-gzip trailing bytes after the last member.

## Source

- Header: [`libchisel/include/gz_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/gz_processor.hpp)
- Implementation: [`libchisel/src/processors/gz_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/gz_processor.cpp)
- Zopfli wrapper: [`libchisel/include/zopfli_compressor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/zopfli_compressor.hpp), [`libchisel/src/utils/zopfli_compressor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/zopfli_compressor.cpp)
