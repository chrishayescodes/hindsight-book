# Chapter 8: Pattern Matching

> *"Programmers are not to be measured by their ingenuity and their logic but by the completeness of their case analysis."*
> — Alan J. Perlis

---

## 8.1 Overview

Pattern matching is the primary way to inspect and destructure values in Hindsight. It replaces:

- `if/else` chains
- `switch` statements
- `instanceof` checks
- Null checks
- Type casting

---

## 8.2 Pattern Types

### Literal Patterns

Match exact values:

```hindsight
match status_code {
    200 => "OK",
    404 => "Not Found",
    500 => "Server Error",
    _ => "Unknown",
}
```

### Variable Patterns

Bind values to names:

```hindsight
match point {
    Point { x, y } => "({x}, {y})",
}
```

### Wildcard Pattern

Match anything, ignore value:

```hindsight
match result {
    Success _ => "It worked",  // Don't care what value
    Failure _ => "It failed",
}
```

### Union Variant Patterns

Match specific variants:

```hindsight
match order {
    Draft d => "Draft order",
    Submitted s => "Submitted at {s.submittedAt}",
    Paid p => "Paid {p.payment.amount}",
    Shipped s => "Tracking: {s.tracking}",
    Cancelled c => "Cancelled: {c.reason}",
}
```

### Nested Patterns

Patterns compose:

```hindsight
match user {
    User { address: Address { city, .. }, .. } => "Lives in {city}",
}

match result {
    Success { value: Some x } => "Got {x}",
    Success { value: None } => "Success but empty",
    Failure e => "Failed: {e}",
}
```

### Or Patterns

Match multiple alternatives:

```hindsight
match day {
    Saturday | Sunday => "Weekend",
    _ => "Weekday",
}

match status {
    Success | PartialSuccess => handle(),
    Failure | Timeout => retry(),
}
```

### Range Patterns

Match value ranges:

```hindsight
match score {
    90..=100 => "A",
    80..=89 => "B",
    70..=79 => "C",
    60..=69 => "D",
    _ => "F",
}
```

---

## 8.3 Destructuring

### Record Destructuring

```hindsight
let Person { name, age, email } = person;
// name, age, email are now bound

let Point { x, y: vertical } = point;  // Rename y to vertical
let Address { city, .. } = address;    // Ignore other fields
```

### Tuple Destructuring

```hindsight
let (x, y, z) = tuple;
let (first, _, third) = triple;  // Ignore second
let (head, ..tail) = list;       // Head and rest
```

### In Function Parameters

```hindsight
fn distance(Point { x: x1, y: y1 }: Point, Point { x: x2, y: y2 }: Point) -> f64 {
    let dx = x2 - x1;
    let dy = y2 - y1;
    sqrt(dx * dx + dy * dy)
}
```

---

## 8.4 Guards

Add conditions to patterns:

```hindsight
match user {
    User { age, .. } where age < 18 => "Minor",
    User { age, .. } where age < 65 => "Adult",
    User { .. } => "Senior",
}

match request {
    Request { method: GET, path } where path.startsWith("/api") => handleApi(path),
    Request { method: GET, path } => handleStatic(path),
    Request { method: POST, .. } => handlePost(request),
    _ => notFound(),
}
```

### Guards with Binding

```hindsight
match numbers {
    [first, ..rest] where first > 100 => "Starts high: {first}",
    [first, ..rest] where rest.length > 10 => "Long list starting with {first}",
    _ => "Other",
}
```

---

## 8.5 Exhaustiveness

The compiler requires all cases to be handled:

```hindsight
type Color = Red | Green | Blue;

match color {
    Red => "red",
    Green => "green",
    // ERROR: Non-exhaustive match. Missing: Blue
}
```

### The Wildcard Escape

```hindsight
match color {
    Red => "red",
    _ => "other",  // Catches Green, Blue
}
```

But be careful — wildcards can hide missing cases when types change:

```hindsight
// Later, someone adds Yellow to Color
type Color = Red | Green | Blue | Yellow;

// This code silently handles Yellow as "other"
// No compiler warning
match color {
    Red => "red",
    _ => "other",
}
```

Prefer explicit matches when possible.

---

## 8.6 Match in Let Bindings

```hindsight
// Only valid if pattern is irrefutable (always matches)
let Point { x, y } = point;  // OK — Point always has x, y

// Refutable patterns need match
let Some value = maybeValue;  // ERROR — might be None

// Use match instead
let value = match maybeValue {
    Some v => v,
    None => defaultValue,
};
```

---

## 8.7 Match as Expression

Match returns a value:

```hindsight
let description = match status {
    Active => "active",
    Inactive => "inactive",
};

let discount = match tier {
    Gold => 0.20,
    Silver => 0.10,
    Bronze => 0.05,
    _ => 0.0,
};
```

All branches must return the same type.

---

## 8.8 Common Patterns

### Option Handling

```hindsight
match findUser(id) {
    Some user => processUser(user),
    None => handleMissing(),
}
```

### Result Handling

```hindsight
match apiCall() {
    Success data => use(data),
    Failure error => handleError(error),
}
```

### List Patterns

```hindsight
match list {
    [] => "empty",
    [single] => "one element: {single}",
    [first, second] => "two elements",
    [first, ..rest] => "starts with {first}, {rest.length} more",
}
```

### Type Narrowing

```hindsight
fn process(shape: Circle | Rectangle | Triangle) {
    match shape {
        Circle c => "Circle with radius {c.radius}",
        Rectangle r => "Rectangle {r.width}x{r.height}",
        Triangle t => "Triangle with sides {t.a}, {t.b}, {t.c}",
    }
    // Each branch knows the exact type
}
```

---

## 8.9 Summary

| Pattern | Example | Use Case |
|---------|---------|----------|
| Literal | `200 =>` | Exact values |
| Variable | `x =>` | Bind value |
| Wildcard | `_ =>` | Ignore value |
| Variant | `Success s =>` | Union types |
| Nested | `User { address: Address { city, .. } }` | Deep extraction |
| Or | `A \| B =>` | Multiple alternatives |
| Range | `1..=10 =>` | Value ranges |
| Guard | `x where x > 0 =>` | Conditional |

**Key Principle:** Pattern matching is exhaustive. All cases handled. No hidden paths.

---

[← Chapter 7: Functions](07-functions.md) | [Chapter 9: Errors & Faults →](09-errors-and-faults.md)
