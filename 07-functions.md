# Chapter 7: Functions

> *"Functions should do one thing. They should do it well. They should do it only."*
> — Robert C. Martin

---

## 7.1 Function Declaration

```hindsight
fn add(a: i32, b: i32) -> i32 {
    a + b
}

fn greet(name: String) -> String {
    "Hello, {name}!"
}

fn log(message: String) -> () {
    print(message);
}
```

### Syntax

```
fn name(param: Type, ...) -> ReturnType {
    body
}
```

- Parameters require type annotations
- Return type is explicit (use `()` for no return)
- Last expression is returned (or use `return`)

---

## 7.2 Methods (Functions on Types)

Methods are functions with a receiver:

```hindsight
fn (self: Person) fullName() -> String {
    "{self.firstName} {self.lastName}"
}

fn (self: Rectangle) area() -> i32 {
    self.width * self.height
}

// Usage
let name = person.fullName();
let area = rect.area();
```

### Mutable Methods

```hindsight
fn (self: mut Counter) increment() {
    self.value = self.value + 1;
}
```

The `mut` indicates the method modifies the receiver.

### Methods on Specific Variants

For state machines, methods can target specific union variants:

```hindsight
fn (self: Draft) submit() -> Submitted {
    Submitted { ..self, submittedAt: Instant.now() }
}

fn (self: Submitted) pay(payment: PaymentInfo) -> Paid {
    Paid { ..self, paidAt: Instant.now(), payment: payment }
}

// Can't call submit() on Paid — won't compile
// Can't call pay() on Draft — won't compile
```

---

## 7.3 Closures

Anonymous functions that capture their environment:

```hindsight
let double = (x: i32) => x * 2;
let sum = (a: i32, b: i32) => a + b;

// Multi-line
let process = (x: i32) => {
    let y = x * 2;
    let z = y + 1;
    z
};
```

### Type Inference in Closures

Closure parameter types can often be inferred:

```hindsight
let numbers = [1, 2, 3, 4, 5];

// Type inferred from context
let doubled = numbers.map(x => x * 2);
let evens = numbers.filter(x => x % 2 == 0);
```

### Capturing Variables

```hindsight
let multiplier = 3;
let multiply = (x: i32) => x * multiplier;  // Captures multiplier

multiply(5);  // 15
```

Captures are immutable by default. The closure borrows the value.

---

## 7.4 Higher-Order Functions

Functions that take or return functions:

```hindsight
fn applyTwice(f: fn(i32) -> i32, x: i32) -> i32 {
    f(f(x))
}

let double = (x: i32) => x * 2;
applyTwice(double, 5);  // 20

fn makeMultiplier(n: i32) -> fn(i32) -> i32 {
    (x: i32) => x * n
}

let triple = makeMultiplier(3);
triple(5);  // 15
```

---

## 7.5 Function Types

```hindsight
// Function that takes i32 and returns i32
type UnaryOp = fn(i32) -> i32;

// Function that takes two i32s and returns i32
type BinaryOp = fn(i32, i32) -> i32;

// Function that takes nothing and returns nothing
type Effect = fn() -> ();

// Function in a struct
type Handler = {
    name: String,
    process: fn(Event) -> Response,
}
```

---

## 7.6 Generic Functions

```hindsight
fn identity<T>(x: T) -> T {
    x
}

fn first<T>(list: List<T>) -> T | None {
    match list {
        Cons { head, .. } => head,
        Empty => None,
    }
}

fn map<A, B>(list: List<A>, f: fn(A) -> B) -> List<B> {
    match list {
        Empty => Empty,
        Cons { head, tail } => Cons { 
            head: f(head), 
            tail: map(tail, f) 
        },
    }
}
```

---

## 7.7 Named and Default Parameters

```hindsight
fn createUser(
    name: String,
    email: Email,
    role: Role = Role.User,      // Default value
    active: bool = true,
) -> User {
    User { name, email, role, active }
}

// Usage
let user1 = createUser("Alice", "alice@example.com");
let user2 = createUser("Bob", "bob@example.com", role: Role.Admin);
let user3 = createUser("Carol", "carol@example.com", active: false);
```

Named parameters improve readability at call sites.

---

## 7.8 Multiple Return Values

Return a tuple or record:

```hindsight
fn divmod(a: i32, b: i32) -> (i32, i32) | DivisionError {
    match b {
        0 => DivisionError,
        _ => (a / b, a % b),
    }
}

let (quotient, remainder) = divmod(17, 5);  // (3, 2)
```

Or use a named record for clarity:

```hindsight
type DivModResult = { quotient: i32, remainder: i32 };

fn divmod(a: i32, b: i32) -> DivModResult | DivisionError {
    match b {
        0 => DivisionError,
        _ => DivModResult { quotient: a / b, remainder: a % b },
    }
}
```

---

## 7.9 No Function Overloading

Hindsight does not support function overloading. Each function has one signature.

**Why?**
- Overloading creates ambiguity
- Harder to find "which version am I calling?"
- Generic functions cover most use cases

```hindsight
// Instead of overloading
fn add(a: i32, b: i32) -> i32
fn add(a: f64, b: f64) -> f64  // NOT ALLOWED

// Use generics or different names
fn addInt(a: i32, b: i32) -> i32
fn addFloat(a: f64, b: f64) -> f64

// Or a generic with constraints
fn add<T: Numeric>(a: T, b: T) -> T
```

---

## 7.10 Summary

| Feature | Syntax | Notes |
|---------|--------|-------|
| Function | `fn name(params) -> Type { }` | Explicit types |
| Method | `fn (self: Type) name() -> Type { }` | Receiver syntax |
| Closure | `(params) => body` | Captures environment |
| Generic | `fn name<T>(x: T) -> T` | Type parameters |
| Default params | `param: Type = default` | Optional arguments |

**Key Principle:** Functions are explicit. No overloading. Methods can target specific variants for state machine transitions.

---

[← Chapter 6: Control Flow](06-control-flow.md) | [Chapter 8: Pattern Matching →](08-pattern-matching.md)
