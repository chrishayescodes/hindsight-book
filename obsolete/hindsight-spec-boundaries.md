# Hindsight Boundaries Specification

**Date:** December 2025  
**Status:** Design Document  
**Parent:** [Hindsight Philosophy](hindsight-philosophy.md)

---

## Overview

Boundaries are where your code touches physics. HTTP touches network cards. Files touch disks. Databases touch remote machines. Physics always wins.

Boundaries are language-level DSLs, not libraries. Libraries can lie about failures. DSLs cannot.

---

## The Core Insight

```
Internal code:   Types eliminate errors (certainty)
Boundary code:   Types surface errors (honesty)
```

Your pure functions with correct types cannot fail — they're just math. Boundaries touch physics, which can always fail.

---

## What Boundaries Are

| Boundary | Physics |
|----------|---------|
| HTTP | Network cards, cables, remote machines, DNS |
| File | Disks, permissions, inodes, filesystem |
| Database | Remote machines, query engines, transactions |
| Queue | Message brokers, network, persistence |
| Time | System clocks, NTP, timezone databases |
| Random | Hardware entropy, PRNG state |

These aren't abstractions. They're physics. You can't swap them out.

---

## DSLs Define Boundary Contracts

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

## Usage

```hindsight
// HTTP boundary
let customer = http {
    GET "/customers/{id}"
    expect: Customer
};
// Returns: Customer | HttpError | MappingError

// SQL boundary
let orders = sql {
    SELECT * FROM orders WHERE customer_id = {customerId}
    expect: List<Order>
};
// Returns: List<Order> | SqlError

// File boundary
let config = file {
    read "/etc/app/config.json"
    expect: Config
};
// Returns: Config | FileError
```

---

## The Developer Doesn't Decide Failure Modes

The protocol decides:

```hindsight
// You can't do this:
let customer = http {
    GET "/customers/{id}"
    expect: Customer
    errors: None  // INVALID — can't opt out of physics
};

// The DSL defines what can fail
// You handle what the DSL says can fail
// No more, no less
```

---

## MappingError: True Hindsight

When external data doesn't match expected schema:

```hindsight
type MappingError = {
    expected: Type,
    received: String,      // Full payload preserved
    path: String,          // Exact field that diverged
    details: String,       // What went wrong
}

// Example:
MappingError {
    expected: stripe.Customer,
    received: '{"id": "cus_123", "metadata": {"tier": 1}}',
    path: "metadata.tier",
    details: "Expected String, got Number",
}
```

Full context. Exact divergence. Reproducible. Way better than log archaeology.

---

## If The Boundary Lies, It's A Bug

```hindsight
// If http DSL says it returns T | HttpError | MappingError
// And something else happens
// That's a BUG in the DSL, not a reason for try/catch

// Fix the DSL once → everyone benefits
// No "defensive programming" for unknowns
// Unknowns are DSL bugs
```

---

## Three Categories of Failure

```
1. Known failure → In DSL types, must handle
2. DSL bug      → Fix the DSL
3. Truly exceptional → Hardware on fire, process dies
```

No middle ground of "might throw something, who knows."

---

## Standards vs Proprietary

### Standard DSLs

```hindsight
use dsl http.v3;        // HTTP/3 — protocol standard
use dsl sql.iso;        // ISO SQL — portable
use dsl amqp;           // AMQP — protocol standard
```

### Proprietary DSLs

```hindsight
use dsl sql.sqlserver;   // T-SQL — Microsoft specific
use dsl sql.postgres;    // PL/pgSQL — Postgres specific
use dsl azure.servicebus; // Azure — proprietary
use dsl aws.sqs;         // AWS — proprietary
```

The name tells the truth. `sql.iso` is portable. `sql.sqlserver` is not.

---

## Who Writes What

| DSL | Who Writes It |
|-----|---------------|
| `http`, `sql.iso`, `file` | Hindsight team |
| `sql.postgres` | Postgres community |
| `sql.sqlserver` | Microsoft or community |
| `azure.servicebus` | Microsoft |
| `aws.sqs` | Amazon or community |

We provide the framework. Domain experts provide the implementation.

---

## DSL Versioning

DSLs version because protocols evolve:

```hindsight
use dsl http.v2;        // HTTP/2
use dsl http.v3;        // HTTP/3

use dsl postgres.v15;   // Postgres 15
use dsl postgres.v16;   // Postgres 16
```

The language doesn't version. DSLs do. Different concerns.

---

## Schema Sources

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

## Portability Report

```bash
$ hindsight portability

Portability Report
==================

Fully Portable:
  src/core/domain.hs         100% ISO SQL
  src/core/logic.hs          No DSLs

Vendor-Specific:
  src/data/orders.hs         sql.sqlserver (T-SQL)
    Line 47: WITH (NOLOCK)
    Line 89: CROSS APPLY
    
  src/messaging/events.hs    azure.servicebus
    Line 12: ServiceBusClient

Migration Cost Estimate:
  SQL Server → Postgres:      47 changes
  Azure Service Bus → Rabbit: 12 changes
```

Lock-in is visible, searchable, quantified.

---

## DSL Expert Requirements

Each DSL requires deep domain expertise:

| DSL | Expertise Required |
|-----|-------------------|
| `http` | Distributed systems, networking, reliability |
| `sql` | Database internals, query optimization, transactions |
| `websocket` | Real-time systems, connection management |
| `grpc` | Streaming, HTTP/2, protobuf, deadlines |
| `dom` | Browser internals, event loop, rendering |

A DSL is not a weekend project. It's encoded expertise. Years of edge cases.

---

## Every DSL Must Answer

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

## Boundaries vs Libraries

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

You can't npm install physics. Boundaries are built into the language.

---

## What Disappears

```
npm: 2 million packages
├── HTTP wrappers (axios, fetch, got, superagent)    → http DSL
├── File utilities (fs-extra, graceful-fs)           → file DSL
├── Database adapters (pg, mysql, sequelize)         → sql DSL
├── Queue clients (amqplib, bull, bee-queue)         → amqp DSL
└── Wrapping the same boundaries differently

Hindsight:
  Boundaries → Built into language
  Libraries  → Pure logic only
```

---

## Summary

| Principle | Implementation |
|-----------|----------------|
| Boundaries touch physics | DSLs are language-level, not libraries |
| Failures are typed | `T \| HttpError \| MappingError` |
| Developer doesn't decide | DSL declares failure modes |
| If DSL lies, it's a bug | Fix once, everyone benefits |
| Standards vs proprietary | Name tells the truth |
| Domain expertise required | A DSL is years of encoded knowledge |
| Lock-in is visible | Portability report shows migration cost |
