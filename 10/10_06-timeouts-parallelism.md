# 11.6 Timeouts on Async

```hindsight
let result = async {
    fetch(id)
    timeout: 30s
};

match result {
    Complete { value } => use(value),
    Timeout { after, state } => {
        // state tells how far execution got
    },
    Failed { error, at } => handleError(error),
}
```

Timeouts are not just "it took too long." They include the state reached before timeout. Did the fetch complete but validation take too long? Did the network call never return? The state tells you.

---

## Parallelism

```hindsight
// Parallel execution
let (a, b, c) = parallel {
    fetchA(id),
    fetchB(id),
    fetchC(id),
};
// All run concurrently
// Returns when all complete
```

The `parallel` block runs all operations concurrently and waits for all to complete. The result is a tuple of all results.

---

## Race

```hindsight
let first = race {
    primaryApi(id),
    fallbackApi(id),
};
// Returns first to complete
// Cancels others
```

The `race` block runs all operations concurrently and returns when the first completes. Remaining operations are cancelled.

This pattern is useful for:
- Fallback APIs (try primary, fall back to secondary)
- Hedged requests (send to multiple servers, use first response)
- Timeout racing (race operation against a timer)

---

## Cancellation

When operations are cancelled (by race, timeout, or explicit cancellation), they transition to a `Cancelled` state:

```hindsight
type AsyncResult<T, E> =
    | Pending { state: State }
    | Complete { value: T }
    | Failed { error: E, at: State }
    | Cancelled { at: State }
    | Timeout { after: Duration, at: State }
```

Every terminal state includes the state reached before termination. No operation simply "disappears"—its fate is always known.

---

## Structured Concurrency

The `parallel` and `race` blocks implement structured concurrency. Operations started within a block are bounded by that block:
- When the block exits, all operations complete or cancel
- No orphaned operations continue running
- Resource cleanup is guaranteed

This prevents the "fire and forget" pattern that leads to resource leaks and orphaned work in traditional async systems.

---

[← Async Types](10_05-async-types.md) | [Next: Event Sourcing →](10_07-event-sourcing.md)
