# Mp4Processor

`Mp4Processor` shrinks ISO Base Media File Format (ISOBMFF) containers — MP4, M4A, M4B, M4V, QuickTime MOV, and 3GP/3G2 — by stripping container padding (`free`, `skip` and `wide` boxes that hold nothing but zeros) and, under `--no-meta`, metadata boxes (`udta`, `meta`), patching ancestor box sizes and chunk offset tables (`stco`, `co64`) without touching the encoded media in `mdat`, and extracts embedded `covr` cover art for optimization by chisel's image processors.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.mp4`, `.m4a`, `.m4b`, `.m4v`, `.mov`, `.qt`, `.3gp`, `.3g2` | `audio/mp4`, `audio/x-m4a`, `video/mp4`, `video/x-m4v`, `video/quicktime`, `video/3gpp`, `video/3gpp2` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `true`

As a mixed processor, `Mp4Processor` runs across all three phases of the [Processing pipeline](Processing-pipeline): Phase 1 extracts cover art, Phase 2 strips padding (and optionally metadata) from the box tree, and Phase 3 reinserts the optimized cover art on top of Phase 2's output. It shares `SparseRewriteUtil` with [AsfProcessor](AsfProcessor) and [AviProcessor](AviProcessor), and shares `AudioMetadataUtil` with [TagProcessor](TagProcessor) and the other audio/video cover-art processors.

## How it works

### Phase 1: Cover art extraction

1. `prepare_extraction()` delegates to `AudioMetadataUtil::prepareCoverExtraction()` (`mp4-processor` prefix).
2. `AudioMetadataUtil::extractCovers()` opens the file with TagLib (`TagLib::MP4::File`), reads the `"covr"` item from `tag()->itemMap()`, and writes each `TagLib::MP4::CoverArt` payload as `cover_<idx><ext>` (extension from content MIME sniffing), saving each cover's `TagLib::MP4::CoverArt::Format` (`PNG` or `JPEG`) in `AudioCoverInfo::format_specific`. If no covers are found, returns `std::nullopt`.

### Phase 2: Container cleanup

1. **Top-level box scan (`Mp4CleanupPlan::scan()`)**: parses top-level ISOBMFF boxes supporting standard 8-byte headers, 16-byte `size == 1` (`largesize`) headers, and `size == 0` extend-to-end boxes.
2. **Fragmented MP4 guard**: if any top-level `moof` (Movie Fragment) box is present, logs a `Warning` (`"Fragmented MP4, skipping container cleanup"`), copies the file unchanged via `AudioMetadataUtil::placeholderCopyRecompress()`, and returns.
3. **Removal and offset planning**:
   - **What counts as padding (`is_padding()`)**: a `free`, `skip` or `wide` box whose payload is empty or all zeros (`SparseRewriteUtil::all_zero()`, commit [`4b31211`](https://github.com/Snesnopic/chisel/commit/4b31211)). A box that holds anything else is data some program put there and stays, unless `!options.preserve_metadata`.
   - **Top level**: schedules removal of padding boxes; when `!options.preserve_metadata`, also schedules removal of top-level `meta`. Descends into `moov`. Leaves `ftyp`, `mdat`, and unrecognized boxes untouched.
   - **Inside `moov`**: schedules removal of padding boxes; when `!options.preserve_metadata`, also `udta`, `meta` and `gps `. Descends into every `trak`.
   - **Inside `trak`**: schedules removal of padding boxes; when `!options.preserve_metadata`, also `udta`. Descends through `mdia` -> `minf` -> `stbl`.
   - **Inside `stbl`**: locates every `stco` (32-bit chunk offset table) and `co64` (64-bit chunk offset table) box and records its entry offset (`payload_start + 8`), `entry_count`, and width.
   - **Ancestor box sizes**: sorts removed ranges and computes updated explicit 32-bit or 64-bit `largesize` values for every enclosing container box (`moov`, `trak`, etc.) that lost bytes (`size == 0` boxes are skipped because they extend implicitly to EOF).
   - **Offsets chisel can't update (`has_fixed_offsets`)**: a `gps ` table in `moov` (camera GPS index), a `saio` box in `stbl`, or an `iloc` in a `meta` box at top level, in `moov` or in `trak` places data by absolute file offset. When one of them stays in the file every planned removal is dropped, so no byte moves, and an `Info` is logged (`"MP4 with file offsets chisel can't update, container left as is"`).
4. **Early exit**: if `removed_ranges` is empty, copies the input unchanged via `AudioMetadataUtil::placeholderCopyRecompress()` and returns.
5. **Streaming copy and patching**:
   - Streams bytes from `input` to `output` in 1 MiB chunks via `SparseRewriteUtil::stream_copy_with_skips()`, omitting all `removed_ranges`.
   - Reopens `output` in `apply_patches()`, updates every recorded ancestor box size (big-endian 32-bit or 64-bit) at its shifted offset, and reads, shifts via `SparseRewriteUtil::shift()`, and rewrites every `stco` and `co64` chunk offset.

### Phase 3: Cover art reinsertion

1. `finalize_extraction()` delegates to `AudioMetadataUtil::finalizeCoverExtraction()` on Phase 2's kept output (or the original file if Phase 2 did not shrink it).
2. `rebuildCovers()` opens the file with `TagLib::MP4::File`, builds a new `TagLib::MP4::CoverArtList` using each cover's saved `TagLib::MP4::CoverArt::Format` (or inferring `PNG`/`JPEG` from MIME type), replaces `"covr"` on `mp4File->tag()`, and calls `mp4File->save()`.

## What is preserved

- **Preserved identically**: every top-level `mdat` media payload byte-for-byte, `ftyp` and all unrecognized boxes, track count, sample counts (`stsz`/`stz2`), timing/codec metadata in `moov`/`trak`/`mdia`/`minf`/`stbl`, and (by default) `udta` and `meta` boxes.
- **May change**: removal of `free`/`skip`/`wide` boxes that hold only zeros (and, under `--no-meta`, of every such box and of `udta`/`meta`/`gps `), updated container box sizes (`moov`, `trak`), shifted `stco`/`co64` chunk offsets, and embedded `covr` cover image payloads.

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**: strips only `free`, `skip` and `wide` boxes that hold nothing but zeros, at top level, inside `moov`, and inside `trak`. All `udta` and `meta` boxes stay intact; Phase 3 updates `covr` images in place.
- **With `--no-meta` (`preserve_metadata = false`)**: additionally strips top-level `meta`, `moov/udta`, `moov/meta`, `moov/'gps '` and `trak/udta` boxes in Phase 2, and every `free`, `skip` and `wide` box whatever it holds. If embedded cover art was extracted in Phase 1, Phase 3 reinserts the optimized cover art via TagLib onto Phase 2's stripped output (creating a fresh tag container with the `covr` atom).

## Verification

- `raw_equal(a, b)`: parses top-level boxes and `moov`/`trak`/`mdia`/`minf`/`stbl` in both files (`summarize()`) and verifies:
  1. Equal `trak` count (`track_count`).
  2. Identical `stsz`/`stz2` sample counts across all tracks (`sample_counts`).
  3. Byte-for-byte equality of the concatenated payloads of all top-level `mdat` boxes (`mdat_bytes_equal()`, streamed in 1 MiB chunks).
  On any parse exception, logs a `Warning` and returns `false`.
- **Phase 3 rebuild check**: `ProcessorExecutor` automatically runs `compare_reextraction()` on the rebuilt file (see [Verification](Verification)).

## Damaged and unusual input

- **Data in padding boxes** (commit [`4b31211`](https://github.com/Snesnopic/chisel/commit/4b31211)): some dashcams and cameras keep their GPS log or other data in `free` and `skip` boxes. Up to 2.2.0 those boxes were removed whatever they held and the integrity check, which compares tracks and media, didn't notice; the same releases also moved data that `gps `, `saio` and `iloc` offsets point at.
- **Digitally signed (`is_signed()`)**: calls `c2pa::bmff_has_manifest(file_path)` ([`libchisel/src/utils/c2pa_manifest.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/c2pa_manifest.cpp)), which scans top-level ISOBMFF boxes for a `uuid` box matching the C2PA UUID (`D8FEC3D6-1B0E-483C-9297-5828877EC481`). Skipped in Phase 1 with `SkipReason::Signed` unless `--break-signatures` is passed (see [Damaged and skipped files](Damaged-and-skipped-files)).
- **Fragmented MP4 (`moof` box present)**: logged as a `Warning` and copied unchanged in Phase 2 (cover art extraction still runs in Phases 1 and 3 if cover art is present).
- **Truncated or out-of-range box headers, `stco`/`co64` headers or entry counts their box can't hold, and files that are nothing but padding or metadata** (commit [`93ad0e1`](https://github.com/Snesnopic/chisel/commit/93ad0e1)): `parse_boxes()` and `scan_stbl()` throw `DamagedMp4`, as does `recompress()` when the planned removals cover the whole file; `recompress()` catches it, logs a `Warning` (`"Damaged MP4 (...), left as is"`) and copies the input unchanged. Before 2.2.0 these failed with `[ERROR] Pipeline failed`: on the MP4 fuzzing corpus (2,504 files) about 1,400 such errors became warnings. A file holding a single `skip` box was stripped to 0 bytes, which `ProcessorExecutor` counts as a failure, and an `stco` claiming 2^32−1 entries in a 416-byte file had `apply_patches()` patch entries one by one for 95 s before failing (now 1 s, `"stco entries past the end of the box"`).
- **Box sizes past the end of their range** (commit [`1bc6895`](https://github.com/Snesnopic/chisel/commit/1bc6895)): `parse_boxes()` compares each box's size with what is left of its range instead of adding it to the position, so a 64-bit `largesize` can't wrap the parser into an endless loop (a 2.1.0-equivalent build was still running after 10 s on a 100-byte file).

## Design choices

- **Dedicated container cleanup split out from `TagProcessor`**: MP4/M4A/MOV/3GP files were originally handled as cover-art-only containers in [TagProcessor](TagProcessor); `Mp4Processor` was added alongside [AsfProcessor](AsfProcessor) and [AviProcessor](AviProcessor) in commit [`66d7ea7`](https://github.com/Snesnopic/chisel/commit/66d7ea7) to strip padding and optional metadata boxes while sharing `SparseRewriteUtil`.
- **Skipping fragmented MP4s**: fragmented files (`moof`) carry relative/fragment offsets across `trun`/`tfhd`/`sidx` boxes that `stco`/`co64` patching alone does not cover, so they are skipped safely rather than risk corrupting offsets.
- **Explicit `video/x-m4v` MIME type**: added in commit [`a4a2aa2`](https://github.com/Snesnopic/chisel/commit/a4a2aa2) to match `qadmimes`'s `M4V` brand detection.

## Measured results

On 44 real videos that hold padding and 14 M4A files, the rule above (commit [`4b31211`](https://github.com/Snesnopic/chisel/commit/4b31211)) gives the same bytes as the build before it, and 45 of the 58 files get smaller. No compression-ratio benchmarks are documented.

## Limitations

- Does not recompress audio or video streams inside `mdat`.
- Skips container cleanup on fragmented MP4 files containing top-level `moof` boxes.
- Strips padding only at top level, inside `moov`, and inside `trak` (not inside `mdia`, `minf`, or `stbl`), and strips `meta` only at top level and directly inside `moov` (not directly inside `trak`).
- Patches only `stco` and `co64` chunk offset tables. Files with a `gps ` table, a `saio` box or an `iloc` keep their padding; offsets in boxes other than these aren't recognized.

## Source

- Header: [`libchisel/include/mp4_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/mp4_processor.hpp)
- Implementation: [`libchisel/src/processors/mp4_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/mp4_processor.cpp)
- Shared sparse rewrite utility: [`libchisel/include/sparse_rewrite_util.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/sparse_rewrite_util.hpp), [`libchisel/src/utils/sparse_rewrite_util.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/sparse_rewrite_util.cpp)
- Shared cover art utility: [`libchisel/include/audio_metadata_util.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/audio_metadata_util.hpp), [`libchisel/src/utils/audio_metadata_util.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/audio_metadata_util.cpp)
- C2PA manifest detector: [`libchisel/include/c2pa_manifest.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/c2pa_manifest.hpp), [`libchisel/src/utils/c2pa_manifest.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/c2pa_manifest.cpp)
- External library: [taglib/taglib](https://github.com/taglib/taglib)
