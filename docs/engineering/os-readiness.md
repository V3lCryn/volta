# Volta OS Readiness Assessment

How ready is Volta today to serve as the systems language for Volta OS / Volta One?

## What Works Now

| Capability | Status | Notes |
|-----------|--------|-------|
| ARM64 cross-compilation | ✅ Working | `--target aarch64-linux-gnu` with `aarch64-linux-gnu-gcc` in PATH |
| `@device` MMIO register blocks | ✅ Working | Emits `volatile` pointer macros |
| `@interrupt fn` | ✅ Working | GCC `__attribute__((interrupt))` |
| `@critical do...end` | ✅ Working | Platform-adaptive IRQ disable/enable (ARM/AVR/RISC-V/x86) |
| `@packed struct` | ✅ Working | Bit-field extraction via bitmask macros |
| Ring buffer (`VRing`) | ✅ Working | Power-of-two, integer samples, overwrite-on-overflow |
| Arena allocator (`VArena`) | ✅ Working | Bump-pointer, reset/free-all |
| Signal processing (`ema`, `lpf_alpha`, `rms_buf`, etc.) | ✅ Working | |
| Precision timing (`ticks`, `sleep_us`) | ✅ Working | POSIX `clock_gettime` / `nanosleep` |
| Binary triage (`file_read_bin`, `buf_entropy`, `strings_extract`, PE/ELF helpers) | ✅ Working | |
| Memory inspection (`mem_dump`, `mem_scan`, `mem_diff`, typed r/w, pointer arith) | ✅ Working | |
| Conditional linking (tcp/pg only when used) | ✅ v0.5.0 | No dead includes in embedded builds |

## Gaps for Volta One Target

### Blocking

| Gap | Why It Blocks | Phase |
|-----|--------------|-------|
| No `usize`/`isize` | Pointer arithmetic is `i64` — wrong for 32-bit ARM | Phase 1 |
| glibc dependency (`nanosleep`, `clock_gettime`) | Bare-metal firmware has no glibc | Phase 2 |
| `#include <ctype.h>` emitted mid-runtime | May not exist in freestanding env | Phase 2 |
| No `--no-stdlib` flag | Can't strip the runtime for bare-metal | Phase 2 |

### Non-Blocking but Important

| Gap | Impact |
|-----|--------|
| Closures don't capture env | Can't use callbacks with state without manual struct workarounds |
| No generics | Copy-paste for each element type |
| `_vbuf` not thread-safe | Multi-core Volta One needs care |
| LSP incomplete | Developer productivity |

## Recommended Bring-Up Order for Volta One

1. Build a simple "blinky" firmware in Volta targeting `aarch64-linux-gnu` → verify ARM64 output
2. Add `usize`/`isize` → fix pointer arithmetic
3. Add `--no-stdlib` or `--freestanding` → gate glibc calls
4. Write Volta One HAL (Hardware Abstraction Layer) using `@device` and `@interrupt`
5. Port the Anthem Bionics motor controller to Volta One hardware

## Security Researcher Use (Bug Bounty / CTF)

Volta is **production-ready** for this use case today:

- `bin_triage.vlt` — stage-1 PE/ELF analysis before Ghidra
- `mem_inspect.vlt` — typed memory inspection, pattern scan, diff
- Crypto builtins: `xor_bytes`, `rot13`, `caesar`, `hash_str`, `entropy`
- String forensics: `strings_extract`, `buf_find_str`, `buf_entropy`
- Fast scripting: compile-and-run cycle is < 1 second
