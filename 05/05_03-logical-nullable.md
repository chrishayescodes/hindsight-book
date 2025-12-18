# Chapter 5: Operators

## 5.4 Logical Operators

| Operator | Operation | Short-circuits |
|----------|-----------|----------------|
| `&&` | Logical AND | Yes |
| `\|\|` | Logical OR | Yes |
| `!` | Logical NOT | N/A |

```hindsight
let result = condition1 && condition2;  // condition2 evaluated only if condition1 is true
let result = condition1 || condition2;  // condition2 evaluated only if condition1 is false
```

### `!` Is Not Force-Unwrap

In Swift and some other languages, `!` forces an optional to unwrap, crashing if nil. Here, `!` is logical negation only. There is no force-unwrap operator—absence must be handled explicitly.

---

## 5.5 Nullable Operators

### Safe Access

```hindsight
let name = user?.profile?.displayName;  // String | None
```

If any part of the chain is `None`, the entire expression evaluates to `None`. No null pointer exception. No crash. The type says exactly what can happen.

This is sugar over pattern matching:

```hindsight
// user?.name expands to:
match user {
    User u => u.name,
    None => None,
}
```

### Nullish Coalescing

```hindsight
let name = user?.name ?? "Anonymous";  // String (never None)
```

Provides a default when the left side is `None`. The result type is guaranteed non-optional.

---

[← Division & Comparison](05_02-division-comparison.md) | [Next: Pipe Operator →](05_04-pipe.md)
