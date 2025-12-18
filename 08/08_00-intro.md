# Chapter 8: Errors & Faults

> *"Exceptions hide control flow. Result types make errors values."*

---

## 8.1 Philosophy: No Exceptions

"Exception" conflates two different things:

| Traditional | Reality |
|-------------|---------|
| HTTP timeout | Expected, recoverable |
| File not found | Expected, recoverable |
| Division by zero | Expected, preventable |
| Out of memory | Unrecoverable |
| Stack overflow | Unrecoverable |

Hindsight separates these:

- **Errors**: Expected failure modes → union types
- **Panics**: Unrecoverable situations → process termination

---

## 8.2 Errors as Values

Errors are return values, not thrown exceptions:

```hindsight
fn divide(a: i32, b: i32) -> i32 | DivisionError {
    match b {
        0 => DivisionError,
        _ => a / b,
    }
}

fn findUser(id: UserId) -> User | NotFound {
    // ...
}

fn parseJson(text: String) -> Json | ParseError {
    // ...
}
```

### Handling Errors

```hindsight
match divide(10, x) {
    i32 result => use(result),
    DivisionError => handleError(),
}
```

You cannot ignore errors. The type forces handling.

### Error Types

```hindsight
type DivisionError = DivideByZero;

type FileError =
    | NotFound { path: String }
    | PermissionDenied { path: String }
    | DiskFull
    | IoError { code: i32, message: String };

type ParseError = {
    line: i32,
    column: i32,
    message: String,
    context: String,
};
```

---

[← Chapter Index](08_-errors-and-faults.md) | [Next: Panic →](08_01-panic.md)
