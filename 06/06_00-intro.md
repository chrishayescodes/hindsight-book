# Chapter 6: Control Flow

> *"Deep nesting has hidden bugs for fifty years. The syntax that enables it can be removed."*

---

## The Problem Is Known

Open any production codebase of sufficient age and a pattern emerges. Functions begin flat, then descend into nested conditions. Each `if` begets another. Validation wraps validation. The actual work—the reason the function exists—hides somewhere in the center, indented five or six levels deep.

This is not speculation. It is observed, documented, and lamented. Style guides universally advise "prefer early returns." Linters measure cyclomatic complexity and nesting depth. The terms "arrow code" and "pyramid of doom" exist because the shape is recognizable. Code reviewers repeat "can you flatten this?" across decades and languages.

The pattern has a name because it is common. It is common because `if/else` enables it. And `if/else` exists in nearly every language designed in the past fifty years.

A question emerges: if `if/else` enables the problem, what happens when it is simply unavailable?

---

## Booleans Are Union Types

Before exploring what might replace `if/else`, it is worth asking: what *is* `if/else`?

Consider: a boolean is not a primitive. It is a union type with exactly two variants:

```hindsight
type Bool = true | false
```

If that is true, then `if condition { a } else { b }` is not a distinct construct. It is syntactic sugar for:

```hindsight
match condition {
    true => a,
    false => b,
}
```

The `if/else` keywords do not do anything that `match` does not already do. They are a shortcut—a way to avoid writing out the pattern match explicitly.

Shortcuts have costs. They hide what is actually happening. A developer who learns `if/else` as a primitive concept must later unlearn it when they encounter pattern matching. They must realize that boolean branching was always just a special case of discriminated union matching—the union happens to have two variants named `true` and `false`.

What if the shortcut did not exist? What if branching on booleans looked like what it actually is—pattern matching on a two-variant type?

This is the philosophical foundation for removing `if/else`. It is not merely that `if/else` enables nesting (though it does). It is that `if/else` is redundant in a language with exhaustive pattern matching on union types.

---

> **On Booleans and Union Types**
>
> The insight that `Bool = true | false` is not new. ML recognized this in 1973. Haskell made it explicit. Rust's `bool` is a primitive for performance, but conceptually it behaves like an enum with two variants.
>
> What is less common is taking the insight seriously at the syntax level. Most languages treat boolean branching as special—a dedicated construct with its own keywords and rules. Pattern matching is something else, learned later, applied to "complex" types.
>
> This creates a conceptual gap. Beginners learn `if/else` as fundamental. Later they learn pattern matching. The connection between them—that `if` is just pattern matching on a two-variant type—often never becomes explicit. Two mental models coexist where one would suffice.
>
> What if there were no gap? What if boolean branching looked like what it is from the start?
>
> The cost is verbosity. `match x { true => a, false => b }` is longer than `if x { a } else { b }`. The benefit, perhaps, is a simpler mental model—one concept (pattern matching) instead of two (pattern matching plus boolean branching).
>
> Whether this tradeoff is worthwhile depends on how much the initial verbosity costs versus how much the unified model helps. This is speculation. The conventional wisdom—that `if/else` is essential syntax—has fifty years of momentum. But conventional wisdom has been wrong before.

---

[← Chapter Index](06_-control-flow.md) | [Next: Fewer Constructs →](06_01-fewer-constructs.md)
