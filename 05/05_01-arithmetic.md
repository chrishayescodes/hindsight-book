# Chapter 5: Operators

## Handling Arithmetic Results

If `+` returns a union, handling becomes explicit:

```hindsight
match orderTotal + shippingCost {
    Money result => applyDiscount(result),
    OverflowError => Err("Order total exceeded system limits"),
}
```

Or with defaults:

```hindsight
let total = subtotal + tax |> unwrapOr(Money.max);
```

The developer sees every path. Nothing is hidden.

---

### Sidebar: A Rust Fan Might Ask

> "Rust already solved this. Debug mode panics on overflow, release mode wraps. You get safety during development and performance in production. What's wrong with that?"

The split creates two languages wearing one syntax. Code that "works" in debug can produce silent wrong answers in release. The developer tested with panic semantics but deployed with wrapping semantics.

Whether Hindsight's approach (always explicit, always in the type) is better remains unproven. The observation is: behavioral splits create hidden failure modes. The design question is whether the cure is worse than the disease.

---

## Explicit Overflow Operators

Not every addition needs a union return. Sometimes the developer knows the semantics they want:

| Operator | Behavior | Returns | Use Case |
|----------|----------|---------|----------|
| `+` | Safe (may fail) | `T \| OverflowError` | Unknown bounds |
| `+%` | Wrapping (modular) | `T` | Hashes, circular buffers |
| `+\|` | Saturating (clamp) | `T` | Audio levels, color values |
| `+!` | Panic on overflow | `T` | Proven safe externally |

```hindsight
// I want wrapping — it's a hash calculation
let hash = value +% seed;  // Returns i32, wraps on overflow

// I want clamping — audio shouldn't wrap to negative
let sample = left +| right;  // Returns i32, clamps to MAX/MIN

// I've proven this can't overflow — crash if I'm wrong
let index = base +! offset;  // Returns i32, panics on overflow
```

The default (`+`) forces the developer to think. Then they pick the semantics they actually want.

---

## Borrowed From Bare Metal: Zig, Swift, and Rust

These operators aren't invented here. They're borrowed from languages designed for systems programming—contexts where developers need precise control over what the hardware does.

**Zig** provides the clearest precedent. Andrew Kelley's language offers explicit operator variants for every overflow behavior:

| Zig Operator | Behavior |
|--------------|----------|
| `+` | Illegal behavior on overflow (trapped in safe builds) |
| `+%` | Wrapping (two's complement) |
| `+\|` | Saturating (clamp to bounds) |

Zig's philosophy: the programmer should always know what happens at the limits. No silent wrapping. No hidden mode switches. The operator itself declares the intent.

**Swift** takes a similar approach with its `&` prefix operators:

```swift
let max = UInt8.max        // 255
let wrapped = max &+ 1     // 0 (wrapping addition)
let normal = max + 1       // Runtime error
```

Swift's default arithmetic traps on overflow. The `&+`, `&-`, and `&*` operators opt into wrapping behavior explicitly.

**Rust** provides methods rather than operators, but the same semantics exist:

```rust
let wrapped = x.wrapping_add(1);
let saturated = x.saturating_add(1);
let checked = x.checked_add(1);  // Returns Option<T>
```

---

## Why Borrow From Systems Languages?

Enterprise web development and systems programming seem like different worlds. One builds business applications; the other writes operating systems. Why would a language targeting web development borrow operator design from languages targeting bare metal?

Because the lesson generalizes. Systems programmers learned—through buffer overflows, security vulnerabilities, and crashed rockets—that silent overflow is dangerous. They developed explicit operators not because they're writing device drivers, but because **ambiguity about arithmetic behavior causes bugs**.

The specific use cases differ. A game engine cares about wrapping for texture coordinates. A web application cares about order totals that shouldn't silently become negative. But the principle is the same: when arithmetic can fail, the failure mode should be explicit.

What changes is the default. Systems languages often default to "fast and dangerous" with opt-in safety. A language targeting enterprise development might reasonably default to "safe and explicit" with opt-in speed. The operators themselves—the vocabulary for expressing intent—transfer directly.

---

### Sidebar: Two Perspectives on Performance

**A Casey Muratori fan might ask:**

> "Show me the assembly. If every addition returns a union, you're adding branches and memory overhead to the hottest paths. Where's the zero-cost abstraction?"

A fair challenge. The performance claims here are unproven—no benchmarks exist. The assertion that bounded types can eliminate runtime checks at compile time is logical but not yet demonstrated.

**A Clean Code advocate might respond:**

> "In enterprise applications, the bottleneck is almost never arithmetic. It's the database. It's the network. It's the API call that takes 200 milliseconds while you're worried about 2 nanoseconds of branch prediction."

This perspective has weight. Donald Knuth's famous observation—"premature optimization is the root of all evil"—comes with context often forgotten: "We should forget about small efficiencies, say about 97% of the time." The question is whether overflow checking falls into the 3% that matters or the 97% that doesn't.

**The honest answer: it depends on the domain.**

In enterprise web development—the domain this exploration targets—the arithmetic operations that matter most are things like:
- Calculating order totals
- Counting retry attempts
- Summing inventory quantities
- Computing page offsets

These operations happen once per request, amid database queries that take orders of magnitude longer. The overhead of a union return type is unlikely to appear in any profiler.

In game engines, audio processing, or cryptographic code, the calculus differs. Every cycle matters. The escape hatches (`+!`, `+%`, `+|`) exist precisely for contexts where performance is measured in nanoseconds.

The design choice: default to safety for the common case, provide explicit escape hatches for the exceptional case. Whether this trade-off is correct depends on what code you're writing.

---

### Sidebar: Prior Art — Liquid Haskell

The idea that types can prove arithmetic safety isn't novel. **Liquid Haskell**, developed by Ranjit Jhala's team at UC San Diego, uses refinement types to prove properties at compile time.

A function receiving `{v: Int | 0 <= v && v < len xs}` can safely index into `xs` without runtime bounds checks—the type proves the index is valid. The compiler, backed by an SMT solver, verifies that all callers satisfy the constraint.

```haskell
{-@ safeIndex :: xs:[a] -> {v:Int | 0 <= v && v < len xs} -> a @-}
safeIndex xs i = xs !! i  -- No runtime check needed
```

Hindsight's `where` clauses pursue a similar goal with simpler machinery. Whether the simpler approach provides sufficient power—without the full weight of SMT solvers and refinement type theory—remains to be seen. The trade-off is expressiveness versus accessibility.

What's established: bounded types that prove properties at compile time are not theoretical. They exist, they work, and they've been applied to real Haskell codebases. The question is how much of that power can be captured with less complexity.

---

## How Bounded Types Might Enable Safe Arithmetic

If construction validates bounds, the compiler might prove overflow impossible:

```hindsight
named SmallInt = i32 where -1000..=1000;

fn add(a: SmallInt, b: SmallInt) -> i32 {
    // Compiler knows: -2000..=2000 fits in i32
    // Could emit unchecked addition
    a.value + b.value
}
```

The `where` clause guarantees `SmallInt` values fall within the range. The compiler can see that adding two values in `[-1000, 1000]` produces a result in `[-2000, 2000]`, which fits in `i32`. No runtime check needed.

Whether this optimization is actually implemented remains speculative. But the path exists: construction-as-validation (Chapter 4) enables compile-time reasoning about arithmetic safety (Chapter 5). The features compose.

---

## Escape Hatches Cannot Be Silent

The `+!` operator requires acknowledgment:

```hindsight
// This generates a compiler warning
let sum = a +! b;  // WARNING: panics on overflow

// Acknowledged — warning silenced, intent documented
#[allow(panic, reason: "values bounded by Quantity type, can't overflow")]
let sum = a +! b;
```

The annotation isn't suppression—it's documentation. Future readers know this was a deliberate choice, not an oversight. The escape hatch exists. It cannot hide.

---

[← Introduction](05_00-intro.md) | [Next: Division & Comparison →](05_02-division-comparison.md)
