# Chapter 14: Optimization

> *"Constraints as features. Safety comes from what you can't do."*

---

Constraints don't limit the compiler—they inform it. Every restriction the language enforces is information the compiler can use to generate better code.

No null means no null checks. No exceptions means no exception tables. No inheritance means direct dispatch. Immutability means safe parallelization. The restrictions that make code safer also make it faster.

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](13_00-intro.md) | Constraints Enable Optimization, Compiler Knowledge |
| [14.1 Explicitness](13_01-explicitness.md) | Compile-Time vs Runtime Costs |
| [14.2 Trapdoors](13_02-trapdoors.md) | Escape Hatches, Explicit Bypasses |
| [14.3 Optimization Levels](13_03-optimization-levels.md) | Algorithmic, Structural, Micro |
| [14.4 Profiling](13_04-profiling.md) | Profile-Guided Optimization, Build Config |
| [14.5 Summary](13_05-summary.md) | Philosophy, Principles |

---

## Quick Reference

| Constraint | What It Enables |
|------------|-----------------|
| No null | No null checks needed |
| No exceptions | No exception tables |
| No inheritance | Direct dispatch, no vtable |
| Immutable by default | Safe parallelization |
| Known state machines | Predictable memory layout |

---

## The Core Insight

```hindsight
fn process(order: Paid) -> Shipped { ... }
```

The compiler knows: `order` is definitely `Paid`. No null check needed. No status field check needed. Memory layout is exact. No exception possible.

Constraints give the compiler more information, not less.

---

[← Chapter 13: Technical Debt](../12/13-debt.md) | [Chapter 15: Toolchain →](../14/15-toolchain.md)
