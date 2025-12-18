# Chapter 8: Errors & Faults

> *"Exceptions hide control flow. Result types make errors values."*

---

"Exception" conflates two different things: recoverable failures and unrecoverable situations. Hindsight separates these explicitly—errors are values you handle, panics terminate the process.

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](08_00-intro.md) | Philosophy, Errors as Values |
| [8.3 Panic](08_01-panic.md) | Unrecoverable Errors, The `!` Type |
| [8.4 Fault Layers](08_02-fault-layers.md) | What Can Be Typed |
| [8.5 Timeout & Uncertainty](08_03-timeout-uncertainty.md) | The Uncertain State |
| [8.6 Retry Strategies](08_04-retry.md) | Backoff, Jitter, Configuration |
| [8.7 Circuit Breakers](08_05-circuit-breakers.md) | Preventing Cascading Failures |
| [8.8-8.10 Mapping & Summary](08_06-mapping-process-summary.md) | MappingError, Process Death, Summary |

---

## Quick Reference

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

---

## The Core Insight

If it can fail, the type says so. If it can't be typed, design for restart.

| Traditional | Reality |
|-------------|---------|
| HTTP timeout | Expected, recoverable |
| File not found | Expected, recoverable |
| Division by zero | Expected, preventable |
| Out of memory | Unrecoverable |
| Stack overflow | Unrecoverable |

---

[← Chapter 7: Functions](../07/07_-functions.md) | [Chapter 9: Boundaries →](../09/09_-boundaries.md)
