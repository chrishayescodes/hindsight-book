# Hindsight Faults Specification

**Date:** December 2025  
**Status:** Design Document  
**Parent:** [Hindsight Philosophy](hindsight-philosophy.md)

---

## Overview

There are faults we can type and faults we cannot. The line is: did your process receive a response?

---

## Fault Layers

```
┌─────────────────────────────────────────────────────────────────────┐
│  YOUR CODE                                                          │
│  Logic errors, type errors                                          │
│  Hindsight: Prevented at compile time                               │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────────┐
│  PROTOCOL BOUNDARIES                                                │
│  HTTP timeout, SQL error, disk full, queue down                     │
│  Hindsight: Typed in DSL return types                               │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────────┐
│  PROCESS BOUNDARIES                                                 │
│  Out of memory, killed by OOM, segfault, process restart            │
│  Hindsight: Cannot type. Process dies. Orchestrator restarts.       │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────────┐
│  INFRASTRUCTURE BOUNDARIES                                          │
│  Node failure, network partition, region outage                     │
│  Hindsight: Cannot type. Outside our process.                       │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────────┐
│  PHYSICAL                                                           │
│  Data center fire, earthquake, cosmic ray                           │
│  Hindsight: Cannot type. Truly exceptional.                         │
└─────────────────────────────────────────────────────────────────────┘
```

---

## What We Can Type

| Layer | Example Faults | Typeable? |
|-------|----------------|-----------|
| Your code | Logic error | ✓ Compile error |
| Your code | Invalid state | ✓ Union types prevent |
| Protocol | HTTP timeout | ✓ `T \| HttpError` |
| Protocol | SQL deadlock | ✓ `T \| SqlError` |
| Protocol | Disk full | ✓ `T \| FileError` |
| Process | OOM killed | ✗ Process dies |
| Process | Segfault | ✗ Process dies |
| Infra | Node dies | ✗ Outside process |
| Physical | Cosmic ray | ✗ Truly exceptional |

---

## The Line

```
WE CAN TYPE                     WE CANNOT TYPE
─────────────────────────────── ───────────────────────────────
HTTP returns 500                Your process gets killed
SQL returns deadlock            Your node loses power
File system returns disk full   Network cable unplugged
Queue returns unavailable       Kubernetes evicts pod
                                OOM killer visits
                                Region goes down
```

**The line is: did your process receive a response?**

- Yes → We can type it
- No → We can't

---

## Why We Can't Type Process Death

```hindsight
// This is impossible:
fn doWork() -> Result | ProcessKilled {
    // ...
}

// Because if the process is killed, this code doesn't run.
// There's no "return ProcessKilled" — there's nothing.
// The process is gone.
```

You can't type what you can't catch. Process death isn't catchable.

---

## Who Handles Each Layer

| Fault Layer | Handler |
|-------------|---------|
| Your code | Hindsight compiler (prevents) |
| Protocol | Hindsight DSLs (types) |
| Process death | Orchestrator (Kubernetes, systemd) |
| Node failure | Cloud platform |
| Region outage | Multi-region architecture |
| Physical | Disaster recovery, backups |

---

## State Machines Survive Process Death

```hindsight
actor OrderActor(id: OrderId) {
    state: Order,  // Persisted after each transition
    
    fn receive(msg: OrderMessage) {
        state = match (state, msg) {
            (Draft d, Submit) => Submitted { ..d, submittedAt: Instant.now() },
            // ...
        };
        // State persisted HERE
    }
}

// Process dies between messages? Fine.
// State was persisted.
// New process picks up where we left off.
// No message lost.
```

We can't type process death. But we can design for it.

---

## Timeout Is Uncertainty

Timeout is not like other errors:

```
Connection Refused:  Server said no.        → CERTAIN failure
HTTP 500:            Server said error.     → CERTAIN failure
Timeout:             We stopped waiting.    → UNCERTAIN
```

Timeout means "we don't know what happened." The operation might have:
- Never arrived
- Arrived, still processing
- Completed, response lost
- Completed, response slow

### The Type Model

```hindsight
type HttpResult<T> =
    | Success { value: T }
    | Failure { error: HttpError }           // Certain failure
    | Uncertain { reason: UncertainReason }  // We don't know

type UncertainReason =
    | Timeout { after: Duration }
    | ConnectionLost { phase: RequestPhase }

type RequestPhase =
    | SendingRequest       // Lost while sending — probably didn't arrive
    | WaitingForResponse   // Sent, waiting — might have processed
    | ReceivingResponse    // Response started — definitely processed
```

### Handling Uncertainty

```hindsight
match http { POST "/orders" body: order } {
    Success o => done(o),
    
    Failure e => {
        // Certain failure — safe to retry
        retry();
    },
    
    Uncertain u => {
        // We don't know — must check before retry
        match checkOrderExists(order.idempotencyKey) {
            Some existing => done(existing),
            None => retry(),
        }
    },
}
```

---

## Idempotency Changes Everything

```hindsight
// Without idempotency key — retry is dangerous
let result = http { POST "/orders" body: order };
// Uncertain means: maybe created, maybe not. Retry might duplicate.

// With idempotency key — retry is safe
let result = http {
    POST "/orders"
    body: order
    idempotency_key: order.clientId
};
// Uncertain means: server will dedupe. Safe to retry.
```

### Method Safety

```hindsight
// GET is naturally idempotent
http { GET "/orders/{id}" }
// Timeout? Safe to retry. GET doesn't mutate.

// POST is not
http { POST "/orders" body: order }
// Timeout? NOT safe to retry without idempotency.
```

---

## Retry Strategies

### Backoff Types

```
None (immediate):
  Retry 1: 0ms, Retry 2: 0ms, Retry 3: 0ms
  Problem: Hammers failing service

Linear:
  Retry 1: 100ms, Retry 2: 200ms, Retry 3: 300ms
  Problem: Still aggressive

Exponential:
  Retry 1: 100ms, Retry 2: 200ms, Retry 3: 400ms, Retry 4: 800ms
  Better: Backs off quickly

Exponential with cap:
  Retry 1: 100ms, Retry 2: 200ms, Retry 3: 400ms, Retry 4: 1000ms (cap)
  Best: Backs off, doesn't wait forever
```

### Jitter Is Mandatory

```
Without jitter:
  Server fails at 10:00:00
  1000 clients retry at 10:00:00.100
  Server fails again — "thundering herd"

With jitter:
  Server fails at 10:00:00
  Client A retries at 10:00:00.087
  Client B retries at 10:00:00.134
  Spread out — server can recover
```

**Jitter is baked. Not configurable. Because without it, you cause outages.**

### Retry Strategy Type

```hindsight
type RetryStrategy = {
    max_attempts: i32 where 0..=10,
    backoff: BackoffStrategy,
    retry_on: Set<RetryCondition>,
    per_attempt_timeout: Duration?,
    total_timeout: Duration?,
}

type BackoffStrategy =
    | None
    | Linear { delay: Duration }
    | Exponential { base: Duration, cap: Duration }

type RetryCondition =
    | Timeout
    | ConnectionError
    | ServerError       // 5xx
    | RateLimited       // 429
```

### Named Strategies

```hindsight
retry_strategy aggressive {
    max_attempts: 5,
    backoff: exponential { base: 50ms, cap: 1s },
    retry_on: [Timeout, ConnectionError, ServerError],
}

retry_strategy conservative {
    max_attempts: 3,
    backoff: exponential { base: 500ms, cap: 30s },
    retry_on: [Timeout, ConnectionError],
}

retry_strategy none {
    max_attempts: 0,
}

// Usage
http { GET "/status" retry: aggressive }
http { POST "/payment" retry: none }
```

### Default Strategies by Method

```hindsight
dsl http {
    default_retry: {
        GET: conservative,   // Safe to retry
        HEAD: conservative,
        POST: none,          // NOT safe without idempotency
        PUT: none,
        PATCH: none,
        DELETE: none,
    }
}

// Override with idempotency
http {
    POST "/orders"
    idempotency_key: key
    retry: conservative    // NOW safe
}
```

---

## Per-Attempt vs Total Timeout

```hindsight
// Per-attempt: each try gets 5s
http {
    GET "/api"
    timeout: 5s
    retries: 3
}
// Attempt 1: 5s, Attempt 2: 5s, Attempt 3: 5s
// Total possible: 15s + backoff delays

// Total: all attempts share 10s
http {
    GET "/api"
    total_timeout: 10s
    retries: 3
}
// If attempt 1 takes 8s, only 2s left

// Both: belt and suspenders
http {
    GET "/api"
    timeout: 5s           // Each attempt max
    total_timeout: 15s    // All attempts max
    retries: 3
}
```

---

## Circuit Breakers

Prevent cascading failures:

```hindsight
circuit_breaker orders_api {
    failure_threshold: 5,       // Open after 5 failures
    success_threshold: 2,       // Close after 2 successes
    reset_timeout: 30s,         // Try half-open after 30s
}

http {
    GET "/orders"
    circuit: orders_api
    retry: conservative
}
```

### Circuit States

```
Closed:     Normal operation. Failures counted.
Open:       Failing fast. No network calls. Wait for reset timeout.
Half-Open:  Trial call. Success → close. Failure → re-open.
```

### Return Type with Circuit

```hindsight
http { GET "/api" circuit: breaker }
// Returns: T | HttpError | Uncertain | CircuitOpen

match result {
    Success s => ...,
    Failure f => ...,
    Uncertain u => ...,
    CircuitOpen c => {
        // Circuit is open — fail fast
        // c.openedAt, c.resetAt available
    },
}
```

---

## Retry Budget

For high-throughput services:

```hindsight
app retry_budget http {
    window: 10s,
    max_retries_percent: 20,  // Only 20% of calls can be retries
}

// 100 calls/sec → max 20 retries/sec
// Prevents retry storms from killing recovery
```

---

## Return Type With Full History

```hindsight
type Uncertain = {
    reason: UncertainReason,
    attempts: List<AttemptInfo>,
}

type AttemptInfo = {
    attempt: i32,
    duration: Duration,
    result: AttemptResult,
}

type AttemptResult =
    | Timeout
    | ConnectionError { reason: String }
    | ServerError { status: i32 }
```

Full history. You know exactly what happened on each attempt.

---

## Summary

| Principle | Implementation |
|-----------|----------------|
| Faults have layers | Type what we can, design for what we can't |
| Timeout is uncertainty | `Uncertain`, not `Error` |
| Retry on failure is safe | Certain failure → retry |
| Retry on uncertainty needs idempotency | Uncertain → check first or use idempotency key |
| Jitter is mandatory | Baked. Prevents thundering herd. |
| Circuit breakers prevent cascading | Fail fast when service is down |
| Full history available | Every attempt recorded |
