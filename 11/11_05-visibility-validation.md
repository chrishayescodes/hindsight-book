# 12.7-12.8 Configuration Visibility & Validation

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

[← Policies](11_04-policies.md) | [Next: Named Configurations & Summary →](11_06-named-configs-summary.md)
