# 14.1 Where Explicitness Lives

| Feature | Compile Time | Runtime |
|---------|--------------|---------|
| Union types | ✓ Type checking | Tagged value (1 byte) |
| Named types | ✓ Type checking | Zero cost |
| Pattern matching | ✓ Exhaustiveness | Jump table |
| `T \| Error` | ✓ Must handle | Same as struct |
| Boundary DSLs | ✓ Syntax checking | Same HTTP call |

Most "explicitness" is compile-time. Runtime doesn't care that you handled the error.

---

## The Myth of Type System Overhead

A common misconception: richer type systems mean slower programs. The opposite is often true.

**Union types** add a tag byte to discriminate variants. This is the same cost as a null pointer check—but the null check happens every time, while the tag is only checked when pattern matching.

**Named types** (`type UserId = i64`) are completely erased at compile time. The runtime sees `i64`. The type checker sees `UserId`. Zero overhead.

**Pattern matching** compiles to jump tables or decision trees. The same code you'd write manually with if/else chains—but the compiler guarantees exhaustiveness.

**Error returns** (`T | Error`) are the same as returning a struct with a discriminant. The runtime cost is identical to manual error handling—but the compiler ensures you don't forget.

---

## Compile-Time is Free

Every check that happens at compile time doesn't happen at runtime:
- Exhaustive match checking: compile time
- Type compatibility: compile time
- Null safety: compile time
- Error handling completeness: compile time

The developer experiences these as "restrictions." The runtime experiences them as "already verified." The generated code can proceed without checks.

---

## Runtime Costs That Remain

Some features do have runtime cost:
- **Tagged unions**: 1 byte per value for the discriminant
- **Bounds checks**: Array access verification (bypassable when proven safe)
- **Overflow checks**: Arithmetic verification (bypassable with explicit operators)

These costs are typically negligible. When they matter, explicit escape hatches exist.

---

[← Introduction](13_00-intro.md) | [Next: Trapdoors →](13_02-trapdoors.md)
