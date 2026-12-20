# ZopfliPngProcessor

`ZopfliPngProcessor` recompresses PNG images using ZopfliPNG (built on Zopfli, a slow and thorough deflate encoder) to search PNG row filter strategies and build smaller `IDAT` deflate streams than `libpng`'s zlib encoder. It runs as the second stage of the PNG pipeline after [PngProcessor](PngProcessor).

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.png`, `.apng` | `image/png` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`
- **Position in the chain**: stage 2 of 2 for `image/png` (and for `.png`/`.apng` when matched by extension), registered immediately after [PngProcessor](PngProcessor) in [`libchisel/src/utils/processor_registry.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/processor_registry.cpp). It does not declare `image/apng`, so files sniffed as `image/apng` run only `PngProcessor`; animated PNGs sniffed as `image/png` (or matched by extension) pass through `PngProcessor` first and then reach `ZopfliPngProcessor`.

Because `PngProcessor` runs first, `ZopfliPngProcessor` normally receives an already normalized 8-bit PNG (or, when `PngProcessor` passed the file through untouched, the original 16-bit, color-bound, or fixed-pixel-format PNG). If `ZopfliPngProcessor` fails or produces no further gain, `ProcessorExecutor` falls back to `PngProcessor`'s output (when `ZopfliPngProcessor` throws) or evaluates the stage 2 output against the original file size.

## How it works

1. **Structural check and tail split**: reads the input into memory, locates `IEND` with `png::image_end()`, and runs `png::check_image()`. If the image is unreadable or has an out-of-range palette index (which `PngProcessor` already warned about), logs at `Debug` and copies the input unchanged. Trailing bytes after `IEND` are saved in `tail` and removed from the buffer passed to ZopfliPNG.
2. **Animation detection and chunk extraction**: walks chunk headers before `IDAT` (`has_actl_chunk()`) to detect APNG (`acTL`). Calls `png::carried_chunks(origpng, options.preserve_metadata, animated)` with `keep_animation = animated` so `acTL`, `fcTL`, and `fdAT` chunks are carried verbatim across ZopfliPNG (which only re-encodes `IDAT`). If `carried->blocked` is set (an unknown unsafe-to-copy chunk), logs at `Debug` and copies the input unchanged.
3. **ZopfliPNG options**: configures `ZopfliPNGOptions`:
   - `lossy_transparent = false`, `lossy_8bit = false`, `use_zopfli = true`.
   - `num_iterations = options.iterations` (default `15`).
   - `num_iterations_large = options.iterations_large` (default `5`).
   - **Filter strategy search**: when `options.iterations <= 15` (`kIterationsThreshold`), leaves ZopfliPNG's default heuristic selection (`auto_filter_strategy = true`). When `options.iterations > 15`, sets `auto_filter_strategy = false` and runs all 9 strategies at full Zopfli effort: `kStrategyZero`, `kStrategyOne`, `kStrategyTwo`, `kStrategyThree`, `kStrategyFour`, `kStrategyMinSum`, `kStrategyEntropy`, `kStrategyPredefined`, and `kStrategyIncremental` (`kStrategyBruteForce` is excluded).
   - **Incremental filters** (`choose_filters = choose_incremental_filters`, not for APNG; commit [`2e80da2`](https://github.com/Snesnopic/chisel/commit/2e80da2)): one more strategy, after ECT's. Each row takes the filter that adds the fewest bytes to a streaming zlib level 2 compression of the rows before it. The heuristic selection tries it among its quick estimates; when it wins, the best of the other strategies is run at full Zopfli effort too, since the estimate alone sometimes picks the larger one.
   - `keep_colortype = animated || carried->color_bound || options.keep_pixel_format`. Keeping the color type prevents desynchronizing verbatim-copied `fdAT` animation frames, keeps `hIST` and `pCAL` valid, and honors container-declared pixel formats (such as PDF images).
   - **Thread-pool and stop hooks**: when running on a `ThreadPool` worker, attaches `ThreadPool::parallel_for_c` (when `pool->size() > 1`) and `ThreadPool::stop_requested_c` so filter strategies, master blocks, and match-cache filling share idle pool workers and stop early on cancellation.
4. **Optimize**: calls `ZopfliPNGOptimize(origpng, opts, false, &resultpng)`. If `pool->stop_requested()` is set, throws `Interrupted`. If `ZopfliPNGOptimize` returns non-zero, tests whether bundled `lodepng::decode()` can read `origpng`: if `lodepng` rejects the image (some inputs valid in `libpng` are refused by `lodepng`), logs a `Warning` and copies the input unchanged; otherwise logs an `Error` and throws.
5. **Chunks tied to the color type**: when ZopfliPNG was free to change the color type, `png::retype_chunks()` rewrites `bKGD` and `sBIT` for it and checks that it still suits the ICC profile (see [PngProcessor](PngProcessor)). If it can't, ZopfliPNG runs again with `keep_colortype = true` and the chunks go back as they were.
6. **Reassembly**: calls `png::insert_chunks()` to restore carried ancillary (and APNG) chunks in their original sections, appends `tail` bytes after `IEND`, and writes `output`.

## What is preserved

- **Preserved identically**: every decoded pixel (including 16-bit samples because `lossy_8bit = false`, and RGB channels of fully transparent pixels because `lossy_transparent = false`), carried ancillary chunks in their original chunk section, APNG `acTL`/`fcTL`/`fdAT` chunks verbatim, and trailing bytes after `IEND`.
- **May change**: row filter choices, `IDAT` deflate compression, and — only when `keep_colortype` is `false` — color type and bit depth (for example packing to 1-, 2-, or 4-bit palette/grayscale when `ZopfliPNG` finds it smaller). `iDOT` is always dropped.

## Metadata and `--no-meta`

Uses the same `png::carried_chunks()` rules ([`libchisel/src/utils/png_structure.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/png_structure.cpp)) as [PngProcessor](PngProcessor), except `keep_animation` is `true` for APNGs so `acTL`/`fcTL`/`fdAT` chunks survive verbatim:

- **Default (`preserve_metadata = true`)**: preserves color/rendering chunks (`iCCP`, `sRGB`, `gAMA`, `cHRM`, `cICP`, `mDCV`, `cLLI`, `sTER`), Android 9-patch chunks (`npTc`, `npLb`, `npOl`), known metadata chunks (`tEXt`, `zTXt`, `iTXt`, `eXIf`, `tIME`, `pHYs`, `oFFs`, `sCAL`, `sPLT`, `gIFg`, `gIFx`, `dSIG`, `caBX`), `bKGD` and `sBIT` (rewritten for the new color type), color-bound chunks (`hIST`, `pCAL`, triggering `keep_colortype = true`), and unknown safe-to-copy chunks. Drops `iDOT`.
- **With `--no-meta` (`preserve_metadata = false`)**: keeps the color/rendering and 9-patch chunks above, keeps `pHYs` only when pixels are non-square (`x != y`), reduces `eXIf` via `jpeg::appearance_exif(data, false)` to keep only non-default orientation or Adobe RGB camera markings, and drops all other metadata chunks.

## Verification

- `raw_equal(a, b)`: decodes the primary image of both files to big-endian RGBA16 via `libpng` (`decode_png_rgba16()`) and compares width, height, RGBA16 pixel buffers, and `png::trailing_data()` after `IEND`. (In the chain, `ProcessorExecutor` calls `candidates[0]->raw_equal()`, which is [PngProcessor](PngProcessor)'s APNG-aware `raw_equal()`, rather than `ZopfliPngProcessor::raw_equal()`.)
- No separate post-write read-back is performed inside `recompress()`.

## Damaged and unusual input

- **Digitally signed**: `ZopfliPngProcessor` does not override `is_signed()`, because `ProcessorExecutor` checks `is_signed()` across all matching processors in Phase 1 and `PngProcessor::is_signed()` already catches `caBX` and `dSIG` chunks.
- **Damaged or out-of-range palette index**: `png::check_image()` catches these before `ZopfliPNGOptimize`; logged at `Debug` (already warned by `PngProcessor`) and copied unchanged.
- **Images rejected by `lodepng` but accepted by `libpng`**: checked with `lodepng::decode()` on `ZopfliPNGOptimize` failure; logs a `Warning` (`"PNG lodepng can't read (...), left as is"`) and copies the input unchanged.
- **Unknown unsafe-to-copy chunk**: logged at `Debug` and copied unchanged.

## Design choices

- **Color-type lock for APNGs**: `fdAT` animation frames are copied byte-for-byte across `ZopfliPNGOptimize`, so letting `ZopfliPNG` change `IHDR`'s color type or bit depth would desynchronize `fdAT` frames from `IHDR`. Setting `keep_colortype = true` whenever `acTL` is present fixes this while still letting Zopfli shrink the default `IDAT` frame (commit [`343bd46`](https://github.com/Snesnopic/chisel/commit/343bd46)).
- **Two-tier filter search (`kIterationsThreshold = 15`)**: at the default 15 iterations, `ZopfliPNG`'s heuristic `auto_filter_strategy` keeps run times reasonable; above 15 iterations, the user has explicitly asked for slower, harder compression, so every strategy is evaluated at full Zopfli effort (commit [`c25971c`](https://github.com/Snesnopic/chisel/commit/c25971c)).
- **Incremental filters through a hook**: the zopfli fork takes one filter per row from a callback, so it needs no zlib of its own; without the callback its output is unchanged (zopfli [`b91b26a`](https://github.com/Snesnopic/zopfli/commit/b91b26a), commit [`2e80da2`](https://github.com/Snesnopic/chisel/commit/2e80da2)).
- **Thread-pool sharing inside Zopfli (`third_party/zopfli`)**: the `Snesnopic/zopfli` fork adds `parallel_for` and `stop_requested` callbacks plus byte-identical algorithmic speedups (per-thread caches, Huffman fast path, match-search improvements), allowing filter strategies, master blocks, and match caches to use idle pool workers without changing a single output byte (commits [`9ed26a4`](https://github.com/Snesnopic/chisel/commit/9ed26a4), [`c57ac09`](https://github.com/Snesnopic/chisel/commit/c57ac09)).

## Measured results

From maintainer measurements of the `Snesnopic/zopfli` fork's thread-pool parallelization and match-search optimizations (with byte-identical PNG output):

- **Single PNG wall-clock speedup from `parallel_for`**: 1.6–2.5x faster wall time on multi-threaded runs with identical output.
- **Scanned RGB page (1712×2458, 5 iterations as used for large images)**: match-search optimization reduced wall time from `75.6 s` to `44.8 s` (RSS `330 MB` -> `480 MB`), with MD5-identical output.
- **14 PNGs + 18 MB PDF combined run (earlier CPU speedup in `zopfli` fork)**: user CPU dropped from `368 s` to `215 s`, outputs MD5-identical.
- **Incremental filter strategy** (commit [`2e80da2`](https://github.com/Snesnopic/chisel/commit/2e80da2), 4 threads): the Drive sample's PNGs 77,812,188 -> 77,618,067 bytes (-0.249%) in 384 s instead of 243; PngSuite 85,492 -> 83,455. All 194 rewritten files decode to the same 16-bit pixels with pypng.

## Limitations

- For APNG files, only the primary `IDAT` stream is recompressed by Zopfli; `fdAT` animation frames are copied verbatim (they are only re-encoded by `PngProcessor` with `libpng`).
- Cannot process PNG variants that `lodepng` refuses to decode (falls back to leaving the input — or `PngProcessor`'s output — as is).
- `ZopfliPngProcessor::raw_equal()` itself decodes only the primary image (not APNG `fdAT` frames); full APNG frame verification relies on `PngProcessor` being `candidates[0]` in the chain.

## Source

- Header: [`libchisel/include/zopflipng_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/zopflipng_processor.hpp)
- Implementation: [`libchisel/src/processors/zopflipng_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/zopflipng_processor.cpp)
- Shared PNG structure utility: [`libchisel/include/png_structure.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/png_structure.hpp), [`libchisel/src/utils/png_structure.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/png_structure.cpp)
- Zopfli fork: [Snesnopic/zopfli](https://github.com/Snesnopic/zopfli)
