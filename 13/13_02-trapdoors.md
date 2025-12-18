# 14.2 Trapdoors

Every language has an escape to the layer below:

| Language | Escape |
|----------|--------|
| Python | C extensions |
| Java | JNI |
| C# | `unsafe { }` |
| Rust | `unsafe { }` |
| C | inline asm |
| Hindsight | `#[allow(...)]` |

The question isn't whether escapes exist—they always do. The question is whether they're visible, documented, and auditable.

---

## Hindsight's Trapdoors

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

## Good Trapdoors Are Explicit

```hindsight
// Safe by default
let sum = a + b;  // i32 | OverflowError

// Explicit trapdoor with reason
#[allow(unchecked_arithmetic, reason: "Loop counter, max 1000 iterations")]
let sum = a +! b;  // i32
```

The trapdoor is visible in the code. The reason is documented. A reviewer can find all trapdoors with a simple search. The compiler can report trapdoor usage in build output.

---

## Why Require Reasons?

```hindsight
#[allow(unchecked_index, reason: "Index verified in guard clause above")]
let value = array[i];
```

Reasons serve multiple purposes:
- **Documentation**: Future readers understand why the escape was necessary
- **Auditing**: Security reviews can evaluate whether reasons are valid
- **Maintenance**: When code changes, reasons help determine if escapes are still justified

A bare `#[allow(unchecked_index)]` tells you nothing. A reason tells you everything.

---

## Trapdoors vs. Footguns

Some languages hide their trapdoors. Integer overflow in C doesn't look different from safe arithmetic. Null dereference in Java looks like normal method calls.

Hindsight makes trapdoors syntactically distinct:
- `+!` instead of `+` for unchecked arithmetic
- `#[allow(...)]` annotations for safety bypasses
- Explicit keywords for dangerous operations

You can't accidentally use a trapdoor. You have to explicitly choose it.

---

[← Explicitness](13_01-explicitness.md) | [Next: Optimization Levels →](13_03-optimization-levels.md)
