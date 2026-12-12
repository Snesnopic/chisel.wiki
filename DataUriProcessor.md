# DataUriProcessor

`DataUriProcessor` is a pure container processor for HTML, CSS, and Markdown files. It leaves all surrounding markup and text untouched, extracting only Base64-encoded image and font `data:` URIs so chisel's other processors can optimize them, and splices back any payload that became smaller.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.html`, `.htm`, `.css`, `.md`, `.markdown` | `text/html`, `text/css`, `text/markdown` |

- `can_recompress()`: `false`
- `can_extract_contents()`: `true`
- Only `DataUriProcessor` handles these formats.

`DataUriProcessor` shares its `data:` URI scanner and reinserter (`data_uri.cpp`) with [XmlProcessor](XmlProcessor) and its `Base64Utils` encoder/decoder (`base64_utils.cpp`) with [XmlProcessor](XmlProcessor) and [MimeProcessor](MimeProcessor).

## How it works

### Phase 1: Extraction (`prepare_extraction`)

1. **Scan for Base64 `data:` URIs (`extract_data_uris`)**: reads the file as raw bytes and calls `extract_data_uris()` ([`libchisel/src/utils/data_uri.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/data_uri.cpp)). Matches `"data:"` immediately preceded by `"`, `'`, or `(` (a quoted attribute/string or CSS `url(...)`), followed by `<type>/<subtype>...;base64,`, and closed by the matching quote or `)`. Whitespace inside the Base64 payload is permitted only when quoted; trailing whitespace before `)` is allowed for `url(...)`.
2. **Filter media types**: extracts only `image/*`, `font/*`, and `application/*font*`. Derives the temporary file extension from the subtype by stripping a leading `x-` or `font-`, truncating at `+`, and keeping ASCII alphanumeric characters (falling back to `.bin`).
3. **Deduplicate and validate**: removes whitespace (`' '`, `\t`, `\n`, `\r`, `\f`) from the Base64 text, deduplicates identical payloads by `(std::hash<std::string>, compact_length)`, and decodes with `Base64Utils::decode_canonical()` (requiring non-empty text, length divisible by 4, and exact round-trip `encode(decode(s)) == s`).
4. **Write temporary files**: lazily creates `temp_dir` (`"datauri"`) before writing the first valid asset as `asset_<n><ext>`. Always returns an `ExtractedContent` (with an empty `extracted_files` list if no eligible data URIs were found).

### Phase 2: Recursive optimization

`ProcessorExecutor` runs the full pipeline on each extracted image or font file (for example [PngProcessor](PngProcessor) + [ZopfliPngProcessor](ZopfliPngProcessor), [JpegProcessor](JpegProcessor), [WebpProcessor](WebpProcessor), [OptigifProcessor](OptigifProcessor), [XmlProcessor](XmlProcessor) for inline SVGs, [WoffProcessor](WoffProcessor), or [Woff2Processor](Woff2Processor)).

### Phase 3: Reinsertion (`finalize_extraction`)

1. **Re-encode shrunken assets (`reinsert_data_uris`)**: re-reads the source file and checks every extracted asset. For each asset whose file on disk shrank (`0 < bytes.size() < asset.decoded_size`), encodes the optimized bytes with `Base64Utils::encode()` (standard Base64 with `=` padding and no line breaks) and splices it into every occurrence matching `(payload_hash, payload_length)`.
2. **Cleanup and output**: removes `temp_dir`. If no asset shrank, returns an empty path (leaving the original untouched); otherwise writes the rebuilt text to a temporary file and returns its path. `ProcessorExecutor` replaces the original only if the rebuilt file is strictly smaller.

## What is preserved

- **Preserved identically**: every byte outside replaced `data:` URI payloads (all HTML, CSS, and Markdown syntax, whitespace, comments, line endings, and quotes), plus any `data:` URI whose decoded payload did not shrink or failed canonical Base64 validation.
- **May change**: only the Base64 payload bytes of `image/*`, `font/*`, and `application/*font*` `data:` URIs whose extracted files shrank in Phase 2 (re-encoded without embedded whitespace/line breaks).

## Metadata and `--no-meta`

`DataUriProcessor` ignores `ProcessingOptions::preserve_metadata` on the enclosing HTML, CSS, or Markdown file (comments and markup are never stripped). However, `--no-meta` applies to the extracted image and font assets optimized in Phase 2.

## Verification

- `get_raw_checksum()`: returns `""`. `raw_equal()` is not overridden and is never called by `ProcessorExecutor` because `can_recompress()` is `false` (see [Verification](Verification)).
- **Automatic rebuild check**: `checks_own_rebuild()` is `false`, so in Phase 3 `ProcessorExecutor` runs `compare_reextraction()`, verifying that re-running `prepare_extraction()` on the rebuilt file recovers the exact same multiset of asset fingerprints that went into `finalize_extraction()`.

## Damaged and unusual input

- **Unreadable file or no eligible `data:` URIs**: `prepare_extraction()` returns an `ExtractedContent` with 0 extracted files and no temporary directory; `finalize_extraction()` returns `{}` so the original file stays untouched.
- **Non-canonical Base64** (stray characters, invalid padding, length not a multiple of 4, non-zero trailing pad bits): skipped by `Base64Utils::decode_canonical()` and left verbatim.
- **Unquoted data URIs outside `url(...)`, whitespace inside unquoted `url(...)` payloads, or non-Base64 data URIs**: ignored and left verbatim.
- **Write error in `finalize_extraction()`**: logs `Error`, removes any partial temporary file, and returns `{}`.

## Design choices

- **No HTML/CSS/Markdown minification**: `DataUriProcessor` touches only Base64 `data:` URI payloads so markup, scripts, and whitespace-sensitive Markdown stay byte-identical (commit [`42ad568`](https://github.com/Snesnopic/chisel/commit/42ad568)).
- **Canonical Base64 requirement (`decode_canonical`)**: avoids altering malformed or non-standard Base64 payloads whose decoded bytes would not round-trip back to the original string.
- **Shared `data_uri.cpp` helper**: reusing the same extraction and reinsertion code as [XmlProcessor](XmlProcessor) guarantees consistent scanning, deduplication, and media-type filtering across HTML, CSS, Markdown, SVG, and XML (commit [`42ad568`](https://github.com/Snesnopic/chisel/commit/42ad568)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Does not minify HTML, CSS, or Markdown text itself.
- Extracts only `image/*`, `font/*`, and `application/*font*` Base64 `data:` URIs that are quoted (`"..."`, `'...'`) or inside CSS `url(...)`.
- Does not extract URL-encoded (non-`;base64`) `data:` URIs (such as percent-encoded inline SVGs).
- Deduplication keys on `(std::hash<std::string>, compact_length)` without re-comparing full payload strings on hash collision.
- Does not override `is_signed()`.

## Source

- Header: [`libchisel/include/data_uri_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/data_uri_processor.hpp)
- Implementation: [`libchisel/src/processors/data_uri_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/data_uri_processor.cpp)
- Shared data URI utility: [`libchisel/include/data_uri.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/data_uri.hpp), [`libchisel/src/utils/data_uri.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/data_uri.cpp)
- Shared Base64 utility: [`libchisel/include/base64_utils.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/base64_utils.hpp), [`libchisel/src/utils/base64_utils.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/base64_utils.cpp)
