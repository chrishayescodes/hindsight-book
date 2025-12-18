# Chapter 4: Type System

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

### Sidebar: Spread Across Bounded Contexts

The state machine insight extends further: **different layers of an enterprise application are different bounded contexts with different types for the same conceptual entity.**

```
API Layer        →   Domain Layer      →   Persistence Layer
(what clients     (business rules      (what the database
 send/receive)     and state machine)   stores)
```

Each layer has its own shapes. The pain in every enterprise codebase is managing these translations—AutoMapper configs, manual mapping functions, DTO factories. All of it is runtime (errors happen in production), stringly-typed (field name typos compile fine), and disconnected from the types (mapping config drifts from actual fields).

Spread makes this a compile-time, type-checked operation:

```hindsight
// API boundary type
type CreateOrderRequest = {
    customerId: String,
    items: List<{ productId: String, quantity: i32 }>,
}

// Boundary crossing: API → Domain
fn (req: CreateOrderRequest) toDraft() -> Draft | ValidationError {
    let customer = CustomerId(req.customerId) ?? give ValidationError("invalid customer");
    let items = req.items |> map(i => LineItem {
        product: ProductId(i.productId) ?? give ValidationError("invalid product"),
        quantity: Quantity(i.quantity),
    });

    Draft { customer: customer, items: items }
}

// Domain → Persistence (when types align, spread handles it)
fn (order: Paid) toRow() -> OrderRow {
    OrderRow { ..order, id: order.id.value }
}
```

The mapping is explicit. The validation is at construction. **The boundary is visible in the code.**

This replaces AutoMapper entirely—and it's compile-time checked, visible in the code (no magic config), and explicit about transformations. When a field is renamed, the compiler catches it. When types don't align, you see exactly what needs manual handling.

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

### Sidebar: Why Ship Money and DateTime?

Money and time are notoriously hard domains. Entire libraries exist just to handle them correctly—Joda-Time, java.time, Moment.js, date-fns, NodaMoney. Why would a language claim to ship these as primitives?

Two reasons:

**First: these domains are universal in enterprise software.** Almost every business application deals with money. Almost every application deals with time. If the language doesn't provide correct primitives, every team reinvents them—usually incorrectly. Floating-point money. Integer months. Timezone-naive timestamps. The bugs are predictable because the mistakes are predictable.

**Second: the patterns are actually known.** Money should be integer cents (or smaller units), not floating point. Instants should be UTC; local times need explicit zones. Months should be enums, not integers that accept 13. These aren't novel insights—they're the distilled wisdom of decades of library development.

Hindsight's position: when a domain is both universal and well-understood, the language should provide correct primitives rather than leaving teams to rediscover the same lessons.

This is scoped expertise in action. Hindsight doesn't ship medical codes or aviation standards—those require domain experts. But Money and DateTime? Those are well-documented enough that getting them right is tractable.

---

[← State Machines](04_04-state-machines.md) | [Next: Generics & Summary →](04_06-generics-summary.md)
