# OggProcessor

`OggProcessor` losslessly recompresses Ogg containers according to the codec(s) they carry — re-deriving Theora video Huffman tables with `rehuff_theora`, optimizing single-stream Vorbis audio with `OptiVorbis`, re-encoding Ogg FLAC audio with `libFLAC`, and optionally stripping Opus text comments — and extracts embedded cover art from Vorbis, Opus, Speex, and Ogg FLAC streams for optimization by chisel's image processors.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.ogg`, `.opus`, `.oga`, `.ogv`, `.ogx` | `audio/ogg`, `audio/vorbis`, `audio/opus`, `audio/oga`, `video/ogg` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `true`
- **Detection note**: `video/ogg` is declared for completeness; `qadmimes` maps every `"OggS"` file (including `.ogv` video) to `audio/ogg`.

As a mixed processor, `OggProcessor` runs across all three phases of the [Processing pipeline](Processing-pipeline): Phase 1 extracts cover art, Phase 2 recompresses the Ogg stream (or strips comments on Opus), and Phase 3 reinserts the optimized cover art on top of Phase 2's output.

## How it works

### Phase 1: Cover art extraction

1. `prepare_extraction()` delegates to `AudioMetadataUtil::prepareCoverExtraction()` (`ogg-processor` prefix), shared with [FlacoutProcessor](FlacoutProcessor), [WavPackProcessor](WavPackProcessor), [ApeProcessor](ApeProcessor), [MpegProcessor](MpegProcessor), [TagProcessor](TagProcessor), [MkvProcessor](MkvProcessor), [Mp4Processor](Mp4Processor), and [AsfProcessor](AsfProcessor).
2. `AudioMetadataUtil::extractCovers()` opens the file with TagLib and extracts embedded images from:
   - **Ogg Vorbis** (`TagLib::Ogg::Vorbis::File`), **Ogg Opus** (`TagLib::Ogg::Opus::File`), and **Ogg Speex** (`TagLib::Ogg::Speex::File`): reads all pictures from the Xiph comment header (`METADATA_BLOCK_PICTURE` and `COVERART`).
   - **Ogg FLAC** (`TagLib::Ogg::FLAC::File`): reads native FLAC `PICTURE` header packets first (`extractOggFlacPictureBlocks()`, tagged with `OggFlacPictureBlock` in `format_specific`), then any pictures stored in the `VORBIS_COMMENT` Xiph comment packet.
3. Writes each image as `cover_<idx><ext>` (extension from content MIME sniffing) and records MIME type, description, picture type, and stored dimensions/depth/colors. Returns `std::nullopt` if no covers are found.

### Phase 2: Stream dispatch and recompression

`recompress()` first runs `scan_ogg_codecs()`, which reads up to 64 contiguous beginning-of-stream (BOS, header flag `0x02`) Ogg version `0` pages at the head of the file and identifies every logical stream's signature: `\x01vorbis`, `OpusHead`, `\x80theora`, `\x7fFLAC`, `fishead` (Skeleton), or unknown. It then dispatches in strict priority order:

1. **Theora (`codecs.theora`)**:
   - Checked before Vorbis because Ogg video files commonly multiplex Theora video with Vorbis audio (and Skeleton).
   - Calls `rehuff_theora::recompress(f_in, f_out, rehuff_theora::Options{})` (`Snesnopic/rehuff_theora`), which re-derives optimal Huffman tables for the Theora video stream(s) and copies every other logical stream untouched, page for page.
   - Throws `std::runtime_error` on write errors or any non-`ok` status.
2. **Vorbis (`codecs.vorbis`)**:
   - Checks `is_chained()` (a BOS page appearing after a non-BOS page). Chained Ogg files are logged at `Debug` and copied unchanged.
   - Checks `codecs.streams != 1`. Multiplexed non-Theora Ogg files carrying Vorbis log a `Warning` and are copied unchanged because `OptiVorbis` would discard all non-Vorbis streams.
   - When built with `ENABLE_OPTIVORBIS=ON` (`HAVE_OPTIVORBIS`), calls the Rust FFI bridge `chisel_optimize_vorbis()` ([`libchisel/rust_bridge/src/lib.rs`](https://github.com/Snesnopic/chisel/blob/development/libchisel/rust_bridge/src/lib.rs)), wrapped in `std::panic::catch_unwind`, which runs `OptiVorbis` (`OggToOgg`) with:
     - `randomize_stream_serials = false` and `first_stream_serial_offset` set to the input's first-page 32-bit little-endian serial number (bytes 14–17);
     - `vendor_string_action = VorbisVendorStringAction::Copy`;
     - `comment_fields_action = Copy` if `options.preserve_metadata` is `true`, or `Delete` if `false`.
   - The bridge maps `OptiVorbis`'s `RemuxError` to a return code: `-6` for a damaged input (an Ogg read error other than an I/O one, a Vorbis optimizer error, no Vorbis stream), `-7` for a valid feature `OptiVorbis` can't rewrite (an unsupported floor type or Vorbis version, grouped streams), `-5` for I/O errors (a page cut short counts as damage, since it reads as an unexpected end of file). On `-6` the file is logged as a `Warning` (`"Damaged Ogg Vorbis, left as is"`), on `-7` as `Info`, and copied unchanged (since 2.2.0, commit [`857db6f`](https://github.com/Snesnopic/chisel/commit/857db6f)); any other non-zero code throws `std::runtime_error`.
3. **Opus (`codecs.opus`)**:
   - Copies the file unchanged (no Opus audio recompressor).
   - If `!options.preserve_metadata`, `codecs.streams == 1`, and `!is_chained()`, calls `AudioMetadataUtil::removeTextTags(output)` (shared with [MpegProcessor](MpegProcessor)), which invokes TagLib `Ogg::Opus::File::tag()->removeAllFields()` — stripping text comment fields while keeping the vendor string and pictures.
4. **Other non-FLAC codecs (`!codecs.flac`, including Speex or unrecognized streams)**:
   - Logs at `Debug` and copies the file unchanged.
5. **Ogg FLAC (`codecs.flac`)**:
   - If `is_chained()`, logs at `Debug` and copies unchanged (`libFLAC` decodes only the first link).
   - Reads existing header metadata packets (all blocks except `STREAMINFO`, supporting both current and pre-1.1.1 Ogg FLAC mappings) via `AudioMetadataUtil::oggFlacMetadata()`. If unreadable, logs a `Warning` and copies unchanged.
   - Filters blocks: when `preserve_metadata` is `true`, drops `PADDING` and `SEEKTABLE`; when `false`, keeps only `PICTURE` blocks. Stable-partitions `VORBIS_COMMENT` first.
   - Transcodes via `libFLAC` (`FLAC__stream_decoder_init_ogg_stream()` -> `FLAC__stream_encoder_init_ogg_stream()`) configured with:
     - `compression_level = 8`, `blocksize = 0`
     - `do_exhaustive_model_search = true`
     - `min_residual_partition_order = 0`, `max_residual_partition_order = 6`
     - `max_lpc_order = 16`
     - `apodization = "tukey(0.5);partial_tukey(2);punchout_tukey(3);gauss(0.2)"`
     - `do_mid_side_stereo = true`, `loose_mid_side_stereo = false`
     - `streamable_subset = false`
     - Allocates one `VORBIS_COMMENT` placeholder and one `APPLICATION` placeholder per non-`VORBIS_COMMENT` block so the Ogg FLAC header packet count matches.
   - Calls `AudioMetadataUtil::putOggFlacMetadata()` to splice the saved metadata blocks back over the encoder's placeholder packets while keeping each packet's last-metadata-block flag. If splicing fails, logs a `Warning` and copies the input unchanged.

### Phase 3: Cover art reinsertion

1. `finalize_extraction()` delegates to `AudioMetadataUtil::finalizeCoverExtraction()` on Phase 2's kept output (or the original file if Phase 2 did not shrink it).
2. Rather than calling TagLib's codec-specific `save()` (which sorts and uppercases all Vorbis comment keys), `AudioMetadataUtil` rewrites comment packets directly via `rebuildOggPictures()` and saves through `TagLib::Ogg::File::save()`:
   - Replaces each `METADATA_BLOCK_PICTURE` or `COVERART` field in place (recomputing `width`/`height`/`depth`/`colors` via `computeImageProps()` for PNG/JPEG/WebP).
   - Appends any covers that were stripped by `--no-meta` in Phase 2 as new `METADATA_BLOCK_PICTURE` fields at the end of the comment header.
   - Strips trailing zero padding (and RFC 7845 even-first-byte padding in Opus, while preserving Vorbis's framing bit).
   - For Ogg FLAC, also updates native `PICTURE` header packets in place via `rebuildOggFlacPictureBlocks()` before saving both packets together.

## What is preserved

- **Preserved identically**:
  - **Theora**: decoded video frames and all non-Theora logical streams (audio, Skeleton, subtitles) forwarded page for page.
  - **Vorbis**: decoded Vorbis audio, stream serial number, vendor string, and (by default) comment fields.
  - **Opus**: `OpusHead` packet, all audio packets, audio page granule positions, vendor string, and embedded pictures.
  - **Ogg FLAC**: decoded PCM samples, audio parameters, and non-padding/non-seektable metadata blocks (by default).
  - **Cover reinsertion**: original Xiph comment order, key casing, vendor string, and cover metadata.
- **May change**: Theora Huffman tables and video packet bytes; Vorbis codebooks, packet framing, and page layout; Ogg FLAC frame compression, block encoding, and stripped `PADDING`/`SEEKTABLE` blocks; comment-packet trailing padding; and embedded cover art image payloads (with recomputed picture dimensions/depth/colors).

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**:
  - **Theora**: untouched.
  - **Vorbis**: `OptiVorbis` copies comment fields and vendor string.
  - **Opus**: copied unchanged in Phase 2.
  - **Ogg FLAC**: keeps all metadata blocks except `PADDING` and `SEEKTABLE` (which are always dropped during re-encoding).
  - Phase 3 updates embedded cover art in place for all supported codecs.
- **With `--no-meta` (`preserve_metadata = false`)**:
  - **Theora**: metadata is not stripped (`rehuff_theora` leaves comments and side streams untouched).
  - **Vorbis**: `OptiVorbis` deletes all comment fields (`VorbisCommentFieldsAction::Delete`) while keeping the vendor string; if covers were extracted in Phase 1, Phase 3 appends them back as `METADATA_BLOCK_PICTURE` fields.
  - **Opus**: for single-stream, non-chained Opus files, `AudioMetadataUtil::removeTextTags()` removes all text comment fields while keeping the vendor string and embedded pictures.
  - **Ogg FLAC**: drops all metadata blocks except `PICTURE` blocks (matching [FlacoutProcessor](FlacoutProcessor)'s behavior on native FLAC).

## Verification

- `raw_equal(a, b)` dispatches by stream type (see [Verification](Verification)):
  1. **Ogg FLAC**: tries `decode_ogg_pcm()` via `libFLAC` on both files. If both return non-empty PCM, compares sample rate, channels, bit depth, and `int32_t` PCM samples. If only one decodes as Ogg FLAC, returns `false`.
  2. **Theora**: requires both files to carry Theora with identical `streams` counts; runs `rehuff_theora::decode_digest()` on both and checks equality, plus checks `hash_non_theora_streams()` (per-serial 64-bit FNV-1a hash over every non-Theora page payload).
  3. **Opus**: returns `true` if `files_byte_equal(a, b)` or `opus_audio_equal(a, b)`. `opus_audio_equal()` parses single-stream Ogg packets and verifies identical packet count (`>= 2`), identical packet `0` (`OpusHead`), identical packets `2..end` (skipping comment packet `1`), and identical `(completed_packet_count, granule_position)` pairs for every page after the two header packets.
  4. **Vorbis**: for single-stream Vorbis (`streams == 1`), returns `true` (trusts `OptiVorbis`'s lossless guarantee because no Vorbis decoder is vendored); for multiplexed Vorbis, checks `files_byte_equal(a, b)`.
  5. **Other codecs**: returns `false`.
- **Phase 3 rebuild check**: `ProcessorExecutor` automatically runs `compare_reextraction()` on the rebuilt file.

## Damaged and unusual input

`OggProcessor` does not override `is_signed()`.

- **Chained Ogg Vorbis or Ogg FLAC**: logged at `Debug` and copied unchanged (`OptiVorbis` emits per-link codebooks that `ffmpeg` cannot switch at link boundaries; `libFLAC` decodes only the first link).
- **Multiplexed Ogg carrying Vorbis without Theora**: logged as a `Warning` and copied unchanged so `OptiVorbis` does not discard the other streams.
- **Unrecognized or unsupported codecs (e.g. Speex) or non-Ogg files**: logged at `Debug` and copied unchanged.
- **Unreadable Ogg FLAC metadata blocks or failed metadata re-injection**: logged as a `Warning` and copied unchanged.
- **Damaged Ogg Vorbis**: what `OptiVorbis` can't read is logged as a `Warning` and copied unchanged (since 2.2.0, commit [`857db6f`](https://github.com/Snesnopic/chisel/commit/857db6f); before, `[ERROR]`).
- **Damaged Ogg FLAC**: any error `libFLAC`'s decoder reports about the input (lost sync, a missing frame, a bad header or CRC), a decoder that stops on the input (Ogg pages libogg can't read, end of stream inside the metadata) or a stream with no audio frame is logged as a `Warning` (`"Damaged Ogg FLAC (<reason>), left as is"`) and copied unchanged (since 2.2.0, commit [`857db6f`](https://github.com/Snesnopic/chisel/commit/857db6f)). Before, `libFLAC` filled a frame it couldn't decode with silence and chisel wrote that out: a damaged 6 s file that `flac -t` rejects came out a valid, smaller file with 0.37 s of zeros in place of the frames it lost, `--verify-checksums` passing since the check decoded the original the same way (2.1.0 too); the rest ended in `[ERROR]`.
- **Encoder or FFI failures (`rehuff_theora`, `OptiVorbis` I/O, `libFLAC`'s encoder, `removeTextTags`)**: logged as `Error` (where applicable) and thrown as `std::runtime_error` (Phase 2 error).
- **Theora file with no readable page**: when `rehuff_theora` writes nothing, the file is logged as a `Warning` (`"Damaged Ogg (no readable page), left as is"`) and copied unchanged (commit [`cf3e8f8`](https://github.com/Snesnopic/chisel/commit/cf3e8f8)). Two crashes in `rehuff_theora` on damaged files were fixed in 2.2.0: `write_pages()` indexed stream −1 when no stream was timed (a segfault on every run; rehuff_theora [`ab2aad5`](https://github.com/Snesnopic/rehuff_theora/commit/ab2aad5)), and a file ending during header parsing queued a BOS page whose memory `ogg_sync_buffer()` had already freed (rehuff_theora [`44d102f`](https://github.com/Snesnopic/rehuff_theora/commit/44d102f)).

## Design choices

- **A fork of OptiVorbis** ([Snesnopic/OptiVorbis](https://github.com/Snesnopic/OptiVorbis), branch `keep-one-codebook-entry`, one commit on 0.3.2: [`30e8df76`](https://github.com/Snesnopic/OptiVorbis/commit/30e8df76), chisel commit [`c336cf3`](https://github.com/Snesnopic/chisel/commit/c336cf3)): OptiVorbis 0.3.1 and later write a codebook no packet uses with 0 entries. `libvorbis` decodes such files, but `stb_vorbis`, common in games, refuses them, so files rewritten by chisel 1.10.0 to 2.2.0 may not open there. The fork keeps one entry in those codebooks.
- **BOS scanning across all streams (`scan_ogg_codecs()`)**: replaced earlier page-0-only detection because the Ogg specification allows BOS pages in any order; checking Theora before Vorbis fixed multiplexed Theora+Vorbis files losing their video track to `OptiVorbis` (commit [`5c0949f`](https://github.com/Snesnopic/chisel/commit/5c0949f)).
- **Deterministic Vorbis serials and vendor string**: `chisel_optimize_vorbis()` copies the input's stream serial and sets `VorbisVendorStringAction::Copy` so identical inputs produce deterministic output without stamping OptiVorbis's vendor tag (commits [`ab902b1`](https://github.com/Snesnopic/chisel/commit/ab902b1), [`c7fce0e`](https://github.com/Snesnopic/chisel/commit/c7fce0e)).
- **Skipping chained Vorbis and Ogg FLAC**: added in commit [`8d36276`](https://github.com/Snesnopic/chisel/commit/8d36276) to avoid broken link boundaries in `ffmpeg` and truncated multi-link FLAC streams.
- **Direct Ogg packet editing for cover art**: `rebuildOggPictures()` and `rebuildOggFlacPictureBlocks()` bypass TagLib's codec-specific `save()` so Vorbis/Opus/Speex/Ogg-FLAC comments keep their original order and key casing, and Ogg FLAC `PICTURE` blocks are treated like native FLAC blocks (commits [`af13cbe`](https://github.com/Snesnopic/chisel/commit/af13cbe), [`1b1fc59`](https://github.com/Snesnopic/chisel/commit/1b1fc59), [`afae446`](https://github.com/Snesnopic/chisel/commit/afae446), [`5629dd4`](https://github.com/Snesnopic/chisel/commit/5629dd4)).
- **Optional Rust bridge (`ENABLE_OPTIVORBIS`)**: CMake allows `-DENABLE_OPTIVORBIS=OFF` for builds without a Rust toolchain (commit [`5f3f244`](https://github.com/Snesnopic/chisel/commit/5f3f244)).

## Measured results

One failure-mode measurement is recorded in [`libchisel/src/processors/ogg_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/ogg_processor.cpp): feeding a `20.6 MB` multiplexed Theora+Vorbis+Skeleton file directly to `OptiVorbis` produced `3.5 MB` of audio-only output by discarding the video and Skeleton streams, motivating the `codecs.streams != 1` guard and the `rehuff_theora` branch. No compression-ratio or timing benchmarks are documented for normal runs.

Keeping one entry in unused codebooks (commit [`c336cf3`](https://github.com/Snesnopic/chisel/commit/c336cf3)) costs at most 3 bytes per file on 22 Vorbis files. Every file `stb_vorbis` opened before chisel it also opens after, with the same audio.

## Limitations

- Does not recompress Opus or Speex audio streams (only cover art optimization and, for single-stream non-chained Opus, `--no-meta` comment stripping).
- Does not recompress chained Ogg Vorbis or chained Ogg FLAC files, or strip comments from chained/multiplexed Opus files.
- When a Theora+Vorbis file is processed, only the Theora video stream is recompressed; the multiplexed Vorbis stream is forwarded untouched.
- If built with `-DENABLE_OPTIVORBIS=OFF`, Vorbis recompression is compiled out and the Vorbis branch returns without writing `output`.
- Single-stream Vorbis verification in `raw_equal()` trusts `OptiVorbis` and does not independently decode Vorbis audio.
- Files already rewritten by chisel 1.10.0 to 2.2.0 whose unused codebooks are empty aren't repaired: a repaired file is larger, so it's discarded.

## Source

- Header: [`libchisel/include/ogg_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/ogg_processor.hpp)
- Implementation: [`libchisel/src/processors/ogg_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/ogg_processor.cpp)
- Rust OptiVorbis FFI bridge: [`libchisel/rust_bridge/src/lib.rs`](https://github.com/Snesnopic/chisel/blob/development/libchisel/rust_bridge/src/lib.rs)
- Shared cover art and Ogg metadata utility: [`libchisel/include/audio_metadata_util.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/audio_metadata_util.hpp), [`libchisel/src/utils/audio_metadata_util.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/audio_metadata_util.cpp)
- External libraries: [Snesnopic/rehuff_theora](https://github.com/Snesnopic/rehuff_theora), [Snesnopic/OptiVorbis](https://github.com/Snesnopic/OptiVorbis) (fork of [OptiVorbis/OptiVorbis](https://github.com/OptiVorbis/OptiVorbis)), [xiph/flac](https://github.com/xiph/flac), [xiph/ogg](https://github.com/xiph/ogg), [taglib/taglib](https://github.com/taglib/taglib)
