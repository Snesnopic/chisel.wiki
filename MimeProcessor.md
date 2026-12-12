# MimeProcessor

`MimeProcessor` is a pure container processor for MIME-structured email and web-archive formats (`.eml`, `.emlx`, `.mht`, `.mhtml`, `.mbx`, and MIME `.msg`). It extracts canonical Base64-encoded MIME parts into temporary files so chisel's other processors can optimize embedded images, PDFs, archives, and documents, then re-encodes them at 76 characters per line using the file's original line-ending style (and updates Apple Mail's leading byte count on `.emlx` files).

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.eml`, `.msg`, `.mht`, `.mhtml`, `.mbx`, `.emlx` | `message/rfc822`, `application/vnd.ms-outlook`, `multipart/related`, `message/x-mixed-replace` |

- `can_recompress()`: `false`
- `can_extract_contents()`: `true`
- Only `MimeProcessor` handles these MIME types and extensions.

`MimeProcessor` shares `Base64Utils` (`base64_utils.cpp`, providing `decode_canonical()` and `encode()`) with [XmlProcessor](XmlProcessor) and [DataUriProcessor](DataUriProcessor).

## How it works

### Phase 1: Extraction (`prepare_extraction`)

1. **Line-by-line MIME scan**: reads the file line by line with `std::getline()`, appending `'\n'` to reconstruct each line and noting whether any line ends with `'\r'` (`state->line_break = crlf ? "\r\n" : "\n"`).
2. **Part boundary and header tracking**: starts in header mode (`in_headers = true`). An empty line switches to body mode (`in_headers = false`), and any line starting with `"--"` flushes any accumulated Base64 body and resets `in_headers = true`, `is_base64 = false`. Inside headers, any line matching the case-insensitive regex `^\s*Content-Transfer-Encoding:\s*base64\s*$` sets `is_base64 = true`.
3. **Canonical Base64 decode (`flush_b64`)**: on reaching a `"--"` boundary or EOF after a Base64 part, strips whitespace (`std::isspace`) and calls `Base64Utils::decode_canonical()` (requiring non-empty input, length divisible by 4, and exact round-trip `encode(decode(s)) == s`):
   - If canonical: writes the decoded bytes to `mime_asset_<random>.bin` inside `temp_dir` (`"MIME"`), flushes preceding text into a `TextChunk`, and appends a `Base64Chunk` referencing the extracted file.
   - If non-canonical (stray characters, mid-stream padding, malformed length, or non-zero padding bits): leaves the raw Base64 text verbatim inside the surrounding `TextChunk`.
4. **Empty check**: if no canonical Base64 parts were extracted, deletes `temp_dir` and returns `std::nullopt` (`SkipReason::NothingToDo`).

### Phase 2: Recursive optimization

`ProcessorExecutor` identifies each extracted `mime_asset_*.bin` file by MIME sniffing (`MimeDetector`) and dispatches it to the matching processor (images, PDFs, archives, documents, nested emails, and so on).

### Phase 3: Reassembly (`finalize_extraction`)

1. **Re-encode parts**: writes each `TextChunk` verbatim and reads each `Base64Chunk`'s file back from disk, encoding it with `Base64Utils::encode()` wrapped at **76 characters per line** terminated by `state->line_break` (`"\r\n"` or `"\n"`).
2. **Apple Mail `.emlx` byte-count update**: when the input's extension is `.emlx`, calls `update_emlx_length()`:
   - Reads the original file's first line, expecting 1 to 15 ASCII digits optionally followed by trailing spaces (Apple Mail's message byte count preceding the RFC 822 message and trailing XML plist).
   - Adjusts the count by `rebuilt_size - original_size` (failing if negative), pads the updated number with trailing spaces to at least the original field width, and rewrites the file.
   - If the first line does not match the expected format or writing fails, logs a `Warning` (`"Unexpected .emlx length line, left as is"`), deletes the temporary file, and returns `{}`.
3. **Cleanup**: removes `temp_dir` and returns the temporary output path. `ProcessorExecutor` replaces the original only if the rebuilt file is strictly smaller.

## What is preserved

- **Preserved identically**: all MIME headers, boundary markers, non-Base64 parts, non-canonical Base64 parts, trailing `.emlx` XML plist metadata, and the file's line-ending convention (`CRLF` vs `LF`).
- **May change**: Base64 wrapping of extracted parts (re-encoded to 76-character lines), the encoded bytes of extracted parts optimized in Phase 2, and the leading byte-count header of `.emlx` files (updated to match the new message size). Note that `std::getline()` always appends `'\n'` when building `TextChunk`s, so a file without a trailing newline gains one at EOF if rebuilt.

## Metadata and `--no-meta`

`MimeProcessor` ignores `ProcessingOptions::preserve_metadata` on the MIME envelope and headers (no email headers or `.emlx` plist fields are removed). However, `--no-meta` is forwarded to the Phase 2 processors optimizing extracted attachments (such as stripping EXIF from attached photos).

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)`: implemented (`parse_mime_memory()` parses both files into `TextChunk` strings and canonical-Base64-decoded byte vectors and checks exact sequence equality), but **unreachable** from Phase 2 because `can_recompress()` is `false` (see [Verification](Verification)).
- **Automatic rebuild check**: `checks_own_rebuild()` is `false`, so in Phase 3 `ProcessorExecutor` automatically runs `compare_reextraction()`, confirming that re-running `prepare_extraction()` on the rebuilt MIME file yields the exact same multiset of attachment fingerprints.

## Damaged and unusual input

- **Digitally signed (`is_signed()`)**: scans lines for a `Content-Type:` header (case-insensitive) containing `multipart/signed` (S/MIME or PGP/MIME) or `pkcs7-mime` (S/MIME). DKIM signature headers are not treated as signatures. Signed messages are skipped in Phase 1 with `SkipReason::Signed` unless `--break-signatures` is given.
- **Non-canonical Base64 parts**: left untouched as raw text rather than extracted, preventing corruption of malformed parts or false re-extraction mismatches.
- **Malformed `.emlx` length header**: logged at `Warning`, temporary output removed, and returns `{}` (original left untouched).
- **Unreadable file or no extractable Base64 parts**: returns `std::nullopt` (`SkipReason::NothingToDo`).
- **Write errors**: throws `std::runtime_error` in `prepare_extraction()` (cleaning up `temp_dir`); logs `Error`, removes partial output, and returns `{}` in `finalize_extraction()`.

## Design choices

- **Canonical Base64 gate (`Base64Utils::decode_canonical`)**: extracting a part whose Base64 contains stray characters or mid-stream padding would re-encode to different bytes and fail rebuild verification; leaving non-canonical parts untouched avoids corrupting them (commit `2718168`).
- **Preserving line endings**: re-encoding Base64 lines using the file's detected `CRLF`/`LF` convention avoids mixing line-ending styles (commit [`552bcc2`](https://github.com/Snesnopic/chisel/commit/552bcc2)).
- **Apple Mail `.emlx` length maintenance**: `.emlx` prefixes the RFC 822 message with a byte count so Apple Mail can locate the trailing XML plist; adjusting that count in `update_emlx_length()` keeps `.emlx` files valid after attachments shrink (commit [`496d4af`](https://github.com/Snesnopic/chisel/commit/496d4af)).
- **Single class for MIME-family formats**: `.eml`, `.msg`, `.mht`, `.mhtml`, `.mbx`, and `.emlx` share identical MIME extraction and reinsertion logic and are handled together in `MimeProcessor` (commits [`3f4c48a`](https://github.com/Snesnopic/chisel/commit/3f4c48a), [`496d4af`](https://github.com/Snesnopic/chisel/commit/496d4af)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Treats any line beginning with `"--"` as a MIME boundary rather than matching the exact `boundary=` parameter from the enclosing `Content-Type` header; a Base64 body cannot legitimately start with `"--"`, though a plain-text line starting with `"--"` inside a non-Base64 part resets the header parser state until the next blank line.
- Extracts attachments with a `.bin` extension (relying on `MimeDetector`'s content sniffing in Phase 2 rather than the `Content-Type` or `filename=` header), so attachments whose formats rely solely on extension fallback may not be recognized.
- Binary Microsoft Outlook `.msg` files (which are CFBF containers rather than RFC 822 text) match `.msg` by extension, find no Base64 MIME parts, and are skipped with `SkipReason::NothingToDo` (unless matched to [CfbfProcessor](CfbfProcessor) by MIME sniffing `application/x-ole-storage`).
- `is_signed()` checks only single-line `Content-Type:` headers (not folded continuation lines where `multipart/signed` or `pkcs7-mime` appears on a subsequent indented line).

## Source

- Header: [`libchisel/include/mime_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/mime_processor.hpp)
- Implementation: [`libchisel/src/processors/mime_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/mime_processor.cpp)
- Shared Base64 utility: [`libchisel/include/base64_utils.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/base64_utils.hpp), [`libchisel/src/utils/base64_utils.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/base64_utils.cpp)
