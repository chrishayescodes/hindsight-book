# Chapter 3: Variables & Mutability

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

[← Shadowing](03_03-shadowing.md) | [Chapter 4: Type System →](04_-types.md)
