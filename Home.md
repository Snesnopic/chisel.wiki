# chisel

chisel is a cross-platform C++20 command-line tool and library for lossless recompression. It walks folders, archives, and containers embedded inside other files (such as cover art inside audio tags or streams inside PDFs), and passes each recognized file to format-specific processors that reduce its size without changing its decoded content, its format, or, by default, its metadata.

A recompressed file replaces the original only when it is strictly smaller in bytes. When an encoder produces an equal or larger output, chisel discards it and leaves the original untouched.

## Parts of the project

- `libchisel`: the C++20 static core library containing the format processors, format detection, execution pipeline, event bus, and public `Chisel` facade.
- `chsl`: the command-line tool (`chisel_cli/`), built on `libchisel`, providing directory scanning, filtering, progress reporting, CSV reports, and trace export. The binary is named `chsl` because the name `chisel` was already taken on Homebrew.
- Desktop apps: `chisel_app/` provides a UI-independent desktop core on top of `libchisel`, consumed by the Windows desktop application `Chisel.exe` (`chisel_win/`). On macOS and iOS, the separate public repositories [ChiselKit](https://github.com/Snesnopic/ChiselKit) and [ChiselSwift](https://github.com/Snesnopic/ChiselSwift) consume `libchisel` as an Apple XCFramework.

For installation instructions, prebuilt packages, building from source, and benchmarks against other optimizers, see the [README](https://github.com/Snesnopic/chisel#readme).

## How this wiki is organized

- **Architecture and pipeline**: [Architecture](Architecture), [Processing pipeline](Processing-pipeline), [Format detection](Format-detection), [Containers](Containers), [Writing results](Writing-results), [Damaged and skipped files](Damaged-and-skipped-files), and [Verification](Verification).
- **Interfaces and frontends**: [Events and library API](Events-and-library-API), [Command line](Command-line), and [Desktop apps](Desktop-apps).
- **Reference and extending**: [Supported formats](Supported-formats), [Dependencies](Dependencies), and [Adding a processor](Adding-a-processor).
- **Processor pages**: one page per registered `IProcessor` class, named after the class (for example [PngProcessor](PngProcessor), [ZopfliPngProcessor](ZopfliPngProcessor), [ChdProcessor](ChdProcessor)).

## How to read a processor page

Every processor page follows the same section layout:

1. **Formats**: declared extensions, MIME types, capabilities (`can_recompress`, `can_extract_contents`), and position in the chain when multiple processors share a format.
2. **How it works**: exact steps from input to output, libraries used, encoder settings, candidates tried, and container extraction or rebuild rules.
3. **What is preserved**: what remains identical and what may change (encoding, layout, padding, headers).
4. **Metadata and `--no-meta`**: behavior with `ProcessingOptions::preserve_metadata` enabled (default) and disabled (`--no-meta`).
5. **Verification**: what `raw_equal` compares (on by default), plus any internal read-back checks.
6. **Damaged and unusual input**: conditions that leave a file untouched with a warning, an info log, a skip, or an error.
7. **Design choices**, **Measured results**, **Limitations**, and **Source**: rationale, documented benchmarks, unsupported cases, and links to the code.

## Branch covered

This wiki describes the `development` branch of [Snesnopic/chisel](https://github.com/Snesnopic/chisel) at commit [`19f356c`](https://github.com/Snesnopic/chisel/commit/19f356c) (version 2.3.0).
