# Chapter 4: Type System

> *"A string is never just a string. Names carry meaning."*

---

## 4.1 Design Philosophy: Types as Constraints

Types aren't just labels — they're constraints that prove properties about your data.

**Traditional thinking:** "This variable holds an integer."
**Hindsight thinking:** "This variable holds a value that is proven to be an integer, proven to be positive, and proven to fit in 32 bits."

The type system is the first line of defense. If a value has a type, the type's constraints are proven. No runtime checks needed.

---

## 4.2 Primitive Types

| Type | Description | Range |
|------|-------------|-------|
| `i8`, `i16`, `i32`, `i64` | Signed integers | -2^(n-1) to 2^(n-1)-1 |
| `u8`, `u16`, `u32`, `u64` | Unsigned integers | 0 to 2^n-1 |
| `f32`, `f64` | Floating point | IEEE 754 |
| `bool` | Boolean | `true`, `false` |
| `char` | Unicode scalar | Single Unicode codepoint |
| `String` | UTF-8 text | Growable string |

---

## 4.3 Named Types (Distinct Wrappers)

Wrap primitives with domain meaning:

```hindsight
named OrderId = UUID;
named CustomerId = UUID;
named Email = String;
named Quantity = i32;
```

### Properties

- **Zero runtime cost**: Just the wrapped type at runtime
- **Compile-time distinction**: Can't pass `OrderId` where `CustomerId` expected
- **The name teaches**: `OrderId` tells you what it is

```hindsight
fn processOrder(orderId: OrderId, customerId: CustomerId) { ... }

let order = OrderId("abc-123");
let customer = CustomerId("xyz-789");

processOrder(order, customer);    // OK
processOrder(customer, order);    // ERROR: types don't match
```

### With Constraints (where clauses)

```hindsight
named PositiveInt = i32 where . > 0;
named Percentage = f64 where 0.0..=100.0;
named Email = String where .contains("@") && .length <= 254;
named USZipCode = String where .matches(r"^\d{5}(-\d{4})?$");
```

The `where` clause runs at construction. Invalid values cannot exist.

```hindsight
let x = PositiveInt(5);   // OK
let y = PositiveInt(-3);  // ERROR at compile-time (if known)
                          // Or ERROR at runtime (if dynamic)
```

### Parameterized Constraints

Constraints can depend on external data:

```hindsight
named AllowedEmail = String where 
    .contains("@") && 
    allowedDomains.contains(.domain());

// At construction, provide the dependency
let email = AllowedEmail("user@example.com", allowedDomains: domainList);
```

---

## 4.4 Records (Product Types)

Group related fields:

```hindsight
type Address = {
    street: String,
    city: String,
    state: State,
    zip: ZipCode,
}

type Person = {
    name: String,
    email: Email,
    address: Address,
}
```

### Optional Fields

```hindsight
type Person = {
    name: String,
    email: Email,
    phone: Phone?,      // Phone | None
}
```

### Construction

```hindsight
let addr = Address {
    street: "123 Main St",
    city: "Springfield",
    state: State.IL,
    zip: ZipCode("62701"),
};
```

### Record Constraints

```hindsight
type DateRange = {
    start: Date,
    end: Date,
} where start <= end;

type PasswordChange = {
    current: String,
    new: String,
    confirm: String,
} where new == confirm && new != current;
```

---

## 4.5 Sum Types (Discriminated Unions)

Model "one of these" — states, not status fields:

```hindsight
type Order = 
    | Draft { items: List<Item>, customer: CustomerId }
    | Submitted { items: List<Item>, customer: CustomerId, submittedAt: Instant }
    | Paid { items: List<Item>, customer: CustomerId, submittedAt: Instant, paidAt: Instant, payment: PaymentInfo }
    | Shipped { items: List<Item>, customer: CustomerId, submittedAt: Instant, paidAt: Instant, payment: PaymentInfo, shippedAt: Instant, tracking: TrackingNumber }
    | Cancelled { items: List<Item>, customer: CustomerId, cancelledAt: Instant, reason: String }
```

### The Shape IS The State

No status field. No invalid combinations. The variant determines what data exists.

```hindsight
// These are IMPOSSIBLE to represent:
// - Shipped order without tracking number
// - Paid order without payment info  
// - Draft order with shipped date
```

### Simple Enums

```hindsight
type Color = Red | Green | Blue;
type Direction = North | South | East | West;
type Month = Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec;
```

### Pattern Matching

```hindsight
match order {
    Draft d => "Order is draft with {d.items.length} items",
    Submitted s => "Submitted at {s.submittedAt}",
    Paid p => "Paid via {p.payment.method}",
    Shipped s => "Track at {s.tracking}",
    Cancelled c => "Cancelled: {c.reason}",
}
```

Exhaustive. Compiler enforces all cases handled.

---

## 4.6 State Machine Transitions

Methods on specific variants enforce valid transitions:

```hindsight
fn (d: Draft) submit() -> Submitted {
    Submitted { ..d, submittedAt: Instant.now() }
}

fn (s: Submitted) pay(payment: PaymentInfo) -> Paid {
    Paid { ..s, paidAt: Instant.now(), payment: payment }
}

fn (p: Paid) ship(tracking: TrackingNumber) -> Shipped {
    Shipped { ..p, shippedAt: Instant.now(), tracking: tracking }
}

// Can't call ship() on Draft — won't compile
// Can't call pay() on Shipped — won't compile
// The type system IS the state machine
```

---

## 4.7 Construction as Validation

Types validate at construction, not usage:

```hindsight
named PositiveInt = i32 where . > 0;

fn double(p: PositiveInt) -> PositiveInt {
    // Inside here, p is GUARANTEED positive
    // No validation needed
    // The type already proved it
}
```

**Validate once, trust forever:**

```
Traditional:  Validate at every function entry
Hindsight:    Validate at construction, trust the type everywhere
```

If you have a `PositiveInt`, it's positive. Period.

---

## 4.8 Spread Operator for Types

Universal mechanism for object transformation:

### Same-Type Updates

```hindsight
let updated = { ..order, status: "shipped" };
```

### Projections (Subset of Fields)

```hindsight
let summary: OrderSummary = { ..order };
// Takes only fields that exist in OrderSummary
```

### Boundary Mapping

```hindsight
// External DTO → Internal domain
let user: User = { ..dto, id: UserId(dto.id) };

// Internal domain → External DTO
let response: UserResponse = { ..user, id: user.id.value };
```

### State Transitions

```hindsight
fn (s: Submitted) pay(payment: PaymentInfo) -> Paid {
    Paid { ..s, paidAt: Instant.now(), payment: payment }
}
```

---

## 4.9 Domain Primitives

Expert-built types in standard library:

### Money

```hindsight
type Money = {
    cents: i64,          // Never floating point
    currency: Currency,
}

fn (m: Money) add(other: Money) -> Money | CurrencyMismatch
fn (m: Money) multiply(factor: i32) -> Money | OverflowError
fn (m: Money) display(locale: Locale) -> String
```

### Date and Time

```hindsight
type Date = { year: i32, month: Month, day: i8 }
type Time = { hour: i8, minute: i8, second: i8, nano: i32 }
type DateTime = { date: Date, time: Time }
type Instant = { epochNanos: i64 }  // UTC, no timezone
type ZonedDateTime = { instant: Instant, zone: TimeZone }

// Month is enum, not integer
type Month = Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec

// Arithmetic is type-safe
fn (d: Date) plus(period: Period) -> Date
fn (i: Instant) plus(duration: Duration) -> Instant
```

### Date/Time Literals

```hindsight
let date = #2025-12-11;           // Date
let time = #14:30:00;             // Time
let datetime = #2025-12-11T14:30; // DateTime
let instant = #2025-12-11T14:30Z; // Instant (UTC)

// Interpolated (runtime values)
let d = #{year}-{month}-{day};    // Validated at compile time
```

---

## 4.10 Generics

```hindsight
type List<T> = Empty | Cons { head: T, tail: List<T> };

type Result<T, E> = Ok { value: T } | Err { error: E };

type Map<K, V> = { entries: List<(K, V)> };

fn first<T>(list: List<T>) -> T | None {
    match list {
        Cons { head, .. } => head,
        Empty => None,
    }
}
```

---

## 4.11 Naming Convention

Bad names lie. Good names teach.

| Bad Name | Lie | Good Name | Truth |
|----------|-----|-----------|-------|
| `Address` | All addresses are the same | `USPostalAddress` | Addresses are locale-specific |
| `String` | Any text is fine | `EmailAddress` | Not all strings are emails |
| `number` | Just a number | `Money` | Currency math has rules |
| `Date` | Time is simple | `Instant` / `ZonedDateTime` | Time has different concepts |
| `Error` | Something went wrong | `HttpError` / `SqlError` | Errors have sources |

When the language provides `USPostalAddress`, developers learn to write `CompanyAddress` with their own constraints. The name teaches the pattern.

---

## 4.12 Summary

| Concept | Implementation |
|---------|----------------|
| Named types | `named OrderId = UUID` — domain meaning, zero cost |
| Records | `type Person = { name: String }` — product types |
| Unions | `type Result = Ok \| Err` — sum types |
| Constraints | `where . > 0` — validation at construction |
| State machines | Methods on variants — valid transitions only |
| Spread | `{ ..source, field: value }` — transformation |
| Generics | `List<T>`, `Result<T, E>` — parameterized types |

**Key Principle:** The type proves properties. If you have the type, the properties are guaranteed.

---

[← Chapter 3: Variables](03-variables.md) | [Chapter 5: Operators →](05-operators.md)
