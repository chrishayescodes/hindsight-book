# Syntax Decisions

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

[← Appendix B: Design Decisions](B_-decisions.md) | [Next: Types →](B_02-types.md)
