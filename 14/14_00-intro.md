# Chapter 14: Toolchain

> *"Sugar is convenience, not concealment. If sugar is added, there's an obligation to reveal what it becomes."*

---

## 14.1 Compilation Pipeline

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

## 14.2 Compiler Transparency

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

[← Chapter Index](14_-toolchain.md) | [Next: Sugar Transparency →](14_01-sugar-transparency.md)
