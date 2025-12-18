# Appendix B: Design Decisions

> *"Good judgment comes from experience, and experience comes from bad judgment."*
> — Fred Brooks

A log of design decisions with dates and rationale.

---

## Syntax Decisions

| Decision | Date | Rationale |
|----------|------|-----------|
| `let`/`let mut` over `val`/`var` | 2025-12 | Visual distinction when scanning |
| `T?` as sugar for `T \| None` | 2025-12 | Common pattern, ergonomic shorthand |
| No force-unwrap (`!`) | 2025-12 | Swift's `!` causes majority of crashes |
| `for` only loop construct | 2025-12 | Simplicity, use iterator methods |
| `give` for block returns | 2025-12 | Distinguish from function `return` |
| `()` for unit type | 2025-12 | Consistent with tuple syntax |
| `(x) => expr` for closures | 2025-12 | Familiar to JS/TS developers |
| Trailing commas optional | 2025-12 | Developer convenience |
| Semicolons always required | 2025-12 | No ASI ambiguity |

---

## Type System Decisions

| Decision | Date | Rationale |
|----------|------|-----------|
| `named` for wrapper types | 2025-12 | Prevents Mars Climate Orbiter bugs |
| No `alias` (transparent) | 2025-12 | Transparent aliases defeat type safety |
| `where` for type constraints | 2025-12 | DDD value objects baked in |
| Parameterized `where` | 2025-12 | DI for validation |
| Constrained types return `T \| None` | 2025-12 | Construction may fail |

---

## Control Flow Decisions

| Decision | Date | Rationale |
|----------|------|-----------|
| No `if`/`else` | 2025-12 | Prevents deep nesting |
| `when` for side effects | 2025-12 | Structurally cannot nest |
| No loop labels | 2025-12 | Simplicity, refactor nested loops |

---

## Error Handling Decisions

| Decision | Date | Rationale |
|----------|------|-----------|
| No exceptions | 2025-12 | Hidden control flow |
| Panic is not catchable | 2025-12 | Unrecoverable = crash |
| FFI exposes `Panic` type | 2025-12 | External code may panic |
| No `?` propagation | 2025-12 | Explicit matching required |

---

## Arithmetic Decisions

| Decision | Date | Rationale |
|----------|------|-----------|
| Safe arithmetic default | 2025-12 | `a + b` returns `T \| OverflowError` |
| Escape hatches warn | 2025-12 | `+!` requires `#[allow(...)]` with reason |

---

## Operator Decisions

| Decision | Date | Rationale |
|----------|------|-----------|
| Pipe over UFCS | 2025-12 | UFCS causes autocomplete chaos |
| No extension methods | 2025-12 | Dots for stdlib, pipes for user |
| Spread `..` for records | 2025-12 | Cross-type with name+type match |

---

## Literal Decisions

| Decision | Date | Rationale |
|----------|------|-----------|
| Date/time with `#` | 2025-12 | ISO 8601, compile-time validated |
| Regex with `/` | 2025-12 | JS-style, compile-time validated |
| `@` reserved for HSX | 2025-12 | Web language needs HTML syntax |

---

## Package Decisions

| Decision | Date | Rationale |
|----------|------|-----------|
| No public registry | 2025-12 | Exploring curation tradeoffs |
| BDFL governance | 2025-12 | Faster decisions, clearer ownership |
| Git-based dependencies | 2025-12 | Decentralized |
| Pinned + signed packages | 2025-12 | Cryptographic verification |
| WASM sandbox | 2025-12 | Capabilities explicit |

---

## Toolchain Decisions

| Decision | Date | Rationale |
|----------|------|-----------|
| Sugar shows expansion | 2025-12 | Convenience, not concealment |
| Compiler `--emit` flags | 2025-12 | Inspect any stage |
| Stack traces show desugar | 2025-12 | Both original and expansion |
| Compile-time AOP | 2025-12 | Zero runtime cost |

---

## Removed/Rejected Features

| Feature | Rationale |
|---------|-----------|
| `if`/`else` | Enables deep nesting |
| Exceptions | Hidden control flow |
| Null | Use `T \| None` |
| Inheritance | Composition instead |
| Traits/interfaces | Function properties suffice |
| Auto-currying | Obscures arity |
| UFCS | Autocomplete chaos |
| Force unwrap `!` | Causes crashes |
| Transparent aliases | Defeats type safety |

---

[← Appendix A: Grammar](appendix-a-grammar.md) | [Appendix C: Historical Pain Points →](appendix-c-history.md)
