# Chapter 4: Type System

## 4.6 State Machine Transitions

Section 4.5 made invalid *states* unrepresentable. But what about invalid *transitions*?

---

### Sidebar: Why Not Just Enums?

A reasonable question: "My language has enums. Can't I just use those for states?"

```csharp
public enum OrderStatus { Draft, Submitted, Paid, Shipped, Cancelled }

public class Order {
    public OrderStatus Status { get; set; }
    // ... still need all the nullable fields
}
```

The problem: traditional enums are just labels. They carry no semantic meaning. They enforce nothing.

The `Shipped` label doesn't *hold* the tracking number—it just says "this order is shipped, trust me." The tracking number still lives in a nullable field on the Order class. The enum doesn't know about it. The enum can't require it. You can set `Status = Shipped` and leave `TrackingNumber = null` and the compiler says nothing.

Enums are vocabulary without grammar. They give you words for states but no rules about what those states mean.

Sum types are **enums that carry data and enforce structure**. Each variant isn't just a label—it's a contract:

```hindsight
type Order =
    | Draft { items: List<Item>, customer: CustomerId }
    | Shipped { items: List<Item>, customer: CustomerId, ..., tracking: TrackingNumber }
```

`Shipped` isn't a label attached to an Order. `Shipped` *is* an Order—one that structurally requires a tracking number. The compiler enforces it. You cannot construct a `Shipped` without providing the tracking number. The type *means* something.

---

A Draft order can be submitted. A Submitted order can be paid. But can a Cancelled order be shipped? Can a Draft be shipped directly without payment? The states are valid individually—the question is which paths between them are allowed.

Traditional code handles this with guard clauses:

```csharp
public void Ship(Order order, TrackingNumber tracking) {
    if (order.Status != "paid")
        throw new InvalidOperationException("Can only ship paid orders");
    // ... shipping logic
}
```

The same problem as before: the guard is a runtime check, easily forgotten, tested only if someone writes a test for that path. The type system doesn't help.

In Hindsight, methods attach to specific variants. The type signature *is* the guard:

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

### Sidebar: The Value Arrives Valid

This is perhaps the most practical benefit of type-level validation: **function bodies become simpler.**

Consider traditional defensive programming:

```
fn calculateDiscount(price: number, percentage: number): number {
    if (price < 0) throw new Error("price must be positive");
    if (percentage < 0 || percentage > 100) throw new Error("invalid percentage");
    // ... finally, the actual logic
    return price * (1 - percentage / 100);
}
```

Every function that deals with prices repeats the price validation. Every function that deals with percentages repeats the percentage validation. The validation logic is scattered, duplicated, and easy to forget.

Now consider:

```hindsight
named Price = f64 where . >= 0;
named Percentage = f64 where 0.0..=100.0;

fn calculateDiscount(price: Price, percentage: Percentage) -> Price {
    Price(price.value * (1 - percentage.value / 100))
}
```

No validation in the function body. The function just does the calculation. The values arrive already proven valid.

This is the Domain-Driven Design insight about value objects taken to its logical conclusion. When the type encodes the constraint, the constraint is checked once—at construction—and then *trusted everywhere the value travels*.

The business logic becomes visible. The defensive checks disappear. Not because validation stopped happening, but because it moved to the boundary where data enters the system. Inside the system, types carry proof.

---

### Sidebar: Parse, Don't Validate

This pattern has a name in the functional programming community: "parse, don't validate."

The phrase comes from Alexis King's influential 2019 blog post, though the idea predates it. The insight: validation that returns a boolean (`isValid(x)`) is weaker than parsing that returns a new type (`parse(x) -> T | Error`).

Why? Because validation doesn't change the type. After `if (isValidEmail(s))`, the variable `s` is still a `String`. The compiler doesn't know it's been checked. Every function that receives it must either trust the caller or validate again.

Parsing changes the type. `Email.parse(s)` returns `Email | ParseError`. If you have an `Email`, the parsing already happened. The type carries proof of validity.

Hindsight's `where` clauses are this idea made syntax. Instead of:

```
fn validateEmail(s: String) -> bool
fn sendEmail(to: String) { /* hope it's valid */ }
```

You write:

```hindsight
named Email = String where .contains("@") && .length <= 254;
fn sendEmail(to: Email) { /* guaranteed valid */ }
```

The construction *is* the parsing. The type *is* the proof.

---

[← Sum Types](04_03-sum-types.md) | [Next: Spread & Primitives →](04_05-spread-primitives.md)
