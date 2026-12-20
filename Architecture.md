# Architecture

chisel is organized as a core C++20 static library with thin frontends and vendored dependencies. Every processing feature lives in `libchisel`; the CLI and desktop applications only collect inputs, configure options, subscribe to events or logs, and present results.

## Repository components

| Path | Role |
| :--- | :--- |
| [`libchisel/`](https://github.com/Snesnopic/chisel/blob/development/libchisel/CMakeLists.txt) | Core static library (`libchisel`): `IProcessor` implementations, format detection, three-phase executor, thread pool, event bus, logger, and the public `Chisel` facade. |
| [`chisel_cli/`](https://github.com/Snesnopic/chisel/blob/development/chisel_cli/CMakeLists.txt) | Command-line executable (`chsl`): CLI11 argument parsing, directory scanning, progress bar, CSV report generator, Chrome trace recorder, and `chsl.1` man page. |
| [`chisel_app/`](https://github.com/Snesnopic/chisel/blob/development/chisel_app/CMakeLists.txt) | UI-independent desktop application core (`chisel_app` static library): file queue, row tree, output placement modes, settings storage, and persistent statistics. |
| [`chisel_win/`](https://github.com/Snesnopic/chisel/blob/development/chisel_win/CMakeLists.txt) | Native Win32 desktop GUI (`Chisel.exe`) built on `chisel_app`, plus its Inno Setup installer script (`chisel_win/installer/chisel.iss`). |
| [`third_party/`](https://github.com/Snesnopic/chisel/blob/development/.gitmodules) | Vendored codec and container libraries tracked as git submodules (see [Dependencies](Dependencies)). |

Two separate public repositories under `https://github.com/Snesnopic` also consume `libchisel`:

- [ChiselKit](https://github.com/Snesnopic/ChiselKit): Swift package wrapping `libchisel` via `Chisel.xcframework.zip`.
- [ChiselSwift](https://github.com/Snesnopic/ChiselSwift): macOS and iOS desktop/mobile frontend built on ChiselKit.

## Main classes

- **`IProcessor`** ([`libchisel/include/processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/processor.hpp)): abstract interface implemented by every format handler. Declares supported MIME types, extensions, capabilities (`can_recompress()`, `can_extract_contents()`, `checks_own_rebuild()`), operations (`recompress()`, `prepare_extraction()`, `finalize_extraction()`), digital signature detection (`is_signed()`), and verification (`raw_equal()`). Pure containers derive from `ContainerProcessor`, which fixes `can_recompress()` to `false`. Instances are stateless across files.
- **`ProcessorRegistry`** ([`libchisel/include/processor_registry.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/processor_registry.hpp)): constructs and owns all 57 registered `IProcessor` instances in a fixed order. Looks up matching processors by MIME type (`find_by_mime`, `supports_mime`) or case-insensitive extension (`find_by_extension`).
- **`MimeDetector`** ([`libchisel/include/mime_detector.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/mime_detector.hpp)): identifies a file's MIME type from its contents via `qadmimes`, with a pre-check for ZArchive containers (`.wua` and `.zar`).
- **`ProcessorExecutor`** ([`libchisel/include/processor_executor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/processor_executor.hpp)): runs the three-phase pipeline (analysis, recompression, and container finalization), enforces in-place safety checks and metadata preservation, and publishes lifecycle events to an `EventBus`.
- **`ThreadPool`** ([`libchisel/include/thread_pool.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/thread_pool.hpp)): fixed-size worker pool with cooperative cancellation (`stop_token`, `Interrupted`), priority front-insertion (`enqueue_front`), and nested work-sharing loops (`parallel_for` and `parallel_for_c` for C libraries such as zopfli).
- **`EventBus`** ([`libchisel/include/event_bus.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/event_bus.hpp)): thread-safe, type-indexed publish/subscribe bus that decouples `ProcessorExecutor` from frontends.
- **`Logger`** ([`libchisel/include/logger.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/logger.hpp)): process-wide thread-safe static logging facade dispatching messages (`All`, `Debug`, `Info`, `Warning`, `Error`, `Off`) to registered `ILogSink` implementations.
- **`Chisel`** ([`libchisel/include/chisel.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/chisel.hpp)): PIMPL-wrapped blocking facade for library consumers. Owns a `ProcessorRegistry` and `EventBus`, configures `ProcessingOptions`, bridges events and logs to a caller-owned `ChiselObserver`, and runs a `ProcessorExecutor` inside `recompress()`.

## How a run flows

1. A frontend collects input paths (`file_scanner` in `chisel_cli`, `Session::add_paths` in `chisel_app`, or caller-supplied paths in `Chisel::recompress`).
2. The frontend creates or reuses a `ProcessorRegistry`, subscribes handlers to an `EventBus`, registers `ILogSink` instances with `Logger`, and constructs a `ProcessorExecutor`.
3. `ProcessorExecutor::process()` queues Phase 1 analysis tasks onto `ThreadPool`. Each task inspects one file through `MimeDetector` and `ProcessorRegistry`, extracts container children via `prepare_extraction()`, and populates the work list and container tree.
4. Once analysis drains (`pool_.wait_idle()`), `process_work_list()` queues ready containers and Phase 2 recompression tasks onto the same `ThreadPool`.
5. Each Phase 2 task runs matching processors' `recompress()`, checks the strictly-smaller rule (and `raw_equal()` unless `--no-verify-checksums` is given), and writes or holds the result. As a container's children and own recompression finish, Phase 3 `finalize_container()` tasks are pushed to the front of the pool, overlapping with Phase 2.
6. After the pool drains, `ProcessorExecutor` emits skip events for any work dropped by a stop request and, if an output directory was configured with `copy_unchanged`, copies unimproved inputs.

## Static linking requirement

Static linking is enforced across the build:

- The root [`CMakeLists.txt`](https://github.com/Snesnopic/chisel/blob/development/CMakeLists.txt) forces `BUILD_SHARED_LIBS` to `OFF` globally and configures MSVC with the static runtime (`/MT` in Release, `/MTd` in Debug via `CMAKE_MSVC_RUNTIME_LIBRARY`).
- Every vendored library in `third_party/` is configured to build static targets only, and `CMAKE_DISABLE_FIND_PACKAGE_BrotliDec` / `CMAKE_DISABLE_FIND_PACKAGE_BrotliEnc` are set to prevent linking system packages.
- CI runs a dedicated `verify-static-linking` job (`ldd`, `otool`, `dumpbin`) that fails the build if `chsl` (or `Chisel.exe` on Windows) dynamically links any vendored codec library. Only system libraries may be dynamically linked so released binaries are self-contained.
- On Linux the system libraries include glibc and libstdc++, so a binary needs a glibc at least as recent as the one the build machine's symbols come from. CI builds on Ubuntu 24.04 and the same job fails when `chsl` needs a glibc newer than 2.38 (commit [`a175b42`](https://github.com/Snesnopic/chisel/commit/a175b42)). The x64 and x86 binaries up to 2.2.0 were built on Ubuntu 26.04 and need 2.43.

## CMake options and build behavior

The project version is defined once in `project(chisel VERSION ...)` in the root [`CMakeLists.txt`](https://github.com/Snesnopic/chisel/blob/development/CMakeLists.txt) and passed to `libchisel`, `chisel_cli`, `chisel_app`, and `chisel_win` as `CHISEL_VERSION`.

| Option | Default | Effect |
| :--- | :--- | :--- |
| `CHISEL_BUILD_CLI` | `ON` | Builds the `chsl` executable (`chisel_cli/`). Set `OFF` to build only `libchisel`. |
| `ENABLE_OPTIVORBIS` | `ON` | Enables the Rust OptiVorbis bridge (`libchisel/rust_bridge`) via Corrosion (`HAVE_OPTIVORBIS=1`). Set `OFF` to build without a Rust toolchain. |
| `ENABLE_MATROSKA` | `ON` | Enables `libmkclean` and Matroska/WebM support (`HAVE_MATROSKA=1`). |
| `CHISEL_BUILD_GUI` | `ON` on Windows, `OFF` elsewhere | Builds `chisel_app` and (on Windows) `Chisel.exe` (`chisel_win`). |
| `CHISEL_BUILD_APP_HEADLESS` | `OFF` | Builds `chisel_app` and `chisel_app_headless`, a command-line test driver for `chisel_app`. |
| `CHISEL_TSAN` | `OFF` | On non-MSVC platforms, builds with ThreadSanitizer (`-fsanitize=thread`) instead of the Debug build's ASan/UBSan. |

Notable build settings in the root [`CMakeLists.txt`](https://github.com/Snesnopic/chisel/blob/development/CMakeLists.txt):

- **Debug**: `-O0 -g3 -fno-omit-frame-pointer` with AddressSanitizer and UndefinedBehaviorSanitizer on non-MSVC compilers (unless `CHISEL_TSAN` is `ON`); `/Od /Zi` on MSVC.
- **Release**: `-O3`, Unity builds (`CMAKE_UNITY_BUILD`, disabled for targets listed in `NON_UNITY_TARGETS`), interprocedural optimization / LTO when supported (`CMAKE_INTERPROCEDURAL_OPTIMIZATION`), and dead-code stripping (`-ffunction-sections -fdata-sections` with `-Wl,-dead_strip` on Apple, `-Wl,--gc-sections -s` on Linux/MinGW, `/GL` with `/OPT:REF /OPT:ICF` on MSVC).
- **Binary size**: on Apple, `chsl` is stripped after linking (a `POST_BUILD` `strip`, since Apple's linker ignores `-s`), commit [`081694e`](https://github.com/Snesnopic/chisel/commit/081694e); SQLite (`sqlite3-static`) and TagLib (`tag`) are built with `-Os` (`/O1` on MSVC), since chisel's use of them doesn't depend on their speed (commits [`081694e`](https://github.com/Snesnopic/chisel/commit/081694e), [`e192da6`](https://github.com/Snesnopic/chisel/commit/e192da6)); the Rust bridge's `Cargo.toml` sets `lto = true` and `codegen-units = 1` (commit [`25d9b7e`](https://github.com/Snesnopic/chisel/commit/25d9b7e)), except in the XCFramework workflow, which builds Rust with `-C embed-bitcode=no` and so exports `CARGO_PROFILE_RELEASE_LTO=false` (commit [`9ce5eb5`](https://github.com/Snesnopic/chisel/commit/9ce5eb5)). Together they took the macOS arm64 `chsl` from 17,556,168 to 14,185,160 bytes.
- **Output directories**: the root `CMakeLists.txt` sets `CMAKE_RUNTIME_OUTPUT_DIRECTORY` to `bin/debug` or `bin/release` (lowercase), while `chisel_cli/CMakeLists.txt`, `chisel_app/CMakeLists.txt`, and `chisel_win/CMakeLists.txt` override `RUNTIME_OUTPUT_DIRECTORY` per target to `bin/$<CONFIG>` (preserving the exact capitalization of the configuration name, such as `bin/Release`).
- **Rust cross-compilation**: Corrosion's `FindRust.cmake` only detects the host triple on Linux; flag-based cross-builds such as `-m32` pass `-DRust_CARGO_TARGET=<triple>` and optionally `-DRust_RUSTUP_INSTALL_MISSING_TARGET=ON`.
