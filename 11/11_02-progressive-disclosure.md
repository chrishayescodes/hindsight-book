# 12.3 Progressive Disclosure

## Level 0: Zero Config (80% of cases)

```hindsight
let result = http { GET "/api/orders" };
// Timeout: 30s, Retries: 3 (GET), Backoff: exponential, Jitter: on
// Just works. No decisions required.
```

---

## Level 1: Simple Overrides (15% of cases)

```hindsight
let result = http {
    GET "/slow-report"
    timeout: 5m
};
```

---

## Level 2: Named Configurations (4% of cases)

```hindsight
config http.critical {
    timeout: 30s,
    retries: 5,
    backoff: exponential { base: 200ms, cap: 10s },
    circuit: auto,
}

http { POST "/payment" config: http.critical }
```

---

## Level 3: Full Control (1% of cases)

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

[← Configuration Layers](11_01-layers.md) | [Next: Defaults →](11_03-defaults.md)
