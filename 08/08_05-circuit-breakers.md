# Chapter 8: Errors & Faults

## 8.7 Circuit Breakers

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

[← Retry Strategies](08_04-retry.md) | [Next: Mapping & Summary →](08_06-mapping-process-summary.md)
