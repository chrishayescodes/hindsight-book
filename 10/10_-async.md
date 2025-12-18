# Chapter 11: Async & Actors

> *"Async is state, not syntax. State machines are explicit, not hidden."*

---

Concurrency is where implicit state causes the most damage. A simple `async/await` hides a state machine—suspension points become invisible, crash recovery becomes impossible, and debugging becomes archaeology.

What if the state machine were explicit? What if every async operation showed its states, could persist at any point, and could resume from any failure?

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](10_00-intro.md) | The Problem With async/await |
| [11.1 State Machines](10_01-state-machines.md) | Async as Explicit State |
| [11.2 Actors](10_02-actors.md) | Actor Systems, Messages |
| [11.3 Serialization](10_03-serialization.md) | Built-In Serialization |
| [11.4 Supervision](10_04-supervision.md) | Supervision Trees |
| [11.5 Async Types](10_05-async-types.md) | Return Types, Composition |
| [11.6 Timeouts & Parallelism](10_06-timeouts-parallelism.md) | Timeouts, Parallel, Race |
| [11.7 Event Sourcing](10_07-event-sourcing.md) | State Machines + Messages |
| [11.8 Summary](10_08-summary.md) | Concept Reference |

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

[← Chapter 10: Boundaries](../09/10_-boundaries.md) | [Chapter 12: Configuration →](../11/12-configuration.md)
