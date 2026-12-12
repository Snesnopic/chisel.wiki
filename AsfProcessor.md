# AsfProcessor

`AsfProcessor` shrinks Advanced Systems Format (ASF) containers — `.wma`, `.wmv`, and `.asf` — by stripping `Padding Object`s from the ASF `Header Object` and `Header Extension Object` (and, under `--no-meta`, `Content Description` and `Extended Content Description` objects) without touching the media `Data Object`, and extracts embedded `WM/Picture` cover art for optimization by chisel's image processors.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.wma`, `.wmv`, `.asf` | `audio/x-ms-wma`, `video/x-ms-wmv`, `video/x-ms-asf` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `true`

As a mixed processor, `AsfProcessor` runs across all three phases of the [Processing pipeline](Processing-pipeline): Phase 1 extracts cover art, Phase 2 strips ASF header padding (and optionally description objects), and Phase 3 reinserts the optimized cover art on top of Phase 2's output. It shares `SparseRewriteUtil` with [Mp4Processor](Mp4Processor) and [AviProcessor](AviProcessor), and shares `AudioMetadataUtil` with [TagProcessor](TagProcessor) and the other audio/video cover-art processors.

## How it works

### Phase 1: Cover art extraction

1. `prepare_extraction()` delegates to `AudioMetadataUtil::prepareCoverExtraction()` (`asf-processor` prefix).
2. `AudioMetadataUtil::extractCovers()` opens the file with TagLib (`TagLib::ASF::File`), iterates all `"WM/Picture"` attributes on `asfFile->tag()->attributeListMap()`, and writes each valid `TagLib::ASF::Picture` payload as `cover_<idx><ext>` (extension from content MIME sniffing), recording MIME type, UTF-8 description, and picture type. If no valid covers exist, returns `std::nullopt`.

### Phase 2: Container cleanup

1. **Top-level object scan (`AsfCleanupPlan::scan()`)**: walks top-level ASF objects (`[16B GUID][8B little-endian QWORD size][payload]`). Leaves the `Data Object` (`75B22636-668E-11CF-A6D9-00AA0062CE6C`) and any `Index Object`s untouched, descending only into the `Header Object` (`75B22630-668E-11CF-A6D9-00AA0062CE6C`).
2. **Header Object scan (`scan_header()`)**: skips the 30-byte fixed header (`24B` base header + `4B` Number of Header Objects + `2B` reserved) and iterates child objects:
   - Schedules removal of any `Padding Object` (`1806D474-CADF-4509-A4BA-9AABCB96AAE8`).
   - When `!options.preserve_metadata`: also schedules removal of any `Content Description Object` (`75B22633-668E-11CF-A6D9-00AA0062CE6C`) and `Extended Content Description Object` (`D2D0A440-E307-11D2-97F0-00A0C95EA850`).
   - Descends into any `Header Extension Object` (`5FBF03B5-A92E-11CF-8EE3-00C00C205365`, skipping its 46-byte fixed prefix: `24B` base header + `16B` Reserved1 + `2B` Reserved2 + `4B` Header Extension Data Size) and schedules removal of any nested `Padding Object`s, patching the `Header Extension Object`'s 64-bit size (`+16`) and 32-bit Header Extension Data Size (`+40`), and returning the removed byte count to `scan_header()`.
   - Schedules little-endian patches to the `Header Object`'s 64-bit size (`+16`, reduced by both direct removals and bytes removed inside the `Header Extension Object`) and 32-bit `Number of Header Objects` (`+24`, reduced only by direct child objects removed from the `Header Object`).
3. **Early exit**: if `removed_ranges` is empty, copies the input unchanged via `AudioMetadataUtil::placeholderCopyRecompress()` and returns.
4. **Streaming copy and patching**: copies `input` to `output` in 1 MiB chunks via `SparseRewriteUtil::stream_copy_with_skips()`, then reopens `output` in `apply_patches()` to write each planned 32-bit or 64-bit little-endian patch at its `SparseRewriteUtil::shift()`-adjusted position.

### Phase 3: Cover art reinsertion

1. `finalize_extraction()` delegates to `AudioMetadataUtil::finalizeCoverExtraction()` on Phase 2's kept output (or the original file if Phase 2 did not shrink it).
2. `rebuildCovers()` opens the file with `TagLib::ASF::File`, removes existing `"WM/Picture"` attributes, adds each optimized cover back via `tag->addAttribute("WM/Picture", TagLib::ASF::Attribute(pic.render()))` preserving MIME type, description, and picture type, and calls `asfFile->save()`.

## What is preserved

- **Preserved identically**: the entire top-level `Data Object` (header and all media packets) byte-for-byte, all `Index Object`s, stream properties, codec lists, and (by default) `Content Description` and `Extended Content Description` metadata objects.
- **May change**: removal of `Padding Object`s (and description objects under `--no-meta`), updated `Header Object` and `Header Extension Object` size/count fields, and embedded `WM/Picture` cover image payloads.

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**: strips only `Padding Object`s from `Header Object` and `Header Extension Object`. `Content Description Object` and `Extended Content Description Object` stay intact, and Phase 3 updates `WM/Picture` covers in place.
- **With `--no-meta` (`preserve_metadata = false`)**: additionally strips `Content Description Object` and `Extended Content Description Object` from the `Header Object` in Phase 2. If embedded cover art was extracted in Phase 1, Phase 3 reinserts the optimized cover art via TagLib onto Phase 2's stripped output (creating a fresh tag container with the `WM/Picture` attribute(s)).

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: locates the top-level `Data Object` (`kDataObject`) in both files (`find_data_object()`) and compares the entire object (header and payload) byte-for-byte in 1 MiB chunks (`data_object_bytes_equal()`). Logs a `Warning` and returns `false` on any exception (such as a missing `Data Object`).
- **Phase 3 rebuild check**: `ProcessorExecutor` automatically runs `compare_reextraction()` on the rebuilt file (see [Verification](Verification)).

## Damaged and unusual input

`AsfProcessor` does not override `is_signed()`.

- **Truncated object headers, out-of-range object sizes (`< 24` or past enclosing range), or truncated `Number of Header Objects` field** (commit [`93ad0e1`](https://github.com/Snesnopic/chisel/commit/93ad0e1)): `parse_objects()` and `scan_header()` throw `DamagedAsf`, which `recompress()` catches: logged as a `Warning` (`"Damaged ASF (...), left as is"`) and copied unchanged. Before 2.2.0 these failed with `[ERROR] Pipeline failed` (about 1,800 errors on the ASF fuzzing corpus of 3,078 files).
- **Files with no padding (or metadata to strip)**: copied unchanged via `placeholderCopyRecompress()` and skipped by `ProcessorExecutor` as `NoImprovement`.
- **Object sizes past the end of their range** (commit [`aab4ca2`](https://github.com/Snesnopic/chisel/commit/aab4ca2)): `parse_objects()` compares each object's size with what is left of its range instead of adding it to the position, so a 64-bit size can't wrap the parser into an endless loop, which used to hang chisel.
- **Padding inside the Header Extension Object** (commit [`52700f7`](https://github.com/Snesnopic/chisel/commit/52700f7)): before 2.2.0 the bytes removed there weren't subtracted from the Header Object's size, so such files came out with a wrong header size (ffmpeg still played them) and failed `--verify-checksums`.

## Design choices

- **Dedicated container cleanup split out from `TagProcessor`**: ASF/WMA/WMV files were previously handled as cover-art-only containers in [TagProcessor](TagProcessor); `AsfProcessor` was added alongside [Mp4Processor](Mp4Processor) and [AviProcessor](AviProcessor) in commit [`66d7ea7`](https://github.com/Snesnopic/chisel/commit/66d7ea7) to strip ASF padding and optional description objects while sharing `SparseRewriteUtil`.

## Measured results

No measurements are documented for this processor.

## Limitations

- Does not recompress audio or video streams inside the ASF `Data Object`.
- Does not update the `File Size` field inside the ASF `File Properties Object` when header objects are removed.

## Source

- Header: [`libchisel/include/asf_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/asf_processor.hpp)
- Implementation: [`libchisel/src/processors/asf_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/asf_processor.cpp)
- Shared sparse rewrite utility: [`libchisel/include/sparse_rewrite_util.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/sparse_rewrite_util.hpp), [`libchisel/src/utils/sparse_rewrite_util.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/sparse_rewrite_util.cpp)
- Shared cover art utility: [`libchisel/include/audio_metadata_util.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/audio_metadata_util.hpp), [`libchisel/src/utils/audio_metadata_util.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/audio_metadata_util.cpp)
- External library: [taglib/taglib](https://github.com/taglib/taglib)
