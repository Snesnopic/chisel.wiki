# LuaProcessor

`LuaProcessor` shrinks compiled Lua 5.1, 5.2, and 5.3 bytecode files by recursively stripping their debug sections — clearing source filenames, function line-number ranges, instruction-to-line mappings, local variable names/ranges, and upvalue names — while keeping the file header, opcodes, constants, and upvalue descriptors intact. Plain Lua source files (`.lua`) are left untouched.

## Formats

| Extensions | MIME types |
| :--- | :--- |
| `.lua`, `.luac` | `application/x-lua-bytecode` |

- `can_recompress()`: `true`
- `can_extract_contents()`: `false`
- Only `LuaProcessor` handles Lua bytecode.

## How it works

1. **Bytecode detection (`is_lua_bytecode`)**: reads the file into memory and checks for at least 5 bytes starting with the 4-byte Lua signature `\x1BLua` (`0x1B 'L' 'u' 'a'`) followed by version byte `0x51` (Lua 5.1), `0x52` (Lua 5.2), or `0x53` (Lua 5.3). Any other file (such as plain `.lua` source code, Lua 5.4 bytecode, or LuaJIT bytecode) logs at `Debug` and is copied unchanged.
2. **Header copy and `size_t` width**:
   - Copies the version-specific file header verbatim: `12` bytes for 5.1, `18` bytes for 5.2, or `33` bytes for 5.3.
   - Reads the compiler's `sizeof(size_t)` from header offset `8` (5.1/5.2) or offset `13` (5.3); requires `4` or `8` bytes (otherwise aborts stripping and keeps the original).
   - For Lua 5.3 only, copies the 1-byte top-level closure upvalue count that immediately follows the 33-byte header before the main prototype.
3. **Recursive prototype stripping (`strip_debug`)**: parses the top-level function prototype and all nested child prototypes with one parser, `parse_proto`, which follows each version's `lundump.c` through a `LuaLayout` (version and `size_t` width); until commit [`46fd062`](https://github.com/Snesnopic/chisel/commit/46fd062) each version had its own copy:
   - **Lua 5.1**: replaces the leading source-name string with a `0`-length string (`size_t_width` zero bytes), zeroes `line_defined` and `last_line_defined` (`uint32_t`), copies `num_upvalues`, `num_params`, `is_vararg`, `max_stack_size`, the `size_code * 4` instruction bytes, all constants (`LUA_TNIL = 0`, `LUA_TBOOLEAN = 1`, `LUA_TNUMBER = 3` as 8 bytes, `LUA_TSTRING = 4`), and nested prototypes recursively. Skips `lineinfo`, `locvars` (name + `startpc`/`endpc`), and upvalue names, writing `uint32_t(0)` for each count.
   - **Lua 5.2**: zeroes `line_defined` and `last_line_defined`, copies `num_params`, `is_vararg`, `max_stack_size`, instruction bytes, constants (`0`, `1`, `3`, `4`), nested prototypes recursively, and upvalue descriptors (`instack`, `idx` pairs). In the trailing debug section, replaces the source name with `0` (`size_t_width` zero bytes) and skips `lineinfo`, `locvars`, and upvalue names, writing `uint32_t(0)` for each.
   - **Lua 5.3**: replaces the leading source-name string (length+1 encoded, with `0xFF` + `size_t_width` for long strings) with a single `0` byte, zeroes `line_defined` and `last_line_defined`, copies `num_params`, `is_vararg`, `max_stack_size`, instruction bytes, constants (`0` nil, `1` bool, `3` 8-byte float, `19` 8-byte int64, `4` short string, `20` long string), upvalue descriptors (`instack`, `idx`), and nested prototypes recursively. Skips `lineinfo`, `locvars`, and upvalue names, writing `uint32_t(0)` for each.
4. **Write output**: if `strip_debug()` returns empty, logs a `Warning` and copies the original unchanged; otherwise writes the stripped bytecode to `output_path`.

## What is preserved

- **Preserved identically**: the Lua bytecode file header, Lua 5.3's main closure upvalue count byte, function arity/vararg/max-stack fields, every VM instruction (`size_code * 4` bytes), every constant (nil, boolean, number/integer, string), every upvalue binding descriptor (`instack` and `idx` in 5.2/5.3), and the nested prototype tree.
- **Removed**: source filenames, `line_defined` and `last_line_defined` (zeroed), instruction `lineinfo` tables, `locvars` local variable names and PC lifetimes, and upvalue names. Runtime execution semantics are unchanged, except stack tracebacks and Lua's `debug` library (`debug.getinfo`, `debug.getlocal`, `debug.getupvalue`) will no longer report original filenames, line numbers, or variable names.

## Metadata and `--no-meta`

`LuaProcessor` ignores `ProcessingOptions::preserve_metadata`: debug information is stripped whenever a supported Lua 5.1–5.3 bytecode file is processed, even when `preserve_metadata` is `true` (the default).

## Verification

- `raw_equal(a, b)` (used by `--verify-checksums`): if either file is not recognized Lua 5.1–5.3 bytecode, falls back to exact byte equality (`da == db`). Otherwise runs `strip_debug()` on both files and requires both results to be non-empty and byte-identical (`sa == sb`).
- No internal read-back check is performed inside `recompress()`.

## Damaged and unusual input

- **Plain Lua source files (`.lua`) or unsupported bytecode versions (e.g. Lua 5.4, LuaJIT)**: fails `is_lua_bytecode()`, logged at `Debug`, and copied unchanged (`SkipReason::NoImprovement`).
- **Header shorter than expected or `sizeof(size_t)` other than `4` or `8`**: `strip_debug()` returns empty; `recompress()` logs a `Warning` (`"Lua debug strip returned empty result, keeping original"`) and copies the input unchanged.
- **Truncated bytecode or unknown constant type tag** (since 2.2.0, commit [`ba02fa5`](https://github.com/Snesnopic/chisel/commit/ba02fa5)): `ByteReader::take()` / `read_*()` / `skip()` or the constant switch throws `DamagedLua`, which `recompress()` catches: it logs a `Warning` (`"Damaged Lua bytecode (<reason>), left as is: <path>"`) and copies the input unchanged. Before, the exception reached `ProcessorExecutor` as a pipeline failure (`[ERROR]`): 727 of the 828 fuzzed Lua files did.
- **Sizes past the end of the file** (commit [`a4d83fc`](https://github.com/Snesnopic/chisel/commit/a4d83fc)): `ByteReader::skip()` and `take()` compare a size with the bytes left instead of adding it to the position, so a length near 2^64 can't wrap the reader back into the buffer, and every size read from the file is checked in 64 bits before it is narrowed to `size_t`, which matters on 32-bit builds. Before 2.2.0 such a file kept chisel busy for seconds (7.8 s on a 325-byte fuzzed file) before failing.
- **Deep nesting**: function prototypes nested more than 1000 levels (`kMaxProtoDepth`) throw `DamagedLua` instead of recursing further; luac's parser stops at 200 nested C levels, so deeper nesting means a damaged file.

## Design choices

- **Reading `sizeof(size_t)` from the bytecode header**: Lua 5.1/5.2 strings and Lua 5.3 long strings prefix their length with the compiling host's native `size_t` width (`4` or `8` bytes, stored at header offset `8` in 5.1/5.2 and `13` in 5.3); honoring the header's width prevents desyncing on 64-bit bytecode.
- **Version-specific layout differences**: Lua 5.2 moved the prototype source name into the debug section before Lua 5.3 moved it back to the start of the prototype and added the leading main-chunk upvalue-count byte; each version has its own recursive parser (`parse_proto_51`/`52`/`53`) and bounds-checked `ByteReader::take()` to avoid crashes on malformed bytecode (commits [`2ebf1d6`](https://github.com/Snesnopic/chisel/commit/2ebf1d6), [`563dcb1`](https://github.com/Snesnopic/chisel/commit/563dcb1)).

## Measured results

No measurements are documented for this processor.

## Limitations

- Supports only Lua **5.1**, **5.2**, and **5.3** bytecode; Lua 5.0, Lua 5.4, LuaJIT, and Luau bytecode are left untouched.
- Assumes standard little-endian bytecode with 4-byte `int`, 4-byte VM instructions, and 8-byte `lua_Number` (and 8-byte `lua_Integer` in 5.3); big-endian bytecode or builds compiled with custom integer/float/instruction widths are not checked in the header and will fail to parse or throw.
- Always strips debug information regardless of `--no-meta` (`preserve_metadata`).

## Source

- Header: [`libchisel/include/lua_processor.hpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/include/lua_processor.hpp)
- Implementation: [`libchisel/src/processors/lua_processor.cpp`](https://github.com/Snesnopic/chisel/blob/development/libchisel/src/processors/lua_processor.cpp)
