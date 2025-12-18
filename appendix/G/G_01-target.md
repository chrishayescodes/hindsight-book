# Appendix G: Memory Model

## G.1 Target Runtime

<!-- TODO: This section needs to be written -->

### WebAssembly GC

Hindsight compiles to WebAssembly with the GC proposal. This provides:

- **Managed heap** — Runtime handles allocation/deallocation
- **Struct types** — GC-aware record types
- **Array types** — GC-aware dynamic arrays
- **Reference types** — Typed references to GC objects

### Why WASM-GC?

| Alternative | Rejected Because |
|-------------|------------------|
| Native (LLVM) | Not portable, requires OS bindings |
| WASM + manual memory | Complex, error-prone, not the target domain |
| JVM/CLR | Platform lock-in |
| JavaScript | Performance, type erasure |

WASM-GC provides:
- **Portability** — Runs in browsers, servers (Wasmtime, etc.)
- **Sandboxing** — Security by default
- **Interop** — Can call JS, be called from JS
- **Performance** — Better than JS, good enough for enterprise

---

### Runtime Requirements

A Hindsight program requires a WASM runtime with:
- GC proposal support
- Reference types
- Exception handling (for panic)

Current compatible runtimes:
- V8 (Chrome, Node)
- SpiderMonkey (Firefox)
- Wasmtime (standalone)

---

**Status:** Stub - Needs specification

---

[← Memory Model Index](G_-memory.md) | [Next: Allocation →](G_02-allocation.md)
