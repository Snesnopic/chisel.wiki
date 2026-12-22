# Jp2Processor

`Jp2Processor` decodes JPEG 2000 images (`.jp2` container files and raw `.j2k`/`.j2c` codestreams) with `OpenJPEG` and re-encodes only the codestream losslessly using the reversible 5/3 wavelet transform, preserving JP2 container boxes (color profiles, palettes, channel definitions, and metadata boxes) around it.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.jp2`, `.j2k`, `.j2c` | `image/jp2`, `image/jpx` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`

## How it works

1. **Magic-based format detection (`detect_codec_format()`)**: reads the first 12 bytes of the file to distinguish JP2/JPX containers (`00 00 00 0C 6A 50 20 20 0D 0A 87 0A` or 4-byte `0D 0A 87 0A` -> `OPJ_CODEC_JP2`) from raw codestreams (`FF 4F FF 51` -> `OPJ_CODEC_J2K`), falling back to `OPJ_CODEC_JP2`.
2. **Container box and codestream header parsing**:
   - For `OPJ_CODEC_JP2`, walks top-level ISO boxes via `read_boxes()` (supporting 8-byte, 16-byte extended `size == 1`, and EOF-bounded `size == 0` boxes), recording where any trailing non-box bytes start (`tail`).
   - If any box is `"ftbl"` (a fragment table that indexes codestream pieces by file offset), logs at `Debug` and copies the input unchanged.
   - Locates the first `"jp2c"` (contiguous codestream) box; if none exists, logs a `Warning` and copies the input unchanged.
   - Parses the codestream's main header (`main_header()`, walking `0xFF..` marker segments from `SOC` `0xFF4F` until the first `SOT` `0xFF90`). If unreadable, logs a `Warning` and copies the input unchanged.
3. **Decode (`OpenJPEG`)**:
   - Sets `OPJ_DPARAMETERS_IGNORE_PCLR_CMAP_CDEF_FLAG` on `opj_dparameters_t` so components are decoded exactly as stored in the codestream without applying `pclr`/`cmap` palettes or `cdef` channel remappings.
   - Decodes via `opj_read_header()` and `opj_decode()`. Any decode failure logs a `Warning` (`"Damaged JPEG 2000 data (...), left as is"`) and copies the input unchanged.
4. **Lossless re-encode (`OpenJPEG`)**:
   - Creates a raw codestream encoder (`OPJ_CODEC_J2K`) with default `opj_cparameters_t` configured for lossless encoding: `tcp_numlayers = 1`, `tcp_rates[0] = 0`, `cp_disto_alloc = 1`, and `irreversible = 0` (reversible 5/3 wavelet transform).
   - Uses at most as many resolution levels as the shorter side allows: OpenJPEG wants a tile of at least 2^(levels - 1) samples a side and failed on images under 32 samples (commit [`9682a14`](https://github.com/Snesnopic/chisel/commit/9682a14)).
   - Runs `opj_start_compress()`, `opj_encode()`, and `opj_end_compress()` to `output_path`, then reads the resulting codestream back into memory.
5. **Comment replacement (`with_comments()`)**: strips the `COM` (`0xFF64`) marker segment OpenJPEG inserts into the codestream main header and — when `options.preserve_metadata` is `true` — appends the input codestream's original `COM` marker segments verbatim.
6. **Reassembly**:
   - For `OPJ_CODEC_J2K`, writes the recoded codestream directly.
   - For `OPJ_CODEC_JP2`, writes the original box list with the first `"jp2c"` box replaced by the recoded codestream (using a 16-byte extended box header if the size exceeds `UINT32_MAX`), keeps or filters metadata boxes according to `options.preserve_metadata`, and appends any non-box `tail` bytes verbatim.

## What is preserved

- **Preserved identically**: every component's decoded raw `OPJ_INT32` samples and geometry (`w`, `h`, `dx`, `dy`, `prec`, `sgnd`), image area (`x0`, `y0`, `x1`, `y1`), all non-metadata JP2 boxes (`jP  `, `ftyp`, `jp2h` including `ihdr`, `bpcc`, `colr`, `pclr`, `cmap`, `cdef`), any additional `jp2c` boxes after the first, trailing non-box bytes, and (by default) `COM` markers and metadata boxes.
- **May change**: the first codestream's JPEG 2000 encoding (re-encoded as single-layer reversible 5/3 wavelet via OpenJPEG), `jp2c` box length, and (with `--no-meta`) removed `COM` markers and metadata boxes.

## Metadata and `--no-meta`

- **Default (`preserve_metadata = true`)**: preserves the input codestream's `COM` (`0xFF64`) marker segments (removing OpenJPEG's own generated `COM` marker) and copies every JP2 box other than the first `jp2c` verbatim.
- **With `--no-meta` (`preserve_metadata = false`)**:
  - Drops all `COM` markers from the codestream.
  - Drops top-level `xml `, `uuid` (XMP, GeoJP2, etc.), `uinf`, `jp2i` (intellectual property rights), `asoc` (association / GMLJP2), and `lbl ` boxes.
  - Strips any `"res "` (resolution) child box from inside `"jp2h"` (`header_without_resolution()`, provided `jp2h`'s child boxes parse cleanly to the end of `jp2h`).

## Verification

- `raw_equal(a, b)`: decodes both files via OpenJPEG with `OPJ_DPARAMETERS_IGNORE_PCLR_CMAP_CDEF_FLAG` (`decode_raw()`) and verifies exact equality of image area `{x0, y0, x1, y1}`, every component's `{w, h, dx, dy, prec, sgnd}`, and every component's `OPJ_INT32` sample vector (`comp.w * comp.h` values).
- No separate post-write read-back is performed inside `recompress()`.

## Damaged and unusual input

- **Digitally signed**: `Jp2Processor` does not override `is_signed()`.
- **Fragment table (`ftbl` box)**: logged at `Debug` (`"Fragment table, left as is"`) and copied unchanged.
- **Missing complete `jp2c` box, unreadable codestream main header, or OpenJPEG decode error**: logged as a `Warning` and copied unchanged.
- **Encoder setup, compression, or I/O failure**: logs OpenJPEG's error callback at `Error` and throws `std::runtime_error`.

## Design choices

- **Content-based format detection**: `ProcessorExecutor` passes `.tmp`-suffixed file paths during processing, so detecting `JP2` vs `J2K` from magic bytes rather than file extension avoids misclassifying codestreams (commit [`8507887`](https://github.com/Snesnopic/chisel/commit/8507887)).
- **Codestream-only recompression**: OpenJPEG handles only a subset of JP2/JPX box types; copying container boxes verbatim around the re-encoded `jp2c` codestream keeps ICC profiles, palettes, channel definitions, and metadata intact (commit [`080ce82`](https://github.com/Snesnopic/chisel/commit/080ce82)).
- **`OPJ_DPARAMETERS_IGNORE_PCLR_CMAP_CDEF_FLAG` and per-component comparison**: decoding raw stored components preserves palette-indexed JPEG 2000 images without expanding palettes, and comparing each component at its own `w * h` supports subsampled components (commits [`80a3571`](https://github.com/Snesnopic/chisel/commit/80a3571), [`080ce82`](https://github.com/Snesnopic/chisel/commit/080ce82), [`cd21e73`](https://github.com/Snesnopic/chisel/commit/cd21e73)).
- **Replacing OpenJPEG's auto-comment with original `COM` markers**: OpenJPEG automatically writes a library version `COM` segment; stripping it and restoring the input's `COM` segments keeps metadata intact (commit [`8507887`](https://github.com/Snesnopic/chisel/commit/8507887)).
- **Leaving damaged files unchanged with a `Warning`**: decode errors are captured via `decode_error_callback` and converted to a warning instead of an `[ERROR]` (commit [`4ab22cf`](https://github.com/Snesnopic/chisel/commit/4ab22cf)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Files containing a fragment table (`ftbl`) box are left unchanged.
- In JP2/JPX files with multiple `jp2c` codestream boxes, only the first `jp2c` box is recompressed.
- Uses OpenJPEG's default single-layer reversible 5/3 wavelet settings without searching tile sizes, decomposition levels, or progression orders.
- Does not detect C2PA or digital signatures (`is_signed()`).

## Source

- Header: [`libchisel/include/jp2_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/jp2_processor.hpp)
- Implementation: [`libchisel/src/processors/jp2_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/jp2_processor.cpp)
- Dependency: [OpenJPEG](https://github.com/uclouvain/openjpeg)
