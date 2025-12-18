# Appendix D: Frequently Asked Questions

> *"Hindsight: Learning from what came before. And tomorrow, more will be known."*

---

Questions about the language's design decisions, what it doesn't have, and why.

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](D_00-intro.md) | Why "Hindsight"?, WebAssembly, Opinionated Design |
| [Errors & Null](D_01-errors-null.md) | No Exceptions, Panics, No Null |
| [OOP Alternatives](D_02-oop-alternatives.md) | No Inheritance, Pipes vs Extensions, No Interfaces, DI |
| [Design & Status](D_03-design-misc.md) | Design Patterns, Safe Arithmetic, No if/else, Status |

---

## Quick Reference

| Question | Short Answer |
|----------|--------------|
| Why no exceptions? | Hidden control flow. Use `T \| Error` instead. |
| Why no null? | Billion dollar mistake. Use `T?` for optional. |
| Why no inheritance? | Tight coupling. Use composition. |
| Why no if/else? | Enables nesting. Use `match`, `when`, or `? :`. |
| Is it ready? | No. Design document only. |

---

[← Appendix C: Historical Pain Points](../C/C_-history.md) | [Appendix E: Language Comparison →](../E/E_-comparison.md)
