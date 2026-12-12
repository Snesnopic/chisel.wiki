# AviProcessor

`AviProcessor` shrinks AVI (RIFF) video containers by stripping `JUNK` padding chunks at the top level and directly inside the `hdrl` header list (and, under `--no-meta`, the top-level `INFO` metadata list), updating the `RIFF` and `hdrl` sizes and — when an `idx1` index uses absolute file offsets — shifting every `idx1` offset without touching the `movi` audio/video payload.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.avi` | `video/x-msvideo`, `video/avi` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`

`AviProcessor` runs only in Phase 2 of the [Processing pipeline](Processing-pipeline) and shares `SparseRewriteUtil` with [Mp4Processor](Mp4Processor) and [AsfProcessor](AsfProcessor).

## How it works

1. **RIFF header check (`AviCleanupPlan::scan()`)**: reads the first 12 bytes and requires magic `"RIFF"` and form type `"AVI "` (a damaged file otherwise, see below). Reads the little-endian 32-bit `riff_payload_size` and limits chunk parsing to `top_end = min(8 + riff_payload_size, file_size)`.
2. **Top-level entry scan (`parse_top_entries()`)**: walks top-level chunks and `LIST` containers (each padded to an even byte boundary) and locates the `movi` list, `idx1` index chunk, and `hdrl` list. If no `movi` list is found, logs at `Debug` and leaves `removed_ranges` empty.
3. **Removal planning**:
   - Schedules removal of every top-level `JUNK` chunk.
   - When `!options.preserve_metadata`, schedules removal of every top-level `INFO` `LIST`.
   - If an `hdrl` list exists, parses its direct children, schedules removal of any direct child `JUNK` chunks, and plans a 32-bit little-endian patch to `hdrl`'s `listSize` field (at `hdrl->start + 4`).
   - If `removed_ranges` is empty, copies `input` to `output` unchanged and returns.
4. **Upfront `idx1` offset calibration (`calibrate_and_plan_idx1()`)**: runs whenever at least one byte is removed before `movi->start` and an `idx1` chunk is present (with `idx1.data_size >= 16`):
   - AVI muxers write `idx1` chunk offsets either relative to the start of `movi` or as absolute file offsets. Adapted from FFmpeg's `avi_read_idx1()`, chisel skips any leading `JUNK` chunks at the start of `movi`'s payload to locate `true_first`, reads the first 16-byte `idx1` entry's offset `raw_first` (at entry offset `+8`), and computes `calibration = true_first - raw_first`:
     - `|calibration| < 512` (`kTolerance`): **absolute convention** — schedules a patch for every `idx1` entry's offset (`idx1.data_size / 16` entries) using `SparseRewriteUtil::shift()`.
     - `|calibration - movi.data_start| < 512`: **`movi`-relative convention** — because `movi` itself is untouched, `idx1` offsets remain valid without patching.
     - Otherwise: the offset convention cannot be confidently determined; logs a `Warning`, clears all planned removals and patches, and copies `input` to `output` unchanged.
5. **RIFF size patch and streaming rewrite**:
   - Schedules a 32-bit little-endian patch to the outer `RIFF` payload size at offset `4` (`riff_payload_size - total_removed`).
   - Streams `input` to `output` in 1 MiB chunks via `SparseRewriteUtil::stream_copy_with_skips()`, then reopens `output` in `apply_patches()` to write each planned 32-bit little-endian field at its `SparseRewriteUtil::shift()`-adjusted position.

## What is preserved

- **Preserved identically**: the entire top-level `movi` `LIST` payload (all audio/video streams and any chunks inside `movi`) byte-for-byte, all stream headers inside `hdrl` (except direct `JUNK` padding), any bytes past `8 + riff_payload_size` (such as OpenDML `RIFF AVIX` extensions), and (by default) top-level `INFO` metadata lists.
- **May change**: removal of top-level and `hdrl`-direct `JUNK` chunks (and top-level `INFO` lists under `--no-meta`), updated `RIFF` and `hdrl` size fields, and shifted offsets inside `idx1` when the file uses absolute `idx1` offsets.

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**: strips only top-level `JUNK` chunks and direct `JUNK` children of `hdrl`. Top-level `INFO` lists are kept.
- **With `--no-meta` (`preserve_metadata = false`)**: additionally strips top-level `INFO` `LIST` containers.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: locates the top-level `movi` `LIST` in both files (`find_movi()`) and compares its payload bytes (`data_start`, `data_size`) in 1 MiB chunks (`movi_bytes_equal()`). Logs a `Warning` and returns `false` on any exception.
- **Internal check**: upfront `idx1` offset calibration aborts cleanup before writing if the file's offset convention is ambiguous (see [Verification](Verification)).

## Damaged and unusual input

- **Digitally signed (`is_signed()`)**: calls `c2pa::riff_has_manifest(file_path)` ([`libchisel/src/utils/c2pa_manifest.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/c2pa_manifest.cpp)), which walks top-level RIFF chunks for a `"C2PA"` chunk. Skipped in Phase 1 with `SkipReason::Signed` unless `--break-signatures` is passed (see [Damaged and skipped files](Damaged-and-skipped-files)).
- **Missing `movi` list**: logged at `Debug` and copied unchanged.
- **Ambiguous `idx1` offset convention**: logged as a `Warning` (`"avi: idx1 offset convention could not be confidently determined, skipping cleanup"`) and copied unchanged.
- **Non-RIFF/AVI header, truncated chunk/LIST headers, or chunk sizes past the end of their list** (since 2.2.0, commit [`ba02fa5`](https://github.com/Snesnopic/chisel/commit/ba02fa5)): `scan()` and `parse_top_entries()` throw `DamagedAvi`, which `recompress()` catches: a `Warning` (`"Damaged AVI (<reason>), left as is"`) and the input copied unchanged. Before, these were `[ERROR]`: 51 of the 117 fuzzed AVI files.

## Design choices

- **Added alongside `Mp4Processor` and `AsfProcessor`**: commit [`66d7ea7`](https://github.com/Snesnopic/chisel/commit/66d7ea7) introduced all three container-cleanup processors sharing `SparseRewriteUtil` for 1 MiB buffered sparse copying and offset shifting.
- **FFmpeg-style `idx1` calibration**: real-world AVI muxers disagree on whether `idx1` offsets are `movi`-relative or file-absolute; calibrating against the first non-`JUNK` chunk in `movi` with a 512-byte tolerance and aborting on ambiguity prevents corrupting indexes of unusual muxers.

## Measured results

No measurements are documented for this processor.

## Limitations

- Does not recompress audio or video streams inside `movi`.
- Does not extract embedded images (`can_extract_contents()` is `false`).
- Only inspects the first `RIFF` (`AVI `) container; any subsequent OpenDML `RIFF AVIX` chunks are copied verbatim without stripping.
- Does not strip `JUNK` chunks nested inside `movi`, `strl`, or deeper sub-lists, and only patches `idx1` (not OpenDML `indx`/`ix##` 64-bit indexes).

## Source

- Header: [`libchisel/include/avi_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/avi_processor.hpp)
- Implementation: [`libchisel/src/processors/avi_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/avi_processor.cpp)
- Shared sparse rewrite utility: [`libchisel/include/sparse_rewrite_util.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/sparse_rewrite_util.hpp), [`libchisel/src/utils/sparse_rewrite_util.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/sparse_rewrite_util.cpp)
- C2PA manifest detector: [`libchisel/include/c2pa_manifest.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/c2pa_manifest.hpp), [`libchisel/src/utils/c2pa_manifest.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/c2pa_manifest.cpp)
