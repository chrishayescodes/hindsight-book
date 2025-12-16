# Chapter 10: Boundaries & DSLs

> *"A string is never just a string. HTML is DOM hierarchy. SQL is relational algebra. They're already compiled—just too late, at runtime."*

---

## 10.0 Boundaries Already Speak Different Languages

Every interesting program talks to something else. Databases. APIs. Browsers. File systems. And at every one of these boundaries, you're already using a domain-specific language—whether you acknowledge it or not.

```
Boundary          Language
─────────────────────────────
Database          SQL
Browser           HTML, CSS, JavaScript
API contracts     JSON Schema, OpenAPI
Configuration     YAML, TOML, JSON
Build systems     Make, Gradle, custom DSLs
```

These aren't arbitrary choices. SQL exists because set-based relational operations don't map cleanly to imperative code. HTML exists because document structure isn't the same as program logic. Each boundary language evolved to express something that general-purpose languages express poorly.

Current approaches to this reality:

| Approach | Problem |
|----------|---------|
| Strings | No compile-time validation. SQL injection. Typos become runtime errors. |
| ORMs/Builders | Verbose. Leak abstractions. Can't express everything the underlying language can. |
| Code generation | Build complexity. Stale artifacts. Two sources of truth. |
| External tools | Separate compilation step. Integration friction. |

These tools add value, but they're working around a fundamental mismatch: the host language wasn't designed to embed other languages.

The question isn't whether to use DSLs at boundaries—you already do. The question is whether the language acknowledges this or forces you to pretend otherwise.

Why should the language at a boundary be the same as the main language? It shouldn't. SQL is better at expressing queries than method chains. HTML is better at expressing document structure than nested function calls. The specialized language exists because it's the right tool for that problem.

What's missing isn't a way to avoid DSLs—it's a way to *embed them safely*. Type-checked. Validated at compile time. With the host language's type system reaching into the embedded language and vice versa.

```hindsight
// The SQL is SQL. The type system ensures it matches.
let users = @sql {
    SELECT id, email, name
    FROM users
    WHERE active = true
} as List<User>
```

This isn't about replacing SQL with a Hindsight equivalent. It's about acknowledging that boundaries speak different languages and providing first-class support for that reality. The embedded language stays expressive. The host language provides safety.

---

## 10.1 What Are Boundaries?

Boundaries are where your code touches physics:

| Boundary | Physics |
|----------|---------|
| HTTP | Network cards, cables, remote machines |
| File | Disks, permissions, inodes |
| Database | Remote machines, query engines |
| Queue | Message brokers, network |
| Time | System clocks, NTP |
| Random | Hardware entropy |

These aren't abstractions. They're physics. You can't swap them out with mocks and expect the same behavior.

---

## 10.2 The Core Insight

```
Internal code:   Types eliminate errors (certainty)
Boundary code:   Types surface errors (honesty)
```

Your pure functions with correct types cannot fail — they're just math. Boundaries touch physics, which can always fail.

---

## 10.3 Boundaries Are DSLs, Not Libraries

Libraries can obscure failure modes. DSLs make them explicit.

```hindsight
// DSL — failure modes are BAKED into the language
let customer = @http {
    GET "/customers/{id}"
} as Customer | HttpError | MappingError
// You MUST handle these. Cannot hide them.

// Library (typical approach in other languages)
let customer = httpClient.get("/customers/" + id);
// Returns: Customer (failures not visible in type)
// Or throws (hidden control flow)
```

---

## 10.4 DSL Definition

Each DSL declares what can go wrong:

```hindsight
dsl http {
    returns: T | HttpError | MappingError,
    
    errors: {
        HttpError: Timeout | ConnectionRefused | DnsError | TlsError | StatusError,
        MappingError: { expected: Type, received: String, path: String },
    },
    
    baked: [jitter_on_retry, error_types_visible],
    
    config: [timeout, retries, backoff, circuit_breaker],
}

dsl sql {
    returns: T | SqlError,
    
    errors: {
        SqlError: ConnectionError | QueryError | DeadlockError | ConstraintViolation,
    },
}

dsl file {
    returns: T | FileError,
    
    errors: {
        FileError: NotFound | PermissionDenied | DiskFull | IsDirectory | IoError,
    },
}
```

---

## 10.5 Usage

```hindsight
// HTTP
let customer = @http {
    GET "/customers/{id}"
} as Customer

// SQL
let orders = @sql {
    SELECT * FROM orders WHERE customer_id = {customerId}
} as List<Order>

// File
let config = @file {
    read "/etc/app/config.json"
} as Config
```

Each returns its declared error types. No surprises.

---

## 10.6 The Developer Doesn't Decide Failure Modes

The protocol decides:

```hindsight
// You can't do this:
let customer = @http {
    GET "/customers/{id}"
} as Customer  // INVALID — can't opt out of physics
              // Return type is ALWAYS Customer | HttpError | MappingError
```

The DSL defines what can fail. You handle what the DSL says can fail. No more, no less.

---

## 10.7 If The Boundary Lies, It's A Bug

```hindsight
// If http DSL says it returns T | HttpError | MappingError
// And something else happens
// That's a BUG in the DSL, not a reason for try/catch

// Fix the DSL once → everyone benefits
// No "defensive programming" for unknowns
```

Three categories of failure:
1. **Known failure** → In DSL types, must handle
2. **DSL bug** → Fix the DSL
3. **Truly exceptional** → Hardware on fire, process dies

No middle ground of "might throw something, who knows."

---

## 10.8 Standards vs Proprietary

Protocol boundaries have standards and proprietary options:

```hindsight
// Standard — portable
use dsl http.v3;        // HTTP/3
use dsl sql.iso;        // ISO SQL
use dsl amqp;           // AMQP protocol

// Proprietary — vendor lock-in
use dsl sql.sqlserver;  // T-SQL (Microsoft)
use dsl sql.postgres;   // PL/pgSQL (Postgres)
use dsl azure.servicebus;
use dsl aws.sqs;
```

**The name tells the truth.** `sql.iso` is portable. `sql.sqlserver` is not.

### Lock-In Visibility

```bash
$ hindsight portability

Portability Report
==================

Fully Portable:
  src/core/domain.hs         100% ISO SQL
  
Vendor-Specific:
  src/data/orders.hs         sql.sqlserver (T-SQL)
    Line 47: WITH (NOLOCK)
    Line 89: CROSS APPLY

Migration Cost Estimate:
  SQL Server → Postgres:      47 changes
  Azure Service Bus → Rabbit: 12 changes
```

---

## 10.9 Schema Sources

Schemas are separate from DSLs:

```hindsight
// Import schema from external source
schema stripe from "https://api.stripe.com/openapi/spec.json";
schema internal from "./schemas/internal.json";

// Use schema in DSL
let customer = @http {
    GET "/v1/customers/{id}"
} as stripe.Customer
```

Schema tells you the shape. DSL tells you the protocol.

---

## 10.10 Who Writes DSLs

Hindsight's position is intentionally restrictive: **DSL creation requires expertise**.

This isn't gatekeeping for its own sake. A DSL for a boundary encodes everything that can go wrong at that boundary. Miss a failure mode, and every program using that DSL has a latent bug. Get the retry semantics wrong, and you've built thundering herds into the language. Misunderstand the protocol's consistency guarantees, and you've created data corruption waiting to happen.

Each DSL requires deep domain expertise:

| DSL | Expertise Required |
|-----|-------------------|
| `http` | Distributed systems, networking, reliability |
| `sql` | Database internals, query optimization |
| `websocket` | Real-time systems, connection management |
| `grpc` | Streaming, HTTP/2, protobuf |
| `dom` | Browser internals, event loop |

A DSL is not a weekend project. It's encoded expertise. Years of edge cases.

### The Pushback

"So only experts can create DSLs? That's elitist."

Perhaps. But consider the alternative. In most ecosystems, anyone can publish an HTTP client library. The result is dozens of libraries with subtly different timeout behaviors, inconsistent error handling, and varying degrees of correctness. Each project reinvents the same boundary, often getting it slightly wrong in ways that only surface under load.

Hindsight takes the position that boundaries are too important to democratize. The expertise required to correctly model HTTP's failure modes, SQL's transaction semantics, or a message queue's delivery guarantees isn't something a weekend project can replicate.

### Who Provides What

| What | Who |
|------|-----|
| DSL framework | Language provides the structure |
| Core DSLs (http, sql, file) | Built by protocol experts |
| Vendor DSLs (aws.sqs, azure.servicebus) | Built by vendor experts or community with expert review |
| Custom DSLs | Built by organizations with domain expertise |

The framework enforces that every DSL answers the same questions: What can fail? What's never safe to hide? What should be configurable? The expertise is in the answers, not the structure.

This is "experts do expert work" applied to language design. Application developers shouldn't need to understand HTTP/2 flow control to make a web request. But someone should—and that someone should encode their knowledge once, correctly, for everyone.

---

## 10.11 DSL Requirements

Every DSL must answer:

```hindsight
// Framework requires:

1. What are ALL the failure modes?
   errors: [...]

2. What is NEVER safe to hide?
   baked: [...]

3. What SHOULD be configurable?
   config: [...]

4. What are SAFE defaults?
   defaults: { ... }

5. What is the return type contract?
   returns: T | Error | ...
```

Framework enforces the questions. Experts answer them.

---

## 10.12 DSL Versioning

DSLs version because protocols evolve:

```hindsight
use dsl http.v2;        // HTTP/2
use dsl http.v3;        // HTTP/3

use dsl postgres.v15;   // Postgres 15
use dsl postgres.v16;   // Postgres 16
```

The language doesn't version. DSLs do. Different concerns.

---

## 10.13 Boundaries vs Libraries

```
Boundary:    Touches physics         → Language-level DSL
Library:     Pure computation        → Import

HTTP:        Network card            → DSL (@http { })
Sort:        Just math               → Library (list.sort())
JSON parse:  Just transformation     → Library (Json.parse())
File read:   Disk access             → DSL (@file { })
Regex:       Just pattern matching   → Library (Regex.match())
Database:    Remote machine          → DSL (@sql { })
```

You can't `npm install` physics. Boundaries are built into the language.

---

## 10.14 What Disappears

```
npm: 2 million packages
├── HTTP wrappers (axios, fetch, got)      → http DSL
├── File utilities (fs-extra)              → file DSL
├── Database adapters (pg, mysql)          → sql DSL
├── Queue clients (amqplib, bull)          → amqp DSL
└── All wrapping the same boundaries

Hindsight:
  Boundaries → Built into language
  Libraries  → Pure logic only
```

---

## 10.15 Summary

| Principle | Implementation |
|-----------|----------------|
| Boundaries touch physics | DSLs are language-level |
| Failures are typed | `T \| HttpError \| MappingError` |
| Developer doesn't decide | DSL declares failure modes |
| If DSL lies, it's a bug | Fix once, everyone benefits |
| Standards vs proprietary | Name tells the truth |
| Domain expertise required | DSLs are encoded expertise |
| Lock-in is visible | Portability report |

**Key Principle:** Boundaries can always fail. DSLs make failure types explicit and inescapable.

---

[← Chapter 9: Errors & Faults](09-errors-and-faults.md) | [Chapter 11: Async & Actors →](11-async.md)
