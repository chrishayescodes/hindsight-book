# Chapter 4: Type System

> *"A string is never just a string. Names carry meaning."*

---

The type system is where Hindsight's philosophy becomes concrete. Most of what follows is borrowed—union types from ML, pattern matching from Haskell, named wrappers from domain-driven design. These are battle-tested ideas with decades of production use.

Some pieces are more experimental. The `where` clause for constrained types extends familiar patterns into less-proven territory. The claim that types can encode business rules at construction time is logical but not yet validated at scale.

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](04_00-intro.md) | Types as Constraints & Primitive Types |
| [4.3 Named Types](04_01-named-types.md) | Distinct Wrappers, DDD, Constraints & Where Clauses |
| [4.4 Records](04_02-records.md) | Product Types, Optional Fields & Record Constraints |
| [4.5 Sum Types](04_03-sum-types.md) | Discriminated Unions & Make Illegal States Unrepresentable |
| [4.6-4.7 State Machines](04_04-state-machines.md) | Transitions & Construction as Validation |
| [4.8-4.9 Spread & Primitives](04_05-spread-primitives.md) | Spread Operator & Domain Primitives (Money, DateTime) |
| [4.10-4.12 Generics & Summary](04_06-generics-summary.md) | Generics, Naming Conventions & Summary |

---

## Quick Reference

| Concept | Implementation |
|---------|----------------|
| Named types | `named OrderId = UUID` — domain meaning, zero cost |
| Records | `type Person = { name: String }` — product types |
| Unions | `type Result = Ok \| Err` — sum types |
| Constraints | `where . > 0` — validation at construction |
| State machines | Methods on variants — valid transitions only |
| Spread | `{ ..source, field: value }` — transformation |
| Generics | `List<T>`, `Result<T, E>` — parameterized types |

---

## The Core Insight

Types aren't just labels — they're constraints that prove properties about your data.

```
Traditional:  "This variable holds an integer."
Hindsight:    "This variable holds a value proven to be an integer,
               proven to be positive, and proven to fit in 32 bits."
```

**Key Principle:** The type proves properties. If you have the type, the properties are guaranteed.

---

[← Chapter 3: Variables](03_-variables.md) | [Chapter 5: Operators →](05-operators.md)
