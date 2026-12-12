# Format detection

chisel matches each file to processors by inspecting its content first and falling back to its file extension only when no registered processor accepts the detected MIME type.

## `MimeDetector`

`MimeDetector` ([`libchisel/src/utils/mime_detector.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/mime_detector.cpp)) exposes two static overloads:

- `MimeDetector::detect(const std::filesystem::path& path)`: detects the MIME type of a file on disk.
- `MimeDetector::detect(std::span<const uint8_t> data)`: detects the MIME type of an in-memory buffer directly via `qadmimes::MimeDetector::detect(data)`.

For files on disk, `MimeDetector::detect(path)` delegates to [`qadmimes`](https://github.com/Snesnopic/qadmimes), a vendored content-sniffing and extension-rule library. If detection throws an exception, `MimeDetector` logs an `Error` and returns `"application/octet-stream"`.

### Special case: ZArchive (`.wua` and `.zar`)

Before calling `qadmimes`, `MimeDetector::detect(path)` runs `is_zarchive(path)`:

1. If the lowercase extension is `.wua`, it immediately returns `"application/x-zarchive"` (the `.wua` extension is used only by Cemu's ZArchive format).
2. If the lowercase extension is `.zar`, it opens the file (requiring at least 4 bytes) and checks either the first 4 bytes for the zstd frame magic (`28 B5 2F FD`) or the last 4 bytes for the ZArchive footer magic (`16 9F 52 D6`). If either matches, it returns `"application/x-zarchive"`.

This pre-check exists because a ZArchive whose first block is zstd-compressed begins with a raw zstd frame header, which `qadmimes` would otherwise classify as `application/zstd` and route to `ZstdProcessor` instead of `ZarchiveProcessor`.

## Lookup in `ProcessorRegistry`

`ProcessorRegistry` ([`libchisel/src/utils/processor_registry.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/processor_registry.cpp)) stores all registered `IProcessor` instances in a fixed vector. Both `ProcessorExecutor` (in all three phases) and `chisel_app::Session` look up processors in two steps:

1. **MIME lookup**: `registry.find_by_mime(MimeDetector::detect(path))` scans every registered processor in registration order and collects every processor whose `get_supported_mime_types()` contains an exact string match for the detected MIME type.
2. **Extension fallback**: if `find_by_mime()` returns an empty vector, `registry.find_by_extension(path.extension().string())` scans every registered processor in registration order and collects every processor whose `get_supported_extensions()` matches the extension (requiring a leading `.` and comparing ASCII characters case-insensitively).

Formats without a dedicated `qadmimes` rule (such as `.chd`, `.cso`, `.zso`, or `.gft`), or formats whose sniffed type is `"application/octet-stream"`, are matched through this extension fallback. Because lookup preserves registration order, `procs.front()` is always the earliest registered matching processor, and every processor in `procs` runs in that same order.

A subtlety of the two-step lookup is that when `qadmimes` returns a MIME type that *is* supported by some processor, the extension fallback does not run. For example, `.vsdx` is declared in `OOXMLProcessor`'s extension list without its sniffed MIME type because that MIME type is shared with binary `.vsd` files, and `.ogv` files sniffed by `qadmimes` as `audio/ogg` still reach `OggProcessor` because `OggProcessor` declares `audio/ogg`.

## `Chisel::isCompatible`

`Chisel::isCompatible(const std::filesystem::path& path)` ([`libchisel/src/utils/chisel.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/chisel.cpp)) checks whether a file is processable by any registered processor using the same two-step rule as `ProcessorExecutor`:

1. Returns `false` if `path` is not a regular file (or `std::filesystem::is_regular_file` reports an error).
2. Returns `true` if `registry.supports_mime(MimeDetector::detect(path))` is true or `!registry.find_by_extension(path.extension().string()).empty()`.
3. Catches `std::exception` and returns `false` on unreadable files or detection failures.

Note that `isCompatible()` checks only format support; it does not check whether a file is empty, junk, read-only, digitally signed, or a container with no extractable content.
