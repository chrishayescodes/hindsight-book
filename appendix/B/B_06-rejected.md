# Removed/Rejected Features

Features deliberately excluded from Hindsight, with rationale.

| Feature | Rationale |
|---------|-----------|
| `if`/`else` | Enables deep nesting |
| Exceptions | Hidden control flow |
| Null | Use `T \| None` |
| Inheritance | Composition instead |
| Traits/interfaces | Function properties suffice |
| Auto-currying | Obscures arity |
| UFCS | Autocomplete chaos |
| Force unwrap `!` | Causes crashes |
| Transparent aliases | Defeats type safety |

---

Each rejection represents a feature that exists in other languages, has known appeal, and was still deliberately excluded. The rationale is brief here—see the relevant chapters for full discussion.

---

[← Ecosystem](B_05-ecosystem.md) | [Appendix C: Historical Pain Points →](../C/C_-history.md)
