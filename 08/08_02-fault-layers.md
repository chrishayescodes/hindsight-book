# Chapter 8: Errors & Faults

## 8.4 Fault Layers

Beyond your code, failures exist in layers:

```
┌─────────────────────────────────────────────────────────────────────┐
│  YOUR CODE                                                          │
│  Logic errors, type errors                                          │
│  Hindsight: Prevented at compile time                               │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────────┐
│  PROTOCOL BOUNDARIES                                                │
│  HTTP timeout, SQL error, disk full, queue down                     │
│  Hindsight: Typed in DSL return types                               │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────────┐
│  PROCESS BOUNDARIES                                                 │
│  Out of memory, killed by OOM, segfault, process restart            │
│  Hindsight: Cannot type. Process dies. Orchestrator restarts.       │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────────┐
│  INFRASTRUCTURE                                                     │
│  Node failure, network partition, region outage                     │
│  Hindsight: Cannot type. Outside the process.                       │
└─────────────────────────────────────────────────────────────────────┘
```

### The Line: Did Your Process Receive a Response?

- **Yes** → It can be typed (protocol errors)
- **No** → It can't be typed (process death)

### What Can Be Typed

| Layer | Example | Typeable |
|-------|---------|----------|
| Your code | Logic error | ✓ Compile error |
| Protocol | HTTP timeout | ✓ `T \| HttpError` |
| Protocol | SQL deadlock | ✓ `T \| SqlError` |
| Protocol | Disk full | ✓ `T \| FileError` |
| Process | OOM killed | ✗ Process dies |
| Infra | Node dies | ✗ Outside process |

---

[← Panic](08_01-panic.md) | [Next: Timeout & Uncertainty →](08_03-timeout-uncertainty.md)
