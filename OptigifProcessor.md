# OptigifProcessor

`OptigifProcessor` losslessly recompresses static and animated GIF images using `optigif` (a first-party GIF optimizer), combining animation restructuring (minimal frame rectangles, transparency, palette choices, and merging identical consecutive frames) with LZW clear-code restart search on chisel's thread pool.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.gif` | `image/gif` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`

## How it works

1. **Configure `optigif::Options`**:
   - `restructure = true`: optimizes frame canvases, bounding boxes, transparency, palette selection (including local palettes chosen with the restart search), and merges a repeated frame into the one before it by summing their delays, only when both delays are at least 2 hundredths of a second.
   - `search_restarts = true` with `search.alignment = 640`: searches for LZW clear-code restart positions aligned to `640` symbols to shrink the LZW bitstream.
   - `strip_metadata = !options.preserve_metadata`.
   - **Thread-pool sharing**: defaults `opts.search.threads = 1`; when running on a `ThreadPool` worker, sets `opts.search.threads = pool->size()` and attaches `opts.search.parallel_for` forwarding to `pool->parallel_for()` so `optigif`'s frame processing and restart searches share idle pool workers without spawning extra threads.
2. **Optimize**: calls `optigif::recompress_file(input, output, opts)`; if `!result.ok`, reads the file with `optigif::read_gif()` to tell damage from a failure (see below).

## What is preserved

- **Preserved identically**: logical screen dimensions, the played animation timeline (every distinct rendered RGBA canvas in playback order with identical cumulative durations), looping extensions (`NETSCAPE2.0` and `ANIMEXTS1.0`), embedded ICC color profiles (`ICCRGBG1`), and (by default) comments and application extensions.
- **May change**: frame sub-rectangles, disposal and transparency methods, frame count when consecutive identical frames are merged with summed delays, global/local palette layout, LZW clear-code restart points, and (with `--no-meta`) stripped comments and non-appearance application extensions.

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**: sets `opts.strip_metadata = false`, keeping GIF comments and application extensions.
- **With `--no-meta` (`preserve_metadata = false`)**: sets `opts.strip_metadata = true`, which drops comments and non-essential application extensions while keeping `NETSCAPE2.0` and `ANIMEXTS1.0` animation loop blocks and `ICCRGBG1` ICC color profiles.

## Verification

- `raw_equal(a, b)`: reads both files into memory and calls `gif_animations_equal()` ([`libchisel/src/utils/stb_image_impl.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/stb_image_impl.cpp)):
  - Streams each GIF one rendered RGBA canvas at a time via `stb_image`'s internal `stbi__gif_load_next()` (from the `Snesnopic/stb` fork fixing a GIF LZW dictionary bug), keeping memory bounded regardless of frame count.
  - Collapses consecutive frames that render byte-identical canvases into a single "moment" with their durations summed, both as written in the file and as browsers show them (delays of 0 and 10 ms last 100 ms).
  - Verifies identical moment count, identical summed durations of both kinds, byte-identical RGBA canvases, zero decode errors on either stream, and matching canvas width and height.
- No separate post-write read-back is performed inside `recompress()`.

## Damaged and unusual input

- **Digitally signed (`is_signed()`)**: calls `c2pa::gif_has_manifest()`, scanning the file for the GIF Application Extension header `\x21\xFF\x0B"C2PA_GIF"`. Skipped in Phase 1 with `SkipReason::Signed` unless `--break-signatures` is given.
- **Damaged GIF**: `optigif`'s reader repairs what it can and keeps every frame it reads, so a file it finds no frame in (`read_gif().ok == false`: not a GIF, a truncated screen descriptor, no image) is damaged: logged as a `Warning` (`"Damaged GIF (<the reader's first error>), left as is"`) and copied unchanged (since 2.2.0, commit [`76bac98`](https://github.com/Snesnopic/chisel/commit/76bac98); before, `[ERROR]`). On the fuzzing corpus, 44 files.
- **Failed GIF**: if `optigif::recompress_file()` returns `ok == false` on a file with frames, logs an `Error` (`"optigif recompress_file failed"`) and throws `std::runtime_error`.

## Design choices

- **Replacing `gifsicle` + `flexigif` with `optigif`**: `OptigifProcessor` replaced the earlier `GifProcessor` (`gifsicle`, which relied on global variables) and `FlexiGifProcessor` (`flexigif`) with one thread-safe optimizer that combines animation restructuring and LZW restart search (commits [`eb945ec`](https://github.com/Snesnopic/chisel/commit/eb945ec), [`6810478`](https://github.com/Snesnopic/chisel/commit/6810478), [`a298047`](https://github.com/Snesnopic/chisel/commit/a298047)).
- **`search.alignment = 640`**: chosen as the size-versus-speed sweet spot from `optigif`'s single-thread alignment curve (commit [`d15b249`](https://github.com/Snesnopic/chisel/commit/d15b249), code comment in `optigif_processor.cpp`).
- **Sharing chisel's `ThreadPool`**: avoids thread oversubscription when processing multiple GIFs concurrently (commit [`4a9e75a`](https://github.com/Snesnopic/chisel/commit/4a9e75a)).
- **Preserving `ICCRGBG1` and `ANIMEXTS1.0` under `--no-meta`**: updated `optigif` so stripping metadata retains ICC profiles and `ANIMEXTS1.0` loop blocks alongside `NETSCAPE2.0`, while also choosing local palettes with the restart search (commit [`b5a723d`](https://github.com/Snesnopic/chisel/commit/b5a723d)).
- **Streaming timeline comparison in `raw_equal()`**: comparing raw frame counts falsely rejected valid animations where identical consecutive frames were merged, and decoding all frames at once via `stbi_load_gif_from_memory` could allocate gigabytes on long animations (commits [`a2da472`](https://github.com/Snesnopic/chisel/commit/a2da472), [`884f403`](https://github.com/Snesnopic/chisel/commit/884f403)).
- **Delays browsers stretch** (optigif [`8e41faf`](https://github.com/Snesnopic/optigif/commit/8e41faf), commits [`671c663`](https://github.com/Snesnopic/chisel/commit/671c663) and [`012731d`](https://github.com/Snesnopic/chisel/commit/012731d)): browsers show a frame whose delay is 0 or 1 hundredth for 100 ms, so merging two such frames halved the time on screen. The check compared only the written delays and accepted it; it now compares the shown ones too.
- **Tables per frame** (optigif [`9966729`](https://github.com/Snesnopic/optigif/commit/9966729), commit [`d97db37`](https://github.com/Snesnopic/chisel/commit/d97db37)): optigif [`f14ec4a`](https://github.com/Snesnopic/optigif/commit/f14ec4a) corrupted a GIF whose colors need a table per frame, `iss634.gif` of Pillow's tests. It now comes out at 204,824 bytes from 277,517, with all 42 frames identical.

## Measured results

- **Alignment trade-off curve** (`optigif` test set, 1 thread, `-O -s --strip`, documented in `libchisel/src/processors/optigif_processor.cpp`):
  - `alignment = 640`: `-11.49%` in `87 s`
  - `alignment = 320`: `-11.77%` in `163 s`
  - `alignment = 160`: `-11.88%` in `316 s`
- **133 real-world GIFs** (`--no-meta --verify-checksums`, 4 threads, maintainer measurements after `optigif` update [`b5a723d`](https://github.com/Snesnopic/chisel/commit/b5a723d) / [`f14ec4a`](https://github.com/Snesnopic/optigif/commit/f14ec4a)): `273,815,221` bytes total (down from `274,199,940` bytes on the previous `optigif` revision; `58` files smaller, `0` larger) in `700 s` (down from `804 s`), outputs byte-identical to `optigif`'s standalone CLI, `0 [ERROR]`.

## Limitations

- `OptigifProcessor` does not pass a cancellation callback to `optigif`, so an active GIF compression runs to completion before a stop request takes effect.

## Source

- Header: [`libchisel/include/optigif_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/optigif_processor.hpp)
- Implementation: [`libchisel/src/processors/optigif_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/optigif_processor.cpp)
- Streaming GIF comparator: [`libchisel/include/gif_animation_compare.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/gif_animation_compare.hpp), [`libchisel/src/utils/stb_image_impl.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/stb_image_impl.cpp)
- C2PA GIF detector: [`libchisel/include/c2pa_manifest.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/c2pa_manifest.hpp), [`libchisel/src/utils/c2pa_manifest.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/c2pa_manifest.cpp)
- Dependencies: [Snesnopic/optigif](https://github.com/Snesnopic/optigif), [Snesnopic/stb](https://github.com/Snesnopic/stb)
