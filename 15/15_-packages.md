# Chapter 16: Package Management

> *"If a pattern needs tooling, consider language support."*

---

This chapter explores Hindsight's approach to package management—trading openness for curation, with explicit trust and capability-based security.

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](15_00-intro.md) | Package Ecosystem Tradeoffs & Core Principles |
| [16.3 Blessed](15_01-blessed.md) | The Blessed Collection |
| [16.4-16.5 Capabilities](15_02-capabilities.md) | Capability System & WASM Sandbox |
| [16.6-16.7 Trust](15_03-trust.md) | Trust Hierarchy & What This Prevents |
| [16.8-16.10 Summary](15_04-boundaries-summary.md) | What Boundaries Replace & Summary |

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

[← Chapter 15: Toolchain](../14/14-toolchain.md) | [Appendix A: Grammar Reference →](../appendix-a-grammar.md)
