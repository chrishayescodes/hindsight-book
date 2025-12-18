# Chapter 5: Operators

## 5.9 Operator Precedence

From highest to lowest:

| Level | Operators | Associativity |
|-------|-----------|---------------|
| 1 | `.` `?.` `()` `[]` | Left |
| 2 | `!` `-` (unary) | Right |
| 3 | `*` `/` `%` | Left |
| 4 | `+` `-` | Left |
| 5 | `..` `..=` | Left |
| 6 | `<` `>` `<=` `>=` | Left |
| 7 | `==` `!=` | Left |
| 8 | `&&` | Left |
| 9 | `\|\|` | Left |
| 10 | `??` | Right |
| 11 | `\|>` | Left |
| 12 | `=` `+=` `-=` etc. | Right |

When in doubt, use parentheses. Clarity beats cleverness.

---

## 5.10 Summary

| Category | Pattern |
|----------|---------|
| Safe arithmetic | Returns `T \| Error`, must handle |
| Explicit overflow | `+%` wraps, `+\|` saturates, `+!` panics |
| Comparison | No coercion, chaining allowed |
| Logical | Short-circuit evaluation |
| Nullable | `?.` propagates None, `??` provides default |
| Pipe | `\|>` for left-to-right composition |
| Spread | `..` copies matching fields |
| Range | `..` exclusive, `..=` inclusive |

One pattern emerges: operations that can fail return types that say so. Operations that bypass safety require visible acknowledgment.

Whether this is the right trade-off for enterprise web development—where most arithmetic involves small, predictable values—remains an open question. The philosophy prioritizes teaching correct models over providing comfortable defaults. Whether developers will accept the friction is something only real-world use could answer.

---

[← Spread & Range](05_05-spread-range.md) | [Chapter Index](05_-operators.md)

---

[← Chapter 4: Types](../04/04_-types.md) | [Chapter 6: Control Flow →](../06/06_-control-flow.md)
