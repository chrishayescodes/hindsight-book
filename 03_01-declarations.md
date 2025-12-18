# Chapter 3: Variables & Mutability

## 3.2 Variable Declarations

### Immutable Binding (Default)

```hindsight
let x = 5;
x = 6;  // ERROR: Cannot reassign immutable binding
```

`let` creates an immutable binding. The value cannot be changed after initialization.

### Mutable Binding (Opt-In)

```hindsight
let mut counter = 0;
counter = counter + 1;  // OK: explicitly mutable
```

`let mut` creates a mutable binding. The `mut` keyword signals "this value will change" to readers.

### Inference and Explicit Types

```hindsight
let x = 5;           // Inferred as i32
let y: i64 = 5;      // Explicit type annotation
let z: String = "";  // Required when inference is ambiguous
```

Type inference is used where unambiguous. Explicit annotations are required when:
- The type cannot be inferred
- You want to document the intent
- You want a different type than would be inferred

---

## 3.3 No Uninitialized Variables

```hindsight
let x: i32;      // ERROR: Variable must be initialized
let x: i32 = 0;  // OK: explicitly initialized
```

Every variable must have a value at declaration. This prevents:
- Use-before-initialization bugs
- Null/undefined-like states
- "Maybe it has a value, maybe not" ambiguity

---

[← Introduction](03_00-intro.md) | [Next: Nullability →](03_02-nullability.md)
