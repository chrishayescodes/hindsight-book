# Chapter 6: Control Flow

> *"Deep nesting hides bugs. No if/else. Match or nothing."*

---

## 6.1 Design Philosophy: No If/Else

`if/else` enables deep nesting. Most developers have seen it:

```javascript
// The horror
if (user) {
    if (user.isActive) {
        if (user.hasPermission) {
            if (order) {
                if (order.isValid) {
                    // Finally, the actual logic
                }
            }
        }
    }
}
```

Hindsight doesn't have `if/else`. Instead:

| Need | Solution |
|------|----------|
| Branch on value | `match` expression |
| Conditional side effect | `when` statement |
| Inline conditional | Ternary `? :` |

---

## 6.2 Match Expression

The primary branching construct:

```hindsight
let message = match status {
    Active => "User is active",
    Inactive => "User is inactive", 
    Banned { reason } => "User banned: {reason}",
};
```

### Match Returns a Value

Every branch must return the same type:

```hindsight
let discount = match tier {
    Gold => 0.20,
    Silver => 0.10,
    Bronze => 0.05,
    None => 0.0,
};
```

### Exhaustiveness

All cases must be handled:

```hindsight
type Status = Active | Inactive | Pending;

let message = match status {
    Active => "active",
    Inactive => "inactive",
    // ERROR: Non-exhaustive match. Missing: Pending
};
```

### Wildcard Pattern

Handle remaining cases:

```hindsight
let message = match status {
    Active => "active",
    _ => "not active",  // Catches Inactive, Pending, etc.
};
```

### Guards

Add conditions to patterns:

```hindsight
let category = match age {
    n where n < 13 => "child",
    n where n < 20 => "teenager",
    n where n < 65 => "adult",
    _ => "senior",
};
```

---

## 6.3 When Statement

Conditional side effects without nesting:

```hindsight
when status {
    Active => log("User is active"),
    Banned { reason } => {
        log("User banned: {reason}");
        notifyAdmin(user);
    },
}
```

### When vs Match

| `match` | `when` |
|---------|--------|
| Expression (returns value) | Statement (side effects) |
| Must be exhaustive | Can be partial |
| Must assign or return | Just executes |

```hindsight
// match — must use the value
let x = match foo { ... };

// when — just do something
when foo {
    Bar => doSomething(),
}
// Other cases simply don't trigger
```

---

## 6.4 Ternary Expression

Simple inline conditionals:

```hindsight
let status = isActive ? "active" : "inactive";
let discount = isPremium ? 0.20 : 0.0;
```

### When to Use Each

| Situation | Use |
|-----------|-----|
| Multiple cases | `match` |
| Side effects | `when` |
| Simple binary choice | Ternary |

---

## 6.5 Loops

### For Loop

Iterate over collections:

```hindsight
for item in items {
    process(item);
}

for (index, item) in items.enumerate() {
    print("{index}: {item}");
}

for i in 0..10 {
    print(i);  // 0, 1, 2, ..., 9
}
```

### While Loop

Condition-based iteration:

```hindsight
let mut count = 0;
while count < 10 {
    print(count);
    count = count + 1;
}
```

### Loop (Infinite)

```hindsight
loop {
    let event = waitForEvent();
    when event {
        Quit => break,
        _ => handle(event),
    }
}
```

### Break and Continue

```hindsight
for item in items {
    when item.status {
        Skip => continue,      // Next iteration
        Stop => break,         // Exit loop
        _ => process(item),
    }
}
```

### Loop Labels

For nested loops:

```hindsight
'outer: for row in rows {
    for cell in row {
        when cell {
            Found target => break 'outer,  // Break outer loop
            _ => continue,
        }
    }
}
```

---

## 6.6 Block Expressions

Blocks are expressions that return their last value:

```hindsight
let result = {
    let a = computeA();
    let b = computeB();
    let c = combine(a, b);
    c  // Last expression is the value
};
```

### Early Return with `give`

```hindsight
let result = {
    let value = tryCompute();
    when value {
        None => give defaultValue,  // Exit block early
    }
    transform(value)
};
```

`give` exits the immediately enclosing block. `return` exits the function.

---

## 6.7 Return Semantics

### Explicit Return

```hindsight
fn compute(x: i32) -> i32 {
    return x * 2;
}
```

### Implicit Return (Last Expression)

```hindsight
fn compute(x: i32) -> i32 {
    x * 2  // No semicolon — this is returned
}
```

### The Semicolon Rule

- With semicolon: statement, value discarded
- Without semicolon: expression, value returned

```hindsight
fn example() -> i32 {
    let x = 5;      // Statement
    x * 2           // Expression — returned
}

fn example2() -> () {
    let x = 5;
    x * 2;          // Semicolon — value discarded, returns ()
}
```

---

## 6.8 No Early Return Abuse

The lack of `if/else` naturally prevents:

```javascript
// This pattern is impossible in Hindsight
function process(x) {
    if (!x) return null;
    if (!x.valid) return null;
    if (!x.ready) return null;
    return x.value;
}
```

Instead:

```hindsight
fn process(x: Thing | None) -> Value | None {
    match x {
        None => None,
        Thing t where !t.valid => None,
        Thing t where !t.ready => None,
        Thing t => t.value,
    }
}
```

All paths are visible. No hidden returns.

---

## 6.9 Summary

| Construct | Purpose | Returns Value |
|-----------|---------|---------------|
| `match` | Multi-way branch | Yes (expression) |
| `when` | Conditional side effects | No (statement) |
| `? :` | Binary choice | Yes (expression) |
| `for` | Collection iteration | No |
| `while` | Condition loop | No |
| `loop` | Infinite loop | No |
| `{ }` | Block | Yes (last expression) |

**Key Principle:** No `if/else` means no deep nesting. `match` is exhaustive. All paths are visible.

---

[← Chapter 5: Operators](05-operators.md) | [Chapter 7: Functions →](07-functions.md)
