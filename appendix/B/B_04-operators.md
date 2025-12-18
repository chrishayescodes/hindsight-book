# Arithmetic, Operator & Literal Decisions

## Arithmetic

| Decision | Date | Rationale |
|----------|------|-----------|
| Safe arithmetic default | 2025-12 | `a + b` returns `T \| OverflowError` |
| Escape hatches warn | 2025-12 | `+!` requires `#[allow(...)]` with reason |

---

## Operators

| Decision | Date | Rationale |
|----------|------|-----------|
| Pipe over UFCS | 2025-12 | UFCS causes autocomplete chaos |
| No extension methods | 2025-12 | Dots for stdlib, pipes for user |
| Spread `..` for records | 2025-12 | Cross-type with name+type match |

---

## Literals

| Decision | Date | Rationale |
|----------|------|-----------|
| Date/time with `#` | 2025-12 | ISO 8601, compile-time validated |
| Regex with `/` | 2025-12 | JS-style, compile-time validated |
| `@` reserved for HSX | 2025-12 | Web language needs HTML syntax |

---

[← Control & Errors](B_03-control-errors.md) | [Next: Ecosystem →](B_05-ecosystem.md)
