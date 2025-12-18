# Chapter 8: Errors & Faults

## 8.8 MappingError: True Hindsight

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

## 8.9 Design for Process Death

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

## 8.10 Summary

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

[← Circuit Breakers](08_05-circuit-breakers.md) | [Chapter Index](08_-errors-and-faults.md)

---

[← Chapter 7: Functions](../07/07_-functions.md) | [Chapter 9: Boundaries →](../09/09_-boundaries.md)
