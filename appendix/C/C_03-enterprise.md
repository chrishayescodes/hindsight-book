# C.3 Enterprise Architecture Pain

Patterns that emerged from distributed systems complexity.

| Pattern | Pain It "Solves" | Why It Exists |
|---------|------------------|---------------|
| Microservices | Monolith hard to change | No clear module boundaries |
| Event Sourcing | State hard to debug | Mutable state default |
| CQRS | Reads/writes differ | Single model forced by ORM |
| Circuit Breaker | Network calls fail | No built-in resilience |
| Saga | Distributed transactions | No built-in compensation |

---

## Microservices: Solving the Wrong Problem?

Microservices emerged because large monoliths became hard to change. Teams couldn't deploy independently. Changes in one area broke another. The codebase became a big ball of mud.

The solution: split the monolith into separate services with network boundaries.

The observation: if the monolith had enforced module boundaries—if coupling between modules was prevented by the language—would microservices be necessary?

Microservices impose network boundaries because code boundaries weren't enough. The network forces separation that discipline failed to maintain.

This isn't an argument against microservices—they solve real organizational and scaling problems. It's an observation that some microservices exist because monolith modularity failed.

---

## Event Sourcing: Making State Visible

Event sourcing stores events instead of current state. Instead of "balance = $100", it stores "deposited $50, deposited $75, withdrew $25."

Why? Because mutable state is hard to debug. "How did the balance become negative?" With mutable state, you don't know—the evidence is gone. With events, you replay and see exactly what happened.

Event sourcing makes state changes explicit. It's a pattern that compensates for mutable state being the default.

Languages that default to immutability make state changes naturally visible. The before and after are both available. Event sourcing becomes a choice rather than a necessity.

---

## CQRS: Different Shapes for Different Needs

Command Query Responsibility Segregation separates read models from write models. Writes go to one model, reads come from another.

Why? Because ORMs force a single model for both, and reads often need different shapes than writes. A write might accept `{ userId, productId, quantity }`. A read might need `{ orderNumber, customerName, productName, quantity, totalPrice }`.

The ORM makes one model. The application needs two. CQRS is the workaround.

If data access weren't forced through object mapping—if the language had better support for transforming shapes—CQRS might be less common.

---

## Circuit Breaker: Expecting Failure

The circuit breaker pattern prevents cascading failures. When a service fails repeatedly, stop calling it for a while. Let it recover.

This pattern exists because network calls can fail and languages don't make failure handling first-class. Without circuit breakers, one failing service takes down everything that depends on it.

If the type system required handling network failures—if `call(service)` returned `Response | Timeout | ConnectionError`—circuit breakers might be built into the call pattern rather than wrapped around it.

---

## Saga: Compensation Without Transactions

Distributed transactions are hard. The saga pattern replaces them with compensation—if step 3 fails, undo steps 1 and 2.

This exists because databases provide transactions but distributed systems don't. The saga pattern manually implements what databases do automatically.

If the language had built-in support for compensation—explicit rollback actions attached to operations—sagas might be less ad-hoc.

---

## The Enterprise Architecture Tax

These patterns represent significant complexity. Teams need architects who understand them, developers who implement them correctly, operations who run them reliably.

Each pattern is a solution to a real problem. Together, they form a tax on enterprise development—overhead that might be reduced with better language and platform support.

---

[← Practices & Boilerplate](C_02-practices-boilerplate.md) | [Next: Configuration & Testing →](C_04-config-testing.md)
