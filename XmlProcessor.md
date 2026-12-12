# XmlProcessor

`XmlProcessor` is a mixed processor for XML-based formats (including SVG, XHTML, KML, GPX, COLLADA, RSS, Atom, XMP, FictionBook, and XSLT). It shrinks files in two ways: it minifies well-formed ASCII-compatible XML by dropping redundant whitespace inside tags and around the root element without altering any content, and it extracts Base64-encoded image and font `data:` URIs so chisel's other processors can optimize them before reinserting smaller payloads.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.xml`, `.xhtml`, `.svg`, `.kml`, `.gpx`, `.dae`, `.rss`, `.atom`, `.xmp`, `.fb2`, `.xsl`, `.xslt` | `application/xml`, `text/xml`, `text/xsl`, `application/xhtml+xml`, `image/svg+xml`, `application/vnd.google-earth.kml+xml`, `application/gpx+xml`, `model/vnd.collada+xml`, `application/rss+xml`, `application/atom+xml`, `application/rdf+xml`, `application/x-fictionbook+xml` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `true`
- Only `XmlProcessor` handles these formats.

Because `XmlProcessor` is a mixed [container](Containers), Phase 1 extracts embedded Base64 `data:` URIs, Phase 2 minifies the XML file itself and optimizes every extracted asset, and Phase 3 splices shrunken `data:` URI payloads back into Phase 2's kept XML output (see [Processing-pipeline](Processing-pipeline)). `XmlProcessor` shares its `data:` URI extraction and reinsertion utility (`data_uri.cpp`) with [DataUriProcessor](DataUriProcessor) and `Base64Utils` (`base64_utils.cpp`) with [DataUriProcessor](DataUriProcessor) and [MimeProcessor](MimeProcessor).

## How it works

### Phase 1: Data URI extraction (`prepare_extraction`)

1. **Scan for Base64 `data:` URIs (`extract_data_uris`)**: reads the XML file and searches for `"data:"` immediately preceded by `"`, `'`, or `(` (quoted attribute/string or CSS `url(...)`), followed by `<type>/<subtype>...;base64,`, and terminated by the matching quote or `)`. Whitespace inside the Base64 payload is allowed only when quoted; trailing whitespace before `)` is skipped for `url(...)`.
2. **Filter media types**: keeps only `image/*`, `font/*`, and `application/*font*`. Derives the temporary file extension from the subtype by stripping any leading `x-` or `font-`, dropping any `+...` suffix, and keeping ASCII alphanumeric characters (falling back to `.bin`).
3. **Deduplicate and validate**: strips whitespace (`' '`, `\t`, `\n`, `\r`, `\f`), deduplicates identical payloads by `(std::hash<std::string>, compact_length)`, and decodes via `Base64Utils::decode_canonical()` (requiring non-empty input, length divisible by 4, and exact round-trip `encode(decode(s)) == s`).
4. **Write temporary files**: lazily creates `temp_dir` (`"XML"`) before writing the first valid asset as `asset_<n><ext>`. Always returns an `ExtractedContent` (with empty `extracted_files` if no data URIs were extracted).

### Phase 2: XML minification (`recompress`)

1. **Encoding check (`ascii_compatible`)**: skips a UTF-8 BOM (`EF BB BF`) if present, rejects UTF-16/UTF-32 (leading NUL byte in the first two bytes, or `FE FF` / `FF FE` BOM), and when an `<?xml ...?>` declaration carries an `encoding` attribute, verifies its lowercased value starts with one of 20 ASCII-compatible prefixes (`utf-8`, `utf8`, `us-ascii`, `ascii`, `iso-8859-`, `iso8859-`, `iso_8859-`, `latin`, `windows-125`, `cp125`, `shift_jis`, `shift-jis`, `sjis`, `euc-`, `gb2312`, `gbk`, `gb18030`, `big5`, `koi8-`, `macintosh`).
2. **Well-formedness and minification (`minify_xml`)**:
   - Rejects any control byte `< 0x20` other than `\t`, `\n`, and `\r`.
   - Copies the UTF-8 BOM, XML declaration (checked against the `version` / `encoding` / `standalone` grammar), processing instructions (target not `xml`), `<!DOCTYPE ...>` (at most one, before the root element, with optional `SYSTEM`/`PUBLIC` literals and `[...]` internal subset), comments (`<!--...-->`), `<![CDATA[...]]>` inside elements, all element text content, and all attribute names, quotes, and values byte-for-byte.
   - Drops whitespace outside the root element (around prolog constructs and after the closing root tag; non-whitespace text outside the root fails validation).
   - Collapses whitespace inside start/empty-element tags to a single space before each attribute, removes whitespace around `=` and before `>`/`/>`, and removes whitespace inside closing tags (`</name>`).
   - Validates matching opening/closing tag names, a single root element, and absence of `<` inside attribute values.
3. **Write or passthrough**: if the document is not ASCII-compatible or fails `minify_xml()`, logs at `Debug` and writes the original bytes unchanged.

### Phase 3: Data URI reinsertion (`finalize_extraction`)

1. **Read current XML**: reads `content.original_path`, which `ProcessorExecutor` redirects to the kept Phase 2 minified output if Phase 2 shrank the file (tag minification never alters quoted data URI payloads).
2. **Reinsert shrunken payloads (`reinsert_data_uris`)**: for each extracted asset whose file on disk shrank (`0 < bytes.size() < asset.decoded_size`), Base64-encodes the optimized bytes with `Base64Utils::encode()` (no line breaks) and replaces every occurrence matching `(payload_hash, payload_length)` in the text.
3. **Cleanup and output**: deletes `temp_dir`. If no payload shrank, returns an empty path (letting `ProcessorExecutor` keep Phase 2's minified XML if it shrank); otherwise writes the rebuilt XML to a temporary file and returns it.

## What is preserved

- **Preserved identically**: UTF-8 BOM, XML declaration, `<!DOCTYPE>` (including internal subset), processing instructions, XML comments, `<![CDATA[...]]>` sections, element and attribute order, exact attribute quote style (`"` vs `'`), entity references, all text nodes inside the root element (including indentation and line endings inside text content), and any non-shrunken or non-canonical `data:` URI.
- **May change**: whitespace outside the root element, whitespace inside opening/empty/closing tags, and Base64 payloads of embedded image/font `data:` URIs whose decoded files shrank in Phase 2 (re-encoded without line breaks).

## Metadata and `--no-meta`

`XmlProcessor` ignores `ProcessingOptions::preserve_metadata` on the XML document itself: comments, processing instructions, XML declarations, and DOCTYPE declarations are always preserved byte-for-byte. However, `--no-meta` applies to image and font assets extracted from `data:` URIs when they are optimized in Phase 2.

## Verification

- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)` (called in Phase 2 when `--verify-checksums` is set): fast-paths byte equality (`*text_a == *text_b`); otherwise parses both files with [pugixml](https://github.com/zeux/pugixml) using verbatim flags (`parse_cdata | parse_pi | parse_comments | parse_declaration | parse_doctype | parse_ws_pcdata` — disabling entity unescaping, line-ending normalization, and attribute whitespace normalization), flattens both trees in document order with node depths, and checks that every node's depth, type, name, value, and ordered attribute names and values match identically.
- **Phase 3 rebuild check**: `checks_own_rebuild()` is `false`, so `ProcessorExecutor` automatically runs `compare_reextraction()` on any rebuilt XML containing reinserted `data:` URIs.

## Damaged and unusual input

- **Digitally signed (`is_signed()`)**: checks via `file_contains()` for the XML Digital Signatures namespace `"http://www.w3.org/2000/09/xmldsig#"` or the SVG C2PA manifest namespace `"http://c2pa.org/manifest"`. Skipped in Phase 1 with `SkipReason::Signed` unless `--break-signatures` is given.
- **Non-ASCII-compatible encoding (UTF-16/UTF-32 or unknown `encoding`), control characters `< 0x20` (other than `\t`/`\n`/`\r`), or malformed XML**: `recompress()` logs at `Debug` (`"Not a well-formed ASCII-compatible document, left as is"`) and copies the original bytes unchanged.
- **Non-canonical Base64 data URIs**: skipped by `extract_data_uris()` and left verbatim.
- **I/O errors**: `recompress()` throws `std::runtime_error` if reading input or writing output fails; `finalize_extraction()` logs `Error`, removes any partial output, and returns `{}`.

## Design choices

- **Custom byte-preserving minifier instead of `pugixml` re-serialization**: `pugixml` normalizes entities, line endings, and quotes, and an earlier implementation dropped XML declarations, comments, DOCTYPEs, and processing instructions (commits [`2608cc3`](https://github.com/Snesnopic/chisel/commit/2608cc3), [`64b007c`](https://github.com/Snesnopic/chisel/commit/64b007c)). The custom scanner modifies only inter-attribute/tag whitespace and prolog/epilog whitespace while copying all content bytes verbatim.
- **Rejecting XML with control characters**: characters below `0x20` other than tab, LF, and CR are illegal in XML 1.0 and can cause `pugixml` verification failures; rejecting them in `minify_xml()` leaves such files untouched (commit [`ea773e3`](https://github.com/Snesnopic/chisel/commit/ea773e3)).
- **Sharing `data_uri.cpp` with [DataUriProcessor](DataUriProcessor)**: both processors extract and reinsert deduplicated canonical Base64 image/font `data:` URIs using the same scanner so HTML, CSS, Markdown, SVG, and XML behave identically (commit [`42ad568`](https://github.com/Snesnopic/chisel/commit/42ad568)).
- **Handling XML without embedded data URIs cleanly**: returning `ExtractedContent` with an empty list lets Phase 2 minify the XML and Phase 3 commit Phase 2's kept result without error (commit [`1e84c3b`](https://github.com/Snesnopic/chisel/commit/1e84c3b)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Does not strip indentation whitespace inside elements (only whitespace inside tags and outside the root element is removed), because whitespace-only text nodes can be significant in XML/SVG/XHTML.
- Leaves UTF-16, UTF-32, and encodings outside the 20 ASCII-superset prefixes untouched during minification.
- Does not extract URL-encoded (non-`;base64`) `data:` URIs, unquoted `data:` URIs outside CSS `url(...)`, or `data:` URIs whose media type is neither `image/*`, `font/*`, nor `application/*font*`.
- Data URI deduplication keys on `(std::hash<std::string>, compact_length)` without re-comparing full strings on hash collision.

## Source

- Header: [`libchisel/include/xml_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/xml_processor.hpp)
- Implementation: [`libchisel/src/processors/xml_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/xml_processor.cpp)
- Shared data URI utility: [`libchisel/include/data_uri.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/data_uri.hpp), [`libchisel/src/utils/data_uri.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/data_uri.cpp)
- Shared Base64 utility: [`libchisel/include/base64_utils.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/base64_utils.hpp), [`libchisel/src/utils/base64_utils.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/base64_utils.cpp)
- Verification parser: [pugixml](https://github.com/zeux/pugixml)
