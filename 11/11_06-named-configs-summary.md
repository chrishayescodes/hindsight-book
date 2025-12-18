# 12.9-12.10 Named Configurations & Summary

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

Named configurations allow reuse across call sites while keeping the configuration visible and explicit.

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

[← Visibility & Validation](11_05-visibility-validation.md) | [Chapter 12: Technical Debt →](../12/12_-debt.md)
