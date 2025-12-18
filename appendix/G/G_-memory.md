# Appendix G: Memory Model

> *"Memory is the canvas. The runtime is the painter."*

---

This appendix specifies how Hindsight manages memory, targeting WebAssembly with garbage collection.

## Sections

| Section | Topic |
|---------|-------|
| [Target Runtime](G_01-target.md) | WASM GC & Why |
| [Allocation](G_02-allocation.md) | How Objects Live |
| [Ownership](G_03-ownership.md) | Semantics Without Borrow Checker |

---

## Design Context

Hindsight targets **WebAssembly with GC** (WASM-GC), not native compilation. This shapes memory model decisions:

| Native (Rust, C++) | WASM-GC (Hindsight) |
|-------------------|---------------------|
| Manual or ownership-based | Garbage collected |
| Stack vs heap explicit | Runtime decides |
| Lifetimes in type system | Not needed |
| Zero-cost abstractions | GC overhead accepted |

---

## Why Not Ownership?

Rust's borrow checker prevents memory bugs at compile time. Why doesn't Hindsight adopt it?

1. **Target domain** — Enterprise web apps, not systems programming
2. **Learning curve** — Borrow checker is notoriously difficult
3. **WASM-GC** — Target runtime provides GC anyway
4. **Tradeoff** — Accept GC overhead for simpler mental model

This may be wrong. The decision is recorded in [Appendix B](../B/B_-decisions.md).

---

## Open Questions

- [ ] Reference types vs value types: explicit or inferred?
- [ ] Escape analysis for stack allocation?
- [ ] Weak references needed?
- [ ] Finalization/destructors?
- [ ] WASM linear memory interop?

---

**Status:** Stub - Needs specification

---

[← Appendix F: Standard Library](../F/F_-stdlib.md) | [Appendix H: Macros →](../H/H_-macros.md)
