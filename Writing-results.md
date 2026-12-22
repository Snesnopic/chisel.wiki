# Writing results

When a file or container gets strictly smaller, `ProcessorExecutor::move_to_destination()` ([`libchisel/src/utils/processor_executor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/processor_executor.cpp)) writes the result either in place over the original or into an output path. Files extracted from containers (`nested == true`) are always updated in place inside their temporary extraction directory so Phase 3 rebuilds the enclosing container from them.

## In-place replacement guards

When replacing top-level inputs in place (no output path and not a dry run), chisel applies two guards before modifying a file:

1. **Read-only guard (Phase 1)**: `replaceable_in_place()` ([`libchisel/src/utils/file_utils.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/file_utils.cpp)) checks whether the input can be replaced where it sits:
   - On POSIX systems: calls `access(file, W_OK) == 0 && access(parent_dir, W_OK) == 0`, which accounts for user, groups, and access control lists.
   - On Windows: opens the file with `FILE_WRITE_DATA` and its folder with `FILE_ADD_FILE`, so the read-only attribute and access control lists both count (commit [`9350445`](https://github.com/Snesnopic/chisel/commit/9350445); before, only the attribute did). Only `ERROR_ACCESS_DENIED` counts as read-only: a file another program holds open is reported when chisel tries to replace it.
   If the check fails, the file is logged as a `Warning` and skipped with `SkipReason::ReadOnly` before any processor reads it.
2. **Changed-during-run guard (Phase 1 -> Phases 2 & 3)**: right after the read-only check passes — before any processor opens the file — `stamp_of()` records the file's size and modification time (`FileStamp`) in `input_stamps_`. Right before replacing the original in Phase 2 or Phase 3, `changed_since_analysis()` compares the current size and modification time against `input_stamps_`. If the file disappeared or either field changed, chisel discards the temporary result, logs a `Warning`, leaves the original untouched, and emits `SkipReason::ChangedDuringRun`. The same comparison runs when an integrity check fails, since the check reads the file as it is at that moment: an input that changed is reported as changed, not as a failed check (commit [`af970c9`](https://github.com/Snesnopic/chisel/commit/af970c9)).

## Preserving file metadata

For normal regular files replaced in place, chisel copies the original's filesystem metadata before replacing it and restores platform-specific ACLs afterward:

| Metadata | macOS | Linux | Windows |
| :--- | :--- | :--- | :--- |
| Permissions (mode bits, including SUID/SGID) | `chmod(to, st.st_mode & 07777)` after `chown` | `chmod(to, st.st_mode & 07777)` after `chown` | Kept by `ReplaceFileW` |
| Owner and group | `chown(uid, gid)`, falling back to `chown(-1, gid)` when only group change is permitted | `chown(uid, gid)`, falling back to `chown(-1, gid)` | Kept by `ReplaceFileW` |
| Extended attributes (Finder tags, comments, quarantine, POSIX ACLs on Linux) | Copied byte-for-byte via `listxattr` / `getxattr` / `setxattr` | Copied byte-for-byte via `listxattr` / `getxattr` / `setxattr` | Alternate data streams (including download Zone.Identifier) kept by `ReplaceFileW` |
| Access control lists (ACLs) | Read before replacement via `acl_get_file(..., ACL_TYPE_EXTENDED)` (`keep_access_control_list`) and applied after replacement via `acl_set_file`. Never copied onto the temporary file, because a deny-delete entry would prevent chisel from removing the temp file on failure. | Stored in extended attributes and copied with them | Kept by `ReplaceFileW` (with `REPLACEFILE_IGNORE_MERGE_ERRORS \| REPLACEFILE_IGNORE_ACL_ERRORS`) |
| Creation date (birth time) | Copied via `setattrlist` with `ATTR_CMN_CRTIME` from `st.st_birthtimespec` | Not set (Linux provides no API to set birth time) | Preserved by `ReplaceFileW` |
| Modification time (`mtime`) | Not kept, unless `--keep-mtime` | Not kept, unless `--keep-mtime` | Not kept, unless `--keep-mtime` |

By default the modification time is the time the replacement was written, because the file's bytes have changed. With `ProcessingOptions::keep_modification_time` (`--keep-mtime`, `Chisel::keepModificationTime(true)`, commit [`a1e7684`](https://github.com/Snesnopic/chisel/commit/a1e7684)) every result gets its original's, read before anything replaces the original. It applies to renamed, overwritten and `ReplaceFileW` results alike, and with `-o` to unchanged copies too.

## Replacement mechanics, retries, and sandboxes

For standard in-place replacement:

1. `replace_file()` calls `ReplaceFileW` on Windows (falling back to `std::filesystem::rename` if `ReplaceFileW` fails) and `std::filesystem::rename` on POSIX.
2. If the temporary file is on a different filesystem (`cross_device_link`) — or on Apple platforms whenever the first rename fails (because temp files sit in `fs::temp_directory_path()` to work inside macOS app sandboxes) — `replace_via_copy()` copies the temp file to a hidden sibling `.chisel-<rand>.tmp` next to the target, copies metadata onto it, and renames it atomically over the target. On Apple platforms, if creating a sibling file also fails (for example in a sandbox granting access only to the target file), `replace_via_copy()` falls back to `overwrite_keeping_backup()`.
3. Transient locking errors are retried up to 10 times (500 ms between retries in place, 250 ms for output directories): Windows error codes 32 (`ERROR_SHARING_VIOLATION`), 5 (`ERROR_ACCESS_DENIED`), and 2 (`ERROR_FILE_NOT_FOUND`), or POSIX `EACCES` and `ETXTBSY`.

## Symlinks and hard links

Renaming a new file over a symbolic link would replace the link with a regular file and leave its target untouched. Renaming over a file with multiple hard links would detach the other names, leaving them pointing at the old larger inode so total disk usage grows instead of shrinking. On Windows, `ReplaceFileW` has the same issue because the result takes the replacement's file ID.

`other_names_share()` checks `fs::is_symlink(file)` and `fs::hard_link_count(file) > 1`. When either is true, chisel uses `overwrite_keeping_backup()` instead of renaming:

1. Copies the original file to a backup in `fs::temp_directory_path()` named via `temp_name(target, ".chisel-backup-")`.
2. Overwrites the target in place from byte 0 (`overwrite_contents()`, reading in 1 MiB chunks) and truncates it to the new size with `fs::resize_file()` only after all bytes are written and flushed.
3. On success, removes both the backup and the temp file. Every hard link and symlink target sees the new bytes, and the existing inode keeps its own metadata.
4. If writing fails partway through, restores the target from the backup. If restoration also fails, logs an `Error` naming the backup path so the original bytes are not lost.

## Output directories and `-o` / `--output`

When an output path is given (`-o` / `--output` in `chsl`, `Chisel::outputDirectory()` in `libchisel`) and `dry_run` is false:

- **Single file vs directory mode**: if there is exactly one root, that root is a regular file, and the output path is not an existing directory (and has a filename), `output_is_directory_` is `false` and the output path is treated as the output file itself. Otherwise `output_is_directory_` is `true`.
- **Mirror layout (`destination_for`)**: `common_parent()` finds the deepest folder containing all input roots (a folder root counts as itself). Each input's destination is `output_dir / path.lexically_relative(output_base_)`. If inputs come from different drives with no common parent, the drive name (stripped of `:`, `/`, `\`) becomes a subfolder under `output_dir`.
- **Copying unchanged inputs**: after all processing finishes (unless stopped), `copy_unchanged_inputs()` copies every non-junk input not already written to `outputs_written_` verbatim to its destination (skipping if source and destination are the same file via `fs::equivalent`), so `-o` produces a complete mirror of the input tree. Setting `ProcessingOptions::copy_unchanged = false` (CLI `--only-improved`, `Chisel::copyUnchanged(false)`) skips this step so only files that got smaller are written.

## Long and network paths on Windows

`chisel::long_path()` ([`libchisel/src/utils/file_utils.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/file_utils.cpp)) gives the absolute path with the prefix that lifts Windows' 260-character limit: `\\?\` for a drive, `\\?\UNC\` for a network share, and nothing more for a path that already has a `\\?\` or `\\.\` prefix. `chisel::open_file()` and [CfbfProcessor](CfbfProcessor) open files through it. Up to 2.2.0 `open_file()` put `\\?\` in front of every path, which made network shares and already prefixed paths invalid: PNG, BMP, PNM, TGA, Ogg and WavPack files there couldn't be opened and were left as they were (commit [`74a4353`](https://github.com/Snesnopic/chisel/commit/74a4353)).

## Temporary file names

Filesystems typically limit a single filename component to 255 bytes, and embedded libraries append their own suffixes to paths they receive (for example `mp3packercpp` appends `.mp3packer-<n>.tmp` and SQLite appends `-journal`). Building temporary names from full original filenames previously caused failures starting around 190–225 bytes.

To prevent path-length failures, [`libchisel/src/utils/file_utils.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/file_utils.cpp) defines:

- `short_name(file)`: takes at most the first **32 bytes** of `file.stem().u8string()` cut cleanly on a UTF-8 code-point boundary (never splitting a multi-byte character), plus `file.extension().u8string()` if the extension is at most **16 bytes** (dropped if longer).
- `temp_name(file, tag, extension)`: builds `<short_stem><tag><random_suffix><extension>`, defaulting to `short_extension(file)` when no extension is specified.
- `make_temp_dir_for(input_path, prefix)`: creates `<system_temp>/chisel-<prefix>/<prefix>_<short_stem>_<random_suffix>`.

Phase 2 temporary files are placed in `temp_dir_for()`: the destination's parent directory for `-o` runs, `fs::temp_directory_path()` on Apple platforms or during dry runs, and `file.parent_path()` (same mount point for atomic rename) elsewhere.
