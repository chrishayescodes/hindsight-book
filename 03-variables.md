# Chapter 3: Variables & Mutability

> *"If you shouldn't do it, you can't do it."*

---

## 3.1 Design Philosophy

Immutability by default. Mutation when explicitly requested.

Most bugs come from unexpected mutation — someone changed a value you thought was stable. Hindsight makes the safe choice the default choice.

---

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

## 3.4 Nullability Model

There is no `null`. Absence is explicit via union types:

```hindsight
// Instead of nullable types
let name: String | None = None;

// Pattern match to use
match name {
    String s => print("Hello, {s}"),
    None => print("Hello, stranger"),
}
```

### Optional Shorthand

```hindsight
// These are equivalent:
let name: String? = None;
let name: String | None = None;
```

The `?` suffix is sugar for `| None`.

### Safe Access

```hindsight
let user: User | None = findUser(id);

// Must handle None case
let displayName = match user {
    User u => u.name,
    None => "Anonymous",
};

// Or use conditional access (returns T | None)
let maybeName = user?.name;  // String | None
```

---

## 3.5 Shadowing Rules

Shadowing is allowed — a new binding can reuse a name:

```hindsight
let x = "hello";
let x = x.length();  // x is now i32, not String
let x = x * 2;       // x is now 10
```

### Why Allow Shadowing?

- Transforms without inventing names (`x`, `x2`, `x3`... is noise)
- Clear intent: "I'm done with the old value"
- Immutability preserved: each `let` is a new binding

### Shadowing vs Mutation

```hindsight
// Shadowing — creates new binding
let x = 5;
let x = 6;   // New x, old x is gone

// Mutation — changes existing binding
let mut x = 5;
x = 6;       // Same x, different value
```

Shadowing creates a new value. Mutation changes an existing value. They're different operations with different semantics.

---

## 3.6 Block Scoping

Variables are scoped to their enclosing block:

```hindsight
let x = 1;
{
    let x = 2;        // Shadows outer x
    let y = 3;        // Only visible in this block
    print(x);         // 2
}
print(x);             // 1
print(y);             // ERROR: y not in scope
```

---

## 3.7 Constants

Compile-time constants use uppercase convention:

```hindsight
const MAX_RETRIES = 3;
const API_ENDPOINT = "https://api.example.com";
const TIMEOUT_MS = 30000;
```

Constants must be:
- Compile-time evaluable
- Immutable (always, no `mut` option)
- Used for configuration that never changes at runtime

---

## 3.8 Summary

| Feature | Syntax | Notes |
|---------|--------|-------|
| Immutable | `let x = value` | Default, cannot reassign |
| Mutable | `let mut x = value` | Explicitly opt into mutation |
| Optional | `T?` or `T \| None` | No null, explicit absence |
| Shadowing | Allowed | New binding, same name |
| Constants | `const NAME = value` | Compile-time, always immutable |

**Key Principle:** The default is safe. Escape to unsafe explicitly.

---

[← Chapter 2: Philosophy](02-philosophy.md) | [Chapter 4: Type System →](04-types.md)
