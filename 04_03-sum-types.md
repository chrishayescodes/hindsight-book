# Chapter 4: Type System

## 4.5 Sum Types (Discriminated Unions)

---

### The Core Insight

Types are not data buckets. They are representations of states.

Once this clicks, everything else follows:

- **Validation at the type level makes sense** — if a type represents a specific state, construction must prove you're actually in that state
- **Union types model processes** — a process isn't one object with nullable fields and a status enum; it's a set of distinct shapes, each representing a different state
- **Spread enables transitions** — moving from one state to another means constructing a new shape, carrying forward what's still relevant
- **OOP's approach is backwards** — modeling an entire process lifecycle in one class with optional fields for every possible state conflates "might be here" with "is here"

The shift is from asking "what fields might this object have?" to asking "what shape is this value right now?"

When you see a `Draft`, you know exactly what's there. When you see a `Shipped`, you know exactly what's there—and it's *different* from what's in a `Draft`. The type doesn't describe what *could* be; it describes what *is*.

---

### Sidebar: "Make Illegal States Unrepresentable"

This insight has a name. Yaron Minsky, in a 2010 guest lecture at Harvard, coined the phrase: **"Make illegal states unrepresentable."**

The idea is deceptively simple: model your data so that nonsensical values can't be expressed. If an order can't be shipped without a tracking number, don't model it as "status = shipped, tracking = maybe null." Model it as a `Shipped` variant that *contains* the tracking number. The invalid state—shipped but no tracking—literally can't be constructed.

But the history goes deeper. Robin Milner developed ML at the University of Edinburgh in the 1970s as the "Meta Language" for the LCF theorem prover. The entire point of LCF's design was that theorems were an abstract type—you could only construct a value of type `theorem` by applying valid inference rules to axioms or other theorems. Invalid proofs weren't just wrong; they were *unconstructable*.

ML's algebraic data types—what we now call sum types or discriminated unions—emerged from this context. They weren't invented for convenience. They were invented for correctness in a domain where correctness was non-negotiable.

Scott Wlaschin's "Domain Modeling Made Functional" (2018) brought these ideas to the enterprise development world, showing how F#'s type system could encode business rules directly.

The functional programming community has known this for fifty years. The insight is finally crossing over.

---

Sum types—also called discriminated unions, tagged unions, or algebraic data types—trace back to Tony Hoare's 1966 work on ALGOL and were made foundational by ML in 1973 at the University of Edinburgh. The ML family (which includes OCaml and F#) built pattern matching around them. Rust, Swift, and TypeScript have since adopted variants of this pattern.

The key insight from fifty years of use: **enums that carry data are fundamentally different from enums that don't**.

---

### Sidebar: The Status Field Graveyard

Every enterprise codebase has a graveyard of status fields.

```csharp
public class Order {
    public string Status { get; set; }  // "draft", "submitted", "paid", "shipped", "cancelled"
    public DateTime? SubmittedAt { get; set; }
    public DateTime? PaidAt { get; set; }
    public PaymentInfo? Payment { get; set; }
    public DateTime? ShippedAt { get; set; }
    public string? TrackingNumber { get; set; }
    public DateTime? CancelledAt { get; set; }
    public string? CancellationReason { get; set; }
}
```

This is familiar. This is everywhere. And this is the source of endless bugs.

What happens when `Status` is "shipped" but `TrackingNumber` is null? The data model permits it. The code has to defend against it. Somewhere, a developer wrote `if (order.Status == "shipped" && order.TrackingNumber != null)` and somewhere else, another developer forgot.

The pattern scales poorly. Each new status adds nullable fields. Each nullable field requires defensive checks everywhere it's accessed. The combinations multiply. The bugs multiply faster.

This isn't a tooling problem. Linters can't save you. Code review catches some of it. The fundamental issue is that the data model *permits invalid states*. The code must constantly guard against states the business logic says are impossible but the type system says are fine.

Functional programmers solved this decades ago. ML had it in 1973. Haskell refined it. The pattern has a name: **make invalid states unrepresentable**.

The insight: if a shipped order *must* have a tracking number, then the type for "shipped order" should *require* a tracking number. Not as a validation rule. Not as a comment. As structure.

---

The idea: model "one of these" with states, not status fields:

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

---

### Sidebar: The Desk Insight

There is no process where every state of an object is exactly the same.

Think of a desk. At any moment, you're working with some grouping of things:

- **Writing**: laptop, coffee, notes
- **Meeting**: laptop, camera, headphones
- **Packaging**: tape, scissors, labels

These aren't "desk states." They're different compositions for different activities. The desk isn't mutating—you're working with different sets of things.

Hindsight models reality:

```hindsight
type DeskActivity =
    | Writing { laptop: Laptop, coffee: Coffee, notes: Notes }
    | Meeting { laptop: Laptop, camera: Camera, headphones: Headphones }
    | Packaging { tape: Tape, scissors: Scissors, labels: Labels }
```

Each state is exactly what you're working with. No more. No less. No nulls. No "which fields are valid right now?" The shape *is* the activity.

---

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

[← Records](04_02-records.md) | [Next: State Machines →](04_04-state-machines.md)
