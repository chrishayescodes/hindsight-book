# 12.4-12.5 System Defaults & App-Level Defaults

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

---

## Environment-Aware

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

[← Progressive Disclosure](11_02-progressive-disclosure.md) | [Next: Policies →](11_04-policies.md)
