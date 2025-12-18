# Chapter 8: Errors & Faults

## 8.3 Panic: Unrecoverable Errors

Some situations cannot be recovered:

```hindsight
fn unreachable(message: String) -> ! {
    panic(message);  // Process terminates
}
```

Panic is for:
- Logic errors that should never happen
- Corrupted state that cannot continue
- Resource exhaustion (OOM)

Panic is NOT for:
- Missing files (use `NotFound`)
- Network failures (use error types)
- Invalid input (use validation)

### The `!` Return Type

`!` means "never returns":

```hindsight
fn alwaysPanics() -> ! {
    panic("This function never returns normally");
}

fn infiniteLoop() -> ! {
    loop { }
}
```

---

[← Introduction](08_00-intro.md) | [Next: Fault Layers →](08_02-fault-layers.md)
