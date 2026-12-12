# CfbfProcessor

`CfbfProcessor` compacts OLE Compound File Binary Format (CFBF) containers — such as legacy Microsoft Office documents, Windows Installer packages, Visio drawings, and CAD files — on **Windows only**. Because CFBF files accumulate slack space and fragmented sectors as applications edit them, rebuilding every storage and stream into a fresh 512-byte-sector docfile through Windows COM Structured Storage removes internal fragmentation without altering any stored data.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.doc`, `.xls`, `.ppt`, `.msi`, `.msp`, `.mst`, `.pub`, `.vsd`, `.vss`, `.vst`, `.adp`, `.mdt`, `.mpd`, `.mpp`, `.mpt`, `.rvt`, `.sldasm`, `.slddrw`, `.sldprt`, `.snt`, `.thumbs.db`, `.spl`, `.dot`, `.xlt`, `.pps`, `.fla`, `.one`, `.ost`, `.rfa`, `.rte`, `.wps` | `application/x-ole-storage`, `application/msword`, `application/vnd.ms-excel`, `application/vnd.ms-powerpoint`, `application/x-msi`, `application/x-ms-spool` |

- `can_recompress()`: `true` on Windows (`_WIN32`); `false` on macOS, Linux, and FreeBSD
- `can_extract_contents()`: `false`
- **Shared extensions**: `.mpp` is also Musepack's ([TagProcessor](TagProcessor)) and `.vst` is also a Truevision TGA variant's ([TgaProcessor](TgaProcessor)). Compound files are detected by their signature, so these extensions only matter for a file whose type isn't recognized.
- Only `CfbfProcessor` handles CFBF formats. On non-Windows platforms, `ProcessorExecutor` matches CFBF files to `CfbfProcessor` and skips them in Phase 1 with `SkipReason::NothingToDo` because both `can_recompress()` and `can_extract_contents()` return `false`.

## How it works

On Windows (`#ifdef _WIN32`):

1. **COM initialization**: initializes COM on the worker thread with `CoInitializeEx(nullptr, COINIT_APARTMENTTHREADED)` and uninitializes it before returning if initialization succeeded (`S_OK` or `S_FALSE`).
2. **Long-path conversion**: converts both input and output paths with `getLongPath()`, prefixing local absolute paths with `\\?\` and UNC paths (`\\server\share\...`) with `\\?\UNC\`.
3. **Open source and create destination (`optimizeCFBF`)**:
   - Opens the input with `StgOpenStorage(..., STGM_DIRECT | STGM_READ | STGM_SHARE_DENY_WRITE, ...)`.
   - Creates the output docfile with `StgCreateStorageEx(..., STGM_CREATE | STGM_READWRITE | STGM_SHARE_EXCLUSIVE, STGFMT_DOCFILE, 0, nullptr, ..., IID_IStorage, ...)`. Passing `largeSectors = false` (`nullptr` for `STGOPTIONS`) selects CFBF v3 512-byte sectors rather than v4 4096-byte sectors.
   - Reads the root storage's `STATSTG` and copies its `clsid` via `SetClass()`.
4. **Topology copy (`copyTopology`)**: recursively enumerates all elements (`EnumElements`). For each sub-storage (`STGTY_STORAGE`), creates the corresponding sub-storage in the destination, sets its `clsid` via `SetClass()`, and queues its `(ctime, atime, mtime)` in `pendingTimes`. For each stream (`STGTY_STREAM`), opens the source stream and creates the destination stream (`STGM_DIRECT | STGM_SHARE_EXCLUSIVE`), recording both handles and their parent storages.
5. **Two-pass stream copy**:
   - Copies all small streams (`size < 4096` bytes, which CFBF packs into the mini-stream) first via `IStream::CopyTo()`, asserting that bytes read and bytes written both equal `size`.
   - Copies all large streams (`size >= 4096` bytes) second via `IStream::CopyTo()`, with the same size check.
6. **Commit and timestamp restoration**: calls `destination->Commit(STGC_OVERWRITE | STGC_CONSOLIDATE)`, then applies every queued sub-storage's `(ctime, atime, mtime)` and the root storage's `(ctime, atime, mtime)` via `SetElementTimes()`. All handles are then released.
7. **Built-in verification**: re-opens both source and output with `StgOpenStorage()` and checks root `clsid`, `ctime`, and `mtime`, then runs `verifyIdentical()` recursively over every sub-storage and stream. Any failure throws `std::runtime_error`, causing `recompress()` to log a `Warning` and copy the input unchanged.

On non-Windows platforms, calling `recompress()` directly logs a `Warning` (`"cfbf optimization is only supported on windows. acting as passthrough."`) and copies the input to the output unchanged.

## What is preserved

- **Preserved identically**: storage hierarchy, stream and sub-storage names, root and sub-storage `clsid` values, root and sub-storage `ctime`/`atime`/`mtime` timestamps, and every stream's exact byte content.
- **May change**: CFBF sector allocation and defragmented layout, removal of unallocated slack sectors, CFBF version/sector size (always written with 512-byte v3 sectors), and stream directory entry ordering (small streams written before large streams). Individual `IStream` timestamps are not copied because COM's `IStream` exposes no `SetElementTimes` and calling it on the parent storage returns `STG_E_ACCESSDENIED`.

## Metadata and `--no-meta`

`CfbfProcessor` ignores `ProcessingOptions::preserve_metadata`. All OLE property streams (such as `\x05SummaryInformation` and `\x05DocumentSummaryInformation`), `clsid`s, and storage timestamps are preserved regardless of `--no-meta`.

## Verification

- **Built-in read-back (`verifyIdentical()` inside `optimizeCFBF()`)**: always runs on Windows after closing the output. Re-opens source and destination with `StgOpenStorage()` and verifies matching root `clsid`, `ctime`, and `mtime`, plus recursively matching `clsid`, `ctime`, `mtime`, and (for streams) `cbSize` for every child element. Does not compare stream bytes (only metadata and sizes).
- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)` (used by `--verify-checksums` on Windows): initializes COM, opens both files with `StgOpenStorage()`, checks root `clsid`, and recursively runs `compareContentIdentical()`, which verifies every sub-storage's `clsid` and reads every stream into memory for an exact byte-for-byte comparison (ignoring timestamps). On non-Windows platforms, returns `true`.

## Damaged and unusual input

- **Digitally signed (`is_signed()`)**: works on all platforms by scanning the raw file (`file_contains()`) for UTF-16LE-encoded directory entry names `\x05DigitalSignature` (MSI/VBA Authenticode), `_xmlsignatures`, or `_signatures` (Office digital signatures). Skipped in Phase 1 with `SkipReason::Signed` unless `--break-signatures` is given.
- **Corrupt, locked, or non-CFBF files**: any COM failure in `optimizeCFBF()` (or failed `verifyIdentical()`) throws an exception caught by `recompress()`, which logs a `Warning` (`"cfbf optimization failed (likely corrupt): ..."`) and copies the input unchanged so `ProcessorExecutor` leaves the original untouched (`SkipReason::NoImprovement`).

## Design choices

- **512-byte sectors (`largeSectors = false`)**: CFBF v4 (4096-byte sectors) is only helpful for very large files; using 512-byte v3 sectors maximizes reader compatibility (code comment in `cfbf_processor.cpp`).
- **Copying small streams (`< 4096` bytes) before large streams**: groups mini-stream allocations before regular-sector streams during fresh docfile creation.
- **Deferring `SetElementTimes()` until after `Commit()`**: COM's `Commit()` updates `mtime` to the current clock time, so applying saved timestamps afterward preserves sub-storage and root timestamps (commit [`cbe680e`](https://github.com/Snesnopic/chisel/commit/cbe680e)).
- **Windows COM dependency**: relies on Windows' `Ole32.lib` Structured Storage API (`StgOpenStorage`/`StgCreateStorageEx`), so optimization is Windows-only (commit [`c33e289`](https://github.com/Snesnopic/chisel/commit/c33e289)).
- **Extension list cleanup**: `.chm` and `.mdb` were removed because neither format is CFBF (commit [`1e243d5`](https://github.com/Snesnopic/chisel/commit/1e243d5)).
- **UNC long-path handling**: `getLongPath()` uses `\\?\UNC\` for `\\server\share` paths because a plain `\\?\` prefix is malformed for UNC paths (commit [`e0aff56`](https://github.com/Snesnopic/chisel/commit/e0aff56)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Optimization works **only on Windows**; on macOS, Linux, and FreeBSD, CFBF files are skipped untouched.
- Does not extract or optimize files stored inside CFBF streams (such as embedded images inside `.doc`/`.xls`/`.ppt` or CABs inside `.msi`); it only defragments the CFBF container itself.
- Always writes 512-byte-sector (v3) docfiles, which imposes CFBF v3's 2 GiB file-size limit; inputs requiring v4 (4096-byte sectors) fail creation/copying and are left unchanged.
- In `compareContentIdentical()` (`raw_equal`), each stream is read completely into a `std::vector<uint8_t>` in memory, and enumeration checks elements of `a` against `b` (it does not check whether `b` gained extra entries not in `a`).

## Source

- Header: [`libchisel/include/cfbf_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/cfbf_processor.hpp)
- Implementation: [`libchisel/src/processors/cfbf_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/cfbf_processor.cpp)
