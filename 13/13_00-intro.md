# Chapter 14: Optimization

> *"Constraints as features. Safety comes from what you can't do."*

---

## Constraints Enable Optimization

Counterintuitive: constraints help the compiler generate better code.

| Constraint | What It Enables |
|------------|-----------------|
| No null | No null checks needed |
| No exceptions | No exception tables |
| No inheritance | Direct dispatch, no vtable |
| Immutable by default | Safe parallelization |
| Known state machines | Predictable memory layout |

Rust proved this. Zero-cost abstractions come from constraints.

When the language guarantees something can't happen, the compiler doesn't need to generate code to check for it. When the type system proves a property, runtime verification becomes redundant.

---

## The Compiler Knows More

```hindsight
fn process(order: Paid) -> Shipped { ... }
```

The compiler knows:
- `order` is definitely `Paid`
- No null check needed
- No status field check needed
- Memory layout is exact
- No exception possible

This generates better code than defensive checks at every entry.

In a language with null and exceptions, every function entry might need:
- Null check on parameters
- Try/catch wrapper for exceptions
- Status field checks for state
- Dynamic dispatch through vtables

When the type system encodes these properties, the checks disappear. The generated code does exactly what the programmer intended—no more, no less.

---

## The Irony of "Dynamic" Languages

Languages marketed as "flexible" often generate slower code precisely because the compiler knows less. Every operation might throw. Every value might be null. Every method call might be overridden.

The compiler must generate defensive code everywhere because it can't prove anything about program behavior.

Constraints feel limiting to the programmer. They're liberating to the optimizer.

---

[← Chapter Index](13_-optimization.md) | [Next: Explicitness →](13_01-explicitness.md)
