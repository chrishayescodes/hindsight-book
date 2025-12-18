# Chapter 14: Toolchain

> *"Sugar is convenience, not concealment. If sugar is added, there's an obligation to reveal what it becomes."*

---

The toolchain embodies a core principle: no magic. Every transformation the compiler performs is visible and inspectable. Sugar expands to explicit code. Build profiles inject behavior transparently. Stack traces show what actually executed.

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](14_00-intro.md) | Compilation Pipeline, Compiler Transparency |
| [14.3-14.4 Sugar Transparency](14_01-sugar-transparency.md) | Sugar Errors, Annotated Desugaring |
| [14.5 Compile-Time AOP](14_02-aop.md) | Aspect-Oriented Programming via Build Profiles |
| [14.6-14.7 Stack Traces & Structure](14_03-stack-traces-structure.md) | Desugared Stack Traces, Project Layout |
| [14.8-14.10 Build & Summary](14_04-build-lsp-summary.md) | Build Commands, LSP Support, Summary |

---

## Quick Reference

| Feature | Purpose |
|---------|---------|
| `--emit` flags | Inspect every compilation stage |
| Annotated output | See what transforms happened |
| Build profiles | Environment-specific injection |
| Stack traces | Show desugared context |
| `hindsight debt` | Technical debt dashboard |

---

## The Core Insight

No magic. Every transformation visible and inspectable.

```bash
# See what any sugar becomes
$ hindsight emit --annotate src/main.hs
```

---

[← Chapter 13: Optimization](../13/13_-optimization.md) | [Chapter 15: Package Management →](../15/15_-packages.md)
