# Control Flow & Error Handling Decisions

## Control Flow

| Decision | Date | Rationale |
|----------|------|-----------|
| No `if`/`else` | 2025-12 | Prevents deep nesting |
| `when` for side effects | 2025-12 | Structurally cannot nest |
| No loop labels | 2025-12 | Simplicity, refactor nested loops |

---

## Error Handling

| Decision | Date | Rationale |
|----------|------|-----------|
| No exceptions | 2025-12 | Hidden control flow |
| Panic is not catchable | 2025-12 | Unrecoverable = crash |
| FFI exposes `Panic` type | 2025-12 | External code may panic |
| No `?` propagation | 2025-12 | Explicit matching required |

---

[← Types](B_02-types.md) | [Next: Operators →](B_04-operators.md)
