# Chapter 14: Toolchain

## 14.8 Build Commands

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

## 14.9 LSP Support

Language Server Protocol for editor integration:

- Inline type hints
- Go to definition
- Find references
- Rename refactoring
- Error squiggles
- Autocomplete

---

## 14.10 Summary

| Feature | Purpose |
|---------|---------|
| `--emit` flags | Inspect every compilation stage |
| Annotated output | See what transforms happened |
| Build profiles | Environment-specific injection |
| Stack traces | Show desugared context |
| `hindsight debt` | Technical debt dashboard |

**Key Principle:** No magic. Every transformation visible and inspectable.

---

[← Stack Traces & Structure](14_03-stack-traces-structure.md) | [Chapter Index](14_-toolchain.md)

---

[← Chapter 13: Optimization](../13/13_-optimization.md) | [Chapter 15: Package Management →](../15/15_-packages.md)
