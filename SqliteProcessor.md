# SqliteProcessor

`SqliteProcessor` compacts SQLite 3 database files using `VACUUM INTO`, which rebuilds all B-trees and indexes into a fresh database file without free-list pages or internal fragmentation. It reads the source immutably without locking or creating sidecar files, skips databases that are currently in use, and restores WAL (Write-Ahead Logging) journal mode and legacy schema format 1 when present.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.sqlite`, `.db`, `.sqlite3` | `application/x-sqlite3`, `application/vnd.sqlite3` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`
- Only `SqliteProcessor` handles SQLite formats.

## How it works

1. **Active-database sidecar guard (`has_sidecar`)**: checks whether `<input>-wal`, `<input>-shm`, or `<input>-journal` exists next to the input file. If any exists, logs at `Info` (`"Skipping ...: in use, with a <suffix> file next to it"`) and copies the input unchanged so uncheckpointed WAL frames or active rollback journals are never lost or replayed onto a rewritten file.
2. **100-byte header inspection (`read_header`)**:
   - Reads the first 100 bytes of the file. Files shorter than 100 bytes log at `Debug` and are copied unchanged; files whose first 16 bytes do not equal `"SQLite format 3\0"` log a `Warning` and are copied unchanged.
   - Detects WAL mode from header bytes 18 and 19 (`header[18] == 2 && header[19] == 2`).
   - Reads the big-endian 32-bit schema format number at offset 44 (`header_u32(header, 44)`). If it is `2` or `3`, logs at `Info` and copies the input unchanged because `VACUUM` can only emit format `4` (or `1` in legacy mode) and cannot preserve formats `2` or `3`.
3. **Input stamp**: records `(file_size, last_write_time)` via `stamp_of(input)` before opening.
4. **Immutable read and `VACUUM INTO`**:
   - Encodes the absolute path as a percent-encoded `file://...?immutable=1` URI (`immutable_uri()`) and opens the source with `sqlite3_open_v2(..., SQLITE_OPEN_READONLY | SQLITE_OPEN_URI, nullptr)` so SQLite takes no locks and creates no `-wal` or `-shm` files next to the input.
   - If `schema_format == 1`, enables `SQLITE_DBCONFIG_LEGACY_FILE_FORMAT` (`1`) on `src_db`.
   - Removes any existing file at `output` (because `VACUUM INTO` refuses to overwrite an existing file) and executes `VACUUM INTO <output>;` using `sqlite3_mprintf` (`%Q`) with UTF-8 paths.
   - Closes `src_db`. Any open or `VACUUM` error logs a `Warning` and copies the input unchanged.
5. **Concurrent-modification check**: because `?immutable=1` takes no locks, re-checks `stamp_of(input) == stamp` and `!has_sidecar(input)`. If the database changed or acquired a sidecar during `VACUUM`, logs a `Warning` and copies the input unchanged.
6. **WAL mode restoration**: because `VACUUM INTO` always writes a rollback-journal database, if `wal_mode` was true, opens `output` with `SQLITE_OPEN_READWRITE`, runs `PRAGMA journal_mode=WAL;`, closes it, and re-reads the first 100 bytes of `output` to confirm bytes 18 and 19 are both `2` and no sidecar files remain next to `output`. If restoration fails, logs a `Warning` and copies the input unchanged.

## What is preserved

- **Preserved identically**: database schema (`sqlite_master`, including `sqlite_sequence` and any existing `sqlite_stat*` tables), all table rows (including `rowid` values and BLOB bytes), page size, text encoding, `user_version`, `application_id`, auto-vacuum and incremental-vacuum settings, WAL journal mode (bytes 18–19), and schema format 1 or 4.
- **May change**: physical page layout, free-list pages (removed), internal B-tree fragmentation (compacted), and physical row storage order on disk.

## Metadata and `--no-meta`

`SqliteProcessor` ignores `ProcessingOptions::preserve_metadata`. All tables, schema comments, `user_version`, `application_id`, and internal SQLite metadata are preserved regardless of `--no-meta`.

## Verification

- **Internal checks inside `recompress()`**: checks for sibling `-wal`/`-shm`/`-journal` files before and after `VACUUM INTO`, verifies the input's `(size, mtime)` stamp did not change during the lockless immutable read, and verifies header bytes 18–19 and absence of sidecars after restoring WAL mode.
- `get_raw_checksum()`: returns `""`.
- `raw_equal(a, b)` (used by `--verify-checksums`): opens both databases read-only with `?immutable=1` and compares the deterministic dumps produced by `dump_sqlite_db()`:
  - Header fields read as big-endian 32-bit integers at offsets `16`, `20`, `44`, `48`, `52 != 0` (auto-vacuum flag), `56`, `60`, `64`, and `68` (covering page size, write/read format versions, reserved space, payload fractions, schema format, page cache size, auto-vacuum, encoding, `user_version`, incremental vacuum, and `application_id`).
  - Output of `PRAGMA integrity_check;` and `SELECT type, name, tbl_name, sql FROM sqlite_master ORDER BY name;`.
  - Every table's rows queried via `SELECT rowid, * FROM "<table>";` (falling back to `SELECT *` for `WITHOUT ROWID` tables), formatted with `'|'` separators, hex-encoded BLOBs (avoiding truncation at embedded NUL bytes), and `"<NULL>"` for SQL NULLs, sorted lexicographically per table so physical row reordering from `VACUUM` compares equal.

## Damaged and unusual input

- **Sidecar present (`-wal`, `-shm`, or `-journal`)**: logged at `Info` and copied unchanged.
- **Schema format `2` or `3`**: logged at `Info` and copied unchanged.
- **File shorter than 100 bytes**: logged at `Debug` and copied unchanged.
- **Invalid SQLite magic (`"SQLite format 3\0"`)**: logged at `Warning` and copied unchanged.
- **Corrupt database (open or `VACUUM INTO` fails)**: logged at `Warning` (`"Cannot open database (likely corrupt): ..."` or `"Vacuum failed (likely corrupt): ..."`) and copied unchanged.
- **Input modified while reading, or WAL restoration fails**: logged at `Warning` and copied unchanged.

## Design choices

- **Immutable URI opens (`?immutable=1`)**: opening a WAL-mode database normally causes SQLite to create `-wal` and `-shm` sidecar files next to the input even when opened read-only; `?immutable=1` avoids touching the input directory at all (commit [`e13a560`](https://github.com/Snesnopic/chisel/commit/e13a560)).
- **Skipping databases with sidecar files**: a sibling `-wal` or `-journal` file means another process holds the database open or left uncheckpointed transactions; reading only the main file would lose uncommitted changes or cause a later replay onto the vacuumed database (commits [`68944ae`](https://github.com/Snesnopic/chisel/commit/68944ae), [`20600c3`](https://github.com/Snesnopic/chisel/commit/20600c3)).
- **Preserving WAL mode and legacy schema format 1**: `VACUUM INTO` resets journal mode to rollback and defaults to schema format 4; re-applying `PRAGMA journal_mode=WAL;` and `SQLITE_DBCONFIG_LEGACY_FILE_FORMAT` preserves compatibility with readers expecting the original mode and format, while formats 2 and 3 are skipped because SQLite cannot write them back via `VACUUM` (commit [`a1f90ca`](https://github.com/Snesnopic/chisel/commit/a1f90ca)).
- **Not running `ANALYZE`**: an earlier version ran `ANALYZE` after `VACUUM`, which created or mutated `sqlite_stat1` statistics tables; it was removed so compaction does not alter database contents (commit [`b807eb9`](https://github.com/Snesnopic/chisel/commit/b807eb9)).
- **Hex-encoding BLOBs in `raw_equal()`**: `sqlite3_exec`'s text callback truncates BLOBs at the first NUL byte, so `dump_table_rows()` uses prepared statements and hex-encodes `SQLITE_BLOB` columns (commit [`20600c3`](https://github.com/Snesnopic/chisel/commit/20600c3)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Databases with a sibling `-wal`, `-shm`, or `-journal` file are skipped untouched.
- Databases using legacy schema formats `2` or `3` are skipped untouched.
- Does not inspect or recompress compressed payloads (such as PNGs or JPEGs) stored inside SQLite BLOB columns.
- In `raw_equal()`, column values are joined with `'|'` without escaping, and `text` vs integer/real representation relies on `sqlite3_column_text()`.

## Source

- Header: [`libchisel/include/sqlite_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/sqlite_processor.hpp)
- Implementation: [`libchisel/src/processors/sqlite_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/sqlite_processor.cpp)
- Bundled SQLite: [rhuijben/sqlite-amalgamation](https://github.com/rhuijben/sqlite-amalgamation) (updated to 3.54.1 in commit [`dc0558f`](https://github.com/Snesnopic/chisel/commit/dc0558f))
