# Hindsight Configuration Specification

**Date:** December 2025  
**Status:** Design Document  
**Parent:** [Hindsight Philosophy](hindsight-philosophy.md)

---

## Overview

Configuration should be progressive: zero-config works, full control is available.

```
Level 0:  Works with zero config        (80% of cases)
Level 1:  Simple overrides              (15% of cases)
Level 2:  Named configurations          (4% of cases)
Level 3:  Full control                  (1% of cases)
```

If everyone uses Level 3, your defaults are wrong.
If nobody can use Level 3, your system is too rigid.

---

## Configuration Layers

```
┌─────────────────────────────────────────┐
│  System defaults (Hindsight provides)   │  Lowest priority
├─────────────────────────────────────────┤
│  App defaults (your hindsight.config)   │
├─────────────────────────────────────────┤
│  Named config (config: http.fast)       │
├─────────────────────────────────────────┤
│  Call-site override (timeout: 5s)       │  Highest priority
└─────────────────────────────────────────┘

Each layer overrides the one above.
Most specific wins.
```

---

## Level 0: Zero Config

```hindsight
// Just works. No decisions required.
let result = http { GET "/api/orders" };

// Effective configuration:
//   timeout: 30s
//   retries: 3 (GET only)
//   backoff: exponential { base: 100ms, cap: 30s }
//   jitter: full (always on)
//   connection_pool: 100
```

---

## Level 1: Simple Overrides

```hindsight
// Override just what's different
let result = http { 
    GET "/slow-report" 
    timeout: 5m
};

let result = http {
    POST "/orders"
    idempotency_key: key
    retries: 3              // Safe because idempotent
};

let result = sql {
    SELECT * FROM large_table
    timeout: 2m
};
```

---

## Level 2: Named Configurations

### Standard Library Configs

```hindsight
// Predefined patterns — pick the one that fits

config http.fast {
    timeout: 5s,
    retries: 2,
    backoff: exponential { base: 50ms, cap: 500ms },
}

config http.patient {
    timeout: 5m,
    retries: 5,
    backoff: exponential { base: 1s, cap: 30s },
}

config http.critical {
    timeout: 30s,
    retries: 5,
    backoff: exponential { base: 200ms, cap: 10s },
    circuit: auto,
}

config http.fire_and_forget {
    timeout: 5s,
    retries: 0,
}
```

### Usage

```hindsight
http { GET "/health" config: http.fast }
http { GET "/report" config: http.patient }
http { POST "/payment" config: http.critical }
http { POST "/analytics" config: http.fire_and_forget }
```

### Custom Named Configs

```hindsight
// Define your own patterns
config our_internal_api {
    timeout: 5s,
    retries: 3,
    backoff: exponential { base: 50ms, cap: 1s },
    circuit: breakers.internal,
}

config third_party_api {
    timeout: 30s,
    retries: 2,
    backoff: exponential { base: 500ms, cap: 10s },
    circuit: breakers.external,
}
```

---

## Level 3: Full Control

```hindsight
let result = http {
    GET "/special-case"
    timeout: 10s,
    retries: 5,
    backoff: exponential { base: 100ms, cap: 5s },
    retry_on: [Timeout, ServerError],
    circuit: breakers.special,
    pool: pools.dedicated,
};
```

---

## System Defaults

These are THE defaults. Chosen carefully. Based on production experience.

```hindsight
system defaults {
    http {
        timeout: 30s,
        retries: {
            GET: 3,
            HEAD: 3,
            POST: 0,
            PUT: 0,
            PATCH: 0,
            DELETE: 0,
        },
        backoff: exponential { base: 100ms, cap: 30s },
        jitter: full,               // BAKED — not changeable
        connection_pool: 100,
        follow_redirects: true,
        max_redirects: 5,
    },
    
    sql {
        timeout: 30s,
        connection_pool: 20,
        transaction_isolation: read_committed,
        retry_on_deadlock: true,
        max_deadlock_retries: 3,
    },
    
    file {
        buffer_size: 64kb,
        create_parents: true,
        overwrite: false,           // Safe default
    },
    
    amqp {
        prefetch: 10,
        ack_timeout: 30s,
        reconnect: true,
        reconnect_delay: exponential { base: 1s, cap: 60s },
    },
}
```

### Where Defaults Come From

| Source | Examples |
|--------|----------|
| Protocol specs | HTTP timeout semantics, SQL isolation levels |
| Cloud provider recommendations | AWS: 30s timeout, exponential backoff |
| Production war stories | Thundering herd → jitter mandatory |
| Research papers | "Exponential Backoff and Jitter" (AWS) |
| Framework conventions | Rails, Spring defaults that worked |

Defaults aren't arbitrary. They're distilled experience.

---

## App-Level Defaults

Override system defaults for your whole project:

```hindsight
// hindsight.config

app defaults {
    http {
        timeout: 10s,               // Our services are fast
        connection_pool: 50,        // We don't need 100
    },
    
    sql {
        timeout: 60s,               // Our queries are complex
        connection_pool: 50,        // More DB connections
    },
}
```

### Environment-Aware Defaults

```hindsight
app defaults {
    http {
        timeout: match env {
            development => 5s,      // Fast feedback
            staging => 30s,
            production => 30s,
        },
        
        retries: match env {
            development => 0,       // Fail fast in dev
            staging => 3,
            production => 3,
        },
        
        circuit_breaker: match env {
            development => disabled, // Don't mask failures in dev
            staging => enabled,
            production => enabled,
        },
    },
}
```

---

## Retry Configuration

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
    | None                                          // Immediate (rarely correct)
    | Linear { delay: Duration }                    // delay * attempt
    | Exponential { base: Duration, cap: Duration } // base * 2^attempt, capped

type RetryCondition =
    | Timeout
    | ConnectionError
    | ServerError           // 5xx
    | RateLimited           // 429
    | Specific { codes: Set<i32> }
```

### Named Retry Strategies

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
```

### Per-Attempt vs Total Timeout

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

## Circuit Breaker Configuration

```hindsight
circuit_breaker orders_api {
    failure_threshold: 5,       // Open after 5 failures
    success_threshold: 2,       // Close after 2 successes in half-open
    reset_timeout: 30s,         // Try half-open after 30s
    half_open_max_calls: 3,     // Max concurrent calls in half-open
}

circuit_breaker payments_api {
    failure_threshold: 3,       // More sensitive
    success_threshold: 3,
    reset_timeout: 60s,         // Longer cooldown
}

// Usage
http { GET "/orders" circuit: orders_api }
http { POST "/payments" circuit: payments_api }
```

### Auto Circuit Breakers

```hindsight
// Auto-create circuit breaker per host
http {
    GET "/api"
    circuit: auto
}

// Equivalent to:
circuit_breaker auto_api_example_com {
    failure_threshold: 5,
    success_threshold: 2,
    reset_timeout: 30s,
}
```

---

## Connection Pool Configuration

```hindsight
pool default_http {
    max_connections: 100,
    max_connections_per_host: 10,
    idle_timeout: 60s,
    connection_timeout: 5s,
}

pool high_throughput {
    max_connections: 500,
    max_connections_per_host: 50,
    idle_timeout: 120s,
    connection_timeout: 10s,
}

pool database {
    max_connections: 20,
    min_connections: 5,         // Keep warm
    idle_timeout: 300s,
    connection_timeout: 10s,
    max_lifetime: 1h,           // Recycle connections
}
```

---

## App-Level Policies

Cross-cutting concerns that apply to all calls:

```hindsight
app policy http {
    before_request: (req) => {
        req.headers.add("Authorization", "Bearer {getToken()}");
        req.headers.add("X-Request-Id", RequestId.generate());
        req.headers.add("X-Client-Version", BUILD_VERSION);
    },
    
    after_response: (req, res, duration) => {
        metrics.record("http.request", {
            method: req.method,
            host: req.host,
            status: res.status,
            duration: duration,
        });
    },
    
    on_error: (req, err) => {
        log.error("HTTP request failed", {
            method: req.method,
            url: req.url,
            error: err,
        });
    },
    
    on_retry: (req, attempt, err) => {
        log.warn("HTTP retry", {
            url: req.url,
            attempt: attempt,
            reason: err,
        });
    },
}

app policy sql {
    before_query: (query) => {
        span.addTag("db.statement", query.truncated(1000));
    },
    
    after_query: (query, duration, rows) => {
        metrics.record("sql.query", {
            duration: duration,
            rows: rows,
        });
        
        if duration > 1s {
            log.warn("Slow query", { query: query, duration: duration });
        }
    },
}
```

---

## Configuration Visibility

### Show Effective Config

```bash
$ hindsight build --show-config

http GET "/api/orders":
  timeout: 30s              (system default)
  retries: 3                (system default for GET)
  backoff: exponential      (system default)
    base: 100ms
    cap: 30s
  jitter: full              (baked)
  connection_pool: default  (100 connections)
  circuit: none

http POST "/payments":
  timeout: 30s              (app default)
  retries: 0                (system default for POST)
  circuit: payments_api     (explicit)
    failure_threshold: 3
    reset_timeout: 60s
```

### Explain Config Option

```bash
$ hindsight config --explain http.timeout

http.timeout
============

Default: 30s
Type: Duration (1ms to 1h)
Overridable: Yes (app default, named config, call-site)

How long to wait for a response before returning Uncertain.

Recommendations:
  - Internal services: 5-10s
  - External APIs: 30s
  - Report generation: 1-5m
  - File uploads: based on size

Related:
  - http.retries: How many times to retry
  - http.total_timeout: Max time including retries
  - http.per_attempt_timeout: Alias for http.timeout

See also: Philosophy Doc, Part XXI (Timeout Is Uncertainty)
```

### List All Config

```bash
$ hindsight config --list http

http.timeout          30s         Duration    Per-request timeout
http.total_timeout    none        Duration?   Total time including retries
http.retries          0-3         i32         Retry count (by method)
http.backoff          exponential Backoff     Retry backoff strategy
http.jitter           full        Jitter      BAKED - not configurable
http.connection_pool  100         i32         Max connections
http.follow_redirects true        bool        Follow HTTP redirects
http.max_redirects    5           i32         Max redirect hops
```

---

## Configuration Validation

```hindsight
app defaults {
    http {
        timeout: -5s,               // ERROR: must be positive
        retries: 100,               // WARNING: > 10 is unusual
        connection_pool: 10000,     // WARNING: > 1000 is unusual
        backoff: exponential {
            base: 0ms,              // ERROR: base must be > 0
            cap: 50ms,              // WARNING: cap < base * 2^retries
        },
    },
}
```

```bash
$ hindsight check

ERROR: http.timeout must be positive (got: -5s)
ERROR: http.backoff.base must be greater than 0

WARNING: http.retries of 100 is unusually high
  Typical values: 0-5
  Are you sure this is intentional?

WARNING: http.connection_pool of 10000 is unusually high
  Typical values: 10-500
  This may exhaust system resources

WARNING: http.backoff.cap (50ms) is less than base * 2^retries
  With base=100ms and retries=3, cap should be >= 800ms
  Current cap will be reached on first retry
```

---

## What's Baked (Not Configurable)

| Setting | Value | Why |
|---------|-------|-----|
| Jitter | Always on | Prevents thundering herd. Always correct. |
| Error in return type | Always | Protocol reality. Can't hide failures. |
| Timeout = Uncertain | Always | That's what timeout means. |
| Backoff minimum | 10ms | Faster causes CPU spin. |
| Max retries cap | 10 | More is almost always wrong. |

```hindsight
// These are ERRORS, not configuration:

app defaults {
    http {
        jitter: none,       // ERROR: jitter cannot be disabled
        retries: 50,        // ERROR: max retries is 10
    },
}
```

---

## Anti-Patterns

### Over-Configuration

```hindsight
// BAD: Configuring everything explicitly
let result = http {
    GET "/api"
    timeout: 30s,                   // Same as default
    retries: 3,                     // Same as default  
    backoff: exponential {          // Same as default
        base: 100ms,
        cap: 30s,
    },
};

// GOOD: Use defaults
let result = http { GET "/api" };
```

### Copy-Paste Configuration

```hindsight
// BAD: Repeating config everywhere
let r1 = http { GET "/a" timeout: 10s, retries: 5 };
let r2 = http { GET "/b" timeout: 10s, retries: 5 };
let r3 = http { GET "/c" timeout: 10s, retries: 5 };

// GOOD: Named config
config internal_api { timeout: 10s, retries: 5 }

let r1 = http { GET "/a" config: internal_api };
let r2 = http { GET "/b" config: internal_api };
let r3 = http { GET "/c" config: internal_api };
```

### Arbitrary Values

```hindsight
// BAD: Numbers without rationale
app defaults {
    http {
        timeout: 47s,       // Why 47?
        retries: 7,         // Why 7?
        connection_pool: 73, // Why 73?
    },
}

// GOOD: Intentional, documented values
app defaults {
    http {
        timeout: 45s,       // 3x our p99 latency (15s)
        retries: 3,         // Standard for idempotent calls
        connection_pool: 50, // 2x expected concurrent requests
    },
}
```

---

## Summary

| Principle | Implementation |
|-----------|----------------|
| Zero config works | System defaults handle 80% of cases |
| Progressive disclosure | Level 0 → 1 → 2 → 3 as needed |
| Override hierarchy | System → App → Named → Call-site |
| Constraints prevent footguns | Validation catches mistakes |
| Transparency | `--show-config` reveals effective settings |
| Documentation built-in | `--explain` for every option |
| Baked when correct | Jitter always on, errors always typed |

**The goal: Level 0 just works. Level 3 is there when you need it.**
