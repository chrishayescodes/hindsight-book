# Chapter 5: Operators

## 5.7 Spread Operator

The `..` operator enables record transformation:

### Same-Type Updates

```hindsight
let updated = { ..order, status: Shipped };
```

This creates a new record with all fields copied from `order` except `status`, which gets a new value.

### What the Compiler Expands

```hindsight
// What you write
let updated = { ..order, status: Shipped };

// What it becomes
let updated = Order {
    id: order.id,
    customer: order.customer,
    items: order.items,
    status: Shipped,
};
```

### Cross-Type Spread

When source and target types differ, matching field names with matching types are copied:

```hindsight
type UserDto = { id: String, name: String, email: String }
type User = { id: UserId, name: String, email: Email }

let user: User = {
    ..dto,                    // copies name (String → String)
    id: UserId(dto.id),       // explicit transform required
    email: Email(dto.email),  // explicit transform required
};
```

The rule: **name matches + type matches → assign.** Everything else requires explicit handling.

### Sugar Is Convenience, Not Concealment

When spread fails, errors show both forms:

```
Error at line 47:
  let user = { ..dto, id: UserId(dto.id) };
              ^^^^^

Expanded to:
  let user = User {
      id: UserId(dto.id),
      name: dto.name,
      email: dto.email,      // ERROR: String is not Email
  };

Cannot assign String to Email. Did you mean: email: Email(dto.email)?
```

The compiler reveals what the sugar became. No mystery about why it failed.

---

## 5.8 Range Operators

| Operator | Meaning | Example |
|----------|---------|---------|
| `..` | Exclusive end | `0..10` → 0 through 9 |
| `..=` | Inclusive end | `0..=10` → 0 through 10 |

```hindsight
for i in 0..10 { ... }     // 0, 1, 2, ..., 9
for i in 0..=10 { ... }    // 0, 1, 2, ..., 10

let slice = list[2..5];    // Elements at indices 2, 3, 4
let slice = list[2..=5];   // Elements at indices 2, 3, 4, 5
```

Rust originally used `...` for inclusive ranges, but it was too similar to `..`—easy to typo, hard to spot in review. `..=` is visually distinct.

---

[← Pipe Operator](05_04-pipe.md) | [Next: Precedence & Summary →](05_06-precedence-summary.md)
