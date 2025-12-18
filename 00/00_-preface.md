# Preface

> *"I call it my billion-dollar mistake. It was the invention of the null reference in 1965..."*
> — Tony Hoare

---

This preface establishes what Hindsight is—and isn't. It's a thought experiment, not a specification. A question, not an answer.

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](00_00-intro.md) | What This Book Is & An Inversion |
| [The Domain](00_01-domain.md) | Enterprise Web Development & Imagined Features |
| [Scope & Invitation](00_02-scope.md) | What This Book Is Not & An Invitation to Engage |
| [Reading Guide](00_03-reading.md) | On Tone, How to Read & The Name |

---

## The Core Question

What if it were possible to start over? What if the lessons of the past fifty years were taken seriously—not just the mistakes, but the solutions that emerged?

---

## Quick Reference

**What Hindsight imagines:**
- No null — absence is explicit via `T?` or union types
- No exceptions — errors are values in return types
- Immutable by default — mutation is opt-in
- No `if/else` chains — pattern matching enforces flat, exhaustive handling
- Strings know what they are — SQL, HTML have compile-time validation
- Overflow is visible — `a + b` might overflow, and the type says so

**What this book is not:**
- A proof of type system soundness
- A performance analysis
- A demonstration of ergonomics at scale
- An ecosystem with libraries

---

*"Fifty years of lessons. Still learning."*

---

[Next: Chapter 1 - The Zen of Hindsight →](01-zen.md)
