# Hindsight: Philosophy Synthesis

**Date:** December 2025  
**Status:** Design Document  
**Source:** Collaborative design session

---

## The Name

Hindsight works on multiple levels:

| Level | Meaning |
|-------|---------|
| Language design | 50 years of language mistakes, learned from |
| Type system | Constraints that prevent the errors we've seen before |
| Error handling | Full payload captured, always know what happened |
| Schema drift | See exactly what changed, when |
| Debugging | Reproduce anything, no log archaeology |
| State machines | Full history of transitions, not just current state |

The philosophy isn't just "learn from history." It's "never lose history."

---

## Part 1: Language Hindsight

### What Other Languages Got Wrong

Every "best practice" is a workaround for language failure:

| Best Practice | Actually Means | Root Cause |
|---------------|----------------|------------|
| "Prefer composition over inheritance" | Don't use inheritance | Inheritance was a mistake |
| "Program to interfaces" | Don't depend on concrete types | Nominal typing too rigid |
| "Dependency Injection" | Don't hardcode dependencies | No language support for wiring |
| "Fail fast" | Check early, crash early | No types to prevent bad states |
| "Make illegal states unrepresentable" | Types should prevent bugs | Most languages allow too much |

Every framework patches a language hole:

| Framework | Exists Because |
|-----------|----------------|
| React/Vue/Angular | No declarative UI in browser |
| Redux/MobX | Mutable state + no clear boundaries |
| Hibernate/EF | Object-relational impedance mismatch |
| AutoMapper | No language support for mapping |
| Lombok | Languages create busywork |

Every tool compensates for missing compiler information:

| Tool | The Real Problem |
|------|------------------|
| Linters | Bad code should be compile error |
| Type Checkers (mypy, TypeScript) | Types should be required |
| Formatters | One true style, enforced |
| Documentation Generators | Types ARE documentation |

**Hindsight's approach:** If a pattern is common, it should be a feature. If a tool is required, the language failed.

### Constraints as Features

Hindsight's constraints aren't arbitrary restrictions. Each one enables something:

| Constraint | What It Enables |
|------------|-----------------|
| No inheritance | Unions work cleanly, serialization is trivial |
| Immutable by default | State machines are explicit, no hidden mutation |
| No null | `T \| None` forces handling, pattern matching works |
| No exceptions | Failures in types, boundaries are honest |
| Construction validation | Domain types are always valid |
| Union types | State is shape, not a status field + nulls |

These constraints compound. Because there's no inheritance, unions are simple. Because unions are simple, state machines are natural. Because state machines are natural, serialization is trivial. Because serialization is trivial, actors work.

**The constraints chosen for one reason enable features for other reasons.**

---

## Part 2: Type Validation as Logic

### The Core Insight

Most imperative logic compensates for weak types.

```typescript
// Traditional: logic everywhere
function submitOrder(order: Order) {
  if (order.status !== 'draft') throw new Error("Can only submit drafts");
  if (order.items.length === 0) throw new Error("Order must have items");
  if (!order.customerId) throw new Error("Order must have customer");
  // 20 more checks...
  order.status = 'submitted';
  return order;
}
```

```hindsight
// Hindsight: types are the logic
type Order = 
    | Draft { customer: Customer, items: List<LineItem> }
    | Submitted { customer: Customer, items: List<LineItem>, submittedAt: Instant }

fn (draft: Draft) submit() -> Submitted {
    Submitted { ..draft, submittedAt: Instant.now() }
}
```

The function signature IS the validation. You can't call `submit()` on a non-Draft. You can't have an order without items. The "logic" is just: construct the next state.

### The State Machine Mantra

**There is no process where every state of an object is exactly the same.**

Think of a desk. At any moment, you're working with different things:

- Writing: laptop, coffee, notes
- Meeting: laptop, camera, headphones  
- Packaging: tape, scissors, labels

These aren't "desk states." They're different compositions for different activities.

OOP forces this:

```java
class Desk {
    Laptop laptop;           // sometimes
    Coffee coffee;           // sometimes
    Notes notes;             // sometimes
    Camera camera;           // sometimes
    Headphones headphones;   // sometimes
    DeskActivity activity;   // which nulls are valid?
}
```

Hindsight models reality:

```hindsight
type DeskActivity = 
    | Writing { laptop: Laptop, coffee: Coffee, notes: Notes }
    | Meeting { laptop: Laptop, camera: Camera, headphones: Headphones }
    | Packaging { tape: Tape, scissors: Scissors, labels: Labels }
```

Each state is exactly what you're working with. No more. No less.

### OOP's Fundamental Lie

OOP says objects have identity and state that changes over time. But look at what actually happens:

| Stage | What You Actually Have |
|-------|----------------------|
| Draft | customer, items |
| Submitted | customer, items, timestamp |
| Awaiting Payment | customer, items, timestamp, payment intent |
| Paid | customer, items, timestamp, payment (intent is GONE) |
| Shipped | customer, items, timestamp, payment, shipment |

The payment intent *disappears* when payment completes. It's not nulled out — it's not part of the picture anymore. OOP can't express "this field no longer exists."

Hindsight can:

```hindsight
type Order = 
    | Draft { customer: Customer, items: List<LineItem> }
    | AwaitingPayment { customer: Customer, items: List<LineItem>, submittedAt: Instant, paymentIntent: PaymentIntent }
    | Paid { customer: Customer, items: List<LineItem>, submittedAt: Instant, payment: Payment }
```

The shape IS the state. Transitions construct new shapes.

---

## Part 3: Spread as Universal Mechanism

Spread is simple: **name matches + type matches → assign.**

It's not specialized for any use case. It just works for many.

### Same-Type Updates

```hindsight
let updated = { ..order, status: "shipped" };
```

### Projections

```hindsight
type User = { id: UserId, email: Email, name: String, passwordHash: String }
type PublicUser = { id: UserId, email: Email, name: String }

fn (u: User) toPublic() -> PublicUser {
    PublicUser { ..u }  // Matches 3 of 4 fields
}
```

### Boundary Mapping

```hindsight
fn (vm: ViewModel) toUser() -> User | ValidationError {
    User {
        ..vm,                    // firstName, lastName match
        id: UserId(vm.id),       // Explicit conversion
    }
}
```

### State Transitions

```hindsight
fn (draft: Draft) submit() -> Submitted {
    Submitted { ..draft, submittedAt: Instant.now() }
}
```

### Cross-Bounded-Context Mapping

```hindsight
// Order domain → Fulfillment domain
fn (order: Paid) toShipment() -> Pending {
    Pending {
        orderId: order.id,
        items: order.items |> map(i => ShipmentItem { ..i }),
        destination: order.shippingAddress,
    }
}
```

One mechanism. Compiler checks completeness. Errors show what matched and what's missing.

**This replaces AutoMapper entirely.** Compile-time checked. Visible in code. No magic config.

---

## Part 4: Construction as Validation

Validation happens at type construction, not inside functions.

```hindsight
// BOUNDARY: Raw input → Valid types
fn apiEndpoint(json: RawJson) -> Result<Response, Error> {
    let order = Order {
        id: OrderId(json.get("orderId")) ?? give Err("invalid order id"),
        qty: Quantity(json.get("qty")) ?? give Err("invalid quantity"),
    };
    
    Ok(processOrder(order))
}

// DOMAIN: Only valid types exist
fn processOrder(order: Order) -> Response {
    // No validation. Types guarantee validity.
}
```

**The boundary validates. The domain trusts.**

### Parameterized Constraints (DI for Validation)

Some validation needs external context:

```hindsight
type User = {
    username: String,
} where (isUsernameAvailable: (String) => bool) {
    username.length() >= 3,
    isUsernameAvailable(username),
}

// Production
let user = User { username: "alice" } where (db.isUsernameAvailable);

// Test
let user = User { username: "test" } where ((_) => true);
```

The type defines what validation it needs. The caller provides how.

---

## Part 5: Documents Over Tables

### The Relational Lie

Relational databases and OOP share the same mistake — decomposing things that belong together.

```sql
CREATE TABLE loan_applications (...);
CREATE TABLE application_documents (...);
CREATE TABLE application_reviews (...);
CREATE TABLE credit_reports (...);
```

To get "the loan application" you join five tables. But which joins are valid depends on status. You've spread the grouping across tables, then reconstruct in code, then check which pieces are valid.

### Why Document Databases Appeal

```hindsight
type LoanApplication = 
    | Started { applicant: Applicant, application: Application }
    | DocumentsUploaded { applicant: Applicant, application: Application, documents: List<Document> }
    | CreditChecked { applicant: Applicant, application: Application, documents: List<Document>, creditReport: CreditReport }
    | Approved { applicant: Applicant, application: Application, loanOffer: LoanOffer }
```

One read. Everything you need. The shape IS the state.

The gut feeling is right: certain data belongs together, not across tables.

### References vs Snapshots vs Embedded

Not everything should be embedded. The type should be explicit:

```hindsight
type Invoice = {
    customerId: CustomerId,              // Reference — lives elsewhere
    billingAddressSnapshot: Address,     // Snapshot — point-in-time
    lineItems: List<LineItem>,           // Embedded — belongs here
}
```

| Pattern | When |
|---------|------|
| Reference | Entity has independent lifecycle |
| Snapshot | Need point-in-time value (legal, audit) |
| Embedded | Belongs to this aggregate |

There's no reason to keep copying a customer's billing address to every invoice. But you DO need to capture what address was on the invoice when it was created.

---

## Part 6: DSLs — Protocols, Not Vendors

### The Mistake

Building a DSL for every API:

```hindsight
// WRONG — DSL per vendor
stripe { GET /v1/customers/{id} }
twilio { POST /Messages }
sendgrid { POST /mail/send }
```

### The Reality

Stripe, Twilio, and SendGrid are all just HTTP:

```hindsight
// RIGHT — protocol DSLs
http { GET "https://api.stripe.com/v1/customers/{id}" }
http { POST "https://api.twilio.com/Messages" }
```

DSLs are for protocols with fundamentally different syntax:

| DSL | Protocol | Why It Needs Syntax |
|-----|----------|---------------------|
| `http` | REST/HTTP | Verbs, headers, paths |
| `sql` | SQL | SELECT, JOIN, WHERE — different language |
| `grpc` | gRPC | Streaming, service methods |
| `graphql` | GraphQL | Query language |
| `amqp` | RabbitMQ | Exchanges, routing keys |
| `redis` | Redis | Commands, data structures |

### Schema Import Is Separate

```hindsight
// Schema sources — generate types at compile time
schema stripe from "https://api.stripe.com/openapi/spec.json";
schema db from postgres connection ENV.DATABASE_URL;

// Types exist: stripe.Customer, stripe.PaymentIntent, db.orders, etc.

// Protocol DSL uses those types
let customer = http {
    GET "https://api.stripe.com/v1/customers/{id}"
    expect: stripe.Customer
};
```

**Schema import generates types. Protocol DSLs handle communication.** Two separate concerns.

### SQL Schema → Types → Queries

```hindsight
schema db from postgres connection ENV.DATABASE_URL;

// db.orders is now a type matching the table schema

let pending = sql {
    SELECT * FROM orders WHERE status = 'pending'
};  // List<db.orders>

// Schema changes in DB → compile error in Hindsight
```

No ORM. No runtime surprises. Schema drift is a compile error.

---

## Part 7: Boundaries Force Failure Planning

**Five words. Entire philosophy.**

### The Trust Gradient

```
┌─────────────────────────────────────────────────────────────────────┐
│                         YOUR CODE                                   │
│                                                                     │
│   Types enforced. Construction validated. Transitions explicit.     │
│   If it compiles, the domain logic is correct.                      │
│                                                                     │
│                         TRUST: COMPLETE                             │
└─────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         BOUNDARIES                                  │
│                                                                     │
│   HTTP: T | HttpError | MappingError                                │
│   SQL:  T | QueryError                                              │
│   Queue: T | DeliveryError                                          │
│                                                                     │
│                         TRUST: NONE                                 │
└─────────────────────────────────────────────────────────────────────┘
```

Internal code: types eliminate errors.  
Boundary code: types surface errors.

### SQL: Honest Boundary

```hindsight
let orders = sql {
    SELECT id, customer_id, total FROM orders
};
// Type: List<{ id: uuid, customer_id: uuid, total: decimal }>
// Guaranteed — schema enforced by database
```

### HTTP: Dishonest Boundary

```hindsight
let result = http {
    GET "https://api.stripe.com/v1/customers/{id}"
    expect: stripe.Customer
};
// Type: stripe.Customer | HttpError | MappingError
```

External APIs lie. The type system reflects that:

| Result | What Happened |
|--------|---------------|
| `stripe.Customer` | Response matched expected schema |
| `HttpError` | Network failure, 4xx, 5xx |
| `MappingError` | Got 200, but payload didn't match |

### MappingError: True Hindsight

```hindsight
type MappingError = {
    expected: TypeSchema,
    received: String,          // Raw response — FULL, not truncated
    path: String?,             // Where it diverged
    details: String,
}
```

When production breaks at 3am:

```hindsight
MappingError {
    expected: stripe.Customer,
    received: '{"id": "cus_123", "metadata": {"tier": 1}}',
    path: "metadata.tier",
    details: "Expected String, got Number",
}
```

Everything you need. Always. Structured. Reproducible.

**This is WAY more valuable than slurping through HTTP logs for "hidden" errors.**

---

## Part 8: Errors Are Data, Not Logs

### The Logging Lie

```typescript
try {
    const customer = await stripe.customers.retrieve(id);
} catch (e) {
    logger.error("Failed to get customer", { error: e });
    // Hope someone reads the logs
    // Hope it wasn't truncated
    // Hope you can find it
}
```

### Hindsight: Errors Are Queryable

```hindsight
match result {
    Customer c => process(c),
    
    MappingError e => {
        // e.received is the ACTUAL payload
        // e.path is WHERE it broke
        metrics.increment("stripe.schema_drift", { path: e.path });
        alerts.send("Stripe API changed: {e.path}");
    },
    
    HttpError e => {
        metrics.increment("stripe.http_error", { status: e.status });
    },
}
```

| Old Way (Logs) | New Way (Typed Errors) |
|----------------|------------------------|
| "Something failed" | Exactly what failed |
| Grep through logs | Pattern match in code |
| Truncated payloads | Full payload in `received` |
| Post-mortem reconstruction | Immediate reproduction |

**The type system IS the observability system.**

Logging becomes audit trails, not debugging tools.

---

## Part 9: Messages and Serialization

### Everything Is Messages

| Layer | "Message" |
|-------|-----------|
| HTTP | Request/Response |
| Actors | Mailbox message |
| Events | Fact that happened |
| Queue | Command/Event |
| Database | Transaction |

The web won because HTTP is simple: here's a message, here's a response. Protocol is the glue.

### Serialization Built-In

Hindsight's constraints make serialization trivial:

| Problem in Other Languages | Hindsight's Constraint |
|---------------------------|------------------------|
| Polymorphic deserialization | No inheritance — unions are tagged |
| Circular references | Immutable by default |
| Private field access | Structural types, no hiding |
| Null vs missing vs undefined | Single `None` |

Everything except functions and external resources is serializable by default. No `[Serializable]`. No protobuf definitions. The type IS the schema.

### Boundary-Specific Serialization

Internal serialization (actor state, events) can use Hindsight's format.

External boundaries use their own formats — and that's fine:

```hindsight
// SQL has its types
// Stripe has its JSON
// RabbitMQ has its format
// Redis has its protocol

// DSLs handle translation
// Types flow through all of it
```

Don't reinvent the wheel. People's data is in SQL Server. Stripe is REST. RabbitMQ has its own serialization. The DSL should know each boundary's reality.

---

## Part 10: Async as State, Not Syntax

### The Problem With async/await

```typescript
async function processOrder(order: Order) {
    const payment = await chargeCard(order);  // suspend
    const shipment = await createShipment(order);  // suspend
    return { payment, shipment };
}
```

Runtime holds execution context. Process dies, you lose everything.

### Async as State Machine

```hindsight
type OrderProcess = 
    | Received { order: Order }
    | AwaitingPayment { order: Order, paymentIntentId: PaymentIntentId }
    | PaymentComplete { order: Order, payment: Payment }
    | Complete { order: Order, payment: Payment, shipment: Shipment }

fn (r: Received) initiatePayment() -> AwaitingPayment {
    let intent = paymentService.createIntent(r.order);
    AwaitingPayment { ..r, paymentIntentId: intent.id }
    // Function returns. State persisted. Process can die.
}

fn (a: AwaitingPayment, event: PaymentSucceeded) -> PaymentComplete {
    PaymentComplete { order: a.order, payment: event.payment }
}
```

"Waiting" isn't a suspended function. It's being in a state that responds to events. Workflows survive restarts.

### Actor Systems

Orleans and Akka have built-in serialization. Why not a language?

```hindsight
actor OrderActor(id: OrderId) {
    state: Order,  // Union type — runtime knows how to persist
    
    fn receive(msg: OrderMessage) {
        state = match (state, msg) {
            (Draft d, Submit) => Submitted { ..d, submittedAt: Instant.now() },
            (Submitted s, Pay p) => Paid { ..s, payment: p.payment },
        };
        // State automatically persisted
    }
}
```

The constraints enable this: no inheritance, unions are tagged, immutable by default, everything serializable.

---

## Summary: Two Kinds of Hindsight

### Language Hindsight

Learn from 50 years of mistakes:

| Mistake | Hindsight's Response |
|---------|---------------------|
| Null pointers | `T \| None`, exhaustive matching |
| Inheritance hierarchies | Composition, union types |
| Hidden exceptions | Errors in return types |
| Mutable-by-default | Immutable-by-default |
| Weak typing | Construction validation |
| Ceremony (boilerplate) | Named types, spread, inference |
| ORM impedance mismatch | Schema-generated types, spread mapping |
| Framework churn | Features in language, not libraries |

### Runtime Hindsight

Always know what happened:

| Situation | What You Have |
|-----------|---------------|
| API returns unexpected data | `MappingError` with full payload |
| State machine transition | Previous state, event, new state |
| Production failure | Typed error, reproducible |
| Schema drift | Exact field that changed |
| Debugging | Error is data, not log archaeology |

---

## The Unified Philosophy

```
Language constraints     →  Enable features
    ↓
Construction validation  →  Domain types always valid
    ↓
Union types             →  State is shape
    ↓
Spread operator         →  Mapping is trivial  
    ↓
Serialization built-in  →  Actors/events work
    ↓
Boundary types          →  Failures are explicit
    ↓
MappingError            →  Always know what happened
```

Each layer builds on the previous. The constraints chosen for one reason enable features for other reasons.

**Hindsight: Learn from history. Never lose history.**

---

## Tagline

**Boundaries force you to plan for failure.**

Inside: certainty through types.  
Outside: honesty about uncertainty.  
Always: the ability to understand what happened.
