# Chapter 10: Async & Actors

> *"Async is state, not syntax. State machines are explicit, not hidden."*

---

Concurrency is where implicit state causes the most damage. A simple `async/await` hides a state machine—suspension points become invisible, crash recovery becomes impossible, and debugging becomes archaeology.

What if the state machine were explicit? What if every async operation showed its states, could persist at any point, and could resume from any failure?

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](10_00-intro.md) | The Problem With async/await |
| [10.1 State Machines](10_01-state-machines.md) | Async as Explicit State |
| [10.2 Actors](10_02-actors.md) | Actor Systems, Messages |
| [10.3 Serialization](10_03-serialization.md) | Built-In Serialization |
| [10.4 Supervision](10_04-supervision.md) | Supervision Trees |
| [10.5 Async Types](10_05-async-types.md) | Return Types, Composition |
| [10.6 Timeouts & Parallelism](10_06-timeouts-parallelism.md) | Timeouts, Parallel, Race |
| [10.7 Event Sourcing](10_07-event-sourcing.md) | State Machines + Messages |
| [10.8 Summary](10_08-summary.md) | Concept Reference |

---

## Quick Reference

| Concept | Implementation |
|---------|----------------|
| Async is state | Explicit state machines |
| Actors process messages | Single-threaded, supervised |
| Messages are unions | Same type system |
| Serialization automatic | Types know their shape |
| Supervision handles failure | Parents decide recovery |
| State can persist | Survive restarts |

---

## The Core Insight

```hindsight
type ProcessState =
    | NotStarted
    | Step1Complete { a: A }
    | Step2Complete { a: A, b: B }
    | Finished { result: C }
    | Failed { error: Error, at: ProcessState }
```

The state machine is explicit. You can see all states, persist any state, resume from any state, and know exactly where failure occurred.

---

[← Chapter 9: Boundaries](../09/09_-boundaries.md) | [Chapter 11: Configuration →](../11/11_-configuration.md)
