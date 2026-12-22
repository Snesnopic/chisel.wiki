# FlacoutProcessor

`FlacoutProcessor` losslessly recompresses native FLAC (Free Lossless Audio Codec) files using `flacoutcpp`, a FLAC optimizer that searches variable block sizes, windowing functions, and linear predictive coding (LPC) predictors more thoroughly than standard encoders, and extracts embedded cover art so chisel's image processors can shrink it before reinserting it. It handles all native FLAC files, cover art included; the older `libFLAC`-based `FlacProcessor`, unregistered since `FlacoutProcessor` replaced it, was deleted in 2.2.0.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.flac` | `audio/flac`, `audio/x-flac` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `true`

Because both `can_recompress()` and `can_extract_contents()` are `true`, `FlacoutProcessor` runs as a mixed processor in the three-phase [Processing pipeline](Processing-pipeline): Phase 1 extracts embedded pictures, Phase 2 recompresses the FLAC audio stream, and Phase 3 reinserts the optimized pictures on top of Phase 2's output.

## How it works

### Phase 1: Cover art extraction

1. `prepare_extraction()` delegates to `AudioMetadataUtil::prepareCoverExtraction()` (shared with [WavPackProcessor](WavPackProcessor), [ApeProcessor](ApeProcessor), [MpegProcessor](MpegProcessor), [OggProcessor](OggProcessor), [TagProcessor](TagProcessor), [MkvProcessor](MkvProcessor), [Mp4Processor](Mp4Processor), and [AsfProcessor](AsfProcessor)).
2. `AudioMetadataUtil::extractCovers()` opens the file with TagLib (`TagLib::FLAC::File`) and writes every embedded `PICTURE` block to a temporary directory (`flacout-processor` prefix), naming each file `cover_<idx><ext>` using the MIME type detected from the image bytes rather than the tag's declared MIME type.
3. For each picture, it records MIME type, UTF-8 description, picture type, and the stored technical properties (`width`, `height`, `depth`, `colors`) in `AudioExtractionState`. If the file has no embedded pictures, `prepare_extraction()` cleans up the temporary directory and returns `std::nullopt`.
4. Extracted images enter the normal pipeline recursively (see [Containers](Containers)), where processors such as [PngProcessor](PngProcessor) and [ZopfliPngProcessor](ZopfliPngProcessor) optimize them.

### Phase 2: Audio recompression

1. Configures `flacoutcpp::Config`:
   - `copy_metadata = options.preserve_metadata`
   - `verbose = false`
   - When `options.flac_exhaustive` is `true` (`--flac-exhaustive` in `chsl`, `Chisel::exhaustiveFlac(true)` in `libchisel`): sets `exhaustive = true`, `max_candidates = 0`, `precision_rungs = 0`, and `adaptive_windows = false` (matching `flacout`'s standalone `-e` mode: exact bit-cost pricing, full predictor sweep, and non-adaptive window set). When `false` (default), uses `flacoutcpp`'s default estimated search.
   - Connects `cfg.on_message` to chisel's `Logger` (`Warning` for warnings, `Debug` for other messages, recording error text).
   - Sets `cfg.max_threads = 1` outside a worker pool; inside `ThreadPool`, sets `cfg.max_threads = pool->size()` and wires `cfg.parallel_for` to `pool->parallel_for()` so `flacoutcpp` shares chisel's thread pool instead of spawning one thread per CPU core per file.
2. Calls `flacoutcpp::optimise(input, output, cfg)`, which takes 1 to 8 channels and 4 to 32 bits per sample. Before finishing, it decodes its own output and compares the audio with the input's.
3. If `flacoutcpp::optimise()` returns `false`, runs `input_problem(input)` via `libFLAC` with MD5 checking enabled to distinguish damaged inputs (logged as `Warning` and copied unchanged) from genuine encoder failures (logged as `Error` and thrown as `std::runtime_error`).

### Phase 3: Cover art reinsertion

1. `finalize_extraction()` delegates to `AudioMetadataUtil::finalizeCoverExtraction()` operating on Phase 2's kept output (or the untouched original if Phase 2 did not shrink the file).
2. Copies the file to a temporary path. If the file starts with foreign leading ID3v2 tags (plus any trailing zero padding) before the `"fLaC"` signature, strips them with `AudioMetadataUtil::foreignId3v2Tags()` and `writeWithHead()` so `libFLAC` can edit metadata cleanly, and prepends them back verbatim afterward.
3. Calls `rebuildFlacPictures()` using `libFLAC`'s `FLAC__Metadata_Chain` (rather than TagLib, which would re-render and sort Vorbis comments):
   - Updates existing `PICTURE` blocks in place with the optimized image bytes and recomputed `width`, `height`, `depth`, and `colors` (parsed from PNG via `libpng`, JPEG via `libjpeg`, or WebP via `libwebp`; stored values are kept if the image format is unsupported).
   - If Phase 2 stripped `PICTURE` blocks (under `--no-meta`), creates new `FLAC__METADATA_TYPE_PICTURE` blocks and appends them after the last metadata block.
   - Writes the chain with `FLAC__metadata_chain_write(chain, false, false)` (without adding padding) so the file shrinks by the full image savings.

## What is preserved

- **Preserved identically**: all decoded PCM samples, sample rate, channel count, and bit depth; Vorbis comment order and bytes (untouched by Phase 3 because `libFLAC` edits only `PICTURE` blocks); embedded picture MIME types, descriptions, and picture types; leading foreign ID3v2 tags and any zero padding following them (kept by `flacoutcpp` during recompression and restored around Phase 3 cover edits).
- **May change**: FLAC frame sizes, LPC predictors, apodization windows, residual coding, and `PICTURE` block payloads and technical dimension/depth/color fields (updated to match the optimized cover images).

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**: `cfg.copy_metadata` is `true`, so `flacoutcpp` keeps metadata blocks and leading ID3v2 tags. Phase 3 updates `PICTURE` blocks in place.
- **With `--no-meta` (`preserve_metadata = false`)**: `cfg.copy_metadata` is `false`, so `flacoutcpp` drops metadata blocks (such as Vorbis comments, seek tables, cuesheets, and `PICTURE` blocks). If the file had embedded cover art extracted in Phase 1, Phase 3 appends the optimized `PICTURE` blocks back after the last metadata block.

## Verification

- `raw_equal(a, b)`: used by `ProcessorExecutor` unless `--no-verify-checksums` is given (see [Verification](Verification)). Strips any leading foreign ID3v2 tags and trailing zero padding into a temporary file via `AudioMetadataUtil::foreignId3v2Tags()` and `writeWithHead()` (because `libFLAC` does not skip zero padding after ID3v2 tags), decodes both streams to `int32_t` PCM using `decode_flac_pcm()` (in `flacout_processor.cpp`), and compares sample rate, channel count, bits per sample, and every PCM sample.
- **Phase 3 rebuild check**: `checks_own_rebuild()` is `false`, so `ProcessorExecutor` automatically runs `compare_reextraction()` on the rebuilt file to verify that every reinserted cover image reads back with identical size, CRC32, and FNV-1a hash.

## Damaged and unusual input

`FlacoutProcessor` does not override `is_signed()`.

When `flacoutcpp::optimise()` fails, `input_problem()` skips any leading foreign ID3v2 tags and zero padding and decodes the input with `libFLAC` (`FLAC__stream_decoder_set_md5_checking(dec, true)`). If any of the following conditions is found, `FlacoutProcessor` logs a `Warning` (`"<reason>, left as is: <path>"`) and copies the input unchanged (see [Damaged and skipped files](Damaged-and-skipped-files)):

- A frame whose channel count or bit depth disagrees with `STREAMINFO`, or with more samples than its maximum block size.
- A `libFLAC` decoder error status or decoding stopping before end of stream.
- `STREAMINFO` declaring `0` total samples (`"No sample count in STREAMINFO"`).
- Decoded sample count differing from `STREAMINFO`'s `total_samples`.
- Decoded audio failing the MD5 checksum stored in `STREAMINFO` (when an MD5 is set).

If `input_problem()` finds no fault in the input, `FlacoutProcessor` logs an `Error` with `flacoutcpp`'s last error message and throws `std::runtime_error`.

## Design choices

- **Replacing `libFLAC` encoding with `flacoutcpp`**: `FlacoutProcessor` replaced `FlacProcessor` in `processor_registry.cpp` (commit [`6810478`](https://github.com/Snesnopic/chisel/commit/6810478)) while keeping `decode_flac_pcm()` in `flac_processor.cpp` to avoid duplicating the PCM decode loop, and later restored cover art extraction through `AudioMetadataUtil` (commit [`d0ce064`](https://github.com/Snesnopic/chisel/commit/d0ce064)). `FlacProcessor`, unregistered since then, was deleted in 2.2.0 and `decode_flac_pcm()` moved into `flacout_processor.cpp` (commit [`153fc17`](https://github.com/Snesnopic/chisel/commit/153fc17)).
- **Default estimated search vs `--flac-exhaustive`**: default mode uses `flacoutcpp`'s fast estimated search; `--flac-exhaustive` enables exact pricing and the full predictor/window sweep (`exhaustive = true`, `max_candidates = 0`, `precision_rungs = 0`, `adaptive_windows = false`) for small additional savings at many times the runtime (commit [`ca2ab36`](https://github.com/Snesnopic/chisel/commit/ca2ab36)).
- **Pool-integrated threading**: wiring `cfg.parallel_for` and `cfg.max_threads` to `ThreadPool` prevents `flacoutcpp` from oversubscribing cores when multiple files run concurrently and respects `--threads` (commit [`d7aab98`](https://github.com/Snesnopic/chisel/commit/d7aab98)).
- **`libFLAC` metadata chain for cover reinsertion**: Phase 3 edits `PICTURE` blocks through `libFLAC` rather than TagLib because TagLib re-renders Vorbis comments sorted by key (commit [`13fe2e7`](https://github.com/Snesnopic/chisel/commit/13fe2e7)).
- **Foreign ID3v2 preservation**: FLAC does not define ID3v2 tags, though decoders skip them; `flacoutcpp` preserves leading ID3v2 tags itself (commit [`c5cdb8c`](https://github.com/Snesnopic/chisel/commit/c5cdb8c)), while `AudioMetadataUtil::foreignId3v2Tags()` preserves them plus any zero padding across Phase 3 cover edits and lets `libFLAC` decode/verify such files cleanly (commits [`020d35d`](https://github.com/Snesnopic/chisel/commit/020d35d), [`f1f1770`](https://github.com/Snesnopic/chisel/commit/f1f1770)).
- **More than two channels and 25-32 bits** (flacoutcpp [`7ec5c15`](https://github.com/Snesnopic/flacoutcpp/commit/7ec5c15), commit [`fac9e59`](https://github.com/Snesnopic/chisel/commit/fac9e59)): 2.2.0 crashed on files of 3 to 8 channels or wrote wrong audio for some, and rewrote 32-bit stereo files with wrong samples. flacoutcpp now handles up to 8 channels, computes side channels and predictions in 64 bits above 24 bits, and keeps residuals within the 32 bits RFC 9639 allows.
- **Old decoders** (flacoutcpp [`6fc68a8`](https://github.com/Snesnopic/flacoutcpp/commit/6fc68a8), commit [`5e432bc`](https://github.com/Snesnopic/chisel/commit/5e432bc)): a partition whose residuals are all zero was written as an escape with a raw width of 0 bits, which libFLAC before 1.4.0 refuses. The width is now at least 1. Files that 2.1.0 and 2.2.0 already wrote stay as they are: the repaired file would be slightly larger, and chisel keeps only smaller ones.

## Measured results

From maintainer measurements:

- **1-second FLAC clip**: default mode produced `20,061` bytes in `0.1 s`; `--flac-exhaustive` produced `19,981` bytes in `9.4 s` (identical decoded audio).
- **Two 3-second clips (16-bit and 24-bit, CPU user time)**:
  - Default mode: `0.21 s` (16-bit) and `0.22 s` (24-bit).
  - `--flac-exhaustive`: `-0.73%` in `170 s` (16-bit) and `-0.64%` in `219 s` (24-bit) relative to default mode.
- **CPU cost profile (`flacoutcpp` 1.5.0, 4 threads)**: default mode takes about `3.3 s` of CPU time per minute of audio; `--flac-exhaustive` takes about `60–73 s` of CPU time per second of audio.
- **IETF FLAC test files** (78 files): every rewritten file decodes to its source's audio with both `flac` and ffmpeg. With flac 1.3.4, 16 outputs didn't decode before [`5e432bc`](https://github.com/Snesnopic/chisel/commit/5e432bc) and all do since, for 0.007% more bytes.

## Limitations

- Does not handle Ogg-encapsulated FLAC streams (`.oga`/`.ogg`); those are handled by [OggProcessor](OggProcessor).
- Inputs with `total_samples == 0` in `STREAMINFO` (unknown stream length) are refused by `flacoutcpp` and left unchanged with a `Warning`.
- Cover picture dimension/depth/color fields (`computeImageProps`) are recomputed only for PNG, JPEG, and WebP images; other embedded image types keep their previously stored values.

## Source

- Header: [`libchisel/include/flacout_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/flacout_processor.hpp)
- Implementation: [`libchisel/src/processors/flacout_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/flacout_processor.cpp)
- Shared cover art and ID3v2 utility: [`libchisel/include/audio_metadata_util.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/audio_metadata_util.hpp), [`libchisel/src/utils/audio_metadata_util.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/audio_metadata_util.cpp)
- External libraries: [Snesnopic/flacoutcpp](https://github.com/Snesnopic/flacoutcpp), [xiph/flac](https://github.com/xiph/flac), [taglib/taglib](https://github.com/taglib/taglib)
