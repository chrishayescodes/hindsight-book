# Chapter 4: Type System

> *"A string is never just a string. Names carry meaning."*

---

The type system is where Hindsight's philosophy becomes concrete. Most of what follows is borrowed—union types from ML, pattern matching from Haskell, named wrappers from domain-driven design. These are battle-tested ideas with decades of production use.

Some pieces are more experimental. The `where` clause for constrained types extends familiar patterns into less-proven territory. The claim that types can encode business rules at construction time is logical but not yet validated at scale.

This chapter presents both: the borrowed foundations and the novel extensions. Where something is established, it's noted. Where something is experimental, that's noted too.

---

## 4.1 Design Philosophy: Types as Constraints

Types aren't just labels — they're constraints that prove properties about your data.

**Traditional thinking:** "This variable holds an integer."
**Hindsight thinking:** "This variable holds a value that is proven to be an integer, proven to be positive, and proven to fit in 32 bits."

The type system is the first line of defense. If a value has a type, the type's constraints are proven. No runtime checks needed.

---

## 4.2 Primitive Types

| Type | Description | Range |
|------|-------------|-------|
| `i8`, `i16`, `i32`, `i64` | Signed integers | -2^(n-1) to 2^(n-1)-1 |
| `u8`, `u16`, `u32`, `u64` | Unsigned integers | 0 to 2^n-1 |
| `f32`, `f64` | Floating point | IEEE 754 |
| `bool` | Boolean | `true`, `false` |
| `char` | Unicode scalar | Single Unicode codepoint |
| `String` | UTF-8 text | Growable string |

These are the raw materials. They exist because computation ultimately operates on bits, bytes, and sequences.

But here's the thing: **you should rarely see them in application code.**

An `i32` doesn't know if it's a quantity, an age, a year, or a port number. A `String` doesn't know if it's an email, a password, a SQL query, or a person's name. The primitive carries no meaning. It can't protect you from mixing up an order ID with a customer ID—they're both just `UUID`.

Primitives are for libraries, algorithms, and the rare case where you genuinely need "just a number." Domain code should wrap them. That's what named types are for.

---

[← Chapter Index](04_-types.md) | [Next: Named Types →](04_01-named-types.md)
