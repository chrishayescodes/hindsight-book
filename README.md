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

### [Preface](00_-preface.md)

Why Hindsight exists, the philosophy behind it, and how to read this book.

### Part I: Philosophy & Principles

| Chapter | Title | Description |
|---------|-------|-------------|
| [01](01-zen.md) | The Zen of Hindsight | Core principles in verse form |
| [02](02_-philosophy.md) | Design Philosophy | Why decisions are made |

### Part II: Language Fundamentals

| Chapter | Title | Description |
|---------|-------|-------------|
| [03](03_-variables.md) | Variables & Mutability | Declarations, shadowing, immutability |
| [04](04_-types.md) | Type System | Named types, unions, records, construction |
| [05](05-operators.md) | Operators | Arithmetic, comparison, pipes, spread |
| [06](06-control-flow.md) | Control Flow | Match, when, loops, blocks |
| [07](07-functions.md) | Functions | Declarations, closures, methods |
| [08](08-pattern-matching.md) | Pattern Matching | Patterns, exhaustiveness, guards |

### Part III: System Design

| Chapter | Title | Description |
|---------|-------|-------------|
| [09](09-errors-and-faults.md) | Errors & Faults | Error handling, fault layers, uncertainty |
| [10](10_-boundaries.md) | Boundaries & DSLs | Protocol boundaries, failure modes |
| [11](11-async.md) | Async & Actors | State machines, actors, messages |
| [12](12-configuration.md) | Configuration | Progressive disclosure, defaults |
| [13](13-debt.md) | Technical Debt | Escape hatches, tracking, visibility |
| [14](14-optimization.md) | Optimization | Constraints enable optimization, trapdoors |

### Part IV: Toolchain & Ecosystem

| Chapter | Title | Description |
|---------|-------|-------------|
| [15](15-toolchain.md) | Toolchain | Compilation, emit flags, AOP |
| [16](16-packages.md) | Package Management | Trust hierarchy, capabilities |

### Appendices

| Appendix | Title | Description |
|----------|-------|-------------|
| [A](appendix-a-grammar.md) | Grammar Reference | EBNF grammar, reserved keywords |
| [B](appendix-b-decisions.md) | Design Decisions | Decision log with rationale |
| [C](appendix-c-history.md) | Historical Pain Points | What other languages have taught |
| [D](appendix-d-faq.md) | FAQ | Frequently asked questions |
| [E](appendix-e-language-comparison.md) | Language Comparison | F#, Go, Rust — what's borrowed, what's novel |

---

## Open Design Questions

| Topic | Status | Notes |
|-------|--------|-------|
| Generics | 🟡 Needs spec | Have examples, need formal syntax |
| Modules/Imports | 🟡 Needs spec | Mentioned but not defined |
| Standard Library | 🟡 Needs spec | What's built-in? |
| String Interpolation | 🟡 Needs spec | Used in examples but not formalized |
| Memory Model | 🟡 Needs spec | WASM GC target, but details? |
| Visibility/Access | 🔴 Not started | `pub`? Module-private default? |
| Macros | 🟡 Explore | Hygienic macros? Or none? |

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
