# Chapter 3: Variables & Mutability

> *"If you shouldn't do it, you can't do it."*

---

This chapter covers Hindsight's approach to variables and mutation—immutable by default, with explicit opt-in for mutation. This pattern is borrowed directly from Rust and functional programming traditions.

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](03_00-intro.md) | Lessons from Rust & Design Philosophy |
| [3.2-3.3 Declarations](03_01-declarations.md) | Variable Bindings & No Uninitialized Variables |
| [3.4 Nullability](03_02-nullability.md) | No Null, Optional Types & Safe Access |
| [3.5 Shadowing](03_03-shadowing.md) | Shadowing Rules & Shadowing vs Mutation |
| [3.6-3.8 Scoping & Constants](03_04-scoping-constants.md) | Block Scoping, Constants & Summary |

---

## Quick Reference

| Feature | Syntax | Notes |
|---------|--------|-------|
| Immutable | `let x = value` | Default, cannot reassign |
| Mutable | `let mut x = value` | Explicitly opt into mutation |
| Optional | `T?` or `T \| None` | No null, explicit absence |
| Shadowing | Allowed | New binding, same name |
| Constants | `const NAME = value` | Compile-time, always immutable |

---

## The Core Insight

```
Immutable by default → Bugs from unexpected mutation prevented
Explicit mutation    → Intent communicated clearly
No null             → Absence is explicit, not hidden
```

**Key Principle:** The default is safe. Escape to unsafe explicitly.

---

[← Chapter 2: Philosophy](02_-philosophy.md) | [Chapter 4: Type System →](04_-types.md)
