# MpegProcessor

`MpegProcessor` losslessly repacks MP3 (MPEG Audio Layer III) files using `mp3packercpp` — re-packing bit reservoirs into tighter variable-bitrate frames and re-coding Huffman data and scalefactors without decoding or re-quantizing the audio — and extracts embedded ID3v2 cover art for optimization by chisel's image processors.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.mp3` | `audio/mpeg` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `true`

As a mixed processor, `MpegProcessor` runs across all three phases of the [Processing pipeline](Processing-pipeline): Phase 1 extracts ID3v2 cover art, Phase 2 repacks Layer III frames (and strips text tags under `--no-meta`), and Phase 3 reinserts the optimized cover art on top of Phase 2's output.

## How it works

### Phase 1: Cover art extraction

1. `prepare_extraction()` creates a temporary directory (`mp3-processor` prefix) and calls `AudioMetadataUtil::extractCovers()` directly (sharing `AudioMetadataUtil` with [FlacoutProcessor](FlacoutProcessor), [WavPackProcessor](WavPackProcessor), [ApeProcessor](ApeProcessor), [OggProcessor](OggProcessor), [TagProcessor](TagProcessor), [MkvProcessor](MkvProcessor), [Mp4Processor](Mp4Processor), and [AsfProcessor](AsfProcessor)).
2. `AudioMetadataUtil` opens the file with TagLib (`TagLib::MPEG::File`) and extracts every `APIC` frame from its ID3v2 tag (`extractId3v2Covers()`), writing `cover_<idx><ext>` using the MIME type sniffed from the image bytes and storing the frame's MIME type, UTF-8 description, picture type, and original text encoding (`TagLib::String::Type`) in `AudioExtractionState`.
3. If no embedded cover art is found, logs `"No embedded cover art found."` at `Info`, cleans up the temporary directory, and returns `std::nullopt`.

### Phase 2: Frame repacking

1. **MPEG layer check (`mpeg_layer::audio_layer()`)**: skips any leading ID3v2 tag (including a 10-byte footer if header flag `0x10` is set), reads up to 64 KiB (`65536` bytes), and scans for two consecutive valid MPEG-1/2/2.5 frame headers of the same layer (free-format bitrates with bitrate index `0` are not recognized).
   - If the stream is Layer I (MP1) or Layer II (MP2): logs at `Debug`, copies `input` to `output` unchanged, strips text tags via `AudioMetadataUtil::removeTextTags(output)` if `!options.preserve_metadata`, and returns.
2. **Frame check (`scan_frames()`)**: walks all frames with `mp3packer::Mp3Reader`. If no frame is found, logs a `Warning` (`"Damaged MP3 (no audio frames), left as is"`) and copies `input` to `output` unchanged. If the last frame's computed end offset does not equal `reader.data().size() - reader.get_end_junk().size()` (indicating a cut-off final frame or unparsed trailing bytes), logs a `Warning` (`"Last frame cut off, left as is"`) and copies `input` to `output` unchanged, returning immediately.
3. **MP3 repacking**: invokes `mp3packer::Packer` (`Snesnopic/mp3packercpp`) with:
   - `recompress_huffman = true`
   - `keep_crc = true`
   - `preserve_xing = true`
   - `packer.process(input, output)`
4. **Metadata stripping (`--no-meta`)**: if `!options.preserve_metadata`, calls `AudioMetadataUtil::removeTextTags(output)` (shared with [OggProcessor](OggProcessor)'s Opus path).

### Phase 3: Cover art reinsertion

1. `finalize_extraction()` copies Phase 2's kept output (or the original file if Phase 2 did not shrink it) to a temporary `.mp3` path and calls `AudioMetadataUtil::rebuildCovers()`.
2. `rebuildCovers()` opens the file with `TagLib::MPEG::File`, removes existing `APIC` frames, and re-adds each optimized cover preserving its original text encoding, MIME type, description, and picture type.
3. Saves only the ID3v2 tag (`TagLib::MPEG::File::ID3v2`) with `TagLib::File::StripNone`, `TagLib::File::DoNotDuplicate`, and the original ID3v2 version (`v4` for 2.4, `v3` for 2.3 and 2.2), leaving any ID3v1 and APE tags untouched.

## What is preserved

- **Preserved identically**: decoded PCM audio (every MP3 spectral coefficient is preserved without re-encoding), frame CRC16 checksums (`keep_crc = true`), the Xing/Info VBR header frame (`preserve_xing = true`, with updated LAME music length and tag checksums), non-audio tags around the stream (ID3v2 version, ID3v1, and APE tags by default), and `APIC` frame metadata (text encoding, MIME type, description, picture type).
- **May change**: per-frame bitrates (CBR files may become VBR), bit-reservoir layout, Huffman tables, scalefactor encoding, and embedded cover art image payloads. ID3v2.2 tags are upgraded to ID3v2.3 if covers are reinserted (because TagLib only writes ID3v2.3 and ID3v2.4).

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**: `mp3packercpp` passes surrounding ID3v2, ID3v1, and APE tags through unchanged; Phase 3 updates only `APIC` frames while keeping the ID3v2 version and leaving ID3v1/APE tags untouched.
- **With `--no-meta` (`preserve_metadata = false`)**: after repacking (or copying Layer I/II files), `AudioMetadataUtil::removeTextTags()` removes all non-`APIC` frames from the ID3v2 tag, plus any ID3v1 and APE tags.
  - If `APIC` frames remain, saves only the ID3v2 tag (keeping its 2.3/2.4 version) with `StripOthers` and `DoNotDuplicate` so cover art is preserved.
  - If no `APIC` frames remain and any tag is present, strips all tags via `mpeg.strip(TagLib::MPEG::File::AllTags)`.
  - Files skipped early by `scan_frames()` are copied unchanged without running `removeTextTags()`.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: decodes both files to PCM with `mp3packer::decode_pcm()` and compares `channels`, `sample_rate`, and `samples`. On a decode exception, logs a `Warning` and returns `false`.
- **Phase 3 rebuild check**: `ProcessorExecutor` automatically runs `compare_reextraction()` on the rebuilt file (see [Verification](Verification)).

## Damaged and unusual input

- **Digitally signed (`is_signed()`)**: calls `c2pa::id3_has_manifest(file_path)` ([`libchisel/src/utils/c2pa_manifest.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/c2pa_manifest.cpp)), which reads a leading `"ID3"` header's syncsafe tag size and scans the tag bytes for `"application/c2pa"` or `"application/x-c2pa-manifest-store"` (C2PA manifest store inside an ID3v2 `GEOB` frame). Skipped in Phase 1 with `SkipReason::Signed` unless `--break-signatures` is passed (see [Damaged and skipped files](Damaged-and-skipped-files)).
- **MPEG Layer I and Layer II (`audio/mpeg`)**: detected by `mpeg_layer::audio_layer()`, logged at `Debug`, and copied unchanged (with text tags still stripped if `--no-meta` is set).
- **Truncated last frame**: detected by `scan_frames()`, logged as a `Warning`, and copied unchanged because repacking a truncated final frame would turn it into a complete frame that plays longer than the original.
- **No MPEG audio frames** (commit [`93ad0e1`](https://github.com/Snesnopic/chisel/commit/93ad0e1)): detected by `scan_frames()`, logged as a `Warning` and copied unchanged. Content sniffing takes a file starting with `ID3` for MP3 whatever follows, so this covers other formats behind a tag too: five fuzzed Matroska files starting with `ID3` came here. Before 2.2.0 `mp3packercpp` threw `"No valid MP3 frames found!"` and the file failed with `[ERROR] Pipeline failed` (about 230 errors on the MP3, MP4 and ASF fuzzing corpora).
- **Other `mp3packercpp` or tag-removal failures**: caught and rethrown as `std::runtime_error` (Phase 2 error).

## Design choices

- **`mp3packercpp` replacing OCaml `mp3packer`**: the C++ port (`Snesnopic/mp3packercpp`) replaced the original OCaml `mp3packer` submodule in commit [`efae848`](https://github.com/Snesnopic/chisel/commit/efae848), removing the OCaml/opam runtime and enabling uniform cross-platform static builds. Subsequent updates added correct LAME music length and tag checksums (commit [`5104c23`](https://github.com/Snesnopic/chisel/commit/5104c23)) and optimal frame sizing and scalefactor re-coding for MPEG-1 and MPEG-2/2.5 (commit [`7b66b01`](https://github.com/Snesnopic/chisel/commit/7b66b01)).
- **Keeping CRCs and Xing frames**: `keep_crc = true` and `preserve_xing = true` were enabled in commit [`e4d6348`](https://github.com/Snesnopic/chisel/commit/e4d6348) to preserve frame error-detection bits and the original Xing/Info header frame.
- **Skipping Layer I/II and cut-off last frames**: `mp3packercpp` only repacks Layer III frames (commit [`4c62a17`](https://github.com/Snesnopic/chisel/commit/4c62a17)), and repacking a file whose final frame is truncated alters decoded duration in players (commit [`935b25e`](https://github.com/Snesnopic/chisel/commit/935b25e)).
- **Preserving cover art under `--no-meta`**: `removeTextTags()` keeps `APIC` frames while dropping text frames, ID3v1, and APE tags so `--no-meta` matches chisel's behavior on other audio formats (commit [`6fd1948`](https://github.com/Snesnopic/chisel/commit/6fd1948)).
- **PCM verification**: `raw_equal()` decodes through `mp3packer::decode_pcm()` (commit [`d66373e`](https://github.com/Snesnopic/chisel/commit/d66373e)) to verify bit-identical audio output.

## Measured results

No measurements are documented for this processor.

## Limitations

- Only recompresses MPEG Audio Layer III (MP3); Layer I (MP1) and Layer II (MP2) streams are left untouched (aside from optional `--no-meta` tag stripping and cover art optimization).
- Leaves MP3 files with a cut-off final frame untouched.
- Free-format MPEG bitrates (bitrate index `0`) are not recognized by `mpeg_layer::parse_header()`.
- Because TagLib writes only ID3v2.3 and ID3v2.4, rewriting covers or stripping text tags from an ID3v2.2 file upgrades its ID3v2 header to 2.3.

## Source

- Header: [`libchisel/include/mpeg_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/mpeg_processor.hpp)
- Implementation: [`libchisel/src/processors/mpeg_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/mpeg_processor.cpp)
- Shared cover art and tag utility: [`libchisel/include/audio_metadata_util.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/audio_metadata_util.hpp), [`libchisel/src/utils/audio_metadata_util.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/audio_metadata_util.cpp)
- C2PA manifest detector: [`libchisel/include/c2pa_manifest.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/c2pa_manifest.hpp), [`libchisel/src/utils/c2pa_manifest.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/c2pa_manifest.cpp)
- External libraries: [Snesnopic/mp3packercpp](https://github.com/Snesnopic/mp3packercpp), [taglib/taglib](https://github.com/taglib/taglib)
