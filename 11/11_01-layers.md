# 12.2 Configuration Layers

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

---

## What's Baked

These cannot be changed:

- Return type includes errors (protocol reality)
- Timeout returns `Uncertain` (that's what it means)
- Jitter on retries (prevents thundering herd)
- Error types match protocol

---

## What's Configurable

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

[← Configuration Philosophy](11_00-intro.md) | [Next: Progressive Disclosure →](11_02-progressive-disclosure.md)
