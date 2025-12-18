# 7.9-7.10 Named/Default Parameters & Multiple Return Values

## 7.9 Named and Default Parameters

Parameters can have default values:

```hindsight
fn createUser(
    name: String,
    email: Email,
    role: Role = Role.User,
    active: bool = true,
) -> User {
    User { name, email, role, active }
}
```

Call sites can use names for clarity:

```hindsight
let user1 = createUser("Alice", "alice@example.com");
let user2 = createUser("Bob", "bob@example.com", role: Role.Admin);
let user3 = createUser("Carol", "carol@example.com", active: false);
```

Named parameters at call sites improve readability, particularly for boolean arguments where `true` or `false` alone offers no context.

---

## 7.10 Multiple Return Values

Functions returning multiple values use tuples or records:

```hindsight
fn divmod(a: i32, b: i32) -> (i32, i32) | DivisionError {
    match b {
        0 => DivisionError,
        _ => (a / b, a % b),
    }
}

let (quotient, remainder) = divmod(17, 5)?;
```

Named records improve clarity when the meaning isn't obvious from position:

```hindsight
type DivModResult = { quotient: i32, remainder: i32 };

fn divmod(a: i32, b: i32) -> DivModResult | DivisionError {
    match b {
        0 => DivisionError,
        _ => DivModResult { quotient: a / b, remainder: a % b },
    }
}
```

---

[← Generic Functions](07_06-generics.md) | [Next: No Overloading & Summary →](07_08-overloading-summary.md)
