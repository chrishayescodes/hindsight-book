# 14.3 Three Levels of Optimization

### Level 1: Algorithmic (Most Impact)

Choose better algorithms. Nothing about types stops this.

An O(n²) algorithm with perfect micro-optimization loses to an O(n log n) algorithm written carelessly. Profile first. If a function is slow, the first question is always: is the algorithm right?

Type systems don't constrain algorithm choice. They might even help—when data structures are explicit, choosing the right algorithm becomes clearer.

---

### Level 2: Structural (Medium Impact)

Memory layout, cache locality, allocation patterns.

Hindsight's constraints help:
- **Immutable → fewer allocations**: Immutable data can be shared freely. No defensive copies needed.
- **No inheritance → predictable layout**: Objects have fixed sizes known at compile time. No vtable pointers consuming cache lines.
- **Value types → stack allocation**: Small types live on the stack. No heap allocation, no garbage collection pressure.

These optimizations happen automatically when the language design enables them. The programmer doesn't optimize—they write natural code and the constraints enable efficient compilation.

---

### Level 3: Micro (Least Impact)

Removing bounds checks, unchecked arithmetic.

Hindsight allows this explicitly when proven safe:

```hindsight
#[allow(unchecked_index, reason: "Loop from 0 to len-1")]
for i in 0..array.len() {
    process(array[i])
}
```

Micro-optimizations matter in hot loops processing millions of items. They rarely matter elsewhere. Profile before applying.

---

## The Optimization Pyramid

```
        ▲
       /│\        Micro: Bounds checks, overflow
      / │ \       (Least impact, easiest to measure)
     /  │  \
    /───┼───\     Structural: Memory layout, allocation
   /    │    \    (Medium impact, requires design thought)
  /     │     \
 /──────┼──────\  Algorithmic: O(n²) vs O(n log n)
/       │       \ (Most impact, requires problem understanding)
─────────────────
```

Optimize from the bottom up. Get the algorithm right. Then consider structure. Then, only in hot paths identified by profiling, consider micro-optimizations.

The trapdoors exist for level 3. They should rarely be the first tool reached for.

---

[← Trapdoors](13_02-trapdoors.md) | [Next: Profiling →](13_04-profiling.md)
