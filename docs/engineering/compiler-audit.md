# Volta Compiler Audit

Completed 2026-12-02. Covers all source files in `src/` and representative examples.

## Source File Summary

| File | Lines | Role |
|------|-------|------|
| `src/main.rs` | ~440 | CLI, module resolution, C compiler invocation |
| `src/lexer.rs` | ~600 | Tokeniser |
| `src/parser.rs` | ~1800 | Recursive-descent parser |
| `src/ast.rs` | ~270 | AST node types |
| `src/sema.rs` | ~700 | Type checker, builtin registration |
| `src/emit.rs` | ~1800 | C99 transpiler + runtime |
| `src/error.rs` | ~120 | Error rendering |
| `src/lsp.rs` | ~400 | Language Server Protocol skeleton |

## Findings

### Fixed in v0.5.0

1. **`_concat` UB** — pointer assigned before wrap, so after wrap it pointed to freed region.
2. **`str_repeat` negative n** — `strlen * n` with n < 0 passed to `memcpy`.
3. **`INT64_MIN / -1`** — signed integer overflow, undefined behaviour in C.
4. **`var_types` stale leakage** — global map never cleared between functions; stale entries polluted type inference.
5. **Unconditional POSIX socket headers** — emitted even for programs with no networking.
6. **Unconditional `libpq-fe.h`** — emitted even for programs with no database access.
7. **Hardcoded macOS Homebrew paths** — `-I/usr/local/opt/libpq/include` on Linux was a no-op but noisy.
8. **Version mismatch** — Cargo.toml said 0.4.0, main.rs said 0.5.0.

### Remaining (open)

9. **`file_read` large file** — `sz >= 65000` branch leaves `d` unwritten; returns a garbage pointer.
   Location: `emit_runtime`, `file_read` definition.

10. **`pg_escape` buffer overflow** — uses `static char buf[8192]`; SQL strings > ~4KB overflow.
    Location: `emit_runtime`, `pg_escape` definition.

11. **`str_split` strtok not reentrant** — `strtok` is not thread-safe and can't be called recursively.
    Location: `emit_runtime`, `str_split` definition.

12. **`_vbuf` not thread-safe** — the shared ring and `_vpos` counter have no synchronisation.
    Low priority until Volta targets multi-core.

13. **Closures don't capture** — `VClosure.env` is never populated; closures referencing outer
    variables will silently produce undefined behaviour at runtime.
    Location: `emit.rs`, `emit_fn_def` / closure hoisting.

14. **`!` prefix may not parse in all positions** — the `not` keyword works; bare `!` as prefix is
    partially implemented. Needs parser audit.
    Location: `src/parser.rs`, unary expression parsing.

## Runtime Size Breakdown (approximate, v0.5.0)

| Section | Approx lines of C | Required for |
|---------|-------------------|-------------|
| String arena + core string ops | 20 | Always |
| Math builtins | 10 | Always |
| Array (VArray) | 20 | Always |
| Cyber/low-level (hex, xor, caesar, etc.) | 25 | Always |
| File I/O | 15 | Always |
| TCP/sockets | 15 | Only when tcp_* used |
| PostgreSQL | 12 | Only when pg_* used |
| Hash map (VMap) | 15 | Always |
| String utilities | 10 | Always |
| Arena allocator | 5 | Always |
| Closures + Result type | 8 | Always |
| Bionic / real-time | 25 | Always |
| Binary analysis | 20 | Always |
| Memory inspection | 25 | Always |

Total unconditional: ~198 lines. With tcp+pg: ~225 lines.

## Parser Known Limitations

- No `while let` loop
- No destructuring in `let`
- No tuple type or tuple literals
- `else if` requires `elseif` keyword (not `else if` with space)  
  → actually both work: parser handles `else if` as a chain
- String interpolation is a future feature; `{var}` in strings is NOT yet supported

## Sema Known Limitations

- Struct field types not deep-checked (a field of struct type is accepted without validating the struct exists)
- No exhaustiveness check for `match` expressions
- No lifetime / borrow checking (by design — unsafe arena/pointer patterns must be managed manually)
- Generic functions not supported — all types are monomorphic
