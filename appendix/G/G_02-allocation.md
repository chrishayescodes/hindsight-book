# Appendix G: Memory Model

## G.2 Allocation

<!-- TODO: This section needs to be written -->

### Value Types vs Reference Types

Which types are stack-allocated (value) vs heap-allocated (reference)?

| Type | Allocation | Notes |
|------|------------|-------|
| `i32`, `i64`, `f64` | Value | Always on stack/registers |
| `Bool` | Value | |
| Small records | Value? | Escape analysis? |
| Large records | Reference | |
| Unions | Reference | Tagged pointer |
| `String` | Reference | Immutable, interned? |
| Collections | Reference | |

### Escape Analysis

Can the compiler determine when heap allocation is unnecessary?

```hindsight
fn example() {
    let point = { x: 1, y: 2 }  // Never escapes function
    // Could be stack allocated
}
```

---

### Immutability Enables Sharing

Because most values are immutable, the runtime can share them:

```hindsight
let a = "hello"
let b = a  // Same underlying memory, not a copy
```

This is an implementation detail, not observable behavior.

---

### Open Questions

- [ ] Can users control allocation (stack hints)?
- [ ] String interning: automatic? manual?
- [ ] Large value types: copy or reference semantics?

---

**Status:** Stub - Needs specification

---

[← Target Runtime](G_01-target.md) | [Next: Ownership →](G_03-ownership.md)
