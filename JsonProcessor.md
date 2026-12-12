# JsonProcessor

`JsonProcessor` minifies strict JSON files using `yyjson`, removing insignificant whitespace while preserving all numeric literals exactly as written. Non-strict JSON variants (such as JSON with comments or trailing commas) are left untouched.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.json` | `application/json` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`
- Only `JsonProcessor` handles JSON.

## How it works

1. **Read input**: loads the entire input file into memory as a byte buffer.
2. **Parse strictly with raw numbers**: calls `yyjson_read_opts(buffer.data(), buffer.size(), YYJSON_READ_NUMBER_AS_RAW, nullptr, &err)`. Passing `YYJSON_READ_NUMBER_AS_RAW` keeps every number as its raw source text instead of parsing it into an `int64` or IEEE-754 `double`.
3. **Non-strict passthrough**: if `yyjson_read_opts()` returns `nullptr`, logs at `Info` (`"Not strict JSON, left as is: <msg> at <pos>"`), writes the original bytes unchanged to `output_path`, and returns so `ProcessorExecutor` leaves the original file untouched (`SkipReason::NoImprovement`).
4. **Serialize minified**: calls `yyjson_write(doc, 0, &out_len)` (flag `0`: compact output with no pretty-printing whitespace) and writes the result to `output_path`.

## What is preserved

- **Preserved identically**: JSON structure, object member order, array order, string values, `true`/`false`/`null` literals, and the exact textual spelling of every number (including trailing fractional zeros such as `19.90`, exponent notation such as `1e3`, and integers or decimals exceeding 64-bit `int64`/`double` precision).
- **May change**: insignificant whitespace (spaces, tabs, newlines) is removed, and string escape sequences are re-emitted in `yyjson_write()`'s compact canonical form.

## Metadata and `--no-meta`

`JsonProcessor` ignores `ProcessingOptions::preserve_metadata`. Standard JSON has no comments or separate metadata section.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)` (used by `--verify-checksums`): first checks raw byte equality (`read_file(a) == read_file(b)`) so non-strict files left untouched compare equal without parsing. Otherwise parses both files with `yyjson_read_file(..., YYJSON_READ_NUMBER_AS_RAW, nullptr, nullptr)`, writes both minified with `yyjson_write(..., 0, ...)`, and compares the resulting byte buffers with `memcmp`.
- No internal read-back check is performed inside `recompress()`.

## Damaged and unusual input

- **Invalid or non-strict JSON** (comments, trailing commas, single-quoted strings, syntax errors): `yyjson_read_opts()` fails, logged at `Info` with `yyjson`'s message and byte offset, and the input is copied unchanged.
- **I/O or serialization errors**: failing to open/read the input, failing `yyjson_write()`, or failing to write the output throws `std::runtime_error`.

## Design choices

- **Keeping numbers as raw text (`YYJSON_READ_NUMBER_AS_RAW`)**: parsing numbers into binary `int64`/`double` rounded values beyond 64-bit precision and rewrote forms such as `19.90` or `1e3`; keeping them as raw tokens preserves every number verbatim (commits [`d90cfb3`](https://github.com/Snesnopic/chisel/commit/d90cfb3), [`d586232`](https://github.com/Snesnopic/chisel/commit/d586232)).
- **Leaving non-strict JSON untouched**: JSONC and JSON5 files (for example config files with comments) are rejected by strict RFC 8259 parsing and logged at `Info` instead of failing with an error (commit [`5b7f50a`](https://github.com/Snesnopic/chisel/commit/5b7f50a)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Does not handle JSONC, JSON5, or NDJSON (newline-delimited JSON); any file that is not a single strict RFC 8259 JSON document is left untouched.
- Does not extract Base64 `data:` URIs or compressed assets embedded inside JSON strings.

## Source

- Header: [`libchisel/include/json_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/json_processor.hpp)
- Implementation: [`libchisel/src/processors/json_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/json_processor.cpp)
