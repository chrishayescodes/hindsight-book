# 11.5 Async Return Types

```hindsight
fn fetchAndProcess(id: Id) -> AsyncResult<Processed, Error> {
    // Returns one of:
    // - Pending { state: FetchState }
    // - Complete { value: Processed }
    // - Failed { error: Error, at: FetchState }
}
```

The return type tells the full story. An async operation isn't just "success or failure"—it's "pending, complete, or failed at a specific state."

---

## Composition

```hindsight
fn pipeline(id: Id) -> AsyncResult<Final, Error> {
    fetch(id)
        .then(validate)
        .then(transform)
        .then(save)
}
// Each step is a state
// Failure includes which step failed
```

Async operations compose through `.then()`. Each step in the pipeline becomes a state in the resulting state machine. If `transform` fails, the error includes that it failed at the transform step, with the validated data available for debugging or retry.

---

## Why Typed Async?

Traditional async/await returns a `Promise<T>` or `Future<T>`—the value or an error. This loses information:
- Which step failed?
- What was the state when failure occurred?
- Can we retry from that state?

With typed async results:
- `Pending { state }` tells you where execution paused
- `Failed { error, at }` tells you what went wrong and where
- The state at failure can be logged, stored, or used for retry

---

## Retry Logic

```hindsight
fn withRetry<T, E>(
    op: () -> AsyncResult<T, E>,
    maxAttempts: i32
) -> AsyncResult<T, E> {
    let result = op();
    match result {
        Complete _ => result,
        Failed { error, at } when attempts < maxAttempts => {
            log("Retry {attempts}: failed at {at}");
            withRetry(op, maxAttempts - 1)
        },
        Failed _ => result,
        Pending _ => result,
    }
}
```

Retry logic becomes straightforward when failures carry state information. Log which state failed, retry the operation, track attempts.

---

[← Supervision](10_04-supervision.md) | [Next: Timeouts & Parallelism →](10_06-timeouts-parallelism.md)
