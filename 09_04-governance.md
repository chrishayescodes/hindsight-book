# Chapter 10: Boundaries & DSLs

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

[← Standards & Portability](10_03-standards-portability.md) | [Next: Ecosystem →](10_05-ecosystem.md)
