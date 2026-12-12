# MseedProcessor

`MseedProcessor` losslessly recompresses MiniSEED 2 and MiniSEED 3 seismic time-series data files by delegating to [mseedout](https://github.com/Snesnopic/mseedout). `mseedout` merges contiguous records that share identical headers and exact sample timing, repacks integer traces with optimal Steim-2 (falling back to plain 16- or 32-bit integers on high-entropy data) and repacks float/text traces into larger records with less header and padding overhead, verifies every candidate block by decoding it back through `libmseed`, and keeps the original raw records whenever no verified candidate is strictly smaller.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.mseed`, `.mseed2`, `.mseed3` | `application/vnd.fdsn.mseed` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`
- Only `MseedProcessor` handles MiniSEED formats.

## How it works

`MseedProcessor::recompress()` calls `mseedout::recompress_mseed(input, output)` with its default options (`verbose = false`, `mixed_reclen = false`):

1. **Record decoding and classification (`read_input`)**:
   - Reads every record sequentially with `libmseed`'s `ms3_readmsr_r(..., MSF_UNPACKDATA, 0)`. Files that mix MiniSEED 2 and MiniSEED 3 records, decode fewer samples than `samplecnt`, lack raw record bytes, or fail before `MS_ENDOFFILE` return `false`.
   - Sampleless records (`samplecnt == 0`) are buffered verbatim and appended at the end of the output file.
   - For MiniSEED 2 records, `v2_signature()` records quality, station/location/channel/network IDs, flag bytes, time correction, and the blockette chain (up to 64 blockettes). Records containing blockettes outside the round-trippable set (`100`, `200`, `201`, `300`, `310`, `320`, `390`, `395`, `500`, `1000`, `1001`) or a malformed chain are flagged `verbatim = true` and copied untouched.
   - Event records (MiniSEED 2 blockettes other than `100`, `1000`, `1001`; MiniSEED 3 extra headers containing `"Detection"`, `"Calibration"`, or `"Exception"`) are flagged `mergeable = false` so they keep their own record boundaries.
2. **Contiguous block grouping (`make_blocks`)**:
   - Stable-sorts sample-bearing records by `(sid, pubversion, starttime)`.
   - Merges consecutive `mergeable` records into one `Block` when `sid`, `pubversion`, `flags`, extra headers, bitwise-exact sample rate (`std::bit_cast<uint64_t>`), `sampletype`, and MiniSEED 2 `signature` match, the sample period `1e9 / rate` is an integer number of nanoseconds (within `1e-6` ns, or `0` for `rate == 0.0`), and the next record starts at `last.start + last.count * period`.
   - Computes a sample-index alignment `grid` so every output record start time is exactly representable: unsplit (`grid = min(count, UINT32_MAX)`) when the period is non-integer nanoseconds or a single MiniSEED 2 record has a sub-microsecond start time, and `grid = 1000 / gcd(period % 1000, 1000)` for MiniSEED 2 when `period` is not a multiple of 1000 ns (matching MiniSEED 2's microsecond resolution).
3. **Candidate encoding per block (`encode_block`)**:
   - `verbatim` blocks generate no candidates and stay untouched.
   - **Integer traces (`'i'`, `int32_t`)**:
     - **Steim-2 (`DE_STEIM2`)** via `DPPacker`: encodes first-order differences in 32-bit words using Steim-2's bit-width classes (`4, 5, 6, 8, 10, 15, 30` bits packing `7, 6, 5, 4, 3, 2, 1` differences per word; differences outside 30 bits force a new record). Because any sub-window of a valid word is valid, greedy widest-word and longest-record packing reaches minimum record count.
       - For **MiniSEED 2** (`pack_steim2_smallest(..., mixed = false)`): places Steim frames on the next 64-byte boundary after the packed v2 header, respects `MAX_SAMPLES_PER_RECORD = 65535` (v2's 16-bit sample-count field), and evaluates all 10 power-of-two record lengths from `256` to `131072` bytes (`256, 512, 1024, 2048, 4096, 8192, 16384, 32768, 65536, 131072`), choosing the uniform length minimizing `records * reclen`.
       - For **MiniSEED 3** (`pack_steim2_variable`): has no 65,535-sample limit, caps each record at `(131072 - v3_header_length) / 64` frames (where `v3_header_length = 40 + sid.size() + extra.size()`), trims each record tightly to only the 64-byte Steim frames used, and writes its CRC-32C (`ms_crc32c`).
     - **`INT16` (`DE_INT16`)**: tried only when Steim-2 fails or exceeds `2 * sample_count` bytes and all samples lie in `[-32768, 32767]`.
     - **`INT32` (`DE_INT32`)**: tried only when Steim-2 fails or exceeds `4 * sample_count` bytes.
   - **Float and text traces (`'f'`, `'d'`, `'t'`)**: encoded with `encode_fixed()` using `DE_FLOAT32`, `DE_FLOAT64`, or `DE_TEXT` respectively. MiniSEED 2 serializes big-endian and picks the smallest uniform power-of-two record length in `256..131072` bytes (respecting `65535` samples per record and `grid`); MiniSEED 3 serializes little-endian into variable-length records up to `131072` bytes with CRC-32C.
4. **Candidate verification and selection**: sorts candidates by total byte size ascending. For each candidate strictly smaller than the block's original raw bytes, runs `mseedout`'s internal `verify()` read-back check through `libmseed`. The first passing candidate is written; if none beats the original or passes verification, the block's original raw records are written verbatim.
5. **Error and empty-output fallback**: if `mseedout::recompress_mseed()` throws an exception (logged at `Error`), returns `false`, or leaves a 0-byte output file, `MseedProcessor` logs at `Debug` and copies `input` to `output` unchanged so `ProcessorExecutor` keeps the original file (`SkipReason::NoImprovement`).

## What is preserved

- **Preserved identically**: MiniSEED format version (2 stays 2, 3 stays 3), all trace source identifiers (`sid`), publication version (`pubversion`), header flags, extra headers (JSON in v3 and round-trippable blockettes `100`, `200`, `201`, `300`, `310`, `320`, `390`, `395`, `500` in v2), MiniSEED 2 quality/IDs/flag bytes/time correction, exact IEEE-754 sample rate, exact per-sample timestamps (`ms_sampletime`), bitwise-identical unpacked sample values (`int32`, `float32`, `float64`, or text), event record boundaries, non-round-trippable v2 records verbatim, and sampleless records verbatim.
- **May change**: record ordering (sorted by `sid`, `pubversion`, `starttime`, with sampleless records appended at the end), record boundaries and record lengths within contiguous mergeable blocks (uniform power-of-two `256..131072` bytes per block in v2; variable-length up to `131072` bytes in v3), data encoding (e.g. Steim-1 or raw integers -> Steim-2, or high-entropy integers -> `INT16`/`INT32`), MiniSEED 2 header byte order (written big-endian by `msr3_pack_header2()`), 64-byte data-offset alignment for v2 Steim-2, blockette `1000`/`1001` values and sequence numbers, and MiniSEED 3 CRC-32C checksums.

## Metadata and `--no-meta`

`MseedProcessor` ignores `ProcessingOptions::preserve_metadata`. All MiniSEED headers, blockettes, extra JSON headers, and sampleless records are preserved regardless of `--no-meta`.

## Verification

- **Internal read-back check inside `mseedout::recompress_mseed()` (always on)**: before any candidate replaces a block's original records, `verify()` in `third_party/mseedout/src/processor.cpp` re-parses every candidate record with `msr3_parse(..., MSF_UNPACKDATA | (version == 3 ? MSF_VALIDATECRC : 0), 0)` and checks:
  - exact record length, `sid`, `pubversion`, `formatversion`, `flags`, bitwise-exact sample rate, `sampletype`, `numsamples == samplecnt`, exact `extra` headers,
  - exact byte-for-byte decoded sample equality (`memcmp`) against the block's original unpacked samples,
  - for MiniSEED 2, exact reproduction of `v2_signature()` with no unsupported blockettes,
  - for every individual sample, exact timestamp equality (`ms_sampletime()`) against its original record.
  Any failing candidate is discarded in favor of the next candidate or the original raw records.
- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)` (used by `--verify-checksums`): unpacks both files into `MS3TraceList` structures using `libmseed`'s thread-safe `ms3_readtracelist(..., MSF_UNPACKDATA, 0)` and compares:
  - trace ID count (`numtraceids`),
  - for each trace ID in order: `sid` (`strcmp`) and `numsegments`,
  - for each segment in order: `starttime`, `samplecnt`, `sampletype`, and `samprate` via `MS_ISRATETOLERABLE()`,
  - unpacked sample arrays:
    - `'i'` (`int32_t`): exact equality,
    - `'f'` (`float`): `|a - b| <= max(1e-6f, |a| * 1e-6f)`,
    - `'d'` (`double`): `|a - b| <= max(1e-9, |a| * 1e-9)`,
    - `'t'` (text): exact `memcmp` over `samplecnt` bytes.
  - Any unreadable file or unknown `sampletype` returns `false`.

## Damaged and unusual input

- **Mixed MiniSEED 2 and MiniSEED 3 files, incomplete record decodes, or corrupt/truncated streams**: `mseedout`'s `read_input()` returns `false` (printing a message to `stderr`); `MseedProcessor` logs at `Debug` and copies the input unchanged (`SkipReason::NoImprovement`).
- **MiniSEED 2 records with unsupported blockettes or malformed blockette chains**: marked `verbatim` inside `mseedout` and copied untouched while other blocks in the same file can still be optimized.
- **Exceptions from `mseedout`**: caught in `recompress()`, logged at `Error` (`"mseedout exception: ..."`), and followed by copying the input unchanged.

## Design choices

- **Replacing direct `libmseed` repacking with `mseedout`**: originally `MseedProcessor` repacked records directly with `libmseed` (leaving the now-unused `choose_reclen()` and `record_handler_c()` helpers in `mseed_processor.cpp`), before switching to the dedicated `Snesnopic/mseedout` library (commit [`a59cb4d`](https://github.com/Snesnopic/chisel/commit/a59cb4d)), later updated to preserve record headers and sample times and to shrink MiniSEED 3 files with variable-length tightly trimmed Steim-2 records (commit [`268770f`](https://github.com/Snesnopic/chisel/commit/268770f)).
- **Conservative uniform record lengths (`mixed_reclen = false`)**: although `DPPacker` supports a dynamic-programming mixed-record-length planner (`mixed_plan`), `MseedProcessor` calls `mseedout::recompress_mseed()` with `mixed_reclen = false` so MiniSEED 2 blocks use a single uniform power-of-two record length.
- **High-entropy integer fallback (`INT16`/`INT32`)**: Steim-2 adds 1 control word per 15 data words plus 2 integration-constant words in frame 0, so noisy integer channels can be smaller stored as plain 16- or 32-bit integers; `mseedout` tries `INT16`/`INT32` whenever Steim-2 exceeds `2 * n` or `4 * n` bytes.
- **Thread-safe verification**: `raw_equal()` uses `libmseed` v3's `ms3_readtracelist()` rather than global-state v2 functions so multiple worker threads can verify MiniSEED files concurrently (commit [`48a7cf3`](https://github.com/Snesnopic/chisel/commit/48a7cf3)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Files mixing MiniSEED 2 and MiniSEED 3 records are rejected by `mseedout` and left unchanged.
- Does not enable `mseedout`'s `mixed_reclen` option for MiniSEED 2, and does not pass `ProcessingOptions` to `mseedout`.
- `mseedout` prints read/write error messages directly to `stderr` rather than routing them through chisel's `Logger`.
- MiniSEED 2 records carrying blockettes outside `{100, 200, 201, 300, 310, 320, 390, 395, 500, 1000, 1001}` are copied verbatim rather than recompressed.
- In `raw_equal()`, any sample type other than `'i'`, `'f'`, `'d'`, or `'t'` causes verification to return `false`, and floating-point samples are compared with relative/absolute tolerances (`1e-6f` for `float`, `1e-9` for `double`) rather than bitwise equality (though `mseedout`'s internal `verify()` checks bitwise equality).

## Source

- Header: [`libchisel/include/mseed_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/mseed_processor.hpp)
- Implementation: [`libchisel/src/processors/mseed_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/mseed_processor.cpp)
- Compression library: [Snesnopic/mseedout](https://github.com/Snesnopic/mseedout) (`src/processor.cpp`, `src/dp_packer.cpp`, bundling `libmseed`)
