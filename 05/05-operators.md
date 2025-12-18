# Chapter 5: Operators

> *"The direct path forces education. The first time you add two numbers, you learn integers can overflow."*

---

## 5.1 Operator Precedence (Highest to Lowest)

| Level | Operators | Associativity |
|-------|-----------|---------------|
| 1 | `.` `?.` `()` `[]` | Left |
| 2 | `!` `-` (unary) | Right |
| 3 | `*` `/` `%` | Left |
| 4 | `+` `-` | Left |
| 5 | `..` `..=` | Left |
| 6 | `<` `>` `<=` `>=` | Left |
| 7 | `==` `!=` | Left |
| 8 | `&&` | Left |
| 9 | `\|\|` | Left |
| 10 | `\|>` | Left |
| 11 | `=` | Right |

---

## 5.2 Arithmetic Operators

### Safe by Default

```hindsight
let sum = a + b;  // Returns i32 | OverflowError
```

Arithmetic can fail. Integers are finite. The type says so.

```hindsight
match a + b {
    i32 result => use(result),
    OverflowError => handleOverflow(),
}
```

### All Arithmetic Operators

| Operator | Operation | Return Type |
|----------|-----------|-------------|
| `+` | Addition | `T \| OverflowError` |
| `-` | Subtraction | `T \| OverflowError` |
| `*` | Multiplication | `T \| OverflowError` |
| `/` | Division | `T \| DivisionError` |
| `%` | Modulo | `T \| DivisionError` |

### Unchecked Operators (Escape Hatch)

When you've proven safety, use unchecked operators:

```hindsight
#[allow(unchecked_arithmetic, reason: "Counter max is 1000, sum cannot overflow i32")]
let sum = a +! b;  // i32, no overflow check
```

| Safe | Unchecked | Notes |
|------|-----------|-------|
| `+` | `+!` | Requires `#[allow]` |
| `-` | `-!` | Requires `#[allow]` |
| `*` | `*!` | Requires `#[allow]` |
| `/` | `/!` | Requires `#[allow]` |

### Construction Proves Safety

When types prove bounds, safe operators return clean types:

```hindsight
named SmallInt = i32 where -1000..=1000;

fn add(a: SmallInt, b: SmallInt) -> i32 {
    a.value +! b.value  // Compiler knows: -2000..=2000 fits in i32
}
```

---

## 5.3 Comparison Operators

| Operator | Operation |
|----------|-----------|
| `==` | Equal |
| `!=` | Not equal |
| `<` | Less than |
| `>` | Greater than |
| `<=` | Less than or equal |
| `>=` | Greater than or equal |

### Chained Comparisons

```hindsight
// Instead of: x >= min && x <= max
let valid = min <= x <= max;

// Instead of: a < b && b < c
let ordered = a < b < c;
```

Chained comparisons desugar to `&&` expressions.

---

## 5.4 Logical Operators

| Operator | Operation | Short-circuit |
|----------|-----------|---------------|
| `&&` | Logical AND | Yes |
| `\|\|` | Logical OR | Yes |
| `!` | Logical NOT | N/A |

```hindsight
let result = condition1 && condition2;  // condition2 only evaluated if condition1 is true
let result = condition1 || condition2;  // condition2 only evaluated if condition1 is false
```

---

## 5.5 Nullable Operators

### Safe Access

```hindsight
let name = user?.profile?.displayName;  // String | None
```

If any part is `None`, the whole expression is `None`.

### Nullish Coalescing

```hindsight
let name = user?.name ?? "Anonymous";  // String (never None)
```

Provides default when left side is `None`.

---

## 5.6 Pipe Operator

Left-to-right function chaining:

```hindsight
// Instead of nested calls
let result = validate(transform(parse(input)));

// Use pipes
let result = input
    |> parse
    |> transform
    |> validate;
```

### With Arguments

```hindsight
// The piped value becomes the first argument
let result = data
    |> filter(isActive)      // filter(data, isActive)
    |> map(transform)        // map(_, transform)
    |> take(10);             // take(_, 10)
```

### Why Not UFCS?

Universal Function Call Syntax (UFCS) was considered and rejected:

```
UFCS:   data.filter(isActive)     // Is filter a method or free function?
Pipe:   data |> filter(isActive)  // Clearly a free function
```

Pipes make the call explicit. No autocomplete confusion.

---

## 5.7 Spread Operator

Object transformation and updates:

### Record Updates

```hindsight
let updated = { ..original, field: newValue };
```

### How It Works

```hindsight
// What you write
let updated = { ..order, status: "shipped" };

// What compiler expands to
let updated = Order {
    id: order.id,
    customer: order.customer,
    items: order.items,
    status: "shipped",
};
```

### Cross-Type Spread

When types differ, matching fields are copied:

```hindsight
type UserDto = { id: String, name: String, email: String }
type User = { id: UserId, name: String, email: Email }

// name matches directly, others need transformation
let user: User = { 
    ..dto,                  // copies name
    id: UserId(dto.id),     // explicit transform
    email: Email(dto.email) // explicit transform  
};
```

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

---

## 5.8 Range Operators

| Operator | Meaning | Example |
|----------|---------|---------|
| `..` | Exclusive range | `0..10` is 0-9 |
| `..=` | Inclusive range | `0..=10` is 0-10 |

```hindsight
for i in 0..10 { ... }     // 0, 1, 2, ..., 9
for i in 0..=10 { ... }    // 0, 1, 2, ..., 10

let slice = list[2..5];    // Elements 2, 3, 4
let slice = list[2..=5];   // Elements 2, 3, 4, 5
```

---

## 5.9 Summary

| Operator | Purpose | Notes |
|----------|---------|-------|
| `+` `-` `*` `/` | Arithmetic | Returns `T \| Error` |
| `+!` `-!` `*!` `/!` | Unchecked arithmetic | Requires `#[allow]` |
| `==` `!=` `<` `>` | Comparison | Chainable |
| `&&` `\|\|` `!` | Logical | Short-circuit |
| `?.` | Safe access | Returns `T \| None` |
| `??` | Nullish coalescing | Default for `None` |
| `\|>` | Pipe | Left-to-right chaining |
| `..` | Spread / Range | Context-dependent |

**Key Principle:** Safe operators return error types. Unsafe operators require explicit acknowledgment.

---

[← Chapter 4: Types](04_-types.md) | [Chapter 6: Control Flow →](06-control-flow.md)
