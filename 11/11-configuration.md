# Chapter 12: Configuration

> *"Good defaults mean zero config for common cases. Full control available when needed."*

---

## 12.1 Configuration Philosophy

Configuration should be:
- **Progressive**: Simple cases need zero config
- **Discoverable**: Easy to find what's available
- **Layered**: Baked → DSL defaults → Call-site → App policy
- **Transparent**: Always visible what's in effect

---

## 12.2 Configuration Layers

```
BAKED (non-negotiable)
  ↓ Error types, timeout=uncertain, jitter always on
DSL DEFAULTS (project-level)
  ↓ Timeout: 30s, retries by method
CALL-SITE (this specific call)
  ↓ Override timeout, add idempotency key
APP POLICY (cross-cutting)
  ↓ Auth headers, logging, metrics
```

### What's Baked

These cannot be changed:
- Return type includes errors (protocol reality)
- Timeout returns `Uncertain` (that's what it means)
- Jitter on retries (prevents thundering herd)
- Error types match protocol

### What's Configurable

```hindsight
// DSL level
dsl http {
    defaults {
        timeout: 30s,
        retries: 0,
        connection_pool: 100,
    }
}

// Call-site level
http {
    GET "/slow-report"
    timeout: 5m
    retries: 3
}
```

---

## 12.3 Progressive Disclosure

### Level 0: Zero Config (80% of cases)

```hindsight
let result = http { GET "/api/orders" };
// Timeout: 30s, Retries: 3 (GET), Backoff: exponential, Jitter: on
// Just works. No decisions required.
```

### Level 1: Simple Overrides (15% of cases)

```hindsight
let result = http { 
    GET "/slow-report" 
    timeout: 5m
};
```

### Level 2: Named Configurations (4% of cases)

```hindsight
config http.critical {
    timeout: 30s,
    retries: 5,
    backoff: exponential { base: 200ms, cap: 10s },
    circuit: auto,
}

http { POST "/payment" config: http.critical }
```

### Level 3: Full Control (1% of cases)

```hindsight
http {
    GET "/special"
    timeout: 10s,
    retries: 5,
    backoff: exponential { base: 100ms, cap: 5s },
    retry_on: [Timeout, ServerError],
    circuit: breakers.special,
    pool: pools.dedicated,
}
```

---

## 12.4 System Defaults

Based on production experience, research, and cloud provider recommendations:

```hindsight
system defaults {
    http {
        timeout: 30s,
        retries: { GET: 3, HEAD: 3, POST: 0, PUT: 0, DELETE: 0 },
        backoff: exponential { base: 100ms, cap: 30s },
        jitter: full,  // BAKED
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
}
```

Defaults aren't arbitrary. They're distilled experience.

---

## 12.5 App-Level Defaults

```hindsight
app defaults {
    http {
        timeout: 10s,           // Fast services
        connection_pool: 50,
    },
    
    sql {
        timeout: 60s,           // Complex queries
    },
}
```

### Environment-Aware

```hindsight
app defaults {
    http {
        timeout: match env {
            development => 5s,    // Fast feedback
            staging => 30s,
            production => 30s,
        },
        retries: match env {
            development => 0,     // Fail fast in dev
            _ => 3,
        },
    },
}
```

---

## 12.6 App-Level Policies

Cross-cutting concerns:

```hindsight
app policy http {
    before_request: (req) => {
        req.headers.add("Authorization", "Bearer {getToken()}");
        req.headers.add("X-Request-Id", RequestId.generate());
    },
    
    after_response: (req, res, duration) => {
        metrics.record("http.request", {
            method: req.method,
            status: res.status,
            duration: duration,
        });
    },
    
    on_error: (req, err) => {
        log.error("HTTP failed", { url: req.url, error: err });
    },
}
```

---

## 12.7 Configuration Visibility

```bash
$ hindsight build --show-config

http GET "/api":
  timeout: 30s              (system default)
  retries: 3                (system default for GET)
  backoff: exponential      (system default)
  jitter: full              (baked)
  connection_pool: default  (100)

$ hindsight config --explain http.timeout

http.timeout
============
Default: 30s
Type: Duration (1ms to 1h)
Overridable: Yes (DSL default, call-site)

How long to wait before returning Uncertain.

Recommendations:
  - Internal services: 5-10s
  - External APIs: 30s
  - Report generation: 1-5m
```

---

## 12.8 Configuration Validation

```hindsight
app defaults {
    http {
        timeout: -5s,           // ERROR: must be positive
        retries: 100,           // WARNING: > 10 unusual
        connection_pool: 10000, // WARNING: > 1000 unusual
    },
}
```

Constraints prevent footguns. Warnings catch likely mistakes.

---

## 12.9 Named Configurations

```hindsight
// Named retry strategy
retry_strategy conservative {
    max_attempts: 3,
    backoff: exponential { base: 500ms, cap: 30s },
    retry_on: [Timeout, ConnectionError],
}

// Named circuit breaker
circuit_breaker orders_api {
    failure_threshold: 5,
    success_threshold: 2,
    reset_timeout: 30s,
}

// Named complete config
config http.critical {
    timeout: 30s,
    retry: conservative,
    circuit: orders_api,
}

// Usage
http { GET "/orders" config: http.critical }
```

---

## 12.10 Summary

| Layer | Scope | Changeable |
|-------|-------|------------|
| Baked | All calls | No |
| System defaults | All projects | No (by design) |
| DSL defaults | Project | Yes |
| App defaults | Application | Yes |
| Call-site | Single call | Yes |
| App policy | Cross-cutting | Yes |

**Key Principle:** Good defaults mean zero config for common cases. Full control available when needed.

---

[← Chapter 11: Async](11-async.md) | [Chapter 13: Technical Debt →](13-debt.md)
