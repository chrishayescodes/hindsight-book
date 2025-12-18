# 11.1 Async as Explicit State Machine

```hindsight
type ProcessState =
    | NotStarted
    | Step1Complete { a: A }
    | Step2Complete { a: A, b: B }
    | Finished { result: C }
    | Failed { error: Error, at: ProcessState }

fn process(state: ProcessState) -> ProcessState {
    match state {
        NotStarted => {
            let a = step1();
            Step1Complete { a }
        },
        Step1Complete { a } => {
            let b = step2(a);
            Step2Complete { a, b }
        },
        Step2Complete { a, b } => {
            let c = step3(b);
            Finished { result: c }
        },
        Finished f => f,
        Failed f => f,
    }
}
```

The state machine is explicit. You can:
- See all states
- Persist any state
- Resume from any state
- Know exactly where failure occurred

---

## Benefits of Explicit State

### Visibility

Every possible state is enumerated in a union type. Reading the type tells you exactly what states exist. No hidden intermediate states, no implicit suspension points.

### Persistence

Any state can be serialized and stored. A process that reaches `Step1Complete` can save that state to a database, crash, restart, and continue from `Step1Complete` without re-running `step1`.

### Resumability

The function accepts its current state and returns the next state. Resume from any point by calling the function with the saved state.

### Debuggability

When something fails, the `Failed` variant captures both the error and the state at which failure occurred. Logs become meaningful: "Failed at Step2Complete with TimeoutError" tells you exactly what happened.

---

## The Tradeoff

This is more verbose than `async/await`. Three lines of TypeScript become twenty lines of Hindsight. The verbosity is the point—it forces the developer to think about states, name them, and handle them explicitly.

Whether this tradeoff is worthwhile depends on how important crash recovery and debugging are to the application. For a script that runs once and exits, it's overkill. For a payment processor that handles millions of transactions, it might be essential.

---

[← Introduction](10_00-intro.md) | [Next: Actors →](10_02-actors.md)
