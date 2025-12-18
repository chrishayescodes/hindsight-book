# Appendix G: Memory Model

## G.3 Ownership Semantics

<!-- TODO: This section needs to be written -->

### No Borrow Checker

Unlike Rust, Hindsight does not track ownership at compile time:

```hindsight
let list = [1, 2, 3]
let a = list
let b = list  // Both a and b reference the same list
// No compiler error - GC handles the lifetime
```

### Mutability Is Controlled

While ownership isn't tracked, mutability is:

```hindsight
let list = [1, 2, 3]      // Immutable
let mut list2 = [1, 2, 3] // Mutable

// Immutable list cannot be modified
// Even if you have multiple references

let mut x = list2
x.push(4)  // Modifies the underlying list
// What happens to list2? Aliasing + mutation = complexity
```

---

### The Aliasing Problem

Mutable references that alias create complexity:

```hindsight
let mut a = [1, 2, 3]
let mut b = a  // Same underlying array?

a.push(4)
// Does b now contain [1, 2, 3, 4]?
```

**Options:**
1. Copy-on-write (mutation copies)
2. Shared mutability (both see changes)
3. Restrict aliasing of mutable references

---

### Linear Types?

Could Hindsight support linear types for resource management?

```hindsight
linear type FileHandle = ...

fn openFile(path: String) -> FileHandle | IOError
fn closeFile(handle: FileHandle) -> ()  // Consumes handle

// Using handle after close is compile error
```

---

**Status:** Stub - Needs specification

---

[← Allocation](G_02-allocation.md) | [Memory Model Index](G_-memory.md)
