# Chapter 10: Boundaries & DSLs

> *"A string is never just a string. HTML is DOM hierarchy. SQL is relational algebra. They're already compiled—just too late, at runtime."*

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
let customer = http {
    GET "/customers/{id}"
    expect: Customer
};
// Returns: Customer | HttpError | MappingError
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
let customer = http {
    GET "/customers/{id}"
    expect: Customer
};

// SQL
let orders = sql {
    SELECT * FROM orders WHERE customer_id = {customerId}
    expect: List<Order>
};

// File
let config = file {
    read "/etc/app/config.json"
    expect: Config
};
```

Each returns its declared error types. No surprises.

---

## 10.6 The Developer Doesn't Decide Failure Modes

The protocol decides:

```hindsight
// You can't do this:
let customer = http {
    GET "/customers/{id}"
    expect: Customer
    errors: None  // INVALID — can't opt out of physics
};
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
let customer = http {
    GET "/v1/customers/{id}"
    expect: stripe.Customer
};
```

Schema tells you the shape. DSL tells you the protocol.

---

## 10.10 Who Writes DSLs

Each DSL requires deep domain expertise:

| DSL | Expertise Required |
|-----|-------------------|
| `http` | Distributed systems, networking, reliability |
| `sql` | Database internals, query optimization |
| `websocket` | Real-time systems, connection management |
| `grpc` | Streaming, HTTP/2, protobuf |
| `dom` | Browser internals, event loop |

A DSL is not a weekend project. It's encoded expertise. Years of edge cases.

### Three Options

1. **Built by Hindsight** (rare) — Only if there's expertise AND it's core
2. **Experts build it** (common) — The framework is provided, they provide knowledge
3. **Community builds it** (most common) — Open source with expert review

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

HTTP:        Network card            → DSL (http { })
Sort:        Just math               → Library (list.sort())
JSON parse:  Just transformation     → Library (Json.parse())
File read:   Disk access             → DSL (file { })
Regex:       Just pattern matching   → Library (Regex.match())
Database:    Remote machine          → DSL (sql { })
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
