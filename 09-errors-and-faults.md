# Chapter 9: Errors & Faults

> *"Exceptions hide control flow. Result types make errors values."*

---

## 9.1 Philosophy: No Exceptions

"Exception" conflates two different things:

| Traditional | Reality |
|-------------|---------|
| HTTP timeout | Expected, recoverable |
| File not found | Expected, recoverable |
| Division by zero | Expected, preventable |
| Out of memory | Unrecoverable |
| Stack overflow | Unrecoverable |

Hindsight separates these:

- **Errors**: Expected failure modes → union types
- **Panics**: Unrecoverable situations → process termination

---

## 9.2 Errors as Values

Errors are return values, not thrown exceptions:

```hindsight
fn divide(a: i32, b: i32) -> i32 | DivisionError {
    match b {
        0 => DivisionError,
        _ => a / b,
    }
}

fn findUser(id: UserId) -> User | NotFound {
    // ...
}

fn parseJson(text: String) -> Json | ParseError {
    // ...
}
```

### Handling Errors

```hindsight
match divide(10, x) {
    i32 result => use(result),
    DivisionError => handleError(),
}
```

You cannot ignore errors. The type forces handling.

### Error Types

```hindsight
type DivisionError = DivideByZero;

type FileError = 
    | NotFound { path: String }
    | PermissionDenied { path: String }
    | DiskFull
    | IoError { code: i32, message: String };

type ParseError = {
    line: i32,
    column: i32,
    message: String,
    context: String,
};
```

---

## 9.3 Panic: Unrecoverable Errors

Some situations cannot be recovered:

```hindsight
fn unreachable(message: String) -> ! {
    panic(message);  // Process terminates
}
```

Panic is for:
- Logic errors that should never happen
- Corrupted state that cannot continue
- Resource exhaustion (OOM)

Panic is NOT for:
- Missing files (use `NotFound`)
- Network failures (use error types)
- Invalid input (use validation)

### The `!` Return Type

`!` means "never returns":

```hindsight
fn alwaysPanics() -> ! {
    panic("This function never returns normally");
}

fn infiniteLoop() -> ! {
    loop { }
}
```

---

## 9.4 Fault Layers

Beyond your code, failures exist in layers:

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
│  INFRASTRUCTURE                                                     │
│  Node failure, network partition, region outage                     │
│  Hindsight: Cannot type. Outside the process.                       │
└─────────────────────────────────────────────────────────────────────┘
```

### The Line: Did Your Process Receive a Response?

- **Yes** → It can be typed (protocol errors)
- **No** → It can't be typed (process death)

### What Can Be Typed

| Layer | Example | Typeable |
|-------|---------|----------|
| Your code | Logic error | ✓ Compile error |
| Protocol | HTTP timeout | ✓ `T \| HttpError` |
| Protocol | SQL deadlock | ✓ `T \| SqlError` |
| Protocol | Disk full | ✓ `T \| FileError` |
| Process | OOM killed | ✗ Process dies |
| Infra | Node dies | ✗ Outside process |

---

## 9.5 Timeout Is Uncertainty

Timeout is special. It's not like other errors:

```
Connection Refused:  Server said no        → CERTAIN failure
HTTP 500:            Server said error     → CERTAIN failure
Timeout:             Waiting stopped        → UNCERTAIN
```

The operation might have:
- Never arrived at server
- Arrived, still processing
- Completed, response lost
- Completed, response slow

### The Type Model

```hindsight
type HttpResult<T> =
    | Success { value: T }
    | Failure { error: HttpError }           // Certain failure
    | Uncertain { reason: UncertainReason }  // Unknown outcome

type UncertainReason =
    | Timeout { after: Duration }
    | ConnectionLost { phase: RequestPhase }

type RequestPhase =
    | SendingRequest       // Lost while sending
    | WaitingForResponse   // Sent, waiting
    | ReceivingResponse    // Response started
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
        // Unknown outcome — must check before retry
        match checkOrderExists(order.idempotencyKey) {
            Some existing => done(existing),
            None => retry(),
        }
    },
}
```

### Idempotency Keys Make Retry Safe

```hindsight
let result = http {
    POST "/orders"
    body: order
    idempotency_key: order.clientId
};
// Now safe to retry on Uncertain — server will dedupe
```

---

## 9.6 Retry Strategies

### Backoff Types

```
None (immediate):     0ms, 0ms, 0ms          — Hammers failing service
Linear:               100ms, 200ms, 300ms    — Still aggressive
Exponential:          100ms, 200ms, 400ms    — Better
Exponential + cap:    100ms, 200ms, 400ms, 1000ms (cap) — Best
```

### Jitter Is Mandatory

Without jitter:
```
Server fails at 10:00:00
1000 clients retry at 10:00:00.100
Server fails again — "thundering herd"
```

With jitter:
```
Server fails at 10:00:00
Client A retries at 10:00:00.087
Client B retries at 10:00:00.134
Spread out — server can recover
```

**Jitter is baked. Not configurable. Because without it, you cause outages.**

### Retry Configuration

```hindsight
retry_strategy conservative {
    max_attempts: 3,
    backoff: exponential { base: 500ms, cap: 30s },
    retry_on: [Timeout, ConnectionError],
}

retry_strategy aggressive {
    max_attempts: 5,
    backoff: exponential { base: 50ms, cap: 1s },
    retry_on: [Timeout, ConnectionError, ServerError],
}

http { GET "/status" retry: aggressive }
http { POST "/payment" retry: none }  // Don't retry without idempotency
```

### Safe Defaults by Method

```hindsight
// Built into http DSL
GET, HEAD:     retry: conservative  // Safe to retry
POST, PUT, PATCH, DELETE:  retry: none  // Not safe without idempotency
```

---

## 9.7 Circuit Breakers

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
}
```

### Circuit States

```
Closed:     Normal operation. Failures counted.
Open:       Failing fast. No network calls. Wait for timeout.
Half-Open:  Trial call. Success → close. Failure → re-open.
```

### Return Type with Circuit

```hindsight
http { GET "/api" circuit: breaker }
// Returns: T | HttpError | Uncertain | CircuitOpen

match result {
    Success s => use(s),
    CircuitOpen c => {
        // Circuit is open — fail fast
        // c.openedAt, c.resetAt available
    },
    // ...
}
```

---

## 9.8 MappingError: True Hindsight

When external data doesn't match expected schema:

```hindsight
type MappingError = {
    expected: Type,
    received: String,      // Full payload preserved
    path: String,          // Exact field that diverged
    details: String,       // What went wrong
}
```

Example:
```hindsight
MappingError {
    expected: stripe.Customer,
    received: '{"id": "cus_123", "metadata": {"tier": 1}}',
    path: "metadata.tier",
    details: "Expected String, got Number",
}
```

Full context. Exact divergence. Reproducible.

---

## 9.9 Design for Process Death

State machines survive restarts:

```hindsight
actor OrderActor(id: OrderId) {
    #[persist]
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
// Orchestrator restarts process.
// Actor rehydrates from persisted state.
```

Process death can't be typed. But it can be designed for.

---

## 9.10 Summary

| Concept | Implementation |
|---------|----------------|
| Errors are values | `T \| Error` return types |
| No exceptions | No hidden control flow |
| Panic for unrecoverable | Process termination |
| Faults have layers | Type what can be typed, design for what can't |
| Timeout is uncertainty | `Uncertain`, not `Error` |
| Jitter is mandatory | Baked. Prevents thundering herd. |
| Circuit breakers | Fail fast when service is down |
| Full error context | MappingError preserves everything |

**Key Principle:** If it can fail, the type says so. If it can't be typed, design for restart.

---

[← Chapter 8: Pattern Matching](08-pattern-matching.md) | [Chapter 10: Boundaries & DSLs →](10_-boundaries.md)
