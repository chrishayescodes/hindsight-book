# Appendix D: Frequently Asked Questions

## What About Design Patterns?

Most patterns exist because languages lack primitives:

| Pattern | Exists Because | Hindsight Has |
|---------|----------------|---------------|
| Strategy | No first-class functions | `(A) => B` |
| Command | No first-class functions | `() => ()` |
| Observer | No first-class functions | `List<(T) => ()>` |
| Factory | No fallible constructors | `named X = T where` |
| Null Object | No sum types | `T \| None` |
| Visitor | No pattern matching | `match` on unions |

---

## Why Safe Arithmetic by Default?

Because integer overflow is a bug. CPUs are finite. `a + b` returns `i32 | OverflowError`.

If you've proven it's safe, use `a +! b` with a required reason annotation.

---

## Why No if/else?

`if/else` enables deep nesting. Most developers have seen 7-level-deep conditionals.

Use:
- `match` for multi-way branching
- `when` for conditional side effects
- `? :` for simple binary choices

---

## Is This Language Production-Ready?

No. This is a design document. The language doesn't exist yet.

The book is being written before building the language. When the book is right, implementation follows.

---

## How Can I Contribute?

Challenge the design. Find holes in the reasoning. Propose alternatives.

The best contribution is finding a flaw before implementation, not after.

---

[← OOP Alternatives](D_02-oop-alternatives.md) | [Appendix Index](D_-faq.md)

---

[← Appendix C: Historical Pain Points](../C/C_-history.md) | [Appendix E: Language Comparison →](../E/E_-comparison.md)
