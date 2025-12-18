# Chapter 8: Errors & Faults

## 8.6 Retry Strategies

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

[← Timeout & Uncertainty](08_03-timeout-uncertainty.md) | [Next: Circuit Breakers →](08_05-circuit-breakers.md)
