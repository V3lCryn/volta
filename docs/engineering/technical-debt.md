# Volta Technical Debt

Ordered by impact / urgency. Items marked ✅ were fixed in v0.5.0.

## Critical (compiler correctness)

### ✅ `_concat` buffer pointer assigned before wrap check
**Was:** `d = _vbuf + _vpos` before `if(_vpos + n > 131072) _vpos = 0;` — pointer was stale after wrap.  
**Fixed:** Wrap check happens first, then `d` is assigned.

### ✅ `str_repeat` negative n is undefined behaviour
**Was:** `int64_t tot = sl * n` where n < 0 → `memcpy` with negative count.  
**Fixed:** `if(n <= 0) return "";` guard added.

### ✅ `_vdiv` / `_vmod` INT64_MIN ÷ -1 undefined behaviour
**Was:** Only checked `b == 0`; `INT64_MIN / -1` overflows silently.  
**Fixed:** Explicit check exits with a clear runtime error message.

### ✅ `var_types` stale type leakage between functions
**Was:** `Emitter.var_types` accumulated entries from every function body — later functions could infer wrong types for identically-named locals.  
**Fixed:** `var_types` is saved before and restored after each `emit_fn_def` call.

### `file_read` large file returns stale / empty data
`file_read` copies content to `_vbuf` only when `sz < 65000`; for larger files it returns `d` without writing anything. **Needs:** a heap-allocated path for large reads, or an explicit error.

### `pg_escape` fixed-size buffer overflow
`pg_escape` uses a `static char buf[8192]` — input longer than ~4KB will overflow.  
**Fix:** Use `PQescapeLiteral` (heap-allocated) or dynamic `_vbuf` write.

## Serious (broken semantics)

### Closures don't capture enclosing environment
`VClosure` struct exists but `emit_fn_def` doesn't generate capture logic. Closures only work as callbacks where the closure body references no outer variables.

### No `usize` / `isize` pointer-sized integer types
Pointer arithmetic, array sizes, and memory offsets should use pointer-sized integers. Currently everything is `i64` / `int64_t` which works on 64-bit but is wrong for 32-bit ARM targets.

### `INT64_MIN` in string literals / integer types
Parser uses `i64::parse()` on integer literals — `INT64_MIN` (`-9223372036854775808`) cannot be parsed as a positive literal with negation applied.

## Architecture (phase 2 work)

### Unconditional runtime size
Even with net/pg gated, the full runtime is ~400 lines of C inlined into every program. For true embedded targets (Volta One bare-metal), the runtime needs to be split into optional modules, each behind its own `#ifdef VOLTA_USE_*` guard.

### Hardcoded `aarch64` -march flag
`pick_compiler` currently adds `-march=armv8-a` for any `aarch64` target. Should be configurable via `--march` flag or `VOLTA_MARCH` env var.

### No incremental compilation
Every `volta build` regenerates and recompiles the entire program. For large projects this is slow; a dependency-tracking layer is needed.

### LSP incomplete
`src/lsp.rs` exists but hover, go-to-definition, and completion are not fully implemented.

## Minor

- `hex()` builtin always prefixes `0x` — no way to get bare hex digits
- `float_to_str` uses `%g` which suppresses trailing zeros inconsistently
- No `printf`-style formatting builtin; users must concatenate manually
- Example binaries in `examples/` are committed to git (should be in `.gitignore`)
