# Appendix A: Grammar Reference

> *"A language that doesn't affect the way you think about programming is not worth knowing."*
> — Alan J. Perlis

---

This appendix provides a complete reference to Hindsight's syntax: reserved keywords, special tokens, and the formal EBNF grammar.

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](A_00-intro.md) | Reserved Keywords, Special Tokens |
| [A.3 EBNF Grammar](A_01-ebnf.md) | Formal Grammar Specification |
| [A.4-A.6 Reference](A_02-precedence-misc.md) | Operator Precedence, String Interpolation, Comments |

---

## Quick Reference

### Reserved Keywords (17 total)

```
let    mut    fn     match  for    in     return break
continue give  when   where  named  type   as     true
false  None
```

### Special Tokens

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

[← Chapter 15: Packages](../../15/15-packages.md) | [Appendix B: Design Decisions →](../B/B_-decisions.md)
