# Chapter 14: Optimization

> *"Constraints as features. Safety comes from what you can't do."*

---

## 14.1 Constraints Enable Optimization

Counterintuitive: constraints help the compiler generate better code.

| Constraint | What It Enables |
|------------|-----------------|
| No null | No null checks needed |
| No exceptions | No exception tables |
| No inheritance | Direct dispatch, no vtable |
| Immutable by default | Safe parallelization |
| Known state machines | Predictable memory layout |

Rust proved this. Zero-cost abstractions come from constraints.

---

## 14.2 The Compiler Knows More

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

---

## 14.3 Where Explicitness Lives

| Feature | Compile Time | Runtime |
|---------|--------------|---------|
| Union types | ✓ Type checking | Tagged value (1 byte) |
| Named types | ✓ Type checking | Zero cost |
| Pattern matching | ✓ Exhaustiveness | Jump table |
| `T \| Error` | ✓ Must handle | Same as struct |
| Boundary DSLs | ✓ Syntax checking | Same HTTP call |

Most "explicitness" is compile-time. Runtime doesn't care that you handled the error.

---

## 14.4 The Trapdoor Hierarchy

Every language has an escape to the layer below:

| Language | Escape |
|----------|--------|
| Python | C extensions |
| Java | JNI |
| C# | `unsafe { }` |
| Rust | `unsafe { }` |
| C | inline asm |
| Hindsight | `#[allow(...)]` |

---

## 14.5 Hindsight's Trapdoors

| Escape Hatch | What It Bypasses | When To Use |
|--------------|------------------|-------------|
| `+!` `-!` `*!` | Overflow checking | Proven-bounded loops |
| `#[allow(unchecked_index)]` | Bounds checking | Proven indices |
| `#[allow(incomplete_match)]` | Exhaustive matching | Temporary |
| `#[allow(unsafe_cast)]` | Type checking | FFI |
| `#[allow(raw_pointer)]` | Memory safety | Hardware access |

Each is:
- **Visible**: Keyword or annotation
- **Documented**: Requires reason
- **Auditable**: Tracked by compiler
- **Searchable**: Findable via tooling

---

## 14.6 Good Trapdoors Are Explicit

```hindsight
// Safe by default
let sum = a + b;  // i32 | OverflowError

// Explicit trapdoor with reason
#[allow(unchecked_arithmetic, reason: "Loop counter, max 1000 iterations")]
let sum = a +! b;  // i32
```

---

## 14.7 Three Levels of Optimization

### Level 1: Algorithmic (Most Impact)

Choose better algorithms. Nothing about types stops this.

### Level 2: Structural (Medium Impact)

Memory layout, cache locality, allocation patterns.

Hindsight's constraints help:
- Immutable → fewer allocations
- No inheritance → predictable layout
- Value types → stack allocation

### Level 3: Micro (Least Impact)

Removing bounds checks, unchecked arithmetic.

Hindsight allows this explicitly when proven safe.

---

## 14.8 Profile-Guided Optimization

```bash
$ hindsight build --profile
$ ./app --profile
$ hindsight profile --show

Hot Paths:
──────────
1. src/processing/transform.hs:47  42% of time
2. src/processing/validate.hs:89   23% of time

Optimization Opportunities:
───────────────────────────
- process(): 847 bounds checks in hot loop
  Consider: #[allow(unchecked_index)] if indices proven safe
```

---

## 14.9 Build Configuration

```hindsight
build {
    optimization: {
        level: release,
        overflow_checks: false,  // Global disable in release
        bounds_checks: true,     // Usually keep these
        lto: true,
    }
}
```

Per-site control still available:

```hindsight
#[overflow_checks(on)]
fn safeMath(a: i32, b: i32) -> i32 | OverflowError {
    a + b
}
```

---

## 14.10 The Trapdoor Philosophy

```
The safe layer is the default.
The safe layer is where you live.
The safe layer is 99% of your code.

The trapdoor exists.
The trapdoor is explicit.
The trapdoor is documented.

When you need the trapdoor, use it.
When you don't, stay above.
```

---

## 14.11 Summary

| Principle | Implementation |
|-----------|----------------|
| Constraints enable optimization | No null checks, direct dispatch |
| Compiler knows more | State is in the type |
| Trapdoors exist | `#[allow(...)]` |
| Trapdoors are explicit | Visible, documented, auditable |
| Profile first | Don't guess. Measure. |
| Type safety is free | Runtime cost minimal to zero |

**Key Principle:** Constraints give the compiler more information, not less.

---

[← Chapter 13: Technical Debt](13-debt.md) | [Chapter 15: Toolchain →](15-toolchain.md)
