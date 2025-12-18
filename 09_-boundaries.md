# Chapter 10: Boundaries & DSLs

> *"A string is never just a string. HTML is DOM hierarchy. SQL is relational algebra. They're already compiled—just too late, at runtime."*

---

This chapter explores Hindsight's approach to boundaries—the places where code touches physics. Rather than treating boundaries as library concerns, Hindsight makes them first-class language features through domain-specific languages (DSLs).

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](10_00-intro.md) | Boundaries Already Speak Different Languages |
| [10.3-10.5 DSLs, Not Libraries](10_01-dsls-not-libraries.md) | Why Boundaries Need DSLs & DSL Definition |
| [10.6-10.7 Failure Modes](10_02-failure-modes.md) | Developer Doesn't Decide & Trust Model |
| [10.8-10.9 Standards & Portability](10_03-standards-portability.md) | Standards vs Proprietary & Schema Sources |
| [10.10-10.12 Governance](10_04-governance.md) | Who Writes DSLs, Requirements & Versioning |
| [10.13-10.15 Ecosystem](10_05-ecosystem.md) | Boundaries vs Libraries & What Disappears |
| [10.16-10.29 User Input & Validation](10_06-input-validation.md) | The Input Boundary, WASM, & Form State |

---

## Quick Reference

**Core Principles:**
- Boundaries touch physics — DSLs are language-level, not libraries
- Failures are typed — `T | HttpError | MappingError`
- Developer doesn't decide failure modes — DSL declares them
- If DSL lies, it's a bug — fix once, everyone benefits
- Standards vs proprietary — the name tells the truth
- Domain expertise required — DSLs are encoded expertise

**Core DSLs:**

| DSL | Boundary | Returns |
|-----|----------|---------|
| `@http` | Network | `T \| HttpError \| MappingError` |
| `@sql` | Database | `T \| SqlError` |
| `@file` | Filesystem | `T \| FileError` |

**User Input (10.16-10.29):**
- User input is a boundary, but not a protocol boundary
- WASM enables same-type validation on client and server
- Types own validity; applications own experience
- Form state is a union type (state machine pattern)

---

## The Core Insight

```
Internal code:   Types eliminate errors (certainty)
Boundary code:   Types surface errors (honesty)
```

Your pure functions with correct types cannot fail — they're just math. Boundaries touch physics, which can always fail. DSLs make those failure modes explicit and inescapable.

---

[← Chapter 9: Errors & Faults](09-errors-and-faults.md) | [Chapter 11: Async & Actors →](11-async.md)
