# VcfProcessor

`VcfProcessor` is a pure container processor for vCard contact files (`.vcf`, `.vcard`). It extracts Base64-encoded `PHOTO;` entries into temporary image files so chisel's image processors can shrink them, then re-encodes the optimized photos back into the vCard folded at 74 characters per line using the file's original line endings.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.vcf`, `.vcard` | `text/vcard`, `text/x-vcard` |

- `can_recompress()`: `false`
- `can_extract_contents()`: `true`
- Only `VcfProcessor` handles vCard formats.

## How it works

### Phase 1: Extraction (`prepare_extraction`)

1. **Scan for Base64 `PHOTO;` properties**: reads the vCard into memory and searches case-insensitively for `"PHOTO;"` followed by `':'`. Checks that the property parameters between `"PHOTO;"` and `':'` contain `"encoding=b"` or `"encoding=base64"` (case-insensitive); other `PHOTO;` entries (such as external URLs) are skipped.
2. **Unfold continuation lines**: collects lines after `':'` until the first line that does not start with `' '` or `'\t'` (excluding a trailing `'\r'` before the terminating `'\n'`), strips all whitespace (`std::isspace`), and decodes the Base64 text using `TagLib::ByteVector::fromBase64()`.
3. **Magic-byte extension detection and write**: when decoded bytes are non-empty, picks an extension by inspecting the first bytes (`0x89 'P'` -> `.png`, `0xFF 0xD8` -> `.jpg`, `"GIF"` -> `.gif`, otherwise `.bin`) and writes `photo_<index><ext>` inside `temp_dir` (`"vcf"`). Stores each photo's `[start, end)` byte range and `"PHOTO;...:"` prefix in `std::vector<PhotoPosition>`.
4. **Empty check**: if no photos were extracted, cleans up `temp_dir` and returns `std::nullopt` (`SkipReason::NothingToDo`).

### Phase 2: Recursive optimization

`ProcessorExecutor` analyzes and optimizes every extracted photo file using the matching image processor (such as [JpegProcessor](JpegProcessor), [PngProcessor](PngProcessor) + [ZopfliPngProcessor](ZopfliPngProcessor), [OptigifProcessor](OptigifProcessor), or [WebpProcessor](WebpProcessor) via MIME detection).

### Phase 3: Reinsertion (`finalize_extraction`)

1. **Line-ending detection**: re-reads the source vCard and picks `"\r\n"` if `"\r\n"` appears anywhere in the file, otherwise `"\n"`.
2. **Base64 re-encoding and line folding**: copies all text outside the recorded photo spans and each `"PHOTO;...:"` prefix verbatim. Reads each extracted photo back from disk, encodes it with `TagLib::ByteVector::toBase64()`, and wraps lines at **74 characters** (`current_line_len >= 74`, starting the first line's counter at `prefix.length()`), inserting `line_break` followed by a single space (`' '`) on each fold.
3. **Output and cleanup**: writes the rebuilt vCard to a temporary `_final*.vcf` file, removes `temp_dir`, and returns the temporary path. `ProcessorExecutor` replaces the original only if the rebuilt file is strictly smaller.

## What is preserved

- **Preserved identically**: every vCard property, header, and byte outside the extracted Base64 `PHOTO;` values, each photo's `"PHOTO;...:"` parameter prefix, and the file's line-ending style (`CRLF` vs `LF`).
- **May change**: Base64 text of extracted `PHOTO;` values (re-encoded from the optimized image bytes and re-folded to 74-character lines with a leading space on continuation lines).

## Metadata and `--no-meta`

`VcfProcessor` ignores `ProcessingOptions::preserve_metadata` on the vCard fields themselves (all contact properties remain untouched). However, `--no-meta` is forwarded to the Phase 2 image processors optimizing the extracted photos (for example stripping EXIF metadata from embedded JPEG photos).

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: implemented as raw byte equality (`read_file(a) == read_file(b)`), but **unreachable** from Phase 2 because `can_recompress()` is `false` (see [Verification](Verification)).
- **Automatic rebuild check**: `checks_own_rebuild()` is `false`, so in Phase 3 `ProcessorExecutor` automatically runs `compare_reextraction()`, confirming that re-extracting every `PHOTO;` from the rebuilt vCard yields the exact same multiset of fingerprints as the optimized photos written in.

## Damaged and unusual input

- **vCards with no Base64 `PHOTO;` entries (or whose Base64 decodes to 0 bytes)**: `prepare_extraction()` removes `temp_dir` and returns `std::nullopt`, skipping the file with `SkipReason::NothingToDo`.
- **Write failures**: if writing an extracted photo in `prepare_extraction()` or writing the rebuilt file in `finalize_extraction()` fails, `VcfProcessor` cleans up `temp_dir` (and any partial output) and throws `std::runtime_error`.

## Design choices

- **Preserving the file's line endings**: hardcoding `CRLF` previously mixed `CRLF` folded photo lines into `LF`-only vCard files; detecting whether `"\r\n"` occurs in the input preserves the original line-ending style (commit [`a17392e`](https://github.com/Snesnopic/chisel/commit/a17392e)).
- **`.vcard` alias**: added alongside `.vcf` to cover standard vCard files using the full extension (commit [`d2d96c2`](https://github.com/Snesnopic/chisel/commit/d2d96c2)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Only detects `PHOTO;` properties with `encoding=b` or `encoding=base64`; vCard 4.0 inline `PHOTO:data:image/...;base64,...` values (which lack a semicolon immediately after `PHOTO` and `encoding=b`/`base64`) are not extracted.
- Decodes Base64 with `TagLib::ByteVector::fromBase64()` rather than `Base64Utils::decode_canonical()`.
- Re-encodes and re-folds every extracted photo unconditionally in `finalize_extraction()`, even if its image did not shrink (relying on `ProcessorExecutor`'s strictly-smaller check to discard non-improving rebuilds).
- Does not override `is_signed()`.

## Source

- Header: [`libchisel/include/vcf_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/vcf_processor.hpp)
- Implementation: [`libchisel/src/processors/vcf_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/vcf_processor.cpp)
- Base64 codec used: [TagLib](https://github.com/taglib/taglib) (`TagLib::ByteVector::fromBase64` / `toBase64`)
