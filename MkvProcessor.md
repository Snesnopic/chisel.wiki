# MkvProcessor

`MkvProcessor` optimizes the EBML (Extensible Binary Meta Language) container structure of Matroska (`.mkv`, `.mka`) and WebM (`.webm`) files using `libmkclean` — compacting headers, indices, and redundant recovery aids without re-encoding audio or video tracks — and extracts all embedded attachments (cover art, fonts, XML, and other files) so chisel's processors can optimize them before putting them back.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.mkv`, `.mka`, `.webm` | `video/x-matroska`, `audio/x-matroska`, `video/webm`, `audio/webm` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `true`

As a mixed processor, `MkvProcessor` runs across all three phases of the [Processing pipeline](Processing-pipeline): Phase 1 extracts attachments, Phase 2 optimizes the container structure with `mkclean`, and Phase 3 reinserts the optimized attachments on top of Phase 2's output (note that `mkclean` does not run a second time after Phase 3).

## How it works

### Phase 1: Attachment extraction

1. `prepare_extraction()` creates a temporary directory (`mkv-processor` prefix), sets `content.format = ContainerFormat::Mkv`, and calls `AudioMetadataUtil::extractCovers()` directly (sharing `AudioMetadataUtil` with [FlacoutProcessor](FlacoutProcessor), [WavPackProcessor](WavPackProcessor), [ApeProcessor](ApeProcessor), [MpegProcessor](MpegProcessor), [OggProcessor](OggProcessor), [TagProcessor](TagProcessor), [Mp4Processor](Mp4Processor), and [AsfProcessor](AsfProcessor)).
2. `AudioMetadataUtil` opens the file with TagLib (`TagLib::Matroska::File`) and inspects `attachments()->attachedFileList()`.
   - If *any* attachment has `uid() == 0` (missing UID), extraction is skipped and nothing is extracted (logged at `Debug`), because TagLib would generate a random UID on save.
   - Otherwise, every non-empty attachment — including cover images, fonts (`.ttf`, `.otf`, `.woff`, `.woff2`), XML files, and other embedded files — is written as `attachment_<idx><ext>`, taking the extension from the attachment's own `fileName` first and falling back to `extFromMime(mediaType)`.
   - Each record stores its original `uid`, `fileName`, `mediaType`, and `description` in `AudioCoverInfo`.
3. If no attachments are extracted, logs `"no embedded cover art or image attachments found"` at `Info`, cleans up the temporary directory, and returns `std::nullopt`.
4. Extracted attachments run recursively through chisel's matching processors (images, fonts, XML, etc.; see [Containers](Containers)).

### Phase 2: Container optimization (`mkclean`)

1. When built with `ENABLE_MATROSKA=ON` (`HAVE_MATROSKA`), `recompress()` calls `mkclean_optimize_ex()` from `Snesnopic/libmkclean` with:
   - `mkclean --optimize --unsafe --quiet --keep-info <input> <output>`
   - On Windows, converts `std::filesystem::absolute(input)` and `std::filesystem::absolute(output)` to UTF-8 via `u8string()` because `libmkclean` reads `argv` as UTF-8 on Windows and Apple platforms.
   - Captures `mkclean`'s output into a 16 KiB buffer and writes each non-empty line to `Logger` at `Debug` instead of stdout/stderr.
2. **Thread-safe first-run guard**: runs the first `mkclean_optimize_ex()` invocation inside `std::call_once` so `libmatroska2`'s global tables are initialized without races before concurrent runs proceed.
3. **Fallback on failure**: if `mkclean_optimize_ex()` throws an exception or returns a non-zero exit code, logs a `Warning` (with the last output line if present) and copies `input` to `output` unchanged.
4. **Mandatory frame-by-frame read-back**: unconditionally calls `raw_equal(input, output)` after `mkclean` succeeds. If `raw_equal()` returns `false`, copies `input` to `output` unchanged so Phase 2 discards the rewrite.

### Phase 3: Attachment reinsertion

1. `finalize_extraction()` copies Phase 2's kept output (or the original file if Phase 2 did not shrink it) to a temporary `.mkv` path and calls `AudioMetadataUtil::rebuildCovers()`.
2. `rebuildCovers()` clears and rebuilds the attachment list in its exact original order, preserving every attachment's `uid`, `fileName`, `mediaType`, and `description`. Each attachment is matched to its extracted file by `(uid, fileName, mediaType)` only when the match is unambiguous in both the extracted list and the current file (`found == 1 && twins == 1`); only its binary payload is replaced.
3. Calls `raw_equal(content.original_path, final_temp_path)` as an internal verification check. On mismatch, removes the temporary file and returns an empty path (leaving Phase 2's output intact if Phase 2 succeeded).

## What is preserved

- **Preserved identically**: every track's `TrackUID`, `CodecID`, `CodecPrivate` (inflated if zlib-compressed), frame count, frame bytes (after header removal / zlib inflation), block additions (`BlockAdditions`, such as alpha or HDR metadata), and `DiscardPadding`; `Info` metadata (`MuxingApp`, `WritingApp`, `DateUTC`, via `--keep-info`), titles, tags, and chapters; attachment order, `uid`, `fileName`, `mediaType`, and `description`.
- **May change**: EBML element ordering, `SeekHead` and `Cues` layout, `Cluster` layout and block lacing, redundant error-recovery elements dropped by `--unsafe`, and the binary payloads of optimized attachments. (`Snesnopic/libmkclean` is patched never to apply zlib track compression.)

## Metadata and `--no-meta`

`MkvProcessor` ignores `ProcessingOptions::preserve_metadata`. `--unsafe` and `--keep-info` are always passed to `mkclean`, so titles, tags, chapters, `MuxingApp`/`WritingApp`/`DateUTC`, and attachments are always preserved regardless of `--no-meta`.

## Verification

- `raw_equal(a, b)` delegates to `compare_mkv_tracks(a, b)` ([`libchisel/src/utils/mkv_tracks.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/mkv_tracks.cpp)), an independent EBML/Matroska parser that does not rely on `libmkclean`, `libebml`, or `libmatroska`:
  - Parses the EBML header and single `Segment` (requiring no trailing data after the segment and at least one `Tracks` element; elements above `kMaxElement` = 1 GiB cannot be verified).
  - Supports `SimpleBlock`, `BlockGroup` (`Block`, `BlockAdditions`/`BlockMore`, `DiscardPadding`), unknown-size `Cluster`s, all four Matroska lacing modes (none, Xiph, fixed-size, EBML), header-removal compression (`algo == 3`), and zlib compression (`algo == 0`, inflated with `zlib`).
  - Matches tracks between source and result by `TrackUID` (falling back to `TrackNumber`; allows zero-frame tracks to be dropped, rejects newly appearing non-empty tracks) and compares `TrackUID`, `CodecID`, `CodecPrivate`, frame count, total frame bytes, frame digest (CRC32 + Adler32 via `libdeflate` over each frame's size, restored header-removal bytes, and payload), and side-data digest.
  - On the result file (`verify_index = true`), additionally verifies that the segment ends within EOF and that every `SeekHead` and `Cues` entry (`CueTrack`, `CueClusterPosition`, optional `CueRelativePosition`) points to a declared track and a valid element ID / `SimpleBlock` / `BlockGroup`.
  - If the source itself could not be read (`!source_read`), `MkvProcessor::raw_equal()` logs a `Warning`; if the source was read and the result differs, it logs an `Error`.
- **Unconditional read-back**: `MkvProcessor` invokes `raw_equal()` unconditionally at the end of both `recompress()` and `finalize_extraction()`, even with `--no-verify-checksums`. In addition, `ProcessorExecutor` runs `compare_reextraction()` on Phase 3's output (see [Verification](Verification)).

## Damaged and unusual input

`MkvProcessor` does not override `is_signed()`.

- **`mkclean` exception or non-zero exit code**: logged as a `Warning` and copied unchanged.
- **Unreadable source, trailing data after the segment, encrypted blocks (`0xAF`), encrypted or unknown track encodings, cascaded track encodings (`> 1`), bzlib/lzo track compression, or elements larger than 1 GiB**: `compare_mkv_tracks()` reports `!source_read`, logs a `Warning` (`"tracks can't be verified, file left as it is"`), and `recompress()` copies the input unchanged.
- **Attachments missing a UID (`uid == 0`)**: logged at `Debug` and skipped during Phase 1 extraction so TagLib does not invent random UIDs.
- **Attachments TagLib can't write back** (commit [`93ad0e1`](https://github.com/Snesnopic/chisel/commit/93ad0e1)): when `rebuildCovers()` fails in Phase 3 and `compare_mkv_tracks()` can't read the original's tracks either, the file is damaged: logged as a `Warning` (`"Damaged Matroska (attachments can't be rewritten), left as is"`) and left as Phase 2 made it. On a readable file the failure stays an `Error` (`"rebuildCovers failed"`). Before 2.2.0 it was always an `Error`; the fuzzed case was a file whose cover hadn't even shrunk, `finalize_extraction()` rebuilding the attachments regardless.
- **Rewritten tracks differing from source**: logged as an `Error` (`"rewritten tracks differ, file left as it is"`) and discarded (input copied unchanged in Phase 2, empty path returned in Phase 3).
- **Video track without `PixelWidth` or `PixelHeight`**: before 2.2.0 `libmkclean` dereferenced NULL in `CleanTracks()` and chisel crashed; libmkclean [`07584b7`](https://github.com/Snesnopic/libmkclean/commit/07584b7) reads a missing size as 0, so `mkclean` drops the track as invalid ("No Tracks left to use!" on the fuzzed file) and the file is left as it is with a `Warning`.
- **EBML header holding an element of unknown size**: before 2.2.0 `libmkclean`'s `CheckMatroskaHead()` skipped such an element with a NULL parser context, which `EBML_FindNextElement()` dereferenced, and chisel crashed (a 20-byte file did, in 2.1.0 too). libmkclean [`b2b5535`](https://github.com/Snesnopic/libmkclean/commit/b2b5535) (chisel commit [`da4203a`](https://github.com/Snesnopic/chisel/commit/da4203a)) passes the head's context: the file is left as it is with a `Warning` (`mkclean failed (likely corrupt file)`). 457 Matroska outputs (2 real files, 455 fuzzed ones) are md5-identical before and after.

## Design choices

- **Independent track verifier (`mkv_tracks.cpp`)**: added in commit [`780e3c4`](https://github.com/Snesnopic/chisel/commit/780e3c4) (and hardened in commit [`de027ad`](https://github.com/Snesnopic/chisel/commit/de027ad) against unreadable data and post-segment trailing data) so every rewrite by `libmkclean` or TagLib is verified frame-by-frame independently of the libraries performing the rewrite.
- **Never applying zlib track compression in `libmkclean`**: `Snesnopic/libmkclean` was updated in commit [`79c1a2f`](https://github.com/Snesnopic/chisel/commit/79c1a2f) so it never compresses track payloads with zlib, avoiding player incompatibilities.
- **Always passing `--unsafe` and `--keep-info`**: `--unsafe` drops redundant corruption-recovery aids rather than user metadata (commit [`3f8ceaa`](https://github.com/Snesnopic/chisel/commit/3f8ceaa)), while `--keep-info` stops `mkclean` from overwriting `MuxingApp`/`WritingApp` and stamping `DateUTC` (commit [`7a98f7e`](https://github.com/Snesnopic/chisel/commit/7a98f7e)).
- **One-time initialization guard (`std::call_once`)**: added in commit [`0a85cbe`](https://github.com/Snesnopic/chisel/commit/0a85cbe) because `libmatroska2` populates global tables lazily without locking.
- **UTF-8 paths on Windows**: `mkclean_optimize_ex()` interprets `argv` as UTF-8 on Windows and Apple platforms, so Windows paths are passed via `u8string()` (commit [`253238e`](https://github.com/Snesnopic/chisel/commit/253238e)).
- **All attachments extracted and matched by UID**: expanded beyond pictures in commit [`acdffd5`](https://github.com/Snesnopic/chisel/commit/acdffd5) (covering fonts and other attachments), and fixed in commit [`091ca65`](https://github.com/Snesnopic/chisel/commit/091ca65) to preserve attachment order, UIDs, and untouched payloads across `mkclean` reordering.
- **A miscompiled Adler-32 on Windows** (commit [`9cb7301`](https://github.com/Snesnopic/chisel/commit/9cb7301)): in 2.2.0's Windows builds, on Intel CPUs from the 12th generation on, `libdeflate`'s Adler-32 was wrong for inputs under 32 bytes. The frame digest feeds it such short pieces when a track uses header removal, so correct results were refused (`"rewritten tracks differ"`) and the original kept. See [Dependencies](Dependencies#updated-in-230).
- **Optional Matroska build (`ENABLE_MATROSKA`)**: CMake allows `-DENABLE_MATROSKA=OFF` to build without `libmkclean` (commit [`395fd10`](https://github.com/Snesnopic/chisel/commit/395fd10)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Files containing encrypted blocks/tracks, cascaded track encodings, bzlib/lzo track compression, trailing data after the first `Segment`, or single EBML elements exceeding 1 GiB cannot be verified by `compare_mkv_tracks()` and are left unchanged.
- Matroska files where any attachment lacks a UID (`uid == 0`) have all attachments left unextracted.
- `mkclean` is not re-run after Phase 3 attachment reinsertion.
- When built with `-DENABLE_MATROSKA=OFF`, `recompress()` is compiled as a no-op (does not write `output`).

## Source

- Header: [`libchisel/include/mkv_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/mkv_processor.hpp)
- Implementation: [`libchisel/src/processors/mkv_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/mkv_processor.cpp)
- Independent track and index verifier: [`libchisel/include/mkv_tracks.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/mkv_tracks.hpp), [`libchisel/src/utils/mkv_tracks.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/mkv_tracks.cpp)
- Shared attachment utility: [`libchisel/include/audio_metadata_util.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/audio_metadata_util.hpp), [`libchisel/src/utils/audio_metadata_util.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/audio_metadata_util.cpp)
- External libraries: [Snesnopic/libmkclean](https://github.com/Snesnopic/libmkclean) (which bundles its own `libebml2` and `libmatroska2`), [taglib/taglib](https://github.com/taglib/taglib)
