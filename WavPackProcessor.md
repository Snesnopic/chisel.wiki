# WavPackProcessor

`WavPackProcessor` losslessly recompresses WavPack (`.wv`) audio files at `libwavpack`'s highest compression settings (`CONFIG_VERY_HIGH_FLAG` with extra mode `xmode = 6`), merging sibling `.wvc` hybrid correction files when present, and extracts embedded APEv2 cover art for optimization by chisel's image processors.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.wv`, `.wvp` | `audio/x-wavpack`, `audio/x-wavpack-correction` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `true`
- **Standalone `.wvc` correction files**: `.wvc` is not listed in `get_supported_extensions()`, but `.wvc` files share the `"wvpk"` block header with `.wv` files and may be matched via MIME type (`audio/x-wavpack-correction` or `audio/x-wavpack`). `WavPackProcessor` passes standalone `.wvc` files through unchanged because their data is only meaningful alongside their matching `.wv` file.

As a mixed processor, `WavPackProcessor` runs across all three phases of the [Processing pipeline](Processing-pipeline): Phase 1 extracts cover art, Phase 2 recompresses the audio stream, and Phase 3 reinserts the optimized cover art on top of Phase 2's output.

## How it works

### Phase 1: Cover art extraction

1. `prepare_extraction()` delegates to `AudioMetadataUtil::prepareCoverExtraction()` (`wavpack-processor` prefix), shared with [FlacoutProcessor](FlacoutProcessor), [ApeProcessor](ApeProcessor), [MpegProcessor](MpegProcessor), [OggProcessor](OggProcessor), [TagProcessor](TagProcessor), [MkvProcessor](MkvProcessor), [Mp4Processor](Mp4Processor), and [AsfProcessor](AsfProcessor).
2. `AudioMetadataUtil::extractCovers()` opens the file via TagLib (`TagLib::WavPack::File`) and scans its APEv2 tag (`extractApeV2Covers()`): every binary item whose uppercased key begins with `"COVER ART "` is split at its first NUL byte into a UTF-8 description and raw image bytes.
3. Because APEv2 does not store a MIME type, `AudioMetadataUtil` sniffs the image format with `MimeDetector::detect()`, writes `cover_<idx><ext>` into the temporary directory, and stores the original tag key in `AudioCoverInfo::format_specific`. If no cover art is present, `prepare_extraction()` returns `std::nullopt`.

### Phase 2: Audio recompression

1. **Standalone `.wvc` pass-through**: checks `is_correction_file(input)` (case-insensitive `.wvc` extension). If true, logs at `Debug`, copies input bytes verbatim to `output`, and returns.
2. **Decode setup**: opens the input with `WavpackOpenFileInput(..., OPEN_TAGS | OPEN_WVC, 0)`. `OPEN_WVC` automatically loads a sibling `.wvc` correction file so hybrid lossless WavPack inputs decode to their full lossless audio rather than their lossy base layer.
3. **Encoder configuration**: opens `output` via `chisel::open_file(..., "wb")` and `WavpackOpenFileOutput()`, and initializes `WavpackConfig` from the input's `bytes_per_sample`, `bits_per_sample`, `num_channels`, `sample_rate`, and `channel_mask`:
   - `qmode = 0`, `block_samples = 0`
   - `flags = CONFIG_VERY_HIGH_FLAG | CONFIG_EXTRA_MODE` with `CONFIG_HYBRID_FLAG` cleared (forced lossless)
   - `xmode = 6`
   - Calls `WavpackSetConfiguration(ctx_out, &config, -1)` and `WavpackPackInit(ctx_out)`.
4. **Transcode loop**: unpacks and packs `int32_t` samples in chunks of `65536` samples (`WavpackUnpackSamples()` -> `WavpackPackSamples()`), then calls `WavpackFlushSamples()`.
5. **Metadata copy**: when `options.preserve_metadata` is `true`, iterates `0..WavpackGetNumTagItems(ctx_in)` and copies each tag item via `WavpackAppendTagItem()` and `WavpackWriteTag()`. After closing and checking `ferror()`/`fclose()`, checks `AudioMetadataUtil::foreignId3v2Tags(input)` and prepends any leading ID3v2 tags (plus trailing zero padding) to `output` with `AudioMetadataUtil::writeWithHead()`.

### Phase 3: Cover art reinsertion

1. `finalize_extraction()` delegates to `AudioMetadataUtil::finalizeCoverExtraction()` on Phase 2's kept output (or the original file if Phase 2 did not shrink it).
2. Strips any leading foreign ID3v2 tags (+ zero padding) before `"wvpk"` with `foreignId3v2Tags()`/`writeWithHead()`, removes existing `"COVER ART "` APEv2 items via TagLib (`TagLib::WavPack::File::APETag(true)`), writes each optimized cover back under its saved original APEv2 key (`"<description>\0<image bytes>"`), saves with TagLib, and prepends the foreign ID3v2 tags back verbatim.

## What is preserved

- **Preserved identically**: all decoded `int32_t` PCM samples, sample rate, channel count, channel mask, bit depth, bytes per sample, APEv2 text tags (by default), APEv2 cover art keys and descriptions, and leading foreign ID3v2 tags (including trailing zero padding).
- **May change**: WavPack block compression mode (re-encoded as lossless very-high `xmode 6`), block layout, hybrid `.wv`+`.wvc` pairs (folded into a single lossless `.wv` stream when a sibling `.wvc` is present, which only replaces the `.wv` if the combined lossless file is strictly smaller than the original `.wv`), and embedded cover art image payloads.

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**: Phase 2 copies APEv2 tag items through `libwavpack` and restores leading foreign ID3v2 tags; Phase 3 reinserts optimized cover art into the APEv2 tag.
- **With `--no-meta` (`preserve_metadata = false`)**: Phase 2 skips copying APEv2 tags and skips restoring leading foreign ID3v2 tags. If embedded cover art was extracted in Phase 1, Phase 3 still creates an APEv2 tag (`APETag(true)`) and reinserts the optimized cover images.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`:
  - If either path has the `.wvc` extension, compares raw file bytes for equality.
  - Otherwise decodes both files to `int32_t` PCM via `decode_wavpack_pcm()` (`WavpackOpenFileInput(..., OPEN_TAGS | OPEN_WVC, 0)`, reading `65536`-sample blocks) and compares `sample_rate`, `channels`, `bits_per_sample`, and the full PCM sample vector. Returns `false` on any exception.
- **Phase 3 rebuild check**: `ProcessorExecutor` automatically runs `compare_reextraction()` on the rebuilt file (see [Verification](Verification)).

## Damaged and unusual input

`WavPackProcessor` does not override `is_signed()`.

- **Standalone `.wvc` files**: detected by extension (case-insensitive `.wvc`), logged at `Debug`, and copied unchanged (so Phase 2 discards them as `NoImprovement`).
- **Files `WavpackOpenFileInput()` can't open** (commit [`93ad0e1`](https://github.com/Snesnopic/chisel/commit/93ad0e1)): logged as a `Warning` with libwavpack's reason (`"Damaged WavPack (...), left as is"`) and copied unchanged. Before 2.2.0 they failed with `[ERROR]` (180 errors on the MP4 and ASF fuzzing corpora, files content sniffing took for WavPack, all `"not compatible with this version of WavPack file!"`).
- **Encoder failures** (`WavpackSetConfiguration()`, `WavpackPackInit()`, `WavpackPackSamples()`, `WavpackFlushSamples()`): throw `std::runtime_error`, reported as a Phase 2 error.
- **Tag copy warnings**: individual `WavpackAppendTagItem()` or `WavpackWriteTag()` failures log a `Warning` and continue.

## Design choices

- **`CONFIG_VERY_HIGH_FLAG | CONFIG_EXTRA_MODE` with `xmode = 6`**: selected in commit [`635ea0f`](https://github.com/Snesnopic/chisel/commit/635ea0f) to maximize lossless compression ratio.
- **Merging sibling `.wvc` files via `OPEN_WVC`**: added in commit [`6ecc97a`](https://github.com/Snesnopic/chisel/commit/6ecc97a) because opening a hybrid `.wv` without `OPEN_WVC` silently decoded only its lossy core and discarded correction data.
- **Preserving `channel_mask`**: added in commit [`9fba600`](https://github.com/Snesnopic/chisel/commit/9fba600) after dropping `channel_mask` broke multichannel playback in external players.
- **Cover art extraction and MIME sniffing**: added in commit [`a57c147`](https://github.com/Snesnopic/chisel/commit/a57c147); APEv2 binary cover items store no MIME type, so `AudioMetadataUtil` sniffs the actual image bytes (commit [`28b4158`](https://github.com/Snesnopic/chisel/commit/28b4158)) instead of assuming JPEG.
- **Leading foreign ID3v2 preservation**: `libwavpack` skips ID3v2 tags at the start of a file when reading but does not write them back, and TagLib may drop or rewrite them; `AudioMetadataUtil::foreignId3v2Tags()` saves and restores them verbatim across both Phase 2 and Phase 3 (commits [`020d35d`](https://github.com/Snesnopic/chisel/commit/020d35d), [`f1f1770`](https://github.com/Snesnopic/chisel/commit/f1f1770)).

## Measured results

No measurements are documented for this processor.

## Limitations

- `WavpackConfig` copies `bytes_per_sample`, `bits_per_sample`, `num_channels`, `sample_rate`, and `channel_mask` with `qmode = 0` and integer PCM flags only; it does not forward floating-point (`CONFIG_FLOAT_DATA`), DSD, or RIFF/WAV header/trailer wrapper chunks (`OPEN_WRAPPER`).
- Phase 2 copies tags using `WavpackGetNumTagItems()`/`WavpackAppendTagItem()`, which covers text tag items; binary APEv2 items other than `"COVER ART "` covers reinserted in Phase 3 are not copied by Phase 2.
- A file that opens but fails while decoding is still a Phase 2 error, not a `Warning`.

## Source

- Header: [`libchisel/include/wavpack_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/wavpack_processor.hpp)
- Implementation: [`libchisel/src/processors/wavpack_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/wavpack_processor.cpp)
- Shared cover art and ID3v2 utility: [`libchisel/include/audio_metadata_util.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/audio_metadata_util.hpp), [`libchisel/src/utils/audio_metadata_util.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/audio_metadata_util.cpp)
- External libraries: [dbry/WavPack](https://github.com/dbry/WavPack), [taglib/taglib](https://github.com/taglib/taglib)
