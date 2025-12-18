# Chapter 14: Toolchain

## 14.6 Stack Traces Show Desugared Code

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

## 14.7 Project Structure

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

[← Compile-Time AOP](14_02-aop.md) | [Next: Build & Summary →](14_04-build-lsp-summary.md)
