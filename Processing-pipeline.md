# Processing pipeline

`ProcessorExecutor` ([`libchisel/src/utils/processor_executor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/processor_executor.cpp)) runs every optimization in three phases on a shared `ThreadPool`: analysis, recompression, and container finalization. Phase 1 completes before Phase 2 starts; Phase 3 overlaps with Phase 2 as soon as a container's dependencies finish.

## Phase 1: Analysis

`ProcessorExecutor::process()` initializes the output directory layout (when an output path is set and `dry_run` is false), clears `input_stamps_`, creates one `AnalysisRoot` per top-level input, and enqueues each root through `schedule_analysis()`.

Each task runs `analyze_path()` on a worker thread:

1. **Stop check**: returns immediately if `stop_flag_` is set.
2. **Nesting limit**: if `depth > kMaxNestingDepth` (256), logs an `Error`, publishes `FileAnalyzeSkippedEvent` with `SkipReason::NestingTooDeep`, and returns.
3. **Junk filter**: files whose lowercase filename is `.ds_store`, `desktop.ini`, or starts with `._` are skipped with `SkipReason::Junk`.
4. **Empty file check**: zero-byte files are skipped with `SkipReason::Empty`.
5. **In-place write guards**: for top-level inputs (`depth == 0`) being replaced in place (no output directory and not a dry run), `replaceable_in_place()` checks that both the file and its parent directory are writable. Unwritable inputs log a `Warning` and emit `SkipReason::ReadOnly`. Otherwise, the file's size and modification time are recorded in `input_stamps_`.
6. **Format lookup**: publishes `FileAnalyzeStartEvent`, calls `MimeDetector::detect(path)`, and queries `ProcessorRegistry::find_by_mime()`, falling back to `find_by_extension()` if no processor matches the MIME type. If none match, publishes `SkipReason::Unsupported` and returns.
7. **Digital signature check**: unless `options.break_signatures` is true, if any matching processor returns `true` from `is_signed(path)`, logs a `Warning`, publishes `SkipReason::Signed`, and returns.
8. **Extraction (if `procs.front()->can_extract_contents()`)**: calls `prepare_extraction()`. If it returns an `ExtractedContent`, the executor records `original_size`, appends a `ContainerNode` to `containers_` (storing `parent`, `nested`, and `path_cost = (rebuild_cost ? rebuild_cost : original_size) + parent_path_cost`), increments `parent_node->pending` if nested, publishes `FileAnalyzeCompleteEvent` with `extracted = true` before scheduling any children, and calls `schedule_analysis()` for each extracted child at `depth + 1` (passing `keep_pixel_format = content->fixed_pixel_format.contains(child)`). If `prepare_extraction()` throws an exception and the processor cannot directly recompress, publishes `FileAnalyzeErrorEvent` and returns.
9. **Recompression scheduling (if `procs.front()->can_recompress()`)**: appends a `WorkItem` to `work_list_`. Its `waiting` pointer is the container's own `ContainerNode` if it was also extracted, otherwise `parent_node`; `waiting->pending` is incremented. Its `priority` is `waiting->path_cost` if `waiting` is non-null, otherwise the file's own size.
10. **Completion event**: if the file was not already announced as an extracted container, publishes `FileAnalyzeCompleteEvent` (when scheduled) or `FileAnalyzeSkippedEvent` with `SkipReason::NothingToDo` (for example, a cover-art-only container with no embedded images).

When the last analysis task belonging to a top-level input finishes (`--root.outstanding == 0`), `InputAnalyzeCompleteEvent` is published. `process()` waits for all analysis tasks with `pool_.wait_idle()`.

## Phase 2: Recompression

If no stop was requested, `process_work_list()` starts Phases 2 and 3 together:

1. Any `ContainerNode` in `containers_` that already has `pending == 0` (for instance, a container whose extracted children were all unsupported or skipped) is sorted by `path_cost` descending and queued with `schedule_finalize(node, false)`.
2. `work_list_` is stable-sorted by `priority` descending so files blocking the most container rebuild work start first.
3. Each `WorkItem` is enqueued on `pool_`. A `ReleaseGuard` ensures `release(item.waiting)` runs when the task exits, regardless of outcome.
4. For each file, the worker publishes `FileProcessStartEvent`, re-resolves all matching processors (`candidates`) by MIME type then extension, creates a copy of `m_options` with `options.keep_pixel_format = item.keep_pixel_format`, and chains the candidates as described below.

### Chaining processors

All `candidates` are chained in `ProcessorRegistry` registration order. Stage `i` runs `candidates[i]->recompress(current, tmp, options)` where `current` starts as the original file and becomes the previous stage's output. If a stage throws `Interrupted`, it propagates immediately. If a stage throws another exception, the executor logs a `Warning` naming the stage and stops the chain; a stage that writes an empty file stops it too, without a log line of its own. Either way, if an earlier stage succeeded, that earlier output is kept as the candidate result (logged at `Debug`); if stage 0 failed, the task publishes `FileProcessErrorEvent("Pipeline failed")`.

Chaining is the only mode. A `PARALLEL` mode, which ran every candidate on the original and kept the smallest output, was deprecated and was removed in 2.2.0 together with `EncodeMode`, the CLI's `--mode` option and `Chisel::mode()`.

### Strictly-smaller rule and verification

The final output is accepted only if `new_size > 0 && new_size < orig_size` and, when `verify_checksums` is true, `candidates[0]->raw_equal(file, last_tmp)` returns true.

- If verification fails, the temporary file is removed and `FileProcessErrorEvent("Integrity check failed: the result doesn't match the original, which is kept")` is published.
- If the output is not strictly smaller, the temporary file is removed and `FileProcessSkippedEvent` with `SkipReason::NoImprovement` is published.

### Placement and mixed processors

For a processor with both `can_recompress()` and `can_extract_contents()` (a "mixed" processor, such as `FlacoutProcessor`, `ApeProcessor`, `WavPackProcessor`, `OggProcessor`, `MkvProcessor`, `Mp4Processor`, `AsfProcessor`, `MpegProcessor`, `XmlProcessor`, `PsdProcessor`), Phase 1 marks its `WorkItem` with `is_container = true` if `prepare_extraction()` succeeded:

- When Phase 2 succeeds on an `is_container` item, it does **not** replace the original file yet. Instead, `keep_for_finalize()` renames the temporary result to `.chisel-kept-<rand>-<short_name>` in the same folder, records it in `recompressed_paths_` and `kept_files_`, and publishes `FileProcessCompleteEvent` with `replaced = false`.
- Regular (non-container) files are checked with `changed_since_analysis()` (for top-level in-place replacements) and moved into place via `move_to_destination()`. Extracted files (`nested == true`) are always overwritten in place inside their temporary extraction directory, even in `--dry-run` or `--output` runs, so Phase 3 rebuilds the container from the optimized children.

## Phase 3: Finalization

Whenever a Phase 2 task or a child container finishes, `release(node)` atomically decrements `node->pending`. When `pending` drops from 1 to 0, `schedule_finalize()` enqueues `finalize_container()` at the **front** of the thread pool (`enqueue_front`), ahead of remaining Phase 2 files, so completed containers are rebuilt promptly and release their parents.

`finalize_container()` performs:

1. Publishes `ContainerFinalizeStartEvent` and looks up `procs.front()`.
2. **Mixed-processor handoff**: copies `content` into `effective_content`. If `content.original_path` is in `recompressed_paths_`, sets `effective_content.original_path` to the kept Phase 2 result so `finalize_extraction()` rebuilds on top of Phase 2's optimized bytes rather than the untouched original.
3. **Pre-rebuild fingerprinting**: if `procs.front()->checks_own_rebuild()` is false, computes a `Fingerprint` (size, CRC32, and 64-bit FNV-1a) of every file in `effective_content.extracted_files`.
4. Calls `procs.front()->finalize_extraction(effective_content, m_options)`.
5. **Empty return path**: if `finalize_extraction()` returns an empty path (nothing to re-inject):
   - If Phase 2 did not recompress the container, publishes `ContainerFinalizeCompleteEvent` with `replaced = false` and `final_size = original_size`.
   - If Phase 2 did recompress it, checks `changed_since_analysis()` (for top-level in-place runs), moves the kept Phase 2 result to the destination with `move_to_destination()`, deletes the entry via `drop_kept()`, and publishes `ContainerFinalizeCompleteEvent`.
6. **Non-empty return path**: checks `new_size < content.original_size`. If the rebuilt container is not strictly smaller than the original, deletes the rebuilt temp file and any kept Phase 2 file, and publishes `ContainerFinalizeCompleteEvent` with `replaced = false` and `final_size = original_size`.
7. **Rebuild read-back check**: if `checks_own_rebuild()` was false and all input fingerprints were readable, calls `compare_reextraction()`, which runs `prepare_extraction()` on the rebuilt container and verifies that the sorted multiset of output fingerprints matches what went in. On mismatch, logs an `Error`, discards the rebuilt file, and publishes `ContainerFinalizeErrorEvent`.
8. Checks `changed_since_analysis()` (for top-level in-place runs), calls `move_to_destination()`, cleans up `kept_files_` via `drop_kept()`, and publishes `ContainerFinalizeCompleteEvent`.
9. Calls `release(node.parent)` so any enclosing container can start once its own `pending` counter reaches zero.

After `pool_.wait_idle()` returns at the end of `process_work_list()`, `process()` calls `report_unprocessed_files()` and `report_unfinished_containers()`, cleans up any remaining kept Phase 2 files and unfinalized extraction directories via RAII guards, and calls `copy_unchanged_inputs()` if no stop occurred.

## Thread pool

`ThreadPool` ([`libchisel/src/utils/thread_pool.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/thread_pool.cpp)) runs a fixed number of worker threads (at least 1).

- Waiting tasks in `tasks_` always take priority over `parallel_for()` loop iterations (`help_one()` runs only when `tasks_.empty()`), so separate files start before idle workers split a single file's inner loop.
- `parallel_for(n, body)` lets a running task split work across idle workers while executing iterations itself; it supports nesting and propagates the first exception or `Interrupted` if a stop skips iterations.
- `parallel_for_c()` and `stop_requested_c()` expose the same mechanism to C libraries (such as zopfli) without allowing C++ exceptions across C frames.

## Stopping a run

Calling `ProcessorExecutor::request_stop()` sets `stop_flag_` and calls `ThreadPool::request_stop()`, which sets the pool's stop flag and discards all queued tasks that have not started. Running tasks observe `stop_token::stop_requested()` or `ThreadPool::stop_requested()` and throw `Interrupted` (or exit early).

Once active workers finish, `report_unprocessed_files()` emits `FileProcessSkippedEvent` (`SkipReason::Interrupted`) for every `work_list_` item that never started, and `report_unfinished_containers()` emits `ContainerFinalizeSkippedEvent` (`SkipReason::Interrupted`) for every container whose `finalized` flag is false (including containers whose `finalize_container()` caught `Interrupted`). RAII guards remove leftover kept files and extraction temp directories. Files already replaced on disk remain replaced.

## Dry runs

When `dry_run` is true:

- In-place read-only checks and `input_stamps_` are skipped.
- Top-level temporary files are placed in the system temp directory instead of beside the input files.
- Top-level results are never written to disk: `move_to_destination()` logs `[DRY-RUN] Would replace: ...`, removes the temporary file, and returns `replaced = false`.
- Extracted child files (`nested == true`) are still updated inside their temporary extraction directories so parent containers are rebuilt and report their real achievable sizes; the top-level container itself is then discarded.
- `copy_unchanged_inputs()` does nothing.

## `ProcessingOptions`

Defined in [`libchisel/include/options.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/options.hpp):

| Field | Type | Default | What it changes | CLI option (`chsl`) |
| :--- | :--- | :--- | :--- | :--- |
| `iterations` | `size_t` | `15` | Iteration count for Zopfli-based compression (PNG, PDF streams, gzip, zip entries, WOFF, CHD, CSO). Above 15, `ZopfliPngProcessor` also runs all 9 filter strategies at full effort. | `--iterations <n>` |
| `iterations_large` | `size_t` | `iterations / 3` (`5`) | Iteration count for Zopfli on large images or large streams (used by ZopfliPNG, WOFF, gzip, and others). | `--iterations-large <n>` |
| `verify_checksums` | `bool` | `true` | Calls `candidates[0]->raw_equal()` before accepting a smaller Phase 2 result. | `--no-verify-checksums` (sets to `false`) |
| `preserve_metadata` | `bool` | `true` | Keeps metadata (EXIF, XMP, tags, comments, text chunks). When false, strips non-visual metadata while keeping appearance-affecting data (color profiles, non-square `pHYs`, EXIF orientation/Adobe RGB/Apple HDR, PDF/A XMP). | `--no-meta` (sets to `false`) |
| `break_signatures` | `bool` | `false` | When false, skips files where `is_signed()` returns true. When true, optimizes them anyway, invalidating their signatures. | `--break-signatures` |
| `copy_unchanged` | `bool` | `true` | With `-o` / `output_dir`, copies inputs that were not improved into the output directory. When false, writes only files that got smaller. | `--only-improved` (sets to `false`) |
| `jpeg_progressive` | `bool` | `true` | Lets `JpegProcessor` choose whichever of baseline or progressive is smaller. When false, keeps each JPEG's original scan type. | `--no-progressive` (sets to `false`) |
| `flac_exhaustive` | `bool` | `false` | Switches `FlacoutProcessor` from `flacoutcpp`'s estimated search to exhaustive search over block sizes and predictors (slower, slightly smaller). | `--flac-exhaustive` |
| `keep_modification_time` | `bool` | `false` | Gives every replaced input, and every file written to the output, its original's modification time. | `--keep-mtime` |
| `keep_pixel_format` | `bool` | `false` | Internal flag set by `ProcessorExecutor` per extracted child listed in `ExtractedContent::fixed_pixel_format` (such as PDF images whose color type and bit depth the container declares). Not user-configurable. | None (internal) |
