# Chapter 5: Operators

> *"Every failure traces to physics. The CPU has finite registers. The network has finite bandwidth. The disk has finite space. A type system might acknowledge this."*

---

Operators are where abstract code meets physical reality. Addition seems simple—until the result exceeds what a 32-bit register can hold. Division seems straightforward—until the divisor is zero. These aren't edge cases. They're physics.

Most languages hide this. C wraps silently. JavaScript produces `Infinity`. Rust panics differently in debug versus release. Developers learn the reality only when production breaks.

What might happen if the first addition taught the lesson?

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](05_00-intro.md) | Arithmetic & Physics, Historical Failures |
| [5.1 Arithmetic](05_01-arithmetic.md) | Handling Results, Explicit Overflow Operators, Performance |
| [5.2-5.3 Division & Comparison](05_02-division-comparison.md) | Division/Modulo, Comparison Operators |
| [5.4-5.5 Logical & Nullable](05_03-logical-nullable.md) | Logical Operators, Safe Access, Coalescing |
| [5.6 Pipe Operator](05_04-pipe.md) | Function Composition, Why Not UFCS |
| [5.7-5.8 Spread & Range](05_05-spread-range.md) | Record Transformation, Range Operators |
| [5.9-5.10 Precedence & Summary](05_06-precedence-summary.md) | Operator Precedence, Chapter Summary |

---

## Quick Reference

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

---

## The Core Insight

Operations that can fail return types that say so. Operations that bypass safety require visible acknowledgment.

```hindsight
let sum = a + b;  // Returns i32 | OverflowError — physics in the type
```

Whether this is the right trade-off for enterprise web development—where most arithmetic involves small, predictable values—remains an open question. The philosophy prioritizes teaching correct models over providing comfortable defaults.

---

[← Chapter 4: Types](../04/04_-types.md) | [Chapter 6: Control Flow →](../06/06_-control-flow.md)
