# TagProcessor

`TagProcessor` is a pure cover-art container processor for audio formats whose audio streams chisel does not recompress: AIFF, DSDIFF, DSF, WAV, Musepack, and TrueAudio. It extracts embedded cover images into a temporary directory so chisel's image processors can optimize them, then writes the smaller images back into the container tags while preserving surrounding audio and container chunks.

## Formats

| Format | Extensions | MIME types |
| :--- | :--- | :--- |
| AIFF | `.aif`, `.aiff`, `.aifc` | `audio/x-aiff`, `audio/aiff` |
| DSDIFF | `.dff` | `audio/dff`, `audio/x-dff` |
| DSF | `.dsf` | `audio/dsf`, `audio/x-dsf` |
| WAV | `.wav` | `audio/wav`, `audio/x-wav`, `audio/vnd.wave`, `audio/wave` |
| Musepack | `.mpc`, `.mp+`, `.mpp` | `audio/musepack`, `audio/x-musepack` |
| TrueAudio | `.tta` | `audio/tta`, `audio/x-tta` |

- `can_recompress()`: `false`
- `can_extract_contents()`: `true`
- **Shared extension**: `.mpp` is also Microsoft Project's extension, declared by [CfbfProcessor](CfbfProcessor). Files go by their detected MIME type, and both formats have a signature, so the extension only matters for a file whose type isn't recognized.

Because `can_recompress()` is `false`, `TagProcessor` runs only Phases 1 and 3 of the [Processing pipeline](Processing-pipeline) (see [Containers](Containers)). Files with no embedded cover art emit `SkipReason::NothingToDo` in Phase 1 and are left untouched.

## How it works

`TagProcessor` delegates all work to `AudioMetadataUtil` (shared with the cover-art extraction side of [FlacoutProcessor](FlacoutProcessor), [WavPackProcessor](WavPackProcessor), [ApeProcessor](ApeProcessor), [MpegProcessor](MpegProcessor), [OggProcessor](OggProcessor), [MkvProcessor](MkvProcessor), [Mp4Processor](Mp4Processor), and [AsfProcessor](AsfProcessor)):

1. **Extraction (`prepare_extraction()`)**: calls `AudioMetadataUtil::prepareCoverExtraction()` (`tag-processor` prefix), which opens the file via `TagLib::FileRef` and dispatches on the concrete TagLib subtype:
   - **WAV** (`TagLib::RIFF::WAV::File`), **AIFF** (`TagLib::RIFF::AIFF::File`), **DSF** (`TagLib::DSF::File`), **DSDIFF** (`TagLib::DSDIFF::File`), and **TrueAudio** (`TagLib::TrueAudio::File`): extracts every ID3v2 `APIC` frame (`extractId3v2Covers()`), recording MIME type, UTF-8 description, picture type, and text encoding (`TagLib::String::Type`).
   - **Musepack** (`TagLib::MPC::File`): extracts every binary APEv2 item whose uppercased key starts with `"COVER ART "` (`extractApeV2Covers()`), splitting at the first NUL byte into description and image bytes, sniffing the image MIME type via `MimeDetector::detect()`, and recording the original APEv2 key.
   - Each image is written as `cover_<idx><ext>` (extension from content MIME sniffing). If no covers are found, the temporary directory is removed and `std::nullopt` is returned.
2. **Child optimization**: extracted cover images run recursively through chisel's image processors (such as [PngProcessor](PngProcessor) and [ZopfliPngProcessor](ZopfliPngProcessor)).
3. **Reinsertion (`finalize_extraction()`)**: calls `AudioMetadataUtil::finalizeCoverExtraction()`, which copies the original file to a temporary path, strips any leading foreign ID3v2 tags (plus trailing zero padding) before `"MPCK"` or `"MP+"` magic on Musepack files via `foreignId3v2Tags()`/`writeWithHead()`, reinserts the optimized covers via `rebuildCovers()`, and prepends any stripped foreign ID3v2 tags back verbatim:
   - **WAV and AIFF**: detected by `"RIFF"..."WAVE"` or `"FORM"..."AIFF"`/`"AIFC"` header (`isChunkContainer()`). `rebuildChunkId3Covers()` updates `APIC` frames and renders the ID3v2 tag (keeping 2.4 as v4 and older versions as v3) via TagLib, then `replaceId3Chunk()` rewrites only the first `"id3 "` or `"ID3 "` chunk in place — updating its chunk size, even-byte padding, and the outer `RIFF`/`FORM` container size (failing if the updated container size exceeds `UINT32_MAX`).
   - **DSF and DSDIFF**: replaces `APIC` frames preserving original text encoding and ID3v2 version (`v4` for 2.4, `v3` for older) and saves (`dsfFile->save(version)` / `dsdiffFile->save(ID3v2, StripNone, version)`).
   - **TrueAudio**: if the existing ID3v2 tag is older than 2.4, leaves the file unmodified (returning `true` without saving, because TagLib only writes TrueAudio ID3v2 tags as 2.4); otherwise replaces `APIC` frames and calls `ttaFile->save()`.
   - **Musepack**: removes existing `"COVER ART "` items from the APEv2 tag (`APETag(true)`), writes each optimized cover under its saved key (`"<description>\0<image bytes>"`), and calls `mpcFile->save()`.
4. `recompress()` delegates to `AudioMetadataUtil::placeholderCopyRecompress()` and is never called by `ProcessorExecutor` because `can_recompress()` is `false`.

## What is preserved

- **Preserved identically**: all audio data and stream headers (never decoded or re-encoded), all non-cover tags, leading foreign ID3v2 tags (+ zero padding) on Musepack files, cover metadata (descriptions, picture types, ID3v2 text encodings, APEv2 keys), and — for WAV and AIFF — the exact position and bytes of all other chunks (such as `bext`, `iXML`, and audio chunks).
- **May change**: embedded cover art image payloads, the size of the enclosing ID3v2 or APEv2 tag (and outer `RIFF`/`FORM` size for WAV/AIFF), and ID3v2.2 tags upgraded to ID3v2.3 when covers are rewritten on WAV, AIFF, DSF, or DSDIFF.

## Metadata and `--no-meta`

`TagProcessor` ignores `ProcessingOptions::preserve_metadata`. All existing tags and metadata are preserved regardless of `--no-meta`; only embedded cover images are recompressed.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal()`: inherits the base default; unreachable from Phase 2 because `can_recompress()` is `false`.
- **Phase 3 rebuild check**: `checks_own_rebuild()` is `false`, so `ProcessorExecutor` automatically runs `compare_reextraction()` on every rebuilt file to verify that all reinserted cover images read back with identical size, CRC32, and FNV-1a hash (see [Verification](Verification)).

## Damaged and unusual input

- **Digitally signed (`is_signed()`)**: calls `c2pa::riff_has_manifest(file_path)` ([`libchisel/src/utils/c2pa_manifest.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/c2pa_manifest.cpp)), which walks top-level chunks of a `RIFF` container (WAV) looking for a `"C2PA"` chunk (non-RIFF files return `false`). Signed WAV files are skipped in Phase 1 with `SkipReason::Signed` unless `--break-signatures` is passed (see [Damaged and skipped files](Damaged-and-skipped-files)).
- **TrueAudio with ID3v2 < 2.4**: left unmodified during rebuild so the older ID3v2 tag version is not silently upgraded to 2.4; because the temp copy is the same size as the original, Phase 3 discards it without replacing the file.
- **WAV/AIFF without an `"id3 "`/`"ID3 "` chunk or exceeding 4 GiB (`UINT32_MAX`)**: `replaceId3Chunk()` returns `false`, causing `finalizeCoverExtraction()` to log an `Error` and discard the temporary output.
- **Unreadable files or files without cover art**: TagLib returns `nullptr` or an empty cover list, so `prepare_extraction()` returns `std::nullopt` (`SkipReason::NothingToDo`).

## Design choices

- **Single processor for cover-art-only formats**: merged six separate near-identical cover-art-only processors into `TagProcessor` in commit [`309c856`](https://github.com/Snesnopic/chisel/commit/309c856) because all of them delegate to `AudioMetadataUtil`, which dispatches on TagLib's concrete file subtype.
- **Splitting out MP4 and ASF**: MP4/M4A/MOV/3GP and ASF/WMA/WMV were previously handled here as cover-art-only formats until [Mp4Processor](Mp4Processor) and [AsfProcessor](AsfProcessor) were added in commit [`66d7ea7`](https://github.com/Snesnopic/chisel/commit/66d7ea7) to also strip container padding and optional metadata boxes.
- **In-place ID3 chunk patching for WAV and AIFF**: TagLib's own `save()` moves the ID3v2 chunk, `bext`, and `iXML` chunks to the end of WAV/AIFF files; `replaceId3Chunk()` patches only the ID3 chunk in place (commit [`82deed1`](https://github.com/Snesnopic/chisel/commit/82deed1)).
- **Leaving pre-2.4 TrueAudio tags alone**: TagLib writes TrueAudio ID3v2 tags only as 2.4, so older tags are left untouched rather than upgraded (commit [`d451bb0`](https://github.com/Snesnopic/chisel/commit/d451bb0)).
- **Preserving foreign ID3v2 tags on Musepack**: Musepack defines APEv2 tags rather than ID3v2; leading ID3v2 tags (+ zero padding) are stripped before TagLib edits APEv2 and restored verbatim afterward (commits [`020d35d`](https://github.com/Snesnopic/chisel/commit/020d35d), [`f1f1770`](https://github.com/Snesnopic/chisel/commit/f1f1770)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Does not recompress audio streams for any of its six formats; files with no embedded cover art are skipped with `SkipReason::NothingToDo`.
- TrueAudio (`.tta`) files carrying ID3v2 tags older than version 2.4 have their cover art left untouched.
- WAV and AIFF in-place chunk patching (`replaceId3Chunk()`) handles only standard 32-bit `RIFF`/`FORM` sizes (up to `UINT32_MAX`) and patches the first `"id3 "` or `"ID3 "` chunk.
- `is_signed()` checks only RIFF `"C2PA"` chunks (WAV), not C2PA manifests in non-RIFF formats handled by `TagProcessor`.

## Source

- Header: [`libchisel/include/tag_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/tag_processor.hpp)
- Implementation: [`libchisel/src/processors/tag_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/tag_processor.cpp)
- Shared cover art and tag utility: [`libchisel/include/audio_metadata_util.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/audio_metadata_util.hpp), [`libchisel/src/utils/audio_metadata_util.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/audio_metadata_util.cpp)
- C2PA manifest detector: [`libchisel/include/c2pa_manifest.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/c2pa_manifest.hpp), [`libchisel/src/utils/c2pa_manifest.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/c2pa_manifest.cpp)
- External library: [taglib/taglib](https://github.com/taglib/taglib)
