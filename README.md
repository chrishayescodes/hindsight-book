# Hindsight Language Documentation

**Version:** 0.1.0-draft  
**Last Updated:** December 2025  
**Status:** Active Design — The Book Before The Language

---

## About This Documentation

This is the specification for Hindsight, a programming language designed with the benefit of 50 years of language design lessons. The name reflects the approach: **what would be built knowing then what is known now?**

These documents form "the book" — the specification written, debated, and ratified before implementation. Implementation matches book, or implementation is wrong.

---

## Document Structure

### [Preface](00/00_-preface.md)

Why Hindsight exists, the philosophy behind it, and how to read this book.

### Part I: Philosophy & Principles

| Chapter | Title | Description |
|---------|-------|-------------|
| [01](01/01-zen.md) | The Zen of Hindsight | Core principles in verse form |
| [02](02/02_-philosophy.md) | Design Philosophy | Why decisions are made |

### Part II: Language Fundamentals

| Chapter | Title | Description |
|---------|-------|-------------|
| [03](03/03_-variables.md) | Variables & Mutability | Declarations, shadowing, immutability |
| [04](04/04_-types.md) | Type System | Named types, unions, records, construction |
| [05](05/05_-operators.md) | Operators | Arithmetic, comparison, pipes, spread |
| [06](06/06_-control-flow.md) | Control Flow | Match, when, loops, blocks, pattern matching |
| [07](07/07_-functions.md) | Functions | Declarations, closures, methods |

### Part III: System Design

| Chapter | Title | Description |
|---------|-------|-------------|
| [08](08/08_-errors-and-faults.md) | Errors & Faults | Error handling, fault layers, uncertainty |
| [09](09/09_-boundaries.md) | Boundaries & DSLs | Protocol boundaries, failure modes |
| [10](10/10_-async.md) | Async & Actors | State machines, actors, messages |
| [11](11/11_-configuration.md) | Configuration | Progressive disclosure, defaults |
| [12](12/12_-debt.md) | Technical Debt | Escape hatches, tracking, visibility |
| [13](13/13_-optimization.md) | Optimization | Constraints enable optimization, trapdoors |

### Part IV: Toolchain & Ecosystem

| Chapter | Title | Description |
|---------|-------|-------------|
| [14](14/14_-toolchain.md) | Toolchain | Compilation, emit flags, AOP |
| [15](15/15_-packages.md) | Package Management | Trust hierarchy, capabilities |
| [16](16/16_-modules.md) | Modules & Visibility | Imports, exports, namespacing *(stub)* |

### Appendices

| Appendix | Title | Description |
|----------|-------|-------------|
| [A](appendix/A/A_-grammar.md) | Grammar Reference | EBNF grammar, reserved keywords |
| [B](appendix/B/B_-decisions.md) | Design Decisions | Decision log with rationale |
| [C](appendix/C/C_-history.md) | Historical Pain Points | What other languages have taught |
| [D](appendix/D/D_-faq.md) | FAQ | Frequently asked questions |
| [E](appendix/E/E_-language-comparison.md) | Language Comparison | F#, Go, Rust — what's borrowed, what's novel |
| [F](appendix/F/F_-stdlib.md) | Standard Library | Primitives, collections, core types *(stub)* |
| [G](appendix/G/G_-memory.md) | Memory Model | WASM GC, allocation, ownership *(stub)* |
| [H](appendix/H/H_-macros.md) | Macros | Exploration of macro options *(stub)* |

---

## Open Design Questions

| Topic | Status | Notes |
|-------|--------|-------|
| Generics | 🟡 Needs spec | Have examples, need formal syntax |
| Modules/Imports | 🟡 Stub created | See [Chapter 16](16/16_-modules.md) |
| Standard Library | 🟡 Stub created | See [Appendix F](appendix/F/F_-stdlib.md) |
| String Interpolation | 🟢 Specified | See [Appendix A](appendix/A/A_02-precedence-misc.md) |
| Memory Model | 🟡 Stub created | See [Appendix G](appendix/G/G_-memory.md) |
| Visibility/Access | 🟡 Stub created | See [Chapter 16](16/16_03-visibility.md) |
| Macros | 🟡 Stub created | See [Appendix H](appendix/H/H_-macros.md) |

---

## Decided — Not Happening

| Feature | Rationale |
|---------|-----------|
| Exceptions | Hidden control flow; use union types |
| If/Else | Causes nesting; use `match`, `when`, ternary |
| Null | `T \| None` with exhaustive matching |
| Inheritance | Composition via types instead |
| Force unwrap (`!`) | Causes crashes; match instead |
| UFCS/Extension methods | Autocomplete chaos; use pipes |
| Version roadmaps | Get it right or start fresh |

---

## The Tagline

**Hindsight: learning from what came before. And tomorrow, more will be known.**
