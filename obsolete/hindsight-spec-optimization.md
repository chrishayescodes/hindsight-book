# Hindsight Optimization Specification

**Date:** December 2025  
**Status:** Design Document  
**Parent:** [Hindsight Philosophy](hindsight-philosophy.md)

---

## Overview

Constraints enable optimization. The compiler knows more, not less.

Every language has a trapdoor. Ours is explicit, documented, auditable.

---

## Where Explicitness Lives

| Feature | Compile Time | Runtime |
|---------|--------------|---------|
| Union types | ✓ Type checking | Tagged value (1 byte) |
| Named types | ✓ Type checking | Zero cost — just the wrapped type |
| Pattern matching | ✓ Exhaustiveness check | Jump table, same as switch |
| `T \| Error` returns | ✓ Must handle | Same as returning a struct |
| Overflow checking | ✓ Type says possible | Configurable |
| Boundary DSLs | ✓ Syntax checking | Same HTTP call underneath |

Most of Hindsight's "explicitness" is compile-time information. The runtime doesn't care that you *handled* the error.

---

## Constraints Enable Optimization

Counterintuitive: constraints help the compiler generate better code.

| Constraint | What It Enables |
|------------|-----------------|
| No null | No null checks needed |
| No exceptions | No exception tables, no hidden control flow |
| No inheritance | No vtable lookups, direct dispatch |
| Immutable by default | No aliasing analysis needed, safe parallelization |
| Known state machines | Predictable memory layout |
| No hidden failure paths | Compiler knows all paths, can optimize |

Rust proved this. Zero-cost abstractions come from constraints, not from hiding.

---

## The Compiler Knows More

```hindsight
fn process(order: Paid) -> Shipped { ... }
```

The compiler knows:
- `order` is definitely `Paid`, not `Draft` or `Submitted`
- No null check needed
- No status field check needed
- Memory layout is known exactly
- No exception can be thrown from state check

This generates better code than:

```typescript
function process(order: Order) {
    if (order.status !== 'paid') throw new Error('...');
    // Now compiler doesn't know order is paid
    // Exception tables needed
    // Status field exists at runtime
}
```

---

## The Trapdoor Hierarchy

Every language has an escape to the layer below:

```
High Level          →    "Safe"         →    Trapdoor to below
───────────────────────────────────────────────────────────────
Python              →    Everything     →    C extensions
Java                →    Managed        →    JNI
C#                  →    Managed        →    unsafe { }
Rust                →    Safe Rust      →    unsafe { }
C                   →    Structured     →    inline asm
Assembly            →    Mnemonics      →    .byte directives
───────────────────────────────────────────────────────────────
Hindsight           →    Type-safe      →    #[allow(...)]
```

---

## Why Trapdoors Exist

| Reason | Example |
|--------|---------|
| Hardware access | Interrupt handlers, SIMD instructions |
| Performance critical | Inner loops, codecs, crypto |
| FFI | Calling C libraries, system calls |
| Abstraction doesn't fit | Weird hardware, legacy protocols |

You can't anticipate everything. The trapdoor is the release valve.

---

## Hindsight's Trapdoor Taxonomy

| Escape Hatch | What It Bypasses | When You'd Use It |
|--------------|------------------|-------------------|
| `+!` `-!` `*!` | Overflow checking | Proven-bounded hot loops |
| `#[allow(unchecked_index)]` | Bounds checking | Inner loops with proven indices |
| `#[allow(incomplete_match)]` | Exhaustive matching | Temporary during development |
| `#[allow(unsafe_cast)]` | Type checking | FFI boundaries |
| `#[allow(raw_pointer)]` | Memory safety | Hardware access, FFI |

Each one is:
- **Visible**: Keyword or annotation
- **Documented**: Requires a reason
- **Auditable**: Tracked by compiler
- **Searchable**: Findable via tooling

---

## Good Trapdoors Are Explicit

```c
// C — inline assembly, explicitly marked
int fast_popcount(int x) {
    __asm__("popcnt %1, %0" : "=r"(x) : "r"(x));
    return x;
}
```

```rust
// Rust — unsafe block, explicitly marked
fn fast_get(slice: &[u8], index: usize) -> u8 {
    unsafe { *slice.get_unchecked(index) }
}
```

```hindsight
// Hindsight — allow annotation, explicitly marked
#[allow(unchecked_arithmetic, reason: "Loop counter, max 1000 iterations")]
let sum = a +! b;
```

All explicit. All visible. All "you're on your own here."

---

## What The Trapdoor ISN'T

```
NOT: A way to avoid learning the safe layer
NOT: A crutch for lazy code
NOT: The default
NOT: Hidden
NOT: Silent
```

---

## The Three Levels of Optimization

### Level 1: Algorithmic (Most Impact)

Choose better algorithms. Hindsight doesn't prevent this.

Nothing about union types stops you from using quicksort instead of bubble sort. The type system constrains values, not algorithms.

### Level 2: Structural (Medium Impact)

Memory layout, cache locality, allocation patterns.

Hindsight's constraints help here:
- Immutable by default → fewer allocations
- No inheritance → predictable layout
- Value types → stack allocation
- Known state machines → compact representation

### Level 3: Micro (Least Impact, Most Discussed)

Removing bounds checks, unchecked arithmetic, unsafe memory access.

Hindsight allows this explicitly:

```hindsight
#[allow(unchecked, reason: "Proven safe by invariant X")]
fn hotPath(data: List<i32>) -> i32 {
    // Unchecked operations here
}
```

---

## The Optimization Workflow

```
1. Write clear, correct code
2. Profile
3. Find actual bottleneck (usually not where you think)
4. Optimize that specific spot
5. Use escape hatch if needed, with documentation
```

Premature optimization is still the root of all evil. Hindsight doesn't change that.

---

## Profile-Guided Optimization

```bash
$ hindsight build --profile

# Run with profiling
$ ./app --profile

# See hot paths
$ hindsight profile --show

Hot Paths:
──────────
1. src/processing/transform.hs:47    process()       42% of time
2. src/processing/transform.hs:89    validate()      23% of time
3. src/data/query.hs:123             fetchBatch()    15% of time

Optimization Opportunities:
───────────────────────────
- process(): 847 bounds checks in hot loop
  Consider: #[allow(unchecked_index)] if indices proven safe

- validate(): 2341 overflow checks
  Consider: #[allow(unchecked_arithmetic)] if values proven bounded
```

---

## What About HTTP / Sorting / etc.?

"What about making HTTP faster? What about sorting faster?"

These aren't type system questions:

| Optimization | Who Handles It | Hindsight's Role |
|--------------|----------------|------------------|
| Connection pooling | DSL | Configuration |
| HTTP/2 multiplexing | DSL | `use dsl http.v2` |
| HTTP/3 / QUIC | DSL | `use dsl http.v3` |
| Sort algorithm | Standard library | `list.sort()` uses best algorithm |
| Custom sort | Your code | Write your own algorithm |
| Parallel sort | Standard library | `list.parallelSort()` |

The type system doesn't slow down HTTP. The network does. Type safety is free.

---

## The Trapdoor Philosophy

```
The safe layer is the default.
The safe layer is where you live.
The safe layer is 99% of your code.

The trapdoor exists.
The trapdoor is explicit.
The trapdoor is documented.
The trapdoor is searchable.
The trapdoor is auditable.

When you need the trapdoor, use it.
When you don't, stay above.
```

---

## Configuration Interaction

Optimization-related configuration:

```hindsight
// Build configuration
build {
    optimization: {
        level: release,          // debug | release | size
        overflow_checks: false,  // In release, can disable globally
        bounds_checks: true,     // Usually keep these
        lto: true,               // Link-time optimization
        inline_threshold: 100,   // Function size for auto-inlining
    }
}
```

But per-site control is still available:

```hindsight
// Even with overflow_checks: false globally,
// can enable for specific code:
#[overflow_checks(on)]
fn safeMath(a: i32, b: i32) -> i32 | OverflowError {
    a + b
}
```

---

## Summary

| Principle | Implementation |
|-----------|----------------|
| Constraints enable optimization | No null checks, no vtables, direct dispatch |
| Compiler knows more | State is in the type, not runtime checks |
| Trapdoors exist | `#[allow(...)]` for escape |
| Trapdoors are explicit | Visible, documented, auditable |
| Profile first | Don't guess. Measure. |
| Algorithmic > Structural > Micro | Optimize in the right order |
| Type safety is free | Runtime cost is minimal to zero |
