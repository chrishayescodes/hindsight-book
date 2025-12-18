# Chapter 6: Control Flow

> *"Deep nesting has hidden bugs for fifty years. The syntax that enables it can be removed."*

---

Control flow is where code becomes logic. The constructs a language provides—and those it omits—shape how developers think about branching, iteration, and program structure.

Most languages accumulate constructs: `if/else`, `switch`, `while`, `for`, `do-while`, ternary operators. Each addition seems reasonable. Together, they create decision fatigue and enable the deep nesting that style guides universally condemn.

What if the enabling syntax were simply unavailable?

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](06_00-intro.md) | The Problem, Booleans as Union Types |
| [6.1 Fewer Constructs](06_01-fewer-constructs.md) | Cognitive Load, Freedom and Constraint |
| [6.2 Match Expression](06_02-match.md) | Pattern Matching, Guards, Predicate Order |
| [6.3 When & Ternary](06_03-when-ternary.md) | Conditional Side Effects, Inline Binary Choice |
| [6.4 Loops](06_04-loops.md) | Iterator-Based `for`, Break/Continue, Iterator Methods |
| [6.5 Blocks & Returns](06_05-blocks-returns.md) | Block Expressions, `give`, Return Semantics |
| [6.6 Summary](06_06-summary.md) | Construct Reference, Design Philosophy |

---

## Quick Reference

| Construct | Purpose | Returns Value? | Can Nest? |
|-----------|---------|----------------|-----------|
| `match` | Multi-way branching | Yes | Yes (verbose) |
| `when` | Conditional side effect | No | No |
| `? :` | Inline binary choice | Yes | Impractical |
| `for` | Iteration | No | N/A |
| `{ }` | Block expression | Yes | N/A |

---

## The Core Insight

Booleans are union types: `type Bool = true | false`. If that's true, then `if/else` is just pattern matching on a two-variant type. The special syntax is redundant.

```hindsight
// What if/else actually is:
match condition {
    true => a,
    false => b,
}
```

Whether removing the shortcut is worth the verbosity depends on how much the unified mental model helps versus how much the initial friction costs.

---

[← Chapter 5: Operators](../05/05_-operators.md) | [Chapter 7: Functions →](../07/07_-functions.md)
