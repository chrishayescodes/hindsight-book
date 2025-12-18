# Chapter 13: Optimization

> *"Constraints as features. Safety comes from what you can't do."*

---

Constraints don't limit the compiler—they inform it. Every restriction the language enforces is information the compiler can use to generate better code.

No null means no null checks. No exceptions means no exception tables. No inheritance means direct dispatch. Immutability means safe parallelization. The restrictions that make code safer also make it faster.

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](13_00-intro.md) | Constraints Enable Optimization, Compiler Knowledge |
| [13.1 Explicitness](13_01-explicitness.md) | Compile-Time vs Runtime Costs |
| [13.2 Trapdoors](13_02-trapdoors.md) | Escape Hatches, Explicit Bypasses |
| [13.3 Optimization Levels](13_03-optimization-levels.md) | Algorithmic, Structural, Micro |
| [13.4 Profiling](13_04-profiling.md) | Profile-Guided Optimization, Build Config |
| [13.5 Summary](13_05-summary.md) | Philosophy, Principles |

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

[← Chapter 12: Technical Debt](../12/12_-debt.md) | [Chapter 14: Toolchain →](../14/14_-toolchain.md)
