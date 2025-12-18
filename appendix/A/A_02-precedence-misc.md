# Appendix A: Grammar Reference

## A.4 Operator Precedence

From highest to lowest:

| Precedence | Operators | Associativity |
|------------|-----------|---------------|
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
| 12 | `=` `+=` etc. | Right |

---

## A.5 String Interpolation

```hindsight
let name = "Alice";
let greeting = "Hello, {name}!";  // "Hello, Alice!"

let x = 5;
let msg = "Value: {x * 2}";       // "Value: 10"
```

Expressions inside `{}` are evaluated and converted to strings.

---

## A.6 Comments

```hindsight
// Single line comment

/*
   Multi-line
   comment
*/

/// Documentation comment (attaches to next item)
fn documented() -> () { }
```

---

[← EBNF Grammar](A_01-ebnf.md) | [Appendix Index](A_-grammar.md)

---

[← Chapter 15: Packages](../../15/15-packages.md) | [Appendix B: Design Decisions →](../B/B_-decisions.md)
