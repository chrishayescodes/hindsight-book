# Appendix F: Standard Library

## F.1 Primitive Types

<!-- TODO: This section needs to be written -->

### Numeric Types

| Type | Description | Range | Notes |
|------|-------------|-------|-------|
| `i32` | 32-bit signed integer | -2^31 to 2^31-1 | |
| `i64` | 64-bit signed integer | -2^63 to 2^63-1 | |
| `f64` | 64-bit floating point | IEEE 754 | |
| `Decimal` | Arbitrary precision decimal | — | For money |
| `BigInt` | Arbitrary precision integer | — | TBD |

---

### String Type

```hindsight
type String = ...  // UTF-8 encoded, immutable
```

**Open Questions:**
- [ ] Is `String` a primitive or a named type over bytes?
- [ ] Validation: always valid UTF-8?
- [ ] Indexing: by byte, code point, or grapheme cluster?

---

### Boolean Type

```hindsight
type Bool = true | false
```

Booleans are a union type with two variants. This isn't special syntax—it's the type system applied consistently.

---

### Unit Type

```hindsight
type () = ()  // The unit type, with one value
```

Used for functions that return nothing meaningful.

---

### Never Type

```hindsight
type ! = ...  // The never type, with no values
```

Used for functions that never return (panic, infinite loop).

---

**Status:** Stub - Needs specification

---

[← Standard Library Index](F_-stdlib.md) | [Next: Collections →](F_02-collections.md)
