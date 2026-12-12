# Containers

In chisel, a container is any file whose matching `IProcessor` returns `true` from `can_extract_contents()`. Rather than treating archives, documents, executables, or multimedia files as opaque blobs, chisel extracts their processable contents into temporary directories, runs the full pipeline recursively on every extracted item, and then rebuilds each container from the optimized children.

## Pure vs mixed containers

Every processor declares two independent capabilities in [`libchisel/include/processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/processor.hpp):

- **Pure containers** (`can_extract_contents() == true`, `can_recompress() == false`): only extract and reassemble contents (for example `ArchiveProcessor`, `OOXMLProcessor`, `OdfProcessor`, `PdfProcessor`, `BrotliProcessor`, `LzmaProcessor`, `ZstdProcessor`, `Bzip2Processor`, `Lz4Processor`, `KanziProcessor`, `IcoProcessor`, `IcnsProcessor`, `GftProcessor`, `RdbProcessor`, `PeProcessor`, `VcfProcessor`, `MimeProcessor`, `DataUriProcessor`, `TagProcessor`).
- **Mixed processors** (`can_extract_contents() == true`, `can_recompress() == true`): both recompress the container file itself in Phase 2 and extract/reinsert embedded contents in Phases 1 and 3 (for example `FlacoutProcessor`, `ApeProcessor`, `WavPackProcessor`, `MpegProcessor`, `OggProcessor`, `MkvProcessor`, `Mp4Processor`, `AsfProcessor`, `XmlProcessor`, `PsdProcessor`).

## Extraction and `ExtractedContent`

During Phase 1 (`analyze_path()` in [`libchisel/src/utils/processor_executor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/processor_executor.cpp)), when `procs.front()->can_extract_contents()` is true, the executor calls `prepare_extraction(path)`.

- If no extractable content is found (or the input is damaged and left untouched), `prepare_extraction()` returns `std::nullopt`. For a pure container, this results in `FileAnalyzeSkippedEvent` with `SkipReason::NothingToDo`. For a mixed processor, the file still proceeds to Phase 2 recompression.
- When extractable content is present, `prepare_extraction()` writes the extracted items into a unique temporary directory (typically created via `make_temp_dir_for()` under the system temp directory) and returns an `ExtractedContent` struct:

| Field | Purpose |
| :--- | :--- |
| `extras` (`std::any`) | Type-erased per-operation state passed from `prepare_extraction()` to `finalize_extraction()` (for example `AudioExtractionState`, `PdfState`, `MimeState`, or an archive manifest) so processor instances remain stateless and thread-safe. |
| `original_path` | Path to the container file (updated in Phase 3 to the kept Phase 2 output for mixed processors). |
| `original_size` | Original container size in bytes, populated by the executor immediately after `prepare_extraction()` returns. |
| `rebuild_cost` | Estimated work of `finalize_extraction()` in bytes to recompress; `0` means the executor falls back to `original_size`. |
| `temp_dir` | Temporary directory holding the extracted files. |
| `extracted_files` | Absolute paths to the extracted files scheduled for recursive analysis. |
| `fixed_pixel_format` | Subset of `extracted_files` whose color type and bit depth are declared by the enclosing container (such as raw image streams extracted from a PDF as PNGs). The executor sets `ProcessingOptions::keep_pixel_format = true` for those children so image encoders do not alter their pixel layout. |
| `format` (`ContainerFormat`) | Container format classification from [`libchisel/include/file_type.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/file_type.hpp). |

Archive extractors sanitize member paths with `sanitize_archive_entry_path()` and `path_is_within()` ([`libchisel/src/utils/file_utils.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/file_utils.cpp)) to prevent directory traversal (zip-slip) outside `temp_dir`.

## Recursion and nesting

For every path in `content->extracted_files`, the executor schedules another Phase 1 task on `ThreadPool` with:

- `parent` set to the container's path (propagated as `parent_container` on all events emitted for the child),
- `depth + 1`,
- `parent_node` pointing to the container's `ContainerNode`.

Because extracted files go through the same `analyze_path()` routine, archives inside archives, cover art inside audio files inside zip files, or images inside PDFs inside tarballs are all expanded recursively.

To prevent runaway recursion or disk exhaustion from deeply nested archives, `ProcessorExecutor::kMaxNestingDepth` caps nesting at **256** levels (`libchisel/include/processor_executor.hpp`). Any file analyzed at `depth > 256` logs an `Error` and emits `FileAnalyzeSkippedEvent` with `SkipReason::NestingTooDeep`.

## Container tree and finalization order

Each extracted container becomes a `ContainerNode` stored in `ProcessorExecutor::containers_` (a `std::deque` so node pointers remain stable while Phase 1 appends new nodes):

- `parent`: pointer to the enclosing `ContainerNode` (`nullptr` for top-level inputs).
- `nested`: `true` if extracted from another container.
- `pending` (`std::atomic<std::size_t>`): count of unfinished dependencies — every nested `ContainerNode` found inside it, every Phase 2 `WorkItem` extracted directly from it, and (for mixed processors) its own Phase 2 `WorkItem`.
- `path_cost`: `(rebuild_cost ? rebuild_cost : original_size) + (parent ? parent->path_cost : 0)`. This estimates the total rebuild work waiting on this container and every container enclosing it.

Finalization follows dependency order (leaves first) and prioritizes the heaviest work:

1. **Scheduling Phase 2 work**: `work_list_` is sorted by `priority` descending, where a file inside a container inherits its waiting container's `path_cost`. Files blocking the largest container rebuilds start first.
2. **Already-ready containers**: at the start of `process_work_list()`, any `ContainerNode` whose `pending` count is already `0` (for example, a container whose children were all skipped) is sorted by `path_cost` descending and queued for finalization.
3. **Overlap and leaves-first order**: whenever a Phase 2 task finishes (`ReleaseGuard`) or a child container finishes finalizing, `release(node)` decrements `node->pending`. When `pending` drops from 1 to 0, `schedule_finalize()` enqueues `finalize_container()` at the **front** of the thread pool (`enqueue_front`), ahead of remaining Phase 2 items. A container never begins `finalize_extraction()` until every child file and every nested container inside it has finished (and, for mixed processors, its own Phase 2 recompression has finished).
4. **Updating nested containers**: a rebuilt nested container (`nested == true`) overwrites its extracted file inside its parent's `temp_dir` in place — even during `--dry-run` or with `-o` — so its parent's `finalize_extraction()` packs the newly shrunken child.
5. **Cleanup**: each processor's `finalize_extraction()` removes its own `temp_dir`; if a run is stopped early before Phase 3 reaches a container, `PendingContainersGuard` removes every unfinalized container's `temp_dir` before `process()` returns.

## Junk files

Both `chisel_cli`'s file scanner ([`chisel_cli/src/utils/file_scanner.cpp`](https://github.com/Snesnopic/chisel/blob/development/chisel_cli/src/utils/file_scanner.cpp)) and `ProcessorExecutor::analyze_path()` ([`libchisel/src/utils/processor_executor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/processor_executor.cpp)) check `is_junk()`: any file whose case-insensitive filename is `.ds_store`, `desktop.ini`, or starts with `._` (macOS AppleDouble resource fork files).

Inside a container, junk files emit `FileAnalyzeSkippedEvent` with `SkipReason::Junk` and are not recompressed, though archive rebuilders still preserve the entries recorded in their manifest unless the format specifically drops them.

## Cover-art and embedded-image containers

Several containers exist in chisel solely or partly to expose embedded images to the image processors:

- **Audio and video cover art (`AudioMetadataUtil`)**: [`libchisel/include/audio_metadata_util.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/audio_metadata_util.hpp) provides shared TagLib-based cover-art extraction (`prepareCoverExtraction()`) and reinsertion (`finalizeCoverExtraction()`). It backs `TagProcessor` (a pure container covering AIFF, DSDIFF, DSF, WAV, Musepack, and TrueAudio whose audio streams are never recompressed) as well as the cover-art extraction side of mixed processors `FlacoutProcessor`, `ApeProcessor`, `WavPackProcessor`, `MpegProcessor`, `OggProcessor`, `Mp4Processor`, `AsfProcessor`, and `MkvProcessor`. If an audio file has no embedded cover art, `prepareCoverExtraction()` returns `std::nullopt`.
- **Other embedded-image containers**: `IcoProcessor` and `IcnsProcessor` extract embedded PNG/icon entries; `PeProcessor` extracts every leaf resource of a Windows PE executable's resource tree except the `RT_GROUP_ICON`/`RT_GROUP_CURSOR` index tables, and puts back the ones that shrink; `VcfProcessor` extracts Base64-encoded vCard photos; `DataUriProcessor` extracts Base64 image and font `data:` URIs from HTML, CSS, and Markdown; `XmlProcessor` extracts Base64 image and font `data:` URIs (`image/*`, `font/*`, `application/*font*`) from quoted strings and CSS `url(...)` in XML/SVG files via the same `extract_data_uris()` helper; `PsdProcessor` extracts smart-object files and JPEG thumbnails; and `MimeProcessor` extracts Base64 attachments from email and MHTML containers.
