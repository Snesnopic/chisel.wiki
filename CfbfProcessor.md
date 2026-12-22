# CfbfProcessor

`CfbfProcessor` compacts OLE Compound File Binary Format (CFBF) containers, such as legacy Microsoft Office documents, Windows Installer packages and Visio drawings, on every platform. Applications leave free sectors and fragmented streams in these files as they edit them; chisel's own writer lays every storage and stream out again with no free space left. Until [`19264dd`](https://github.com/Snesnopic/chisel/commit/19264dd) (2026-12-17) it went through the Windows storage API and worked only on Windows.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.doc`, `.xls`, `.ppt`, `.msi`, `.msp`, `.mst`, `.pub`, `.vsd`, `.vss`, `.vst`, `.adp`, `.mdt`, `.mpd`, `.mpp`, `.mpt`, `.rvt`, `.sldasm`, `.slddrw`, `.sldprt`, `.snt`, `.thumbs.db`, `.spl`, `.dot`, `.xlt`, `.pps`, `.fla`, `.one`, `.ost`, `.rfa`, `.rte`, `.wps` | `application/x-ole-storage`, `application/msword`, `application/vnd.ms-excel`, `application/vnd.ms-powerpoint`, `application/x-msi`, `application/x-ms-spool` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`
- **Shared extensions**: `.mpp` is also Musepack's ([TagProcessor](TagProcessor)) and `.vst` is also a Truevision TGA variant's ([TgaProcessor](TgaProcessor)). Compound files are detected by their signature, so these extensions only matter for a file whose type isn't recognized.
- Only `CfbfProcessor` handles CFBF formats.

## How it works

1. **Read** ([`cfbf_structure.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/cfbf_structure.cpp)): reads the header (version 3 with 512-byte sectors or version 4 with 4096-byte ones), the DIFAT, the whole FAT, the directory, the mini FAT and the mini stream, then walks the directory trees from the root entry.
2. **Write (`cfbf::rewrite`)**: copies the 128-byte directory entry of everything reachable from the root as it is (name, color, CLSID, state bits, times), renumbering only the tree links, so the tree keeps its shape. Streams of 4096 bytes or more come first, each in consecutive sectors, then the mini stream with the smaller ones in 64-byte mini sectors, the mini FAT, the directory, the FAT and the DIFAT. The output is version 3 unless a stream is larger than 2 GiB, which needs version 4.
3. **Read back**: the output is read again and compared with the source (`cfbf::same_content`). On Windows the storage API (`StgOpenStorage`) must also read both files the same way. If either check fails, the input is kept.

## What is preserved

- **Preserved identically**: the storage hierarchy, every name, every stream's bytes, and each entry's CLSID, state bits, creation and modification times, the root's included.
- **May change**: where the data lies in the file, the order of directory entries, free sectors and unreachable entries (dropped), and the version (3 unless a stream is larger than 2 GiB).

## Metadata and `--no-meta`

`CfbfProcessor` ignores `ProcessingOptions::preserve_metadata`. OLE property streams (such as `\x05SummaryInformation`), CLSIDs and times are kept regardless of `--no-meta`.

## Verification

- **Built-in read-back**: always runs at the end of `recompress()`, `--no-verify-checksums` included (step 3 above).
- `raw_equal(a, b)`: `cfbf::same_content()`, true when both files hold the same storages and streams under the same names, with the same bytes, CLSIDs, state bits and times. On Windows `sameThroughStorageApi()` must agree; it compares only the root's class id, since the API reports the file's own times for the root ([`d984c90`](https://github.com/Snesnopic/chisel/commit/d984c90)), and takes stream times from `IStream::Stat` on both sides ([`0e59de4`](https://github.com/Snesnopic/chisel/commit/0e59de4)).

## Damaged and unusual input

- **Digitally signed (`is_signed()`)**: scans the raw file for the UTF-16LE directory entry names `\x05DigitalSignature` (MSI and VBA Authenticode), `_xmlsignatures` or `_signatures` (Office). Skipped in Phase 1 with `SkipReason::Signed` unless `--break-signatures` is given.
- **Damaged files**: sector chains that loop, leave the file or are shorter than their stream, entries out of range, referenced twice or of another type, bad names, and structures cut short are refused. The file is left as it is with a `Warning`: `CFBF left as is (<reason>): <file name>`.

## Design choices

- **A writer of its own**: the first version, through the Windows storage API, lost streams. An enumeration that failed partway ended like a complete one, and its checks stopped at the same point, so damaged files came out with some or all of their streams missing. [`5f78cd3`](https://github.com/Snesnopic/chisel/commit/5f78cd3) first checked the API's listing against an independent reading of the directory, then [`19264dd`](https://github.com/Snesnopic/chisel/commit/19264dd) replaced the writer and kept the API only as a second reader.
- **Entries copied byte for byte**: whatever an application stores in an entry survives, and lookups work because the tree isn't rebuilt.
- **Extension list cleanup**: `.chm` and `.mdb` were removed because neither format is CFBF ([`1e243d5`](https://github.com/Snesnopic/chisel/commit/1e243d5)).

## Measured results

On the 826 compound files of the public test corpus, many of them damaged on purpose:

- 779 rewritten, 46 refused as damaged; one more can't be read by olefile either before or after. Total 62,280,695 -> 61,658,489 bytes (-1.0%).
- olefile reads the same names, types, CLSIDs, state bits, times and stream bytes from every rewritten file.
- LibreOffice converted 174 of the 177 undamaged Office files and their originals to PDF: 170 render identically, and the other 4 differ only in a file name or the current time.

## Limitations

- On Windows the storage API opens no path of 260 characters or more (256 with a `\\?\` prefix), so a file with such a path is left as it is; the `Warning` gives another reason.
- Doesn't extract or optimize what streams hold, such as images inside `.doc` or CABs inside `.msi`.
- `.msg` files go to [MimeProcessor](MimeProcessor), and encrypted `.docx`/`.xlsx`, which are compound files too, to the processor their type is recognized as.

## Source

- Header: [`libchisel/include/cfbf_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/cfbf_processor.hpp)
- Implementation: [`libchisel/src/processors/cfbf_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/cfbf_processor.cpp)
- CFBF reader and writer: [`libchisel/include/cfbf_structure.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/cfbf_structure.hpp), [`libchisel/src/utils/cfbf_structure.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/utils/cfbf_structure.cpp)
