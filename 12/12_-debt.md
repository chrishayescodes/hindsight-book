# Chapter 12: Technical Debt

> *"Escape hatches exist. They cannot be silent."*

---

This chapter explores Hindsight's approach to technical debt—making every shortcut visible, tracked, and queryable rather than hidden until crisis.

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](12_00-intro.md) | Philosophy & The Mechanism |
| [12.3-12.4 Annotations](12_01-annotations.md) | Annotation Types & What Gets Captured |
| [12.5-12.6 Dashboard](12_02-dashboard.md) | The Debt Dashboard & Queries |
| [12.7-12.8 Trends](12_03-trends-ci.md) | Trend Tracking & CI Integration |
| [12.9-12.11 Summary](12_04-planning-summary.md) | Sprint Planning & Summary |

---

## Quick Reference

| Annotation | What It Allows | Risk Level |
|------------|----------------|------------|
| `incomplete_match` | Ignoring union variants | Medium |
| `panic` | Using panic! | High |
| `unwrap` | Force unwrapping | High |
| `unchecked_arithmetic` | Skipping overflow checks | Medium |
| `unchecked_index` | Skipping bounds checks | High |
| `unsafe_cast` | Type coercion | High |
| `raw_pointer` | Raw pointer manipulation | Critical |
| `deprecated` | Using deprecated APIs | Low |

---

## Core Principles

- **Escape hatches exist** — `#[allow(...)]` annotations
- **Cannot be silent** — Compiler enforces reason
- **Debt is tracked** — Location, type, reason, date, author
- **Debt is queryable** — Filter by any dimension
- **Trends visible** — Week-over-week tracking
- **CI enforces limits** — Fail builds at threshold

**Key Principle:** You can defer handling. You cannot defer documenting why.

---

[← Chapter 11: Configuration](../11/11_-configuration.md) | [Chapter 13: Optimization →](../13/13_-optimization.md)
