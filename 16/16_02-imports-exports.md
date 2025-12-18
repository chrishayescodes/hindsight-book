# 16.2 Imports & Exports

<!-- TODO: This section needs to be written -->

## Import Syntax

Possible syntaxes to consider:

```hindsight
// Import specific items
import { OrderId, processOrder } from Orders.Processing

// Import module with alias
import Orders.Processing as OP

// Import all exports (discouraged?)
import * from Orders.Processing
```

## Export Syntax

How are items marked as available to other modules?

```hindsight
// Option A: Explicit export keyword
export fn processOrder(order: Order) -> ProcessedOrder { ... }

// Option B: Visibility modifier
pub fn processOrder(order: Order) -> ProcessedOrder { ... }

// Option C: Export list at module level
module Orders.Processing
exports { processOrder, OrderResult }
```

---

## Re-exports

Can a module re-export items from another module?

```hindsight
// orders/mod.hs
// Re-export from submodules for convenience?
export { processOrder } from Orders.Processing
export { validateOrder } from Orders.Validation
```

---

## Open Questions

- [ ] Import syntax: `from X import Y` or `import Y from X`?
- [ ] Wildcard imports: allowed? discouraged? forbidden?
- [ ] Re-exports: supported?
- [ ] Cyclic imports: compile error or allowed?

---

**Status:** Stub - Needs specification

---

[← Module Declaration](16_01-declaration.md) | [Next: Visibility →](16_03-visibility.md)
