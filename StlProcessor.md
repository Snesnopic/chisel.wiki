# StlProcessor

`StlProcessor` converts verbose ASCII STL 3D mesh files into compact little-endian binary STL files (an 80-byte header, a 4-byte triangle count, and 50 bytes per triangle), preserving triangle coordinates at IEEE 754 `float32` precision. Already-binary STL files are not recompressed (their 80-byte header is optionally zeroed in memory when `--no-meta` is set, which does not change the file size).

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.stl` | `model/stl`, `model/x.stl-ascii` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`
- Only `StlProcessor` handles STL files.

## How it works

1. **ASCII vs binary disambiguation (`is_ascii_stl`)**:
   - Reads the file into memory. Requires at least 5 bytes, skips an optional UTF-8 BOM (`EF BB BF`) and leading ASCII whitespace, and checks case-insensitively whether the first 5 characters spell `"solid"`.
   - Because many binary STL exporters also start their 80-byte header with `"solid"`, checks when `data.size() >= 84` whether `84 + uint32_le(data[80..83]) * 50 <= data.size()`. If true, treats the file as binary STL (allowing trailing bytes past the triangle array).
2. **ASCII STL path**:
   - Strictly parses the text with `parse_ascii_stl()`: skips a UTF-8 BOM, requires leading `"solid"` (discarding the rest of the first line), then parses each `"facet"` until `"endsolid"`, and goes on with the next solid when another `"solid"` follows, validating every structural keyword (`"normal"`, `"outer"`, `"loop"`, three `"vertex"` tokens, `"endloop"`, `"endfacet"`) case-insensitively via `expect_keyword()` and reading 3 `float`s for the normal and 3 `float`s per vertex into packed 50-byte `StlTriangle` structs with `attr = 0`.
   - Serializes via `write_binary_stl(triangles, nullptr, false)`: writes an 80-byte all-zero header, little-endian `uint32_t` triangle count, and 50 bytes per triangle (`float[3]` normal, `float[3]` v1, `float[3]` v2, `float[3]` v3, `uint16_t` attr).
3. **Binary STL path**:
   - Verifies `in_data.size() >= 84` (a `Warning` and the input copied unchanged otherwise).
   - Copies the binary data; if `options.preserve_metadata` is `false`, zeroes the first 80 bytes (`std::memset(out_data.data(), 0, 80)`). Writes the result to `output_path`. Because the byte size is unchanged, `ProcessorExecutor`'s strictly-smaller rule discards the output and leaves the original binary STL untouched (`SkipReason::NoImprovement`).

## What is preserved

- **Preserved identically**: triangle count, triangle ordering, vertex coordinates at IEEE 754 32-bit `float` precision, facet normals (parsed to `float32`), and per-facet `uint16_t` attribute bytes (`0` for ASCII conversions).
- **May change**: representation changes from ASCII text to little-endian binary STL; the solid name on the ASCII `solid <name>` header line is discarded (replaced by 80 zero bytes); any decimal coordinates exceeding `float32` precision round to `float32`.

## Metadata and `--no-meta`

- **ASCII STL**: `recompress()` always writes an 80-byte all-zero binary header (`preserve_header = false`), discarding the `solid <name>` label regardless of `ProcessingOptions::preserve_metadata`.
- **Binary STL**: when `preserve_metadata = true` (default), the 80-byte header is copied verbatim; when `--no-meta` (`preserve_metadata = false`) is set, `recompress()` zeroes those 80 bytes. However, because zeroing an 80-byte fixed-size header leaves the file size identical (`new_size == orig_size`), `ProcessorExecutor` discards the output as `SkipReason::NoImprovement` and the original binary STL remains unchanged on disk.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)` (used by `--verify-checksums`): parses both files into triangle arrays (`parse_ascii_stl()` if `is_ascii_stl()`, else `read_binary_triangles()`) and calls `triangles_equal()`, checking:
  - identical triangle count,
  - exact 12-byte `memcmp` equality on `v1`, `v2`, and `v3` for every triangle,
  - each normal component within `1e-5f` (`std::fabs(a - b) <= 1e-5f`),
  - exact `uint16_t` `attr` equality.
- No internal read-back check is performed inside `recompress()`.

## Damaged and unusual input

- **Malformed ASCII STL** (missing/unexpected keyword, unparseable normal or vertex coordinate, a `facet` after an `endsolid` with no `solid` before it, or 0 parsed triangles with failed stream; since 2.2.0, commit [`2600f2d`](https://github.com/Snesnopic/chisel/commit/2600f2d)): `parse_ascii_stl()` throws `DamagedStl`, which `recompress()` catches: it logs a `Warning` (`"Damaged STL (<reason>), left as is: <path>"`) and copies the input unchanged. Before, it was a pipeline failure (`[ERROR]`): 364 of the 413 fuzzed STL files.
- **Binary STL shorter than 84 bytes** (since 2.2.0, commit [`2600f2d`](https://github.com/Snesnopic/chisel/commit/2600f2d)): a `Warning` (`"Damaged STL (shorter than a binary STL's header)"`) and the input copied unchanged, instead of an `[ERROR]`. A binary STL truncated below `84 + n_tri * 50` is only read by `raw_equal()`, which never runs on it: its output is never smaller.
- **Several solids in one ASCII STL** (since 2.2.0, commit [`2600f2d`](https://github.com/Snesnopic/chisel/commit/2600f2d)): exporters that write one solid per part put them one after another; every one is read and all their triangles go into the binary file. Before, reading stopped at the first `endsolid`, so the output held only the first solid's triangles, and `--verify-checksums` passed because `raw_equal()` read the original the same way (chsl 2.1.0 turned a two-solid file of 6 triangles into a binary STL of 3). Text after the last `endsolid` that doesn't start another solid is ignored, as before.
- **Binary STL starting with `"solid"` and carrying trailing padding/metadata**: recognized as binary by the `expected <= data.size()` check rather than misparsed as ASCII.
- **ASCII STL with a UTF-8 BOM (`EF BB BF`)** (since 2.2.0, commit [`2600f2d`](https://github.com/Snesnopic/chisel/commit/2600f2d)): `parse_ascii_stl()` skips it as `is_ascii_stl()` does. Before, it read the BOM as part of the first token and failed with `"ASCII STL does not start with 'solid'"`, an `[ERROR]`.

## Design choices

- **Strict keyword validation (`expect_keyword`)**: skipping tokens blindly on malformed ASCII STL caused stream failure states that silently zeroed subsequent vertices; validating every keyword prevents silent geometry corruption (commit [`61d60e0`](https://github.com/Snesnopic/chisel/commit/61d60e0)).
- **Disambiguating binary STLs starting with `"solid"`**: many exporters write `"solid <name>"` into the 80-byte binary header, and some append trailing bytes after the triangles; checking `84 + n_tri * 50 <= file_size` handles both without misclassifying binary files as ASCII (commit [`2ebf1d6`](https://github.com/Snesnopic/chisel/commit/2ebf1d6)).
- **Per-facet `attr` comparison in `raw_equal()`**: some slicers store per-facet colors in the 2-byte attribute field, so `triangles_equal()` requires exact `attr` equality.

## Measured results

No measurements are documented for this processor.

## Limitations

- Binary STL files cannot be shrunk (no mesh deduplication, quantization, or binary compression is performed), and zeroing their 80-byte header under `--no-meta` does not take effect through `ProcessorExecutor` because file size does not decrease.
- Assumes a little-endian host when reading and writing the binary triangle count and `StlTriangle` floats directly via `std::memcpy`.

## Source

- Header: [`libchisel/include/stl_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/stl_processor.hpp)
- Implementation: [`libchisel/src/processors/stl_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/stl_processor.cpp)
