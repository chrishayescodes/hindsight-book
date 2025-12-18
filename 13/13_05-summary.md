# 14.5 Summary

## The Trapdoor Philosophy

```
The safe layer is the default.
The safe layer is where you live.
The safe layer is 99% of your code.

The trapdoor exists.
The trapdoor is explicit.
The trapdoor is documented.

When you need the trapdoor, use it.
When you don't, stay above.
```

Safety and performance aren't opposites. Constraints enable optimization. Explicitness enables auditing. The escape hatches exist for the 1% where they're needed.

---

## Principles

| Principle | Implementation |
|-----------|----------------|
| Constraints enable optimization | No null checks, direct dispatch |
| Compiler knows more | State is in the type |
| Trapdoors exist | `#[allow(...)]` |
| Trapdoors are explicit | Visible, documented, auditable |
| Profile first | Don't guess. Measure. |
| Type safety is free | Runtime cost minimal to zero |

---

## Key Insight

**Constraints give the compiler more information, not less.**

Every guarantee the type system provides is a check the runtime doesn't need. Every restriction the language enforces is an optimization the compiler can apply.

The languages that feel most "flexible" often generate the slowest code—because the compiler can assume nothing. The languages that feel most "restrictive" often generate the fastest code—because the compiler knows everything.

Hindsight chooses constraints that serve enterprise web development: no null, no exceptions, explicit state, immutable by default. These choices make code safer to write, easier to maintain, and faster to run.

The trapdoors exist for when constraints must be bypassed. They're explicit, documented, and auditable. Use them when needed. Stay above them when not.

---

[← Profiling](13_04-profiling.md) | [Chapter Index](13_-optimization.md) | [Chapter 14: Toolchain →](../14/14_-toolchain.md)
