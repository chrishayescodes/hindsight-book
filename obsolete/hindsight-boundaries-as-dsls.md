# Hindsight: Boundaries as Language-Level DSLs

**Date:** December 2025  
**Status:** Design Document  
**Source:** Collaborative design session

---

## The Core Insight

Every "library" that touches hardware is actually a boundary. Boundaries have protocols. Protocols have known failure modes. 

These aren't library concerns. They're language concerns.

---

## The Traditional Lie

```typescript
import axios from 'axios';           // "HTTP library"
import fs from 'fs';                  // "File system library"
import pg from 'pg';                  // "Postgres library"
import amqplib from 'amqplib';        // "RabbitMQ library"
```

These aren't libraries. They're boundaries pretending to be libraries.

Calling them "libraries" treats them as:
- Optional dependencies
- Implementation details
- Swappable components

But you can't swap out physics.

---

## What Boundaries Actually Are

| "Library" | Actually Is | Physics Involved |
|-----------|-------------|------------------|
| axios, fetch, got | HTTP protocol boundary | Network cards, cables, remote machines |
| fs, fs-extra | File system boundary | Disks, SSDs, permissions |
| pg, mysql2, typeorm | Database protocol boundary | Remote machines, query engines |
| amqplib, kafkajs | Message queue boundary | Brokers, network, persistence |
| ioredis | Cache protocol boundary | Memory, network, expiration |
| ws, socket.io | WebSocket boundary | Persistent connections, frames |

Each one touches physics. Each one has a protocol. Each one has known failure modes.

---

## Hindsight's Model: Boundaries Are DSLs

```hindsight
// Not a library import. A boundary DSL.
http { GET "/customers/{id}" expect: Customer }

// Not a library import. A boundary DSL.
file { read "/config/settings.json" expect: Config }

// Not a library import. A boundary DSL.
sql { SELECT * FROM orders WHERE status = 'pending' }

// Not a library import. A boundary DSL.
amqp { publish to "events" body: orderCreated }
```

No imports. No dependencies. These are language constructs because they're boundaries to physical reality.

---

## DSLs Define Boundary Contracts

Each DSL encodes:
1. The syntax for that protocol
2. The known failure modes for that boundary
3. The type transformations in/out

```hindsight
// HTTP DSL defines its failure modes
type HttpResult<T> = T | HttpError | MappingError

type HttpError = 
    | Timeout { after: Duration }
    | ConnectionRefused { host: String }
    | DnsError { host: String }
    | ConnectionReset { reason: String }
    | StatusError { status: i32, body: String }
    | TlsError { reason: String }

type MappingError = {
    expected: TypeSchema,
    received: String,
    path: String?,
    details: String,
}
```

```hindsight
// SQL DSL defines its failure modes
type SqlResult<T> = T | SqlError

type SqlError =
    | ConnectionError { reason: String }
    | QueryError { message: String, code: i32 }
    | ConstraintViolation { constraint: String }
    | Timeout { after: Duration }
    | DeadlockDetected { }
```

```hindsight
// File DSL defines its failure modes
type FileResult<T> = T | FileError

type FileError =
    | NotFound { path: String }
    | PermissionDenied { path: String }
    | DiskFull { }
    | IsDirectory { path: String }
    | IoError { reason: String }
```

The DSL encodes protocol reality. Not library opinion.

---

## The Developer Doesn't Decide Failure Modes

**Traditional (library author decides):**
```typescript
// axios throws AxiosError
// fetch throws TypeError, AbortError
// got throws HTTPError, RequestError, CacheError
// Three libraries. Three error models. All HTTP.
```

**Hindsight (protocol decides):**
```hindsight
// HTTP DSL — same failure modes everywhere
http { ... }  // Always: T | HttpError | MappingError

// Not because a library author decided
// Because HTTP works that way
```

---

## The Contract Is The Truth

```hindsight
http { GET "/customers/{id}" expect: Customer }
// Returns: Customer | HttpError | MappingError

// This is a CLAIM about reality.
// HTTP can fail exactly these ways.
// If anything else happens, the DSL is wrong.
```

---

## If The Boundary Lies, It's A Bug

| What Happened | Whose Fault | Fix |
|---------------|-------------|-----|
| Timeout not caught | DSL bug | Fix DSL |
| Unknown status code | DSL bug | Fix DSL |
| Serialization failure | DSL bug | Fix DSL |
| Connection error untyped | DSL bug | Fix DSL |
| DNS resolution fails unexpectedly | DSL bug | Fix DSL |

It's **never** "add a try/catch."  
It's **always** "the DSL didn't model reality correctly."

---

## Fix Once, Everyone Benefits

**Traditional:**
```
Library has bug → 
  your code crashes → 
    you add try/catch → 
      next developer hits same bug → 
        they add try/catch →
          10,000 developers add same try/catch
```

**Hindsight:**
```
DSL has bug → 
  your code doesn't compile (unhandled case) →
    report DSL bug → 
      DSL fixed → 
        everyone gets fix
```

One fix. Language level. Done.

---

## DSLs Are Auditable

```hindsight
// HTTP DSL claims these are the only failure modes:
type HttpError = 
    | Timeout { after: Duration }
    | ConnectionRefused { host: String }
    | StatusError { status: i32, body: String }
    | TlsError { reason: String }
```

Is this complete? Does HTTP have other failure modes?

- DNS resolution failure? → **Add it or it's a bug**
- Connection reset? → **Add it or it's a bug**
- Redirect loop? → **Add it or it's a bug**

The DSL's error types are a claim about reality. If reality disagrees, the DSL is wrong.

---

## Versioned Boundary Contracts

```hindsight
// DSL version includes error contract
dsl http v1.2.0 {
    errors: [
        Timeout,
        ConnectionRefused, 
        StatusError,
        TlsError,
        DnsError,        // Added in v1.1.0
        ConnectionReset, // Added in v1.2.0
    ]
}
```

New failure mode discovered? DSL version bumps. Compiler tells you there's a new case to handle.

---

## The Chain of Truth

```
Protocol Reality (HTTP spec, TCP/IP, physics)
    ↓
DSL Error Types (claims about reality)
    ↓
Your Code (handles what DSL claims)
    ↓
Compiler (enforces exhaustive handling)
```

If any link lies:
- Protocol does something DSL doesn't model → **DSL bug**
- DSL claims something that can't happen → **DSL bug** (dead code)
- Your code doesn't handle a case → **Compiler error**

---

## No Unknown Failures

There's no "catch unknown exception." There's only:

| Category | Response |
|----------|----------|
| Known failure | In DSL types. Handle it. |
| DSL bug | Fix the DSL. |
| Truly exceptional | Hardware on fire. Process dies. |

The middle ground — "might throw something, who knows" — doesn't exist.

---

## Boundaries vs Libraries

```
Does it touch hardware?
├── Yes → Boundary DSL (language-level)
│         Network, disk, memory, clock, entropy
│
└── No → Library (import)
          Pure functions, transformations, algorithms
```

**Boundaries (DSLs):**
```hindsight
http { }     // Network boundary
file { }     // Disk boundary
sql { }      // Database boundary (network + disk)
amqp { }     // Queue boundary (network)
redis { }    // Cache boundary (network + memory)
grpc { }     // RPC boundary (network)
exec { }     // Process boundary (OS)
```

**Libraries (imports):**
```hindsight
import json;        // Pure transformation
import crypto;      // Pure computation
import validation;  // Pure logic
import datetime;    // Pure calculation
```

---

## The Full Boundary List

| Boundary | Physics | DSL | Failure Modes |
|----------|---------|-----|---------------|
| HTTP | Network, remote machines | `http { }` | Timeout, ConnectionRefused, StatusError, TlsError, DnsError |
| File System | Disks, permissions | `file { }` | NotFound, PermissionDenied, DiskFull, IoError |
| SQL Database | Network, query engine | `sql { }` | ConnectionError, QueryError, ConstraintViolation, Timeout |
| Message Queue | Network, broker | `amqp { }` | ConnectionError, DeliveryFailed, ChannelClosed |
| Cache | Network, memory | `redis { }` | ConnectionError, KeyNotFound, SerializationError |
| WebSocket | Persistent connection | `ws { }` | ConnectionClosed, MessageTooLarge, ProtocolError |
| gRPC | HTTP/2, streaming | `grpc { }` | Unavailable, DeadlineExceeded, Cancelled, Unknown |
| Process/Shell | OS, child processes | `exec { }` | NotFound, PermissionDenied, Timeout, NonZeroExit |

---

## Schema Sources Plug Into DSLs

```hindsight
// Schema tells you the SHAPE (types)
schema stripe from "https://api.stripe.com/openapi/spec.json";
schema db from postgres connection ENV.DATABASE_URL;

// DSL handles the BOUNDARY (protocol)
let customer = http { 
    GET "https://api.stripe.com/v1/customers/{id}" 
    expect: stripe.Customer 
};

let orders = sql {
    SELECT * FROM orders WHERE status = 'pending'
};
```

Schemas define structure. DSLs define boundaries. Separate concerns.

---

## What Disappears

```typescript
// Gone — no HTTP "libraries"
import axios from 'axios';
import fetch from 'node-fetch';
import got from 'got';
import superagent from 'superagent';

// Gone — no file system "libraries"  
import fs from 'fs';
import fs-extra from 'fs-extra';
import graceful-fs from 'graceful-fs';

// Gone — no SQL "libraries"
import pg from 'pg';
import knex from 'knex';
import sequelize from 'sequelize';
import typeorm from 'typeorm';
```

These are boundaries pretending to be libraries. Hindsight makes them language-level.

---

## Ecosystem Implications

```
Traditional Ecosystem:
  npm: 2 million packages
  ├── 500,000 HTTP wrappers
  ├── 300,000 file system utilities  
  ├── 400,000 database adapters
  └── All wrapping the same boundaries differently

Hindsight Ecosystem:
  Boundary DSLs: Built into language
  Libraries: Pure logic only
  
  Result: Far fewer packages
          Consistent error handling
          No dependency hell for basic I/O
```

---

## Code Comparison

**Traditional (libraries lie):**
```typescript
try {
    const response = await fetch(url);
    const data = await response.json();
} catch (e) {
    // What is e? 
    // TypeError? NetworkError? AbortError? SyntaxError?
    // Different in Node vs browser
    // Changes between versions
    // Check the docs. Maybe.
}
```

**Hindsight (DSLs tell truth):**
```hindsight
match http { GET url expect: T } {
    T data => use(data),
    Timeout t => retry(),
    ConnectionRefused c => backoff(),
    StatusError s => handleStatus(s.status),
    TlsError t => checkCerts(),
    DnsError d => checkHostname(),
    ConnectionReset r => retry(),
    MappingError m => logDrift(m),
}

// If HTTP can fail any other way, the DSL is lying.
// Report it. Fix it. Everyone wins.
```

---

## The Philosophy

### Exceptions Exist Because

"I don't know what can fail."

### Hindsight Says

"The DSL knows what can fail. If it doesn't, fix the DSL."

### The Result

- No `throw`
- No `try`
- No `catch`
- No "unknown error"

Just typed failure modes that match protocol reality.

---

## Summary

| Concept | Traditional | Hindsight |
|---------|-------------|-----------|
| HTTP | Library (axios, fetch) | Boundary DSL |
| File IO | Library (fs, fs-extra) | Boundary DSL |
| Database | Library (pg, typeorm) | Boundary DSL |
| Failure modes | Library author's opinion | Protocol reality |
| Error types | Different per library | Consistent per boundary |
| Unknown failure | Catch and hope | DSL bug — fix it |
| Documentation | Library docs | Protocol truth |

---

## Core Principles

1. **Boundaries are language-level** — not library-level
2. **DSLs encode protocol truth** — not library opinion  
3. **Failure modes are known** — or the DSL is wrong
4. **If a boundary lies, it's a bug** — fix the DSL, not your code
5. **No unknown failures** — known, DSL bug, or truly exceptional

---

## Taglines

**Libraries are for algorithms. Boundaries are for physics.**

**If a boundary lies about its failure modes, it's a bug in the boundary, not a reason for try/catch.**

**There's no "unknown error." There's only "DSL doesn't model reality yet."**
