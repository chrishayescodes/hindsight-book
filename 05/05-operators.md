# Chapter 5: Operators

> *"Every failure traces to physics. The CPU has finite registers. The network has finite bandwidth. The disk has finite space. A type system might acknowledge this."*

---

Operators are where abstract code meets physical reality. Addition seems simple—until the result exceeds what a 32-bit register can hold. Division seems straightforward—until the divisor is zero. These aren't edge cases. They're physics.

Most languages hide this. C wraps silently. JavaScript produces `Infinity`. Rust panics differently in debug versus release. Developers learn the reality only when production breaks.

What might happen if the first addition taught the lesson?

---

## 5.1 Arithmetic: Where Physics Enters

Integers are finite. This is not opinion—it's how CPUs work. A 32-bit signed integer holds values from -2,147,483,648 to 2,147,483,647. Add 1 to the maximum, and... what?

Different languages answer differently:

| Language | Behavior | When You Learn |
|----------|----------|----------------|
| C | Wraps silently | Production bug |
| Python | Arbitrary precision | Never (hidden allocation) |
| JavaScript | Becomes `Infinity` | Console confusion |
| Rust (debug) | Panics | Test failure |
| Rust (release) | Wraps silently | Production bug |
| Java | Wraps silently | Production bug |

One possible response: surface the reality in the type.

```hindsight
let sum = a + b;  // Returns i32 | OverflowError
```

The first time a developer writes this, they ask: "Why does addition return a union?" And they learn: computer arithmetic has limits. This is the same model an expert uses. The beginner just encounters less of it at first.

---

### Sidebar: The Direct Path Forces Education

Other languages hide overflow to seem "easy." Developers build incorrect mental models. The code works—until it doesn't.

What if the language taught reality from day one? `a + b` returns `i32 | OverflowError`. There's no scenario where a developer adds two numbers without learning that integers can overflow.

Whether this trade-off is worth the friction remains an open question. The philosophy is clear: teaching correct models might beat providing comfortable lies. But friction is real, and the enterprise web development context—where most arithmetic involves small quantities like page counts, retry attempts, and order totals—might make this overkill for the common case.

The tension is genuine. This exploration doesn't resolve it; it surfaces it.

---

### Sidebar: When Overflow Killed a Rocket

On June 4, 1996, the European Space Agency's Ariane 5 rocket exploded 37 seconds after launch. The cause: a 64-bit floating-point number was converted to a 16-bit signed integer, and the value exceeded 32,767.

The inquiry, chaired by Professor Jacques-Louis Lions of the Académie des Sciences, found that programmers had protected four of seven critical variables against overflow—but not this one. They assumed the value would never exceed the bounds. The assumption was correct for Ariane 4. It was wrong for Ariane 5.

Cost: $370 million in destroyed spacecraft. Four years of delayed scientific research.

The Lions Report became a landmark in software engineering education. Its core finding: assumptions about value ranges are dangerous when they live only in programmers' heads. What might happen if the type system encoded them explicitly?

---

### Sidebar: The Patriot's Fatal Third of a Second

On February 25, 1991, a Patriot missile battery failed to intercept an incoming Scud missile, killing 28 soldiers in Dhahran, Saudi Arabia.

The cause: time was measured in tenths of a second and multiplied by 0.1 to convert to seconds. But 0.1 cannot be represented exactly in binary floating-point. The tiny error—about 0.000000095 per tenth of a second—accumulated over 100 hours of system uptime into a drift of about 0.34 seconds.

A Scud travels over half a kilometer in 0.34 seconds. The missile was outside the tracking window. The interception never happened.

The U.S. General Accounting Office documented the failure (GAO/IMTEC-92-26). The lesson: arithmetic on computers is not mathematics. It's physics. And physics has limits the type system might acknowledge.

---

### Handling Arithmetic Results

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

### Explicit Overflow Operators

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

### Borrowed From Bare Metal: Zig, Swift, and Rust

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

### Why Borrow From Systems Languages?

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

### How Bounded Types Might Enable Safe Arithmetic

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

### Escape Hatches Cannot Be Silent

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

## 5.2 Division and Modulo

Division has its own physics problem: what happens when the divisor is zero?

```hindsight
let ratio = total / count;  // Returns f64 | DivisionError
```

The same pattern applies:

| Operator | Returns |
|----------|---------|
| `/` | `T \| DivisionError` |
| `%` | `T \| DivisionError` |
| `/!` | `T` (panics on zero) |
| `%!` | `T` (panics on zero) |

---

## 5.3 Comparison Operators

Comparison is straightforward—no union returns, no physics boundaries:

| Operator | Operation |
|----------|-----------|
| `==` | Equal |
| `!=` | Not equal |
| `<` | Less than |
| `>` | Greater than |
| `<=` | Less than or equal |
| `>=` | Greater than or equal |

### No `===` Operator

Without implicit type coercion, `==` has unambiguous strict semantics. There's nothing for `===` to distinguish from.

### Chained Comparisons

```hindsight
// Instead of: x >= min && x <= max
let valid = min <= x <= max;

// Instead of: a < b && b < c
let ordered = a < b < c;
```

Chained comparisons desugar to `&&` expressions. The intermediate value (`x`, `b`) is evaluated once.

### Forbidden Chains

```hindsight
// COMPILE ERROR — misleading semantics
a < b > c     // Mixed directions: what does this mean?
a != b != c   // Doesn't mean "all different"
```

Python allows `a != b != c`, but it means `a != b && b != c`, which permits `a == c`. This is surprising enough to warrant rejection.

---

## 5.4 Logical Operators

| Operator | Operation | Short-circuits |
|----------|-----------|----------------|
| `&&` | Logical AND | Yes |
| `\|\|` | Logical OR | Yes |
| `!` | Logical NOT | N/A |

```hindsight
let result = condition1 && condition2;  // condition2 evaluated only if condition1 is true
let result = condition1 || condition2;  // condition2 evaluated only if condition1 is false
```

### `!` Is Not Force-Unwrap

In Swift and some other languages, `!` forces an optional to unwrap, crashing if nil. Here, `!` is logical negation only. There is no force-unwrap operator—absence must be handled explicitly.

---

## 5.5 Nullable Operators

### Safe Access

```hindsight
let name = user?.profile?.displayName;  // String | None
```

If any part of the chain is `None`, the entire expression evaluates to `None`. No null pointer exception. No crash. The type says exactly what can happen.

This is sugar over pattern matching:

```hindsight
// user?.name expands to:
match user {
    User u => u.name,
    None => None,
}
```

### Nullish Coalescing

```hindsight
let name = user?.name ?? "Anonymous";  // String (never None)
```

Provides a default when the left side is `None`. The result type is guaranteed non-optional.

---

## 5.6 Pipe Operator

Function composition, left-to-right:

```hindsight
// Instead of nested calls
let result = validate(transform(parse(input)));

// Pipes read in order of execution
let result = input
    |> parse
    |> transform
    |> validate;
```

### The Rule

```hindsight
x |> f       // Becomes: f(x)
x |> f(y)    // Becomes: f(x, y)
x |> f(y, z) // Becomes: f(x, y, z)
```

The piped value becomes the first argument.

### Why Not UFCS?

Universal Function Call Syntax (UFCS) was considered:

```
// UFCS style
data.filter(isActive).map(transform).take(10)

// Problem: Is filter() a method on data's type, or a free function?
```

With UFCS, autocomplete on `String` would show thousands of functions that accept strings. Resolution rules become complex. Name collisions require disambiguation.

Pipes are explicit:

```hindsight
data
    .filter(isActive)     // Method (dot) — built into the type
    |> customTransform    // Function (pipe) — your code
    |> sendToApi          // Function (pipe) — your code
```

The syntax tells you where the function came from. No ambiguity. No autocomplete pollution.

---

### Historical Note: The Pipe's Lineage

The pipe operator (`|>`) originated with **Tobias Nipkow** in May 1994 for Isabelle/ML, with obvious inspiration from UNIX shell pipes. F# added it to its standard library in 2003 and popularized it widely. Elixir, OCaml, and other languages followed.

This is borrowed infrastructure, not novel invention. The design has been refined over three decades of use in functional programming communities. What's being explored here is whether the same pattern fits well in a language targeting enterprise web development—a different context than theorem proving or concurrent message passing.

---

## 5.7 Spread Operator

The `..` operator enables record transformation:

### Same-Type Updates

```hindsight
let updated = { ..order, status: Shipped };
```

This creates a new record with all fields copied from `order` except `status`, which gets a new value.

### What the Compiler Expands

```hindsight
// What you write
let updated = { ..order, status: Shipped };

// What it becomes
let updated = Order {
    id: order.id,
    customer: order.customer,
    items: order.items,
    status: Shipped,
};
```

### Cross-Type Spread

When source and target types differ, matching field names with matching types are copied:

```hindsight
type UserDto = { id: String, name: String, email: String }
type User = { id: UserId, name: String, email: Email }

let user: User = {
    ..dto,                    // copies name (String → String)
    id: UserId(dto.id),       // explicit transform required
    email: Email(dto.email),  // explicit transform required
};
```

The rule: **name matches + type matches → assign.** Everything else requires explicit handling.

### Sugar Is Convenience, Not Concealment

When spread fails, errors show both forms:

```
Error at line 47:
  let user = { ..dto, id: UserId(dto.id) };
              ^^^^^

Expanded to:
  let user = User {
      id: UserId(dto.id),
      name: dto.name,
      email: dto.email,      // ERROR: String is not Email
  };

Cannot assign String to Email. Did you mean: email: Email(dto.email)?
```

The compiler reveals what the sugar became. No mystery about why it failed.

---

## 5.8 Range Operators

| Operator | Meaning | Example |
|----------|---------|---------|
| `..` | Exclusive end | `0..10` → 0 through 9 |
| `..=` | Inclusive end | `0..=10` → 0 through 10 |

```hindsight
for i in 0..10 { ... }     // 0, 1, 2, ..., 9
for i in 0..=10 { ... }    // 0, 1, 2, ..., 10

let slice = list[2..5];    // Elements at indices 2, 3, 4
let slice = list[2..=5];   // Elements at indices 2, 3, 4, 5
```

Rust originally used `...` for inclusive ranges, but it was too similar to `..`—easy to typo, hard to spot in review. `..=` is visually distinct.

---

## 5.9 Operator Precedence

From highest to lowest:

| Level | Operators | Associativity |
|-------|-----------|---------------|
| 1 | `.` `?.` `()` `[]` | Left |
| 2 | `!` `-` (unary) | Right |
| 3 | `*` `/` `%` | Left |
| 4 | `+` `-` | Left |
| 5 | `..` `..=` | Left |
| 6 | `<` `>` `<=` `>=` | Left |
| 7 | `==` `!=` | Left |
| 8 | `&&` | Left |
| 9 | `\|\|` | Left |
| 10 | `??` | Right |
| 11 | `\|>` | Left |
| 12 | `=` `+=` `-=` etc. | Right |

When in doubt, use parentheses. Clarity beats cleverness.

---

## 5.10 Summary

| Category | Pattern |
|----------|---------|
| Safe arithmetic | Returns `T \| Error`, must handle |
| Explicit overflow | `+%` wraps, `+\|` saturates, `+!` panics |
| Comparison | No coercion, chaining allowed |
| Logical | Short-circuit evaluation |
| Nullable | `?.` propagates None, `??` provides default |
| Pipe | `\|>` for left-to-right composition |
| Spread | `..` copies matching fields |
| Range | `..` exclusive, `..=` inclusive |

One pattern emerges: operations that can fail return types that say so. Operations that bypass safety require visible acknowledgment.

Whether this is the right trade-off for enterprise web development—where most arithmetic involves small, predictable values—remains an open question. The philosophy prioritizes teaching correct models over providing comfortable defaults. Whether developers will accept the friction is something only real-world use could answer.

---

[← Chapter 4: Types](04_-types.md) | [Chapter 6: Control Flow →](06-control-flow.md)
