# Chapter 15: Package Management

> *"If a pattern needs tooling, consider language support."*

---

This chapter explores Hindsight's approach to package management—trading openness for curation, with explicit trust and capability-based security.

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](15_00-intro.md) | Package Ecosystem Tradeoffs & Core Principles |
| [15.3 Blessed](15_01-blessed.md) | The Blessed Collection |
| [15.4-15.5 Capabilities](15_02-capabilities.md) | Capability System & WASM Sandbox |
| [15.6-15.7 Trust](15_03-trust.md) | Trust Hierarchy & What This Prevents |
| [15.8-15.10 Summary](15_04-boundaries-summary.md) | What Boundaries Replace & Summary |

---

## Quick Reference

| Source | Trust Level |
|--------|-------------|
| Standard Library | Highest (hindsight team) |
| Blessed Collection | High (curated, audited) |
| Named Sources | You decide |

```hindsight
[dependencies]
std = "1.0"                              # Standard library
json = "blessed:json/2.0"                # Blessed collection
charts = "github:trusteduser/charts@1.2.3"  # Named source
```

---

## Core Principles

- **No public registry** — Blessed + named sources only
- **Explicit trust** — You choose who to trust
- **Capabilities** — Packages declare what they need
- **WASM sandbox** — Can't escape without capability
- **Boundaries are built-in** — Most "packages" are DSLs

**Key Principle:** You don't trust "the internet." You trust specific sources explicitly.

---

[← Chapter 14: Toolchain](../14/14_-toolchain.md) | [Chapter 16: Modules →](../16/16_-modules.md)
