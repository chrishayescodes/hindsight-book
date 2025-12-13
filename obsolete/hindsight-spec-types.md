# Hindsight Type System Specification

**Date:** December 2025  
**Status:** Design Document  
**Parent:** [Hindsight Philosophy](hindsight-philosophy.md)

---

## Overview

Types are truth. If it can fail, the type says so. If it can't, the type proves it.

---

## Named Types

Wrap primitives with domain meaning:

```hindsight
named OrderId = UUID;
named CustomerId = UUID;
named Email = String where .contains("@") && .length <= 254;
named Quantity = i32 where 1..=10000;
named Money = { cents: i64, currency: Currency };
```

### Properties

- **Zero runtime cost**: Just the wrapped type at runtime
- **Compile-time distinction**: Can't pass `OrderId` where `CustomerId` expected
- **Construction validates**: Invalid values can't exist

### With Constraints

```hindsight
named PositiveInt = i32 where . > 0;
named Percentage = f64 where 0.0..=100.0;
named NonEmptyString = String where .length > 0;
named USZipCode = String where .matches(r"^\d{5}(-\d{4})?$");
```

The `where` clause runs at construction. If it fails, construction fails. Invalid values cannot exist.

### Parameterized Constraints

```hindsight
// Constraint depends on external data
named AllowedEmail = String where 
    .contains("@") && 
    allowedDomains.contains(.domain());

// At construction, you provide the dependency
let email = AllowedEmail("user@example.com", allowedDomains: domainList);
```

---

## Union Types (Sum Types)

Model states, not status fields:

```hindsight
type Order = 
    | Draft { items: List<Item>, customer: CustomerId }
    | Submitted { items: List<Item>, customer: CustomerId, submittedAt: Instant }
    | Paid { items: List<Item>, customer: CustomerId, submittedAt: Instant, paidAt: Instant, payment: PaymentInfo }
    | Shipped { items: List<Item>, customer: CustomerId, submittedAt: Instant, paidAt: Instant, payment: PaymentInfo, shippedAt: Instant, tracking: TrackingNumber }
    | Delivered { items: List<Item>, customer: CustomerId, submittedAt: Instant, paidAt: Instant, payment: PaymentInfo, shippedAt: Instant, tracking: TrackingNumber, deliveredAt: Instant }
    | Cancelled { items: List<Item>, customer: CustomerId, cancelledAt: Instant, reason: String }
```

### The Shape IS the State

No status field. No invalid combinations. The variant you have determines what data exists.

```hindsight
// This is impossible:
// - Shipped order without tracking number
// - Paid order without payment info
// - Draft order with shipped date
```

### Pattern Matching

```hindsight
match order {
    Draft d => "Order is draft with {d.items.length} items",
    Submitted s => "Submitted at {s.submittedAt}",
    Paid p => "Paid via {p.payment.method}",
    Shipped s => "Track at {s.tracking}",
    Delivered d => "Delivered at {d.deliveredAt}",
    Cancelled c => "Cancelled: {c.reason}",
}
```

Exhaustive. Compiler enforces all cases handled.

---

## State Machine Transitions

Methods on specific variants:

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

### The OOP Lie vs Hindsight Truth

**OOP says:** Objects have identity, state, and behavior bundled together.

**Reality:** A desk is wood, screws, and configuration. If you replace every part, it's a different desk. There's no "desk essence."

**Hindsight says:** Data is just data. Functions transform data. State machines are union types. No hidden essence.

---

## Option and Result Types

### Absence is Explicit

```hindsight
fn findUser(id: UserId) -> User | None

match findUser(id) {
    User u => process(u),
    None => handleMissing(),
}
```

No null. No `undefined`. Absence is a type. Must be handled.

### Errors are Values

```hindsight
fn divide(a: i32, b: i32) -> i32 | DivisionError

match divide(10, x) {
    i32 result => use(result),
    DivisionError e => handleError(e),
}
```

No exceptions. Errors are return values. Must be handled.

---

## Spread Operator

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
// Copies all fields from Submitted, adds new ones
```

### How Spread Works

Compiler expands spread at compile time:

```hindsight
// What you write
let updated = { ..order, status: "shipped" };

// What compiler sees
let updated = Order {
    id: order.id,
    customer: order.customer,
    items: order.items,
    status: "shipped",
};
```

If spread fails (missing field, type mismatch), error shows both forms.

---

## Construction as Validation

Types validate at construction, not usage:

```hindsight
named PositiveInt = i32 where . > 0;

let x = PositiveInt(5);   // OK
let y = PositiveInt(-3);  // Compile error OR runtime error if value dynamic

fn double(p: PositiveInt) -> PositiveInt {
    // Inside here, p is GUARANTEED positive
    // No validation needed
    // The type already proved it
}
```

### Validation Once, Trust Forever

```
Traditional:  Validate at every function entry
Hindsight:    Validate at construction, trust the type everywhere
```

If you have a `PositiveInt`, it's positive. Period. The type proved it at construction.

---

## Product Types (Records/Structs)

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
    phone: Phone?,      // Optional — Phone | None
}
```

---

## Overflow and Arithmetic

Integers can overflow. CPUs are finite. The type says so:

```hindsight
let sum = a + b;  // Returns i32 | OverflowError

match sum {
    i32 result => use(result),
    OverflowError => handleOverflow(),
}
```

### Unchecked Arithmetic (Trapdoor)

```hindsight
#[allow(unchecked_arithmetic, reason: "Loop counter, max 1000 iterations")]
let sum = a +! b;  // i32, no overflow check
```

Explicit. Documented. Auditable.

---

## Domain Primitives

Expert-built types in standard library:

### Money

```hindsight
type Money = {
    cents: i64,          // Never floating point
    currency: Currency,
}

fn (m: Money) add(other: Money) -> Money | CurrencyMismatch
fn (m: Money) multiply(factor: i32) -> Money | OverflowError
fn (m: Money) divide(divisor: i32) -> Money | DivisionError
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
// Can't add Duration to Date or Period to Instant — different concepts
```

### Other Primitives

```hindsight
type USPostalAddress = { ... }  // US-specific, validated
type EmailAddress = String where <RFC 5322 validation>
type PhoneNumber = { ... }      // E.164 format
type Url = { ... }              // RFC 3986
type UUID = { ... }             // RFC 4122
```

---

## The Teaching Model

Bad names lie:

| Bad Name | Lie |
|----------|-----|
| `Address` | All addresses are the same |
| `String` | Any text is fine |
| `number` | Money, quantity, ID are interchangeable |
| `Date` | Time is simple |

Good names teach:

| Good Name | Lesson |
|-----------|--------|
| `USPostalAddress` | Addresses are locale-specific |
| `EmailAddress` | Not all strings are emails |
| `Money` | Currency math has rules |
| `Instant` / `ZonedDateTime` | Time has different concepts |

---

## Summary

| Principle | Implementation |
|-----------|----------------|
| Types are truth | Return types show all outcomes |
| Named types | Domain meaning with zero cost |
| Union types | States, not status fields |
| Spread operator | Universal transformation |
| Construction validates | Invalid values can't exist |
| Overflow is explicit | `i32 \| OverflowError` |
| Absence is explicit | `T \| None`, not null |
| Errors are values | `T \| Error`, not exceptions |
