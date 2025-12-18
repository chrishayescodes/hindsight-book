# E.1-E.2 The F# Question

## E.1 The F# Question

A reasonable question when reading this specification: "Didn't you just reinvent F#?"

The honest answer: **substantially, yes**. But also no, in some interesting ways.

---

## E.2 What's Essentially F#

The core of Hindsight is ML-family DNA, and F# is the most mainstream language in that lineage for enterprise development:

| Hindsight | F# |
|-----------|-----|
| `type Order = Draft \| Submitted \| Paid` | Discriminated unions (F# popularized the term) |
| `let x = 5` (immutable default) | Same |
| `let mut x = 5` | `let mutable x = 5` |
| `T \| None` / `T?` | `Option<T>` |
| `T \| Error` return types | `Result<T, Error>` |
| Pattern matching + exhaustiveness | Same, since ML (1973) |
| No null | Same (mostly—F# has some .NET interop leakage) |
| Pipe operator | F#'s signature feature |
| Type inference | Same |
| No function overloading | Same |
| Named types wrapping primitives | Single-case discriminated unions |

The "make illegal states unrepresentable" philosophy cited in Chapter 4 comes from Yaron Minsky, speaking about OCaml at Jane Street. Scott Wlaschin's *Domain Modeling Made Functional*—referenced throughout this book—is an F# book.

This isn't coincidental. F# got these things right. Hindsight's position is that these ideas should be the *default* in more languages, not confined to the ML family.

---

[← Appendix E: Language Comparison](E_-language-comparison.md) | [Next: What's Different →](E_02-differences.md)
