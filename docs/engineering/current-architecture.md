# Volta Compiler Architecture

## Pipeline

```
source.vlt
   │
   ▼
Lexer  (src/lexer.rs)        — tokenise source text
   │
   ▼
Parser (src/parser.rs)       — build AST  (src/ast.rs)
   │
   ▼
Sema   (src/sema.rs)         — type-check, forward-declare builtins
   │
   ▼
Emit   (src/emit.rs)         — transpile AST → C99 source text
   │
   ▼
clang / gcc                  — C99 → native binary
```

## Key Data Structures

| Type | Location | Role |
|------|----------|------|
| `Emitter` | emit.rs | Stateful C emitter; holds indent level, type maps, closures |
| `VArray`  | runtime (C) | Dynamic void* array; ints/ptrs stored by cast, floats by memcpy bits |
| `VMap`    | runtime (C) | FNV-1a separate-chaining hash map, string keys |
| `VRing`   | runtime (C) | Power-of-two ring buffer for real-time / bionic work |
| `VArena`  | runtime (C) | Bump-pointer arena allocator |
| `VResult` | runtime (C) | ok/err result type (ival/sval/fval/err fields) |
| `VClosure`| runtime (C) | Fat pointer (env + fn) for first-class functions |

## Runtime String Arena

All string-returning builtins write into a 128 KB static ring buffer:
```c
static char _vbuf[131072];
static int  _vpos = 0;
```
When a function needs `N` bytes it checks `_vpos + N + 1 > sizeof(_vbuf)` and wraps to 0 before assigning the pointer. The arena is **not thread-safe** and strings are **overwritten** as the ring cycles — callers must not hold references across other string-producing calls.

## Emitter State

The `Emitter` struct carries:
- `fn_types: HashMap<String, String>` — C return type strings for all known functions
- `var_types: HashMap<String, String>` — Volta type strings for in-scope variables
- `struct_defs`, `struct_names`, `enum_defs`, `aliases` — type registry
- `closure_buf` / `closure_counter` — hoisted closure C functions pre-emitted before forward decls
- `current_defers` / `has_defer` / `defer_label_id` — defer-transform state

As of v0.5.0, `var_types` is saved and restored around each function body to prevent cross-function type leakage.

## Module System

`collect_stmts()` in main.rs handles imports recursively. Only definitions cross module boundaries — `FnDef`, `StructDef`, `EnumDef`, `ExternBlock`, `DeviceBlock`, `Const`, `TypeAlias`. Top-level code runs only in the entry file.

Import search order:
1. Relative to importing file
2. `lib/` subdirectory next to importing file
3. CWD
4. `~/.volta/lib/`
5. `VOLTA_LIB` env var

## Target System (v0.5.0)

`--target <triple>` flag in the CLI. Compiler selection:
1. `VOLTA_CC` env var
2. `<triple>-gcc` in PATH (e.g. `aarch64-linux-gnu-gcc`)
3. `clang`
4. `cc`

`VOLTA_SYSROOT` env var passes `--sysroot=<path>` to the cross-compiler.

## Conditional Runtime Sections

As of v0.5.0, the runtime emitter scans the AST before emission to determine which optional sections are needed:

- **Networking** (`tcp_*` builtins, POSIX socket headers) — emitted only when the program calls any `tcp_*` function
- **PostgreSQL** (`pg_*` builtins, `#include <libpq-fe.h>`) — emitted only when the program calls any `pg_*` function

This eliminates ~50 lines of POSIX socket code and the libpq include from every binary that doesn't use them — critical for embedded / Volta One targets.
