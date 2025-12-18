# Appendix B: Design Decisions

> *"Good judgment comes from experience, and experience comes from bad judgment."*
> — Fred Brooks

---

A log of design decisions with dates and rationale. Every choice documented here represents a deliberate tradeoff—what was gained, what was sacrificed, and why.

## Sections

| Section | Topic |
|---------|-------|
| [Syntax](B_01-syntax.md) | `let`/`mut`, closures, semicolons, unit type |
| [Types](B_02-types.md) | Named types, `where` constraints, no aliases |
| [Control & Errors](B_03-control-errors.md) | No `if`/`else`, no exceptions, panic semantics |
| [Operators](B_04-operators.md) | Safe arithmetic, pipes, spread, literals |
| [Ecosystem](B_05-ecosystem.md) | Package management, toolchain |
| [Rejected](B_06-rejected.md) | Features deliberately excluded |

---

## Decision Format

Each decision includes:
- **What**: The choice made
- **Date**: When it was decided
- **Rationale**: Why this tradeoff was chosen

Decisions may be revisited. When they are, the new decision is logged with its own date and rationale, and the old decision is moved to a "superseded" section.

---

[← Appendix A: Grammar](../A/A_-grammar.md) | [Appendix C: Historical Pain Points →](../C/C_-history.md)
