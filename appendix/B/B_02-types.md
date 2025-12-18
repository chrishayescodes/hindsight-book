# Type System Decisions

| Decision | Date | Rationale |
|----------|------|-----------|
| `named` for wrapper types | 2025-12 | Prevents Mars Climate Orbiter bugs |
| No `alias` (transparent) | 2025-12 | Transparent aliases defeat type safety |
| `where` for type constraints | 2025-12 | DDD value objects baked in |
| Parameterized `where` | 2025-12 | DI for validation |
| Constrained types return `T \| None` | 2025-12 | Construction may fail |

---

[← Syntax](B_01-syntax.md) | [Next: Control & Errors →](B_03-control-errors.md)
