# Chapter 7: Functions

> *"Functions seem simple. A name, some parameters, a body, a return value. Yet the history of programming languages reveals that functions are where complexity hides."*

---

This chapter explores how Hindsight approaches functions—learning from documented problems in other languages to make behavior visible and contracts explicit.

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](07_00-intro.md) | What History Teaches |
| [7.2 Declarations](07_01-declarations.md) | Function Declaration & Explicit Types |
| [7.3-7.4 Methods](07_02-methods.md) | Methods as Syntax & Methods on States |
| [7.5 Pipes](07_03-pipes.md) | Why Not Extension Methods? |
| [7.6 Closures](07_04-closures.md) | Anonymous Functions & Partial Application |
| [7.7 Higher-Order](07_05-higher-order.md) | Higher-Order Functions |
| [7.8 Generics](07_06-generics.md) | Generic Functions |
| [7.9-7.10 Parameters](07_07-parameters.md) | Named/Default Parameters & Multiple Returns |
| [7.11-7.12 Summary](07_08-overloading-summary.md) | No Function Overloading & Summary |

---

## Quick Reference

| Concept | Syntax |
|---------|--------|
| Function | `fn name(param: Type) -> ReturnType { body }` |
| Method | `fn (self: Type) name() -> ReturnType { body }` |
| Mutable receiver | `fn (self: mut Type) name() { ... }` |
| Closure | `(x: i32) => x * 2` |
| Pipe | `x \|> f \|> g` |
| Generic | `fn identity<T>(x: T) -> T` |
| Default param | `fn create(role: Role = Role.User)` |

---

## Core Principles

- **Types at boundaries** — Parameters and return types are always explicit
- **Methods are syntax** — `person.fullName()` is just `fullName(person)`
- **Pipes over extension methods** — No collision management, no resolution rules
- **No overloading** — One name, one implementation
- **Explicit partial application** — Closures make the mechanism visible

---

[← Chapter 6: Control Flow](../06/06_-control-flow.md) | [Chapter 8: Errors & Faults →](../08/08_-errors-and-faults.md)
