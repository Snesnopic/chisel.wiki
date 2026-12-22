# Command line

`chsl` is the command-line frontend built from [`chisel_cli/`](https://github.com/Snesnopic/chisel/blob/development/chisel_cli/CMakeLists.txt). It parses arguments with CLI11 ([`chisel_cli/src/cli/cli_parser.cpp`](https://github.com/Snesnopic/chisel/blob/development/chisel_cli/src/cli/cli_parser.cpp)) and ships with the manual page [`chisel_cli/chsl.1`](https://github.com/Snesnopic/chisel/blob/development/chisel_cli/chsl.1).

```text
chsl [options] input...
chsl [options] - -o output
```

## Behavior with no arguments

Running `chsl` with no arguments (`argc <= 1`) prints the help message to standard output and exits with status `0` ([`chisel_cli/src/main.cpp`](https://github.com/Snesnopic/chisel/blob/development/chisel_cli/src/main.cpp)).

## Options

### General

| Option | Default | Effect |
| :--- | :--- | :--- |
| `-h`, `--help` | — | Prints help and exits `0`. |
| `--version` | — | Prints `CHISEL_VERSION` and exits `0`. |
| `inputs` (positional, required) | — | One or more existing file or directory paths, or `-` to read a single file from standard input. |

### Input selection

| Option | Default | Effect |
| :--- | :--- | :--- |
| `-r`, `--recursive` | off | Walks input directories recursively using `std::filesystem::recursive_directory_iterator` (skipping unreadable entries). Without it, only regular files directly inside each input folder are collected. |
| `--include <pattern>` | none | Keeps only files whose path matches at least one ECMAScript regular expression (`std::regex_search`). Repeatable. |
| `--exclude <pattern>` | none | Skips files whose path matches any given regular expression. Repeatable; evaluated before `--include`, so `--exclude` wins over `--include`. |

Junk files (`.DS_Store`, `desktop.ini`, `._*`) are skipped during scanning in [`chisel_cli/src/utils/file_scanner.cpp`](https://github.com/Snesnopic/chisel/blob/development/chisel_cli/src/utils/file_scanner.cpp). Invalid regular expressions log a `Warning` and are ignored.

While walking folders with `-r`, version control folders (`.git`, `.svn`, `.hg`, `.bzr`) and package caches (`.yarn`, `.pnpm-store`, `_cacache`, `__pycache__`, and `.cache` or `.pnpm` directly inside `node_modules`) are skipped: their files are checked against hashes or shared through hard links (`chisel::is_skipped_folder()`, commit [`a9014d0`](https://github.com/Snesnopic/chisel/commit/a9014d0)). A folder given as an input is always walked.

### Output and safety

| Option | Default | Effect |
| :--- | :--- | :--- |
| `-o`, `--output <path>` | empty (in-place) | Writes results to `path` instead of replacing inputs. For `-` (stdin) or a single input file (unless `path` is an existing directory), `path` is the output file; otherwise it is a directory mirroring the inputs' folder structure relative to their common parent (`ProcessorExecutor::output_dir_`). Cannot be combined with `--dry-run`. |
| `--only-improved` | off (`copy_unchanged = true`) | Sets `ProcessingOptions::copy_unchanged = false`. With `-o`, writes only files that got smaller instead of copying unchanged inputs. |
| `--dry-run` | off | Runs the full pipeline without replacing top-level inputs or writing outputs. Cannot be combined with `-o`. |
| `--no-verify-checksums` | off (`verify_checksums = true`) | Sets `ProcessingOptions::verify_checksums = false`, so a smaller Phase 2 output is accepted without calling `raw_equal()`. The check is on by default since [`c014857`](https://github.com/Snesnopic/chisel/commit/c014857); `--verify-checksums`, which used to turn it on, is still accepted but hidden from the help, and wins when both are given. |
| `--keep-mtime` | off | Sets `ProcessingOptions::keep_modification_time = true`. Every replaced input, and every file written to the output, gets its original's modification time (see [Writing results](Writing-results#preserving-file-metadata)). |
| `--break-signatures` | off | Sets `ProcessingOptions::break_signatures = true`. Optimizes digitally signed files as well, invalidating their signatures instead of skipping them. |

### Compression and metadata

| Option | Default | Effect |
| :--- | :--- | :--- |
| `--no-meta` | off (`preserve_metadata = true`) | Sets `ProcessingOptions::preserve_metadata = false`. Drops non-visual metadata (tags, comments, non-visual EXIF, XMP, text chunks) while keeping appearance-critical data (color profiles, non-square `pHYs`, EXIF orientation/Adobe RGB/Apple HDR, PDF/A conformance XMP). |
| `--no-progressive` | off (`jpeg_progressive = true`) | Sets `ProcessingOptions::jpeg_progressive = false`. Keeps each JPEG baseline or progressive as it was instead of choosing whichever is smaller. |
| `--flac-exhaustive` | off (`flac_exhaustive = false`) | Sets `ProcessingOptions::flac_exhaustive = true`. Encodes FLAC with exhaustive block-size and predictor search in `flacoutcpp`. |
| `--iterations <n>` | `15` | Sets `ProcessingOptions::iterations` for Zopfli-based encoders. Above `15`, `ZopfliPngProcessor` also runs all 9 filter strategies at full effort. |
| `--iterations-large <n>` | `5` | Sets `ProcessingOptions::iterations_large` for Zopfli on large images and streams. |
| `--threads <n>` | `max(1, cores / 2)` | Worker thread count passed to `ProcessorExecutor` / `ThreadPool`, from 1 to four times the logical cores (64 on smaller machines). Every thread is started, so without a limit a mistyped count could use up the memory (commit [`99846d5`](https://github.com/Snesnopic/chisel/commit/99846d5)). |

### Output formatting, reports, traces, and logging

| Option | Default | Effect |
| :--- | :--- | :--- |
| `-q`, `--quiet` | off | Suppresses the console log sink, progress bar, container listing, and per-file status output. Does not suppress `--log-file`. |
| `--report <file>` | none | Writes a CSV report of all processed files and containers to `file` (`--report` takes the last value if given multiple times). |
| `--trace <file>` | none | Records a timeline of every analyze/process/finalize task and writes Chrome Trace Event JSON (`displayTimeUnit: "ms"`, `"ph": "X"` spans per worker thread) viewable in Perfetto or `chrome://tracing` (`--trace` takes the last value if given multiple times). |
| `--log-level <level>` | `ERROR` | Sets the minimum severity for console and file log sinks: `ALL`, `DEBUG`, `INFO`, `WARNING`, `ERROR`, or `OFF` (validated case-insensitively by CLI11; `Logger::string_to_level()` compares uppercase strings). |
| `--log-file <file>` | none | Writes formatted log lines to `file` (truncating any existing file on startup). |

### Values that look like options

CLI11 takes the argument after an option as its value even when it is a flag, so before 2.2.0 `chsl --report --dry-run x` wrote the report to a file named `--dry-run` and processed `x` for real. Since then `-o`, `--report`, `--trace` and `--log-file` refuse a value that starts with `-` (write `./-name` for a file with such a name; `-` alone still passes), and `--include`/`--exclude` refuse a pattern that does (write `[-]` for a leading dash). `--threads` accepts only a whole number within its range and says so when given anything else ([`chisel_cli/src/cli/cli_parser.cpp`](https://github.com/Snesnopic/chisel/blob/development/chisel_cli/src/cli/cli_parser.cpp)).

## Colors and progress bar

Console colors follow [no-color.org](https://no-color.org): they are off when `NO_COLOR` is set to anything, when `TERM` is `dumb`, and when standard error isn't a terminal ([`chisel_cli/src/utils/color.hpp`](https://github.com/Snesnopic/chisel/blob/development/chisel_cli/src/utils/color.hpp), commit [`a758e72`](https://github.com/Snesnopic/chisel/commit/a758e72)). The progress bar is drawn, and its line cleared before each log message, only when standard error is a terminal and `TERM` isn't `dumb`, so redirected output holds no control characters (commit [`80b15c4`](https://github.com/Snesnopic/chisel/commit/80b15c4)). `NO_COLOR` doesn't turn the bar off.

## Paths on Windows

- `chsl.exe` has a manifest with the UTF-8 code page and long paths (commit [`04f78aa`](https://github.com/Snesnopic/chisel/commit/04f78aa)). Before, a name given on the command line with characters outside the system's code page wasn't found, and some accented ones crashed it. The UTF-8 code page takes effect from Windows 10 1903; paths over 260 characters also need Windows' `LongPathsEnabled` setting.
- Network shares (`\\server\share`, also written `//server/share`) and paths that already start with `\\?\` work like any other (commits [`74a4353`](https://github.com/Snesnopic/chisel/commit/74a4353) and [`cda86bc`](https://github.com/Snesnopic/chisel/commit/cda86bc); see [Writing results](Writing-results#long-and-network-paths-on-windows)). Windows-style options (`/option`) aren't accepted.

## Standard input (`-`)

Passing `-` as the sole input reads standard input into a temporary file (`<system_temp>/stdin_chisel.bin`), runs `ProcessorExecutor` on it in place, writes the resulting bytes to standard output, and moves (or copies) the result to `-o <path>`. Validation enforces:

- `-` cannot be combined with other input paths.
- `-o` is required with `-` and must not name an existing directory.

## CSV report (`--report`)

Generated by `export_csv_report()` ([`chisel_cli/src/report/report_generator.cpp`](https://github.com/Snesnopic/chisel/blob/development/chisel_cli/src/report/report_generator.cpp)). The file has up to three sections separated by blank lines:

1. **Files table**: sorted by path, columns `File,Container,MIME,Before(bytes),After(bytes),Delta(%),Time(s),Result,Details`. `Container` shows the full enclosing container chain joined by ` > ` (up to 64 levels). `Result` is `FAIL`, `SKIPPED`, `OK (replaced)`, or `OK (kept)`. `Details` holds the skip reason or error message.
2. **Containers table** (present when any container was finalized or skipped): sorted by filename, columns `Container,Inside,Format,Before(bytes),After(bytes),Delta(%),Result,Details`.
3. **Summary**: `Total amount of time`, then `<seconds> seconds`. Up to 2.1.0 the line also had an `Encoding mode used` column (`PIPE` or `PARALLEL`), removed with `--mode`.

## Log file (`--log-file`)

`FileLogSink` ([`chisel_cli/src/utils/file_log_sink.hpp`](https://github.com/Snesnopic/chisel/blob/development/chisel_cli/src/utils/file_log_sink.hpp)) opens the log file with `std::ios::trunc` (`append = false` in `main.cpp`) and flushes each line immediately in the format:

```text
[<LEVEL>][<tag>] <message>
```

where `<LEVEL>` is `ALL`, `DEBUG`, `INFO`, `WARN`, or `ERROR` (`Logger::level_to_string`). Messages below `--log-level` (or when `--log-level OFF`) are dropped.

## Exit codes

| Code | Meaning |
| :--- | :--- |
| `0` | Run completed (even if some files were skipped, unchanged, or had errors), or `--help`, `--version`, or no arguments were given. |
| `1` | `collect_input_files()` found no valid input files (`EXIT_FAILURE`). |
| `130` | Run was interrupted by `SIGINT` or `SIGTERM` (`executor.is_stopped()`). |
| Other non-zero | CLI11 parse or validation error (`app.exit(e)`). |

Signal handling in `main.cpp` is async-signal-safe: `signal_handler()` only sets an atomic flag (`g_stop_requested`), while a background `stop_watcher_loop` thread polls every 50 ms, logs the interrupt, and calls `executor.request_stop()`.
