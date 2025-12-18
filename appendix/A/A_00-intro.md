# Appendix A: Grammar Reference

> *"A language that doesn't affect the way you think about programming is not worth knowing."*
> — Alan J. Perlis

---

## A.1 Reserved Keywords (17 total)

```
let    mut    fn     match  for    in     return break
continue give  when   where  named  type   as     true
false  None
```

### Intentionally NOT Keywords

These are rejected by the parser with helpful messages:

| Keyword | Message |
|---------|---------|
| `if` | Use `match` for branching, `when` for side effects, or `? :` for ternary |
| `else` | Not needed without `if` |
| `while` | Use `for` with ranges or iterators |
| `try` | No exceptions; use union types |
| `catch` | No exceptions; use `match` |
| `throw` | No exceptions; return error variant |
| `null` | Use `None` |
| `alias` | Use `named` for distinct types |

---

## A.2 Special Tokens

```
_      // Discard pattern
..     // Rest pattern / spread / exclusive range
..=    // Inclusive range
?.     // Safe access
??     // Nullish coalescing
|>     // Pipe operator
#      // Date/time literal prefix
```

---

[← Appendix Index](A_-grammar.md) | [Next: EBNF Grammar →](A_01-ebnf.md)
