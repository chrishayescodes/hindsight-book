# Chapter 3: Variables & Mutability

## 3.5 Shadowing Rules

Shadowing is allowed — a new binding can reuse a name:

```hindsight
let x = "hello";
let x = x.length();  // x is now i32, not String
let x = x * 2;       // x is now 10
```

### Why Allow Shadowing?

- Transforms without inventing names (`x`, `x2`, `x3`... is noise)
- Clear intent: "I'm done with the old value"
- Immutability preserved: each `let` is a new binding

### Shadowing vs Mutation

```hindsight
// Shadowing — creates new binding
let x = 5;
let x = 6;   // New x, old x is gone

// Mutation — changes existing binding
let mut x = 5;
x = 6;       // Same x, different value
```

Shadowing creates a new value. Mutation changes an existing value. They're different operations with different semantics.

---

### A Note on Shadowing Debates

Some style guides prohibit shadowing, viewing it as confusing—"wait, which `x` are we talking about?" This is a reasonable concern.

Hindsight allows shadowing because the alternative is often worse: inventing meaningless names (`x`, `x2`, `xParsed`, `xValidated`) that add noise without adding clarity. When a value is transformed and the old version is no longer needed, reusing the name can be cleaner than the proliferation of suffixes.

The key distinction: shadowing preserves immutability. Each `let` creates a new binding. The old value isn't mutated; it's replaced. This is different from `let mut`, where the same binding holds different values over time.

Whether this tradeoff is correct is a matter of taste. Hindsight's position: shadowing is allowed, but mutation requires `mut`.

---

[← Nullability](03_02-nullability.md) | [Next: Scoping & Constants →](03_04-scoping-constants.md)
