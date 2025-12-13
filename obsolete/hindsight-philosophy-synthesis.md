# Hindsight: Philosophy Synthesis

**Date:** December 2025  
**Status:** Design Document  
**Source:** Collaborative design session

---

## The Name

Hindsight works on multiple levels:

| Level | Meaning |
|-------|---------|
| Language design | 50 years of mistakes, learned from |
| Error handling | Full payload captured, always know what happened |
| Schema drift | See exactly what changed, when |
| Debugging | Reproduce anything, no log archaeology |
| State machines | Full history of transitions, not just current state |
| Event sourcing | Every fact preserved, reconstruct any moment |

The philosophy isn't just "learn from history." It's "never lose history."

---

## Core Principle: Boundaries Force Failure Planning

Five words. Entire philosophy.

```
Internal code:   Types eliminate errors
Boundary code:   Types surface errors
```

Inside your domain, strong types make invalid states unrepresentable. You don't handle errors because errors can't exist.

At boundaries, strong types make failure states explicit. You must handle errors because the type demands it.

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
│   File: T | IoError                                                 │
│                                                                     │
│                         TRUST: NONE                                 │
└─────────────────────────────────────────────────────────────────────┘
```

### Failure Is Not Exceptional

Exceptions treat failure as exceptional. But at boundaries, failure is normal:

| Boundary | Failure Rate | Reality |
|----------|--------------|---------|
| HTTP to external API | 0.1% - 5% | Networks fail. APIs have outages. |
| Database query | 0.01% - 1% | Connections drop. Deadlocks happen. |
| Message queue | 0.1% - 2% | Brokers restart. Queues fill. |
| File system | 0.001% - 0.1% | Disks fill. Permissions change. |

If 1 in 100 HTTP calls fails, that's not exceptional. That's expected. The type should say so.

---

## Types as State Machines

### The OOP Lie

OOP says: "An object has identity and state. State changes over time."

```java
class Order {
    Customer customer;
    List<Item> items;
    Instant submittedAt;        // null until submitted
    PaymentIntent paymentIntent; // null until payment starts
    Payment payment;            // null until paid  
    Shipment shipment;          // null until shipped
    OrderStatus status;         // tells you which nulls are "valid"
}
```

This models an Order as a single thing that changes. But that's wrong. At each stage you're working with different data:

| Stage | What You Actually Have |
|-------|----------------------|
| Draft | customer, items |
| Submitted | customer, items, timestamp |
| Awaiting Payment | customer, items, timestamp, payment intent |
| Paid | customer, items, timestamp, payment (intent is gone) |
| Shipped | customer, items, timestamp, payment, shipment, tracking |

The payment intent *disappears* when payment completes. OOP can't express "this field no longer exists." It can only null it.

### The Desk Insight

There is no process where every state of an object is exactly the same.

Think of a desk. At any moment, you're working with some grouping of things:

- Writing: laptop, coffee, notes
- Meeting: laptop, camera, headphones  
- Packaging: tape, scissors, labels

These aren't "desk states." They're different compositions of objects for different activities.

### Hindsight's Model

```hindsight
type Order = 
    | Draft { customer: Customer, items: List<LineItem> }
    | Submitted { customer: Customer, items: List<LineItem>, submittedAt: Instant }
    | Paid { customer: Customer, items: List<LineItem>, submittedAt: Instant, payment: Payment }
    | Shipped { customer: Customer, items: List<LineItem>, submittedAt: Instant, payment: Payment, shipment: Shipment }
```

Each state is exactly what you're working with. No more. No less. Transitioning means constructing a new grouping:

```hindsight
fn (draft: Draft) submit() -> Submitted {
    Submitted { 
        ..draft,
        submittedAt: Instant.now(),
    }
}
```

The type system enforces:
- You can only submit a `Draft` order
- `Submitted` has exactly these fields
- Pattern matching handles all stages

No defensive programming. No null checks. No status enums. The shape IS the state.

---

## Spread Operator: The Universal Mechanism

Spread is a simple mechanism: **name matches + type matches → assign.**

It's useful for many things without being specialized for any of them.

### Same-Type Updates

```hindsight
let updated = { ..order, status: "shipped" };
```

### Projections

```hindsight
type User = { id: UserId, email: Email, name: String, passwordHash: String }
type PublicUser = { id: UserId, email: Email, name: String }

fn (u: User) toPublic() -> PublicUser {
    PublicUser { ..u }  // Spread matches 3 of 4 fields
}
```

### Boundary Mapping

```hindsight
type ViewModel = { id: String, firstName: String, lastName: String }
type User = { id: UserId, firstName: String, lastName: String }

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

One mechanism. The compiler checks completeness. Errors show exactly what matched and what's missing.

---

## Construction as Validation

Validation doesn't happen inside functions. It happens at type construction.

```hindsight
// BOUNDARY: Raw input → Valid types
fn apiEndpoint(json: RawJson) -> Result<Response, Error> {
    let order = Order {
        id: OrderId(json.get("orderId")) ?? give Err("invalid order id"),
        qty: Quantity(json.get("qty")) ?? give Err("invalid quantity"),
        email: Email(json.get("email")) ?? give Err("invalid email"),
    };
    
    Ok(processOrder(order))
}

// DOMAIN: Only valid types exist here
fn processOrder(order: Order) -> Response {
    // No validation needed. Types guarantee validity.
    // Just logic.
}
```

**The boundary validates. The domain trusts.**

### Parameterized Constraints

Some validation needs external context:

```hindsight
type User = {
    username: String,
} where (isUsernameAvailable: (String) => bool) {
    username.length() >= 3,
    isUsernameAvailable(username),
}

// Production — checks database
let user = User { username: "alice" } where (db.isUsernameAvailable);

// Test — always passes
let user = User { username: "test" } where ((_) => true);
```

The type defines what validation it needs. The caller provides how to do it.

---

## DSLs: Protocols, Not Vendors

DSLs are for protocols with fundamentally different syntax. Not for every API.

| DSL | Protocol | Why It Needs Syntax |
|-----|----------|---------------------|
| `http` | REST/HTTP | Verbs, headers, paths |
| `sql` | SQL | SELECT, JOIN, WHERE |
| `grpc` | gRPC/Protobuf | Streaming, services |
| `graphql` | GraphQL | Query language |
| `amqp` | RabbitMQ | Exchanges, routing |
| `redis` | Redis | Commands, data structures |

Stripe and Twilio are both just HTTP. No special DSL needed.

### Schema Import Generates Types

```hindsight
// Schema sources — generate types
schema stripe from "https://api.stripe.com/openapi/spec.json";
schema db from postgres connection ENV.DATABASE_URL;

// Types exist automatically
// stripe.Customer, stripe.PaymentIntent, db.orders, etc.
```

### Protocol DSLs Use Those Types

```hindsight
let customer: stripe.Customer | HttpError | MappingError = http {
    GET "https://api.stripe.com/v1/customers/{id}"
    headers: { Authorization: "Bearer {key}" }
    expect: stripe.Customer
};
```

Schema import is separate from protocol DSL. Don't multiply DSLs for every vendor.

---

## Honest Boundaries

### SQL: Honest Boundary

```hindsight
let orders = sql {
    SELECT id, customer_id, total FROM orders WHERE status = 'pending'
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

Three possibilities:

| Result | What Happened |
|--------|---------------|
| `stripe.Customer` | Response matched expected schema |
| `HttpError` | Network failure, 4xx, 5xx |
| `MappingError` | Got 200, but payload didn't match schema |

### MappingError Is The Key

```hindsight
type MappingError = {
    expected: TypeSchema,
    received: String,          // Raw response body — FULL, not truncated
    path: String?,             // Where it diverged
    details: String,
}
```

When the API changes:

```hindsight
MappingError {
    expected: stripe.Customer,
    received: '{"id": "cus_123", "metadata": {"tier": 1}}',
    path: "metadata.tier",
    details: "Expected String, got Number",
}
```

You see exactly what they sent. Everything you need. Always. Structured. Queryable.

---

## Errors Are Data, Not Logs

### The Logging Lie

```typescript
try {
    const customer = await stripe.customers.retrieve(id);
} catch (e) {
    logger.error("Failed to get customer", { error: e });
    // Hope someone reads the logs
    // Hope you can find it among millions of lines
    // Hope it wasn't truncated
}
```

### Hindsight: Errors Are Structured

```hindsight
match result {
    Customer c => process(c),
    
    MappingError e => {
        // e.received is the ACTUAL payload
        // e.path is WHERE it broke
        // This is data, not a log message
        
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

The type system IS the observability system.

---

## Documents Over Tables

The relational model and OOP share the same lie — decomposing things that belong together.

### Relational Decomposition

```sql
CREATE TABLE loan_applications (...);
CREATE TABLE application_documents (...);
CREATE TABLE application_reviews (...);
CREATE TABLE credit_reports (...);
```

To get "the loan application" you join five tables. But which joins are valid depends on status. You've spread the grouping across tables, then reconstruct in code.

### Document Intuition

```hindsight
type LoanApplication = 
    | Started { applicant: Applicant, application: Application }
    | DocumentsUploaded { applicant: Applicant, application: Application, documents: List<Document> }
    | CreditChecked { applicant: Applicant, application: Application, documents: List<Document>, creditReport: CreditReport }
    | Approved { applicant: Applicant, application: Application, loanOffer: LoanOffer }
```

One type. Each state has exactly what belongs together. The shape IS the state.

### References vs Snapshots

Not everything should be embedded:

```hindsight
type Invoice = {
    customerId: CustomerId,              // Reference — lives elsewhere
    billingAddressSnapshot: Address,     // Snapshot — captured at creation
    lineItems: List<LineItem>,           // Embedded — belongs here
}
```

| Pattern | When |
|---------|------|
| Reference | Entity has independent lifecycle |
| Snapshot | Need point-in-time value |
| Embedded | Belongs to this aggregate |

No ORM magic. Explicit choices. Type tells the story.

---

## Messages and Protocol

Everything is messages:

| Layer | "Message" |
|-------|-----------|
| HTTP | Request/Response |
| Actors | Mailbox message |
| Event sourcing | Event |
| Message queue | Command/Event |
| Database | Transaction |
| WebSocket | Frame |

The web won because HTTP is simple: here's a message, here's a response.

### Serialization Built-In

Hindsight's constraints enable trivial serialization:

| Problem | Cause | Hindsight |
|---------|-------|-----------|
| Polymorphic deserialization | Inheritance | No inheritance — unions are tagged |
| Circular references | Mutable graphs | Immutable by default |
| Null vs missing | Multiple absence types | Single `None` |

Everything except functions and external resources is serializable by default.

### Actor State Is Just Types

```hindsight
actor OrderActor(id: OrderId) {
    state: Order,  // Union type — runtime knows how to persist
    
    fn receive(msg: OrderMessage) {
        state = match (state, msg) {
            (Draft d, Submit) => Submitted { ..d, submittedAt: Instant.now() },
            (Submitted s, Pay p) => Paid { ..s, payment: p.payment },
            // ...
        };
        // State automatically persisted
    }
}
```

No `[Serializable]`. No protobuf. The type definition IS the schema.

---

## Async as State, Not Syntax

Current languages treat async as a function property:

```typescript
async function processOrder(order: Order) {
    const payment = await chargeCard(order);  // suspend
    const shipment = await createShipment(order);  // suspend
    return { payment, shipment };
}
```

The runtime holds execution context. Process dies, you lose everything.

### Hindsight: Async as State Machine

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

The "waiting" isn't a suspended function. It's being in a state that responds to events. Workflows survive restarts.

---

## Summary

| Concept | Hindsight Approach |
|---------|-------------------|
| State | Union types — shape IS state |
| Transitions | Construction — validated, explicit |
| Mapping | Spread — name + type match |
| Boundaries | Typed failures — must handle |
| Errors | Data — full context, queryable |
| Persistence | Built-in — types are serializable |
| Async | State machines — not suspended functions |
| External APIs | Schema import + honest return types |
| Observability | Error types — not log archaeology |

Everything serves one principle: **Boundaries force you to plan for failure.**

Inside: certainty through types.  
Outside: honesty about uncertainty.

---

## Design Implications

1. **Lead with boundaries** — The spec should explain the trust gradient early
2. **Show the Order example** — State machines are more compelling than arithmetic
3. **Schema import is first-class** — Types flow from external sources
4. **MappingError is critical** — Full payload, path, details
5. **Serialization is structural** — No ceremony, types are schemas
6. **DSLs are protocols** — HTTP, SQL, gRPC — not vendors
7. **Logs are audit trails** — Not debugging tools

---

**Hindsight: Because we know better now. And we'll always know what happened.**
