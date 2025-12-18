# Appendix F: Standard Library

## F.4 Built-in Functions

<!-- TODO: This section needs to be written -->

### Output

```hindsight
fn print(value: String) -> ()
fn println(value: String) -> ()
fn debug<T>(value: T) -> ()  // Pretty-print any type
```

---

### Assertions

```hindsight
fn assert(condition: Bool, message: String) -> () | !
fn unreachable(message: String) -> !
```

Note: `assert` may panic (return `!`) if condition is false.

---

### Type Conversion

```hindsight
fn (self: T) toString() -> String  // Available on all types?

// Parsing
fn String.parseInt() -> i32 | ParseError
fn String.parseFloat() -> f64 | ParseError
```

---

### Comparison & Equality

```hindsight
// Are these built-in or derived from type definitions?
fn (self: T) eq(other: T) -> Bool where T: Eq
fn (self: T) compare(other: T) -> Ordering where T: Ord

type Ordering = Less | Equal | Greater
```

---

### Mathematical Functions

```hindsight
fn abs(n: i32) -> i32
fn abs(n: f64) -> f64
fn min<T>(a: T, b: T) -> T where T: Ord
fn max<T>(a: T, b: T) -> T where T: Ord
fn clamp<T>(value: T, min: T, max: T) -> T where T: Ord
```

---

## Open Questions

- [ ] What's in prelude (auto-imported)?
- [ ] Constraints/traits: `Eq`, `Ord`, `Show`?
- [ ] How do built-in functions interact with the "no overloading" rule?

---

**Status:** Stub - Needs specification

---

[← Core Types](F_03-core-types.md) | [Appendix Index](F_-stdlib.md)
