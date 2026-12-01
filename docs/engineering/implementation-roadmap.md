# Volta Implementation Roadmap

Aligned with VOS-LANG-001 spec. Each phase builds on the previous.

## Phase 0 — Stabilise (✅ done)

Audit, document, and fix critical bugs before adding features.

- ✅ Engineering docs (`docs/engineering/`)
- ✅ `_concat` overflow fix
- ✅ `str_repeat` negative-n UB fix
- ✅ `INT64_MIN/-1` division UB fix
- ✅ `var_types` stale type leakage between functions
- ✅ Runtime modularisation (net/pg gated by AST prescan)
- ✅ Remove hardcoded macOS Homebrew linker paths
- ✅ `--target` cross-compile flag + `pkg-config` libpq detection
- ✅ Cargo.toml version aligned with main.rs (0.5.0)

## Phase 1 — ARM64 Cross-Compilation

Goal: `volta build main.vlt --target aarch64-linux-gnu` produces a working ARM64 binary.

- [ ] `usize` / `isize` types (map to `uintptr_t` / `intptr_t`)
- [ ] `--march` flag / `VOLTA_MARCH` env var for fine-grained CPU tuning
- [ ] musl libc target (`aarch64-linux-musl`) — gate `nanosleep`/`clock_gettime` behind `#ifndef __NEWLIB__`
- [ ] Remove `#include <ctype.h>` being emitted mid-runtime (should be with other headers at top)
- [ ] CI: add ARM64 cross-compilation test with `qemu-aarch64-static`

## Phase 2 — Embedded / Volta One Bare-Metal

Goal: compile `.vlt` targeting Volta One hardware with no glibc dependency.

- [ ] `--no-stdlib` / bare-metal flag — emit only the requested runtime modules
- [ ] Runtime modules behind individual `#ifdef VOLTA_USE_*` guards
- [ ] `linker_script` attribute / `VOLTA_LDSCRIPT` for custom linker scripts
- [ ] `u128` / `i128` wide integer types
- [ ] `@packed struct` byte-offset accessors for hardware register maps
- [ ] Named address-space qualifiers (`@mmio`) that emit `volatile` automatically

## Phase 3 — Language Completeness

Goal: Volta is expressive enough to write Volta OS userspace.

- [ ] Working closures with environment capture (fix VClosure emit)
- [ ] Generics / type parameters (simple monomorphisation)
- [ ] `enum` with associated data + pattern matching
- [ ] Error propagation: `?` operator works properly (currently emits try-unwrap only)
- [ ] `for x in start..end` over integer ranges (not just arrays)
- [ ] Mutable reference arguments (`&mut T` annotation)
- [ ] Multi-return via tuple unpacking: `let a, b = fn()`
- [ ] String interpolation: `"Hello, {name}!"` as syntactic sugar

## Phase 4 — Toolchain

Goal: developer experience for Volta OS contributors.

- [ ] Package manager (`volta add <pkg>`, lock file, registry)
- [ ] REPL (`volta repl`)
- [ ] Incremental compilation (file-level caching of .c output)
- [ ] Full LSP: hover, go-to-definition, completion, diagnostics
- [ ] Debugger integration (DWARF annotations in emitted C → GDB/LLDB)
- [ ] `volta fmt` auto-formatter
- [ ] `volta test` built-in test runner

## Phase 5 — Self-Hosting

Goal: Volta compiler written in Volta.

- [ ] Volta stdlib sufficient to implement a lexer + parser
- [ ] Port lexer.rs → Volta
- [ ] Port parser.rs → Volta
- [ ] Port emit.rs → Volta (C99 backend only initially)
- [ ] Bootstrap: old compiler compiles new compiler
