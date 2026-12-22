# Adding a processor

Every file format in chisel is handled by a subclass of `IProcessor` ([`libchisel/include/processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/processor.hpp)) living in `libchisel/include/<format>_processor.hpp` and `libchisel/src/processors/<format>_processor.cpp`, listed in [`libchisel/CMakeLists.txt`](https://github.com/Snesnopic/chisel/blob/development/libchisel/CMakeLists.txt), and instantiated in [`ProcessorRegistry::ProcessorRegistry()`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/processor_registry.cpp).

## The `IProcessor` contract

Processor instances are owned by `ProcessorRegistry` and shared across worker threads. Implementations must be **stateless** across files; any per-file extraction state belongs in `ExtractedContent::extras` (`std::any`).

| Method | Required? | Contract |
| :--- | :--- | :--- |
| `get_name()` | Pure virtual | Human-readable processor name (used as logger tag, e.g. `"ChdProcessor"`). |
| `get_supported_mime_types()` | Pure virtual | `std::span<const std::string_view>` of exact MIME types this processor accepts. |
| `get_supported_extensions()` | Pure virtual | `std::span<const std::string_view>` of lowercase extensions including the leading dot (e.g. `".png"`). Matched case-insensitively as a fallback when MIME lookup finds no processor. |
| `get_category(extension)` | Pure virtual | The `FileCategory` (`Archive`, `Audio`, `Database`, `Document`, `Font`, `Image`, `Scientific`, `Video`) of one of its extensions, for the user interfaces; a processor covering more than one kind tells them apart by extension (e.g. `Mp4Processor`: `.m4a`/`.m4b` audio, the rest video). `ProcessorRegistry::category()` and `Chisel::category()` answer with the first registered processor that declares the extension. |
| `can_recompress()` | Pure virtual | `true` if the processor implements direct file recompression in Phase 2 (`recompress()`). |
| `can_extract_contents()` | Pure virtual | `true` if the processor extracts child files in Phase 1 (`prepare_extraction()`) and reassembles them in Phase 3 (`finalize_extraction()`). A processor can be recompress-only, extract-only, or both ("mixed"). |
| `recompress(input, output, options)` | Pure virtual | Writes a losslessly recompressed version of `input` to `output`. Only called when `can_recompress()` is `true`. Respect `options.preserve_metadata`, `options.iterations`, `options.iterations_large`, `options.keep_pixel_format`, and other format-relevant fields. Call `check_stop()` (`thread_pool.hpp`) in long loops: it throws `Interrupted` once a stop is requested. |
| `prepare_extraction(input_path)` | Virtual (default `std::nullopt`) | Only called when `can_extract_contents()` is `true`. Extracts processable children into a temporary directory and returns `ExtractedContent`, or `std::nullopt` if nothing can be extracted (or if the container is damaged). Populate `fixed_pixel_format` for extracted images whose color type and bit depth the container declares, and optionally `rebuild_cost` (in bytes) to guide scheduling priority. |
| `finalize_extraction(content, options)` | Virtual (default empty path) | Rebuilds the container from `content.original_path` (which Phase 3 updates to the Phase 2 result for mixed processors) and the modified files in `content.extracted_files`, cleans up `content.temp_dir`, and returns the path to the rebuilt temporary file (or an empty path if nothing changed or finalization was skipped). |
| `raw_equal(a, b)` | Pure virtual | Decodes or parses both files and returns `true` iff their semantic content is identical. Only called by `ProcessorExecutor` during Phase 2 (`can_recompress() == true`) unless `--no-verify-checksums` is given, on the first processor of a chain. |
| `is_signed(file_path)` | Virtual (default `false`) | Returns `true` if the file carries a digital signature or C2PA manifest that processing would invalidate. When `true` and `options.break_signatures` is `false`, Phase 1 skips the file with `SkipReason::Signed`. |
| `checks_own_rebuild()` | Virtual (default `false`) | Override to return `true` only if `finalize_extraction()` performs its own full read-back verification of the rebuilt container (as `ArchiveProcessor`, `OOXMLProcessor`, `OdfProcessor`, and `PdfProcessor` do). Otherwise the executor automatically re-extracts the rebuilt container via `prepare_extraction()` and compares fingerprints (`compare_reextraction()`). |

A pure container derives from `ContainerProcessor` instead of `IProcessor`: it fixes `can_recompress()` to `false` and supplies `recompress()` (throws `std::logic_error`) and `raw_equal()` (returns `false`), which the executor never calls. Such a processor implements the self-description methods, `prepare_extraction()` and `finalize_extraction()`.

## Registration and order

Add the new processor in `ProcessorRegistry::ProcessorRegistry()` (`libchisel/src/utils/processor_registry.cpp`):

```cpp
processors_.push_back(std::make_unique<MyFormatProcessor>());
```

Registration order is significant:

- For formats handled by multiple processors (for example `PngProcessor` followed by `ZopfliPngProcessor`), the executor chains them in exact registration order, and `ProcessorExecutor` uses `procs.front()` for Phase 1 capability queries (`can_extract_contents()`, `can_recompress()`) and Phase 2's `raw_equal()` check.
- If a format is covered by a general container processor (like `TagProcessor`) and also needs a dedicated recompressing processor (like `Mp4Processor` or `AsfProcessor`), remove the format from the general processor rather than relying on chaining, because `ProcessorExecutor` consults only `procs.front()` for container capabilities.

## Sharing one class across identical formats

When several formats share identical extraction or reinsertion logic and underlying library — differing only in extension or MIME type — put them in a single processor class rather than duplicating classes:

- `MimeProcessor` covers `.eml`, `.msg`, `.mht`, `.mhtml`, `.mbx`, and `.emlx`.
- `TagProcessor` covers AIFF, DSDIFF, DSF, WAV, Musepack, and TrueAudio via the shared `AudioMetadataUtil`.

## Damaged-input policy

Treat damaged, truncated, or malformed inputs as non-fatal:

- Log a `Warning` explaining what failed to decode (or `Info` for unsupported format variants) and leave the input untouched.
- For a recompressing processor, copy `input` to `output` unchanged (the strictly-smaller rule discards it).
- For an extracting processor, validate or decode the input *before* creating a temporary directory (or clean it up on failure) and return `std::nullopt`.
- Reserve `LogLevel::Error` and thrown exceptions for chisel's own failures (I/O errors writing outputs, encoder bugs, or read-back mismatches).
- Bound every size read from the file before using it. Compare a size with the bytes left (`size > end - pos`) instead of adding it to the position, which a 64-bit size can wrap back into the buffer; add offsets in 64 bits, since 32-bit builds wrap `size_t` sums; and don't allocate what a header promises before checking that the file can hold it (the bytes left, or the format's maximum expansion: 63 bytes per PCX RLE pair, about 1032 per deflated byte). Fuzzing after 2.1.0 found hangs, crashes and multi-gigabyte allocations from each of these, in about a dozen processors.

## Compiler warnings

chisel's own targets build with `-Wall -Wextra -Wpedantic -Wconversion -Wsign-conversion -Wshadow` (`/W4` on MSVC): `chisel_warnings()` in the root [`CMakeLists.txt`](https://github.com/Snesnopic/chisel/blob/development/CMakeLists.txt) takes off the global `-w`/`/W0` that Debug and Release add for third-party code and adds these flags to `libchisel`, `chisel`, `chisel_app`, `chisel_app_headless`, `chisel_win` and `chisel_fuzz`. Third-party include folders must reach `libchisel` as system headers, through its own `target_include_directories(libchisel SYSTEM PRIVATE ...)` call, so their warnings stay out. With Apple clang, `libchisel`, the CLI and `chisel_app` build with no compiler warning; a new processor should keep it that way.

## Fuzzing

`-DCHISEL_BUILD_FUZZERS=ON` builds `chisel_fuzz` ([`fuzz/processor_fuzzer.cpp`](https://github.com/Snesnopic/chisel/blob/development/fuzz/processor_fuzzer.cpp)), a libFuzzer harness that feeds each input to the processor whose `get_name()` is in `CHISEL_FUZZ_PROCESSOR`, through `prepare_extraction()`/`finalize_extraction()` when it extracts and `recompress()`/`raw_equal()` when it recompresses, with `iterations` set to 1. It needs clang with libFuzzer (Homebrew LLVM on macOS, not Apple clang), the whole build configured with `-fsanitize=address,undefined,fuzzer-no-link` in `CMAKE_C_FLAGS` and `CMAKE_CXX_FLAGS`, `ENABLE_OPTIVORBIS=OFF`, `CHISEL_BUILD_CLI=OFF` and `RelWithDebInfo` (no LTO). A run, with a folder of real files of the format as seeds:

```sh
CHISEL_FUZZ_PROCESSOR=MyFormatProcessor \
ASAN_OPTIONS=detect_leaks=0:detect_container_overflow=0:allocator_may_return_null=1 \
UBSAN_OPTIONS=print_stacktrace=1:halt_on_error=1 \
chisel_fuzz -max_total_time=600 -max_len=131072 -timeout=30 -rss_limit_mb=3072 corpus/ seeds/
```

`detect_container_overflow=0` avoids false positives from libFuzzer's own libc++. Some third-party libraries trip UBSan on their first input (signed shifts in TagLib's Shorten reader, function-pointer casts in libmkclean's corec and openjpeg, display-only integer and float conversions in MACLib's `APEHeader.cpp`, and wrapping arithmetic in libFLAC's `fixed.c`/`lpc.c` on damaged streams), so a run of a processor that goes through them needs an UBSan suppressions file for those patterns. Check every artifact against a Release `chsl` before calling it a bug: a 4 GiB dictionary in a legacy `.lzma` header is only virtual memory there, and an image that really decodes to gigabytes isn't a bug.

## Temporary file names

Never build temporary file or directory names from the full original filename: filesystems cap filename components at 255 bytes, and third-party libraries append their own suffixes. Always use the helpers in [`libchisel/include/file_utils.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/file_utils.hpp):

- `short_name(path)` (at most 32 UTF-8 bytes of stem + extension up to 16 bytes),
- `temp_name(path, tag, extension)`,
- `make_temp_dir_for(input_path, prefix)` and `cleanup_temp_dir(dir, tag)`.

## Dependencies and static linking

Any new third-party library must build and link **statically** (`BUILD_SHARED_LIBS` is forced `OFF` globally). CI's `verify-static-linking` job fails if `chsl` or `Chisel.exe` dynamically links any non-system library.

## Implementing `raw_equal()`

For any processor with `can_recompress() == true`, override `raw_equal(a, b)` so the integrity check verifies bit-exact preservation of the format's semantic content (decoded pixels, decoded PCM samples, unpacked records, decompressed streams, or canonical parsed structure). `raw_equal()` is pure virtual, so a recompressing processor doesn't build without one.

## Validation

chisel has no unit test suite (no gtest, Catch2, or CTest). Validation is end-to-end:

- CI builds the multi-platform matrix, runs `verify-static-linking`, and runs the built `chsl` binary recursively over a sample corpus with `--log-level=ALL --log-file chisel.log`, failing the job if any `[ERROR]` line appears in the log.
- A second corpus is public, so anyone can run it ([`tests/public-corpus/`](https://github.com/Snesnopic/chisel/tree/development/tests/public-corpus), commit [`d9e2886`](https://github.com/Snesnopic/chisel/commit/d9e2886)): 3,292 downloads pinned by URL and SHA-256, from PngSuite, the JPEG XL conformance files, the IETF FLAC test files, the OPF format corpus, the test files of pdf.js and Apache POI, and BMP Suite. `fetch.py` downloads them and `check.py` runs `chsl` on them, then checks every changed file with decoders that aren't chisel's own, such as Pillow, pypng, olefile, `flac`, ffmpeg, `qpdf` and `mutool`. CI runs it on Linux, macOS and Windows. Add sample files there when a new format has some with a free license.
- When developing a new processor, test `chsl` with the default options and with `--no-meta`, at `--log-level=ALL`, against representative real files (valid, edge-case, and damaged inputs), check that outputs decode identically with a reference tool for the format, and confirm zero `[ERROR]` lines and no size regressions.
- [`tests/benchmark/`](https://github.com/Snesnopic/chisel/tree/development/tests/benchmark) (commit [`19f356c`](https://github.com/Snesnopic/chisel/commit/19f356c)) holds the benchmark behind the README's tables: 47 public files pinned by SHA-256, on which `bench.py` runs `chsl`, fox, Leanify and ECT, then checks that every changed file still has the same content.
- `get_category()` has to give every extension the processor declares a category: the desktop apps group files by it.
