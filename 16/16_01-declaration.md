# 16.1 Module Declaration

<!-- TODO: This section needs to be written -->

## Defining a Module

How does code become a module? Options to consider:

### Option A: File-Based (Go, Python style)

```hindsight
// File: orders/processing.hs
// Module is implicitly "orders.processing"

fn processOrder(order: Order) -> ProcessedOrder { ... }
```

### Option B: Explicit Declaration (Rust, Haskell style)

```hindsight
module Orders.Processing

fn processOrder(order: Order) -> ProcessedOrder { ... }
```

### Option C: Directory-Based with Manifest

```
orders/
  module.hs      // declares module metadata
  processing.hs
  validation.hs
```

---

## Open Questions

- [ ] One module per file, or multiple?
- [ ] Nested modules: inline or separate files?
- [ ] Module naming: PascalCase or snake_case?
- [ ] Relationship to file system paths?

---

## Design Considerations

Whatever approach is chosen must:
1. Be unambiguous (no "which module is this?" questions)
2. Support tooling (IDE can determine module from file path)
3. Scale to large codebases (thousands of modules)
4. Work with the package system

---

**Status:** Stub - Needs specification

---

[← Introduction](16_00-intro.md) | [Next: Imports & Exports →](16_02-imports-exports.md)
