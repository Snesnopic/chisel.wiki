# Events and library API

`libchisel` exposes two ways to drive the pipeline: directly via `ProcessorRegistry`, `EventBus`, and `ProcessorExecutor` (used by `chsl` and `chisel_app`), or through the simplified blocking `Chisel` facade ([`libchisel/include/chisel.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/chisel.hpp)).

## `EventBus`

`EventBus` ([`libchisel/include/event_bus.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/event_bus.hpp)) is a minimal thread-safe, type-indexed publish/subscribe bus:

- `subscribe<Event>(std::function<void(const Event&)> handler)` registers a callback under `std::type_index(typeid(Event))`.
- `publish<Event>(const Event& event)` copies the subscriber list under an internal mutex and invokes each callback outside the lock.

Because `ProcessorExecutor` publishes from `ThreadPool` worker threads, subscriber callbacks can run concurrently from multiple threads and must synchronize access to any shared state.

## Lifecycle events

All events and `SkipReason` are defined in [`libchisel/include/events.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/events.hpp), with `is_unsupported(SkipReason)`: true for `Junk`, `Empty`, `Unsupported`, `NestingTooDeep` and `NothingToDo` (nothing chisel works on, which user interfaces may hide), false for files chisel handles but left as they are. Every event except `InputAnalyzeCompleteEvent` carries `parent_container` (`std::optional<std::filesystem::path>`) directly after `path`.

### Phase 1: Analysis

| Event | Fields | When emitted |
| :--- | :--- | :--- |
| `FileAnalyzeStartEvent` | `path`, `parent_container` | Analysis begins for a non-junk, non-empty, writable file within the nesting limit. |
| `FileAnalyzeCompleteEvent` | `path`, `parent_container`, `extracted` (`bool`), `scheduled` (`bool`), `num_children` (`std::size_t`), `depth` (`unsigned`), `root` (`fs::path`) | A file is extracted as a container (`extracted = true`, published before its children are scheduled) or scheduled for recompression (`scheduled = true`). |
| `InputAnalyzeCompleteEvent` | `path` | A top-level input and every nested file extracted from it have finished analysis (skipped if stopped). |
| `FileAnalyzeErrorEvent` | `path`, `parent_container`, `error_message` (`std::string`) | `prepare_extraction()` throws an exception on a pure container (`!can_recompress()`). |
| `FileAnalyzeSkippedEvent` | `path`, `parent_container`, `reason` (`SkipReason`), `message` (`std::string`) | A file is skipped during analysis (`NestingTooDeep`, `Junk`, `Empty`, `ReadOnly`, `Unsupported`, `Signed`, or `NothingToDo`). |

### Phase 2: Recompression

| Event | Fields | When emitted |
| :--- | :--- | :--- |
| `FileProcessStartEvent` | `path`, `parent_container`, `is_container` (`bool`) | Recompression begins for a `work_list_` item. `is_container` is true for the intermediate Phase 2 pass of a mixed container. |
| `FileProcessCompleteEvent` | `path`, `parent_container`, `destination`, `original_size` (`uintmax_t`), `new_size` (`uintmax_t`), `replaced` (`bool`), `duration` (`std::chrono::milliseconds`), `is_container` (`bool`) | Recompression produced a strictly smaller (and verified, if enabled) output and saved or held it. |
| `FileProcessErrorEvent` | `path`, `parent_container`, `error_message`, `is_container` (`bool`) | Pipeline failed, integrity verification failed, destination move failed, or an exception escaped. |
| `FileProcessSkippedEvent` | `path`, `parent_container`, `reason` (`SkipReason`), `message`, `is_container` (`bool`) | Skipped in Phase 2 (`NoImprovement`, `Interrupted`, `ChangedDuringRun`, or `Unsupported`). |

### Phase 3: Container finalization

| Event | Fields | When emitted |
| :--- | :--- | :--- |
| `ContainerFinalizeStartEvent` | `path`, `parent_container` | Container reassembly begins. |
| `ContainerFinalizeCompleteEvent` | `path`, `parent_container`, `destination`, `original_size` (`uintmax_t`), `final_size` (`uintmax_t`), `replaced` (`bool`), `duration` (`std::chrono::milliseconds`) | Finalization finished (either replaced with a smaller container, or left untouched with `replaced = false` and `final_size = original_size`). |
| `ContainerFinalizeErrorEvent` | `path`, `parent_container`, `error_message` | Finalization failed, the rebuild read-back check detected a difference, destination move failed, or an exception escaped. |
| `ContainerFinalizeSkippedEvent` | `path`, `parent_container`, `reason` (`SkipReason`), `message` | Container was not rebuilt because the original changed (`ChangedDuringRun`) or the run was stopped (`Interrupted`). |

### Ordering and completeness guarantees

Consumers (such as `chisel_app` and ChiselSwift, which build their file tree incrementally from events) rely on these invariants:

1. Every event except `InputAnalyzeCompleteEvent` carries `parent_container` immediately after `path`.
2. A container's `FileAnalyzeCompleteEvent` is published **before** any of its extracted children are scheduled for analysis.
3. Every analyzed file produces exactly one analysis outcome (`FileAnalyzeCompleteEvent`, `FileAnalyzeSkippedEvent`, or `FileAnalyzeErrorEvent`).
4. Every file scheduled for Phase 2 produces exactly one Phase 2 outcome (`FileProcessCompleteEvent`, `FileProcessErrorEvent`, or `FileProcessSkippedEvent`), even when a stop request discards queued tasks (`report_unprocessed_files()`).
5. Every `FileProcessStartEvent` ends with a Phase 2 outcome event.
6. Every extracted container ends with exactly one of `ContainerFinalizeCompleteEvent`, `ContainerFinalizeErrorEvent`, or `ContainerFinalizeSkippedEvent` (with `SkipReason::Interrupted` from `report_unfinished_containers()` after a stop).
7. Every skip event carries both a typed `SkipReason` (`reason`) and display text (`message`).

## The `Chisel` facade

`Chisel` ([`libchisel/include/chisel.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/chisel.hpp), [`libchisel/src/utils/chisel.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/chisel.cpp)) is a non-copyable, movable PIMPL class providing a blocking API.

### Configuration setters

All setters return `Chisel&` for method chaining:

| Method | Default | Effect |
| :--- | :--- | :--- |
| `preserveMetadata(bool)` | `true` | Sets `ProcessingOptions::preserve_metadata`. |
| `verifyChecksums(bool)` | `true` | Sets `ProcessingOptions::verify_checksums`. |
| `breakSignatures(bool)` | `false` | Sets `ProcessingOptions::break_signatures`. |
| `dryRun(bool)` | `false` | Runs without writing or replacing top-level files. |
| `threads(unsigned)` | `max(1, hardware_concurrency() / 2)` | Worker thread count; `0` resets to the default. |
| `outputDirectory(const fs::path&)` | empty (in-place) | Writes results to a separate file or directory. |
| `copyUnchanged(bool)` | `true` | Sets `ProcessingOptions::copy_unchanged`. |
| `progressiveJpeg(bool)` | `true` | Sets `ProcessingOptions::jpeg_progressive`. |
| `exhaustiveFlac(bool)` | `false` | Sets `ProcessingOptions::flac_exhaustive`. |
| `keepModificationTime(bool)` | `false` | Sets `ProcessingOptions::keep_modification_time`. |

### Query, control, and execution methods

- `bool isCompatible(const std::filesystem::path& path) const`: returns true if `path` is a regular file supported by MIME type or extension fallback.
- `std::set<std::string_view> supportedExtensions() const`: returns all extensions declared by registered processors.
- `FileCategory category(std::string_view extension) const`: the kind of file an extension is (`Archive`, `Audio`, `Database`, `Document`, `Font`, `Image`, `Scientific`, `Video`, or `Unknown` when no processor declares it), with or without the dot, in any case, as the first registered processor declaring it says.
- `std::set<std::string_view> supportedMimeTypes() const`: returns all MIME types declared by registered processors.
- `static std::string_view version()`: returns `CHISEL_VERSION`.
- `void recompress(const std::vector<std::filesystem::path>& paths) const` (plus overloads for a single `std::filesystem::path` and `std::vector<std::string>`): blocks until the pipeline completes.
- `void stop() const`: thread-safe; calls `request_stop()` on the active `ProcessorExecutor`, if any.

### `ChiselObserver` and threading

`setObserver(ChiselObserver* observer)` attaches a caller-owned observer with five virtual callbacks:

- `onFileStart(path)` — called on `FileProcessStartEvent` (when `!is_container`) and `ContainerFinalizeStartEvent`.
- `onFileFinish(path, size_before, size_after, replaced)` — called on `FileProcessCompleteEvent` (when `!is_container`), `FileProcessSkippedEvent` (when `!is_container`, passing `0, 0, false`), and `ContainerFinalizeCompleteEvent`.
- `onFileError(path, error)` — called on `FileProcessErrorEvent` and `ContainerFinalizeErrorEvent`.
- `onFileSkipped(path, reason)` — called on `FileAnalyzeSkippedEvent` and `ContainerFinalizeSkippedEvent`.
- `onLog(level, msg, tag)` — bridged from `Logger` via a scoped `BridgeLogSink` added for the duration of a single `recompress()` call and removed by a scope guard on return or exception.

Callbacks are invoked concurrently from `ThreadPool` worker threads (not serialized onto the caller's thread), and `onLog()` runs while `Logger`'s mutex is held. Observer implementations must synchronize any shared state they touch.

### Example

```cpp
#include "chisel.hpp"
#include <filesystem>
#include <iostream>
#include <mutex>

struct PrintObserver final : chisel::ChiselObserver {
    std::mutex mtx;

    void onFileFinish(const std::filesystem::path& path,
                      uintmax_t before,
                      uintmax_t after,
                      bool replaced) override {
        std::scoped_lock lock(mtx);
        std::cout << path.filename().string() << ": "
                  << before << " -> " << after
                  << (replaced ? " (replaced)\n" : " (kept)\n");
    }

    void onFileError(const std::filesystem::path& path,
                     const std::string& error) override {
        std::scoped_lock lock(mtx);
        std::cerr << "Error on " << path.string() << ": " << error << '\n';
    }
};

int main() {
    chisel::Chisel engine;
    PrintObserver observer;

    engine.threads(4)
          .preserveMetadata(true)
          .verifyChecksums(true)
          .outputDirectory("optimized");
    engine.setObserver(&observer);

    std::filesystem::path input = "photo.png";
    if (engine.isCompatible(input)) {
        engine.recompress(input);
    }
    return 0;
}
```

## Why the CLI drives `ProcessorExecutor` directly

`chisel_cli/src/main.cpp` (and `chisel_app/src/session.cpp`) construct `ProcessorRegistry`, `EventBus`, and `ProcessorExecutor` directly rather than going through `Chisel`:

- They need the full `EventBus` payloads (`parent_container`, `SkipReason`, `InputAnalyzeCompleteEvent`, `is_container`, `duration`, `depth`, `root`) to render container trees, live progress bars, CSV reports, and Chrome trace files.
- `Chisel` does not expose `ProcessingOptions::iterations`, `iterations_large`, or the `roots` parameter of `ProcessorExecutor::process(inputs, roots)`.
- The CLI needs direct control over `Logger` sinks (separate console and file sinks with configurable log levels) and async-signal-safe `SIGINT`/`SIGTERM` handling through a dedicated watcher thread.
