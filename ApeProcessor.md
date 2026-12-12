# ApeProcessor

`ApeProcessor` losslessly recompresses Monkey's Audio (`.ape`) files at `MACLib`'s maximum compression preset (`APE_COMPRESSION_LEVEL_INSANE`) and extracts embedded APEv2 cover art so chisel's image processors can shrink it before reinserting it.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.ape` | `audio/ape`, `audio/x-ape` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `true`

As a mixed processor, `ApeProcessor` runs across all three phases of the [Processing pipeline](Processing-pipeline): Phase 1 extracts cover art, Phase 2 recompresses the audio stream, and Phase 3 reinserts the optimized cover art on top of Phase 2's output.

## How it works

### Phase 1: Cover art extraction

1. `prepare_extraction()` delegates to `AudioMetadataUtil::prepareCoverExtraction()` (`ape-processor` prefix), shared with [FlacoutProcessor](FlacoutProcessor), [WavPackProcessor](WavPackProcessor), [MpegProcessor](MpegProcessor), [OggProcessor](OggProcessor), [TagProcessor](TagProcessor), [MkvProcessor](MkvProcessor), [Mp4Processor](Mp4Processor), and [AsfProcessor](AsfProcessor).
2. `AudioMetadataUtil::extractCovers()` opens the file with TagLib (`TagLib::APE::File`) and extracts every binary APEv2 item whose uppercased key starts with `"COVER ART "`, splitting at the first NUL byte into UTF-8 description and image payload, sniffing the image format with `MimeDetector::detect()`, and storing the original APEv2 key in `AudioCoverInfo::format_specific`. If no covers are found, `prepare_extraction()` returns `std::nullopt`.

### Phase 2: Audio recompression

1. **Decoder setup**: converts the input path via `APE::CAPECharacterHelper::GetUTFNFromANSI()` and opens it with `CreateIAPEDecompress(..., &err, true, true, false)` (full header analysis and CRC verification enabled).
2. **Stream parameters**: queries `sample_rate`, `channels`, `bits_per_sample`, and `total_frames` (`APE_INFO_TOTAL_BLOCKS`), throwing `std::runtime_error` if any of `channels`, `sample_rate`, or `bits_per_sample` is zero. Computes `bytes_per_sample = bits_per_sample / 8` and `block_align = channels * bytes_per_sample`.
3. **Encoder setup**: populates `APE::WAVEFORMATEX` with `WAVE_FORMAT_PCM`, creates an `APE::IAPECompress` instance, and calls `pCompress->Start(output.wstring().c_str(), &wfeAudioFormat, false, maxAudioBytes, APE_COMPRESSION_LEVEL_INSANE, nullptr, 0)` (non-float PCM, no embedded WAV header or terminating data).
4. **Transcode loop**: decodes and encodes in chunks of `16384` frames (`GetData()` -> `AddData()`) until `total_frames` have been processed, then calls `pCompress->Finish(nullptr, 0, 0)`.
5. **Metadata copy**: when `options.preserve_metadata` is `true`:
   - Calls `copy_apetag(input, output)` using `APE::CAPETag` (`SetIgnoreReadOnly(true)`), iterating every tag field and writing non-empty binary fields (`TAG_FIELD_FLAG_DATA_TYPE_BINARY`) with `SetFieldBinary()` and text fields with `SetFieldString()`.
   - Checks `AudioMetadataUtil::foreignId3v2Tags(input)` and prepends any leading ID3v2 tags (plus trailing zero padding) before `"MAC "` onto `output` with `AudioMetadataUtil::writeWithHead()`.

### Phase 3: Cover art reinsertion

1. `finalize_extraction()` delegates to `AudioMetadataUtil::finalizeCoverExtraction()` on Phase 2's kept output (or the original file if Phase 2 did not shrink it).
2. Strips any leading foreign ID3v2 tags (+ zero padding) before `"MAC "`, removes existing `"COVER ART "` items from the APEv2 tag via TagLib (`TagLib::APE::File::APETag(true)`), writes each optimized cover back under its saved original key (`"<description>\0<image bytes>"`), saves the tag, and restores the leading foreign ID3v2 tags verbatim.

## What is preserved

- **Preserved identically**: all decoded integer PCM samples, sample rate, channel count, bit depth, APEv2 text and binary tag fields (by default), APEv2 cover art keys and descriptions, and leading foreign ID3v2 tags with trailing zero padding.
- **May change**: APE compression level (always encoded at `APE_COMPRESSION_LEVEL_INSANE`), frame compression layout, any original embedded WAV header/terminating chunks stored inside the APE container (not forwarded to `Start()`/`Finish()`), and embedded cover art image payloads.

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**: Phase 2 copies all APEv2 tag fields via `CAPETag` and preserves leading foreign ID3v2 tags; Phase 3 reinserts optimized cover art.
- **With `--no-meta` (`preserve_metadata = false`)**: Phase 2 skips `copy_apetag()` and skips restoring leading foreign ID3v2 tags. If cover art was extracted in Phase 1, Phase 3 still creates an APEv2 tag (`APETag(true)`) and reinserts the optimized cover images.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: decodes both files via `decode_ape_pcm()`, which:
  1. Wraps each path in `ApeExtensionGuard`: because `CreateIAPEDecompress()` refuses paths whose extension is not `.ape`, `.mac`, or `.apl` (failing on the executor's `.tmp` outputs), `ApeExtensionGuard` creates a temporary `.ape` hard link (in the temp directory, falling back to the file's directory, then to a copy) and removes it on scope exit.
  2. Opens the file with `CreateIAPEDecompress(..., &err, true, true, false)` (full header analysis and CRC verification enabled).
  3. Decodes in `16384`-frame blocks and unpacks `16`-bit, packed 3-byte little-endian `24`-bit (sign-extended to `int32_t`), or `32`-bit samples into `std::vector<int32_t>`. Any other bit depth throws `"Unsupported bit depth in APE"`.
  4. Compares `sample_rate`, `channels`, `bits_per_sample`, and the full PCM sample vector. On any exception, logs an `Error` and returns `false`.
- **Phase 3 rebuild check**: `ProcessorExecutor` automatically runs `compare_reextraction()` on the rebuilt file (see [Verification](Verification)).

## Damaged and unusual input

`ApeProcessor` does not override `is_signed()`.

- **Corrupt, truncated, or invalid APE files**: `CreateIAPEDecompress()` failures other than the header errors below, invalid parameters (`channels == 0 || sample_rate == 0 || bits_per_sample == 0`), `GetData()`, `Start()`, `AddData()`, or `Finish()` failures throw `std::runtime_error`, causing Phase 2 to report an error rather than a `Warning` skip.
- **Non-`.ape` input path in Phase 2**: unlike `decode_ape_pcm()`, `recompress()` passes `input` directly to `CreateIAPEDecompress()` without `ApeExtensionGuard`, so an APE file matched by MIME type under a non-`.ape`/`.mac`/`.apl` extension will fail to open in `MACLib`.
- **Tag copy failure**: `copy_apetag()` catches exceptions, logs a `Warning`, and lets `recompress()` continue (logging `"APEv2 metadata copy skipped or failed"` at `Debug`).
- **Header MACLib can't read**: `CreateIAPEDecompress()` failing with `ERROR_IO_READ`, `ERROR_INVALID_INPUT_FILE` or `ERROR_INPUT_FILE_TOO_SMALL` is logged as a `Warning` (`"Damaged APE (MACLib error N), left as is"`) and the file copied unchanged (commit [`e2eded6`](https://github.com/Snesnopic/chisel/commit/e2eded6)); other errors still throw. MACLib [`c37ee32`](https://github.com/Snesnopic/MACLib/commit/c37ee32) rejects an old-format header whose frame count doesn't fit an `int`, which made it try to allocate a 2^64-byte seek table.

## Design choices

- **First-party `MACLib` fork (`Snesnopic/MACLib`)**: maintained as a fork to fix portability and build issues across chisel's target platforms (commits [`fcad9c9`](https://github.com/Snesnopic/chisel/commit/fcad9c9), [`5e4b54a`](https://github.com/Snesnopic/chisel/commit/5e4b54a)).
- **`ApeExtensionGuard` in `decode_ape_pcm()`**: `MACLib` requires a `.ape`, `.mac`, or `.apl` filename extension to instantiate a decoder; using a temporary hard link avoids copying large APE files during `--verify-checksums` verification on the executor's `.tmp` files.
- **24-bit packed sample unpacking in `raw_equal()`**: `MACLib` returns 24-bit audio as packed 3-byte samples rather than 4-byte-aligned `int32_t` values; unpacking 3 bytes at a time with sign extension fixed `raw_equal()` failures on 24-bit APE files (commit [`22ce7a8`](https://github.com/Snesnopic/chisel/commit/22ce7a8)).
- **Leading foreign ID3v2 preservation**: `MACLib` skips leading ID3v2 tags on decode without writing them back; `AudioMetadataUtil::foreignId3v2Tags()` preserves them (plus trailing zero padding) across both Phase 2 and Phase 3 (commits [`020d35d`](https://github.com/Snesnopic/chisel/commit/020d35d), [`f1f1770`](https://github.com/Snesnopic/chisel/commit/f1f1770)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Always encodes as integer `WAVE_FORMAT_PCM` (`bFloat = false`) without preserving original embedded WAV header or terminating chunks.
- `raw_equal()` only supports `16`-, `24`-, and `32`-bit APE files; other bit depths (such as 8-bit) cause `raw_equal()` to fail with `"Unsupported bit depth in APE"`.
- `recompress()` does not use `ApeExtensionGuard`, so APE files with non-standard extensions (other than `.ape`, `.mac`, `.apl`) fail to open in `MACLib`.
- Damaged inputs throw `std::runtime_error` (Phase 2 error) rather than being left unchanged with a `Warning`.

## Source

- Header: [`libchisel/include/ape_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/ape_processor.hpp)
- Implementation: [`libchisel/src/processors/ape_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/ape_processor.cpp)
- Shared cover art and ID3v2 utility: [`libchisel/include/audio_metadata_util.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/audio_metadata_util.hpp), [`libchisel/src/utils/audio_metadata_util.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/audio_metadata_util.cpp)
- External libraries: [Snesnopic/MACLib](https://github.com/Snesnopic/MACLib), [taglib/taglib](https://github.com/taglib/taglib)
