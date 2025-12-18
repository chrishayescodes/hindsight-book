# Chapter 15: Toolchain

> *"Sugar is convenience, not concealment. If sugar is added, there's an obligation to reveal what it becomes."*

---

## 15.1 Compilation Pipeline

```
Source (.hs)
    ↓
  Lexer        → Tokens
    ↓
  Parser       → AST
    ↓
  Desugaring   → Core AST (spread, pipes expanded)
    ↓
  Type Check   → Typed AST
    ↓
  Constraint   → Validated AST
    ↓
  Codegen      → WASM
```

---

## 15.2 Compiler Transparency

Every stage is inspectable:

```bash
# Emit desugared code
$ hindsight emit --desugar src/main.hs

# Emit after type resolution
$ hindsight emit --typed src/main.hs

# Emit after constraint validation
$ hindsight emit --validated src/main.hs

# Emit intermediate representation
$ hindsight emit --ir src/main.hs

# Emit all stages
$ hindsight emit --all src/main.hs
```

---

## 15.3 Sugar Transparency

When sugar (spread, pipes) fails, errors show both forms:

```
Error at line 47:
  let user = { ..dto, id: UserId(dto.id) };
              ^^^^^
  
Expanded to:
  let user = User {
      id: UserId(dto.id),
      name: dto.name,
      email: dto.email,      // ERROR: String is not Email
  };
  
Cannot assign String to Email. Did you mean: email: Email(dto.email)?
```

**Sugar is convenience, not concealment.**

---

## 15.4 Annotated Desugaring

```bash
$ hindsight emit --annotate src/main.hs
```

Output:
```hindsight
// Original: let result = data |> parse |> validate;
// ↓ Pipe expansion
let result = validate(parse(data));

// Original: let updated = { ..order, status: "shipped" };
// ↓ Spread expansion
let updated = Order {
    id: order.id,
    customer: order.customer,
    items: order.items,
    status: "shipped",
};
```

Every transformation explained.

---

## 15.5 Compile-Time AOP

Aspect-oriented programming via build profiles:

```hindsight
// hindsight.toml

[profile.development]
inject = [
    { before = "http.*", call = "devtools.logRequest" },
    { after = "http.*", call = "devtools.logResponse" },
]

[profile.production]
inject = [
    { before = "http.*", call = "metrics.startTimer" },
    { after = "http.*", call = "metrics.recordDuration" },
    { on_error = "http.*", call = "alerts.notify" },
]
```

### Your Code

```hindsight
fn fetchUser(id: UserId) -> User | HttpError {
    http { GET "/users/{id}" expect: User }
}
```

### After Injection (Development)

```hindsight
fn fetchUser(id: UserId) -> User | HttpError {
    devtools.logRequest("GET", "/users/{id}");
    let __result = http { GET "/users/{id}" expect: User };
    devtools.logResponse(__result);
    __result
}
```

### Viewing Injections

```bash
# See what's injected
$ hindsight emit --annotate --profile=development src/main.hs

# Original:
#   http { GET "/users/{id}" expect: User }
# 
# Injected by profile 'development':
#   before: devtools.logRequest("GET", "/users/{id}")
#   after: devtools.logResponse(__result)
```

---

## 15.6 Stack Traces Show Desugared Code

```
Error: HttpError.Timeout at src/api/users.hs:47

Call stack:
  fetchUser (src/api/users.hs:47)
    <desugared from: data |> parse |> fetchUser |> validate>
  processRequest (src/handlers/user.hs:23)
  main (src/main.hs:12)
```

When sugar is involved, stack traces show the original and expanded forms.

---

## 15.7 Project Structure

```
my-project/
├── hindsight.toml        # Project config
├── src/
│   ├── main.hs           # Entry point
│   ├── domain/           # Business logic
│   ├── api/              # HTTP handlers
│   └── db/               # Database access
├── test/
│   └── ...
└── schemas/
    └── api.json          # External schemas
```

### hindsight.toml

```toml
[package]
name = "my-project"
version = "0.1.0"

[dependencies]
# From blessed collection
std = "1.0"

[profile.development]
optimize = false
overflow_checks = true

[profile.release]
optimize = true
overflow_checks = false
lto = true
```

---

## 15.8 Build Commands

```bash
# Build
$ hindsight build

# Build for release
$ hindsight build --release

# Run
$ hindsight run

# Run tests
$ hindsight test

# Check without building
$ hindsight check

# Format code
$ hindsight fmt

# Show technical debt
$ hindsight debt

# Show configuration
$ hindsight config --show
```

---

## 15.9 LSP Support

Language Server Protocol for editor integration:

- Inline type hints
- Go to definition
- Find references
- Rename refactoring
- Error squiggles
- Autocomplete

---

## 15.10 Summary

| Feature | Purpose |
|---------|---------|
| `--emit` flags | Inspect every compilation stage |
| Annotated output | See what transforms happened |
| Build profiles | Environment-specific injection |
| Stack traces | Show desugared context |
| `hindsight debt` | Technical debt dashboard |

**Key Principle:** No magic. Every transformation visible and inspectable.

---

[← Chapter 14: Optimization](14-optimization.md) | [Chapter 16: Package Management →](16-packages.md)
