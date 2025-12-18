# Chapter 11: Configuration

> *"Good defaults mean zero config for common cases. Full control available when needed."*

---

This chapter explores Hindsight's approach to configuration—progressive disclosure that starts with zero config and reveals full control only when needed.

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](11_00-intro.md) | Configuration Philosophy |
| [11.2 Layers](11_01-layers.md) | Configuration Layers (Baked → DSL → Call-site → Policy) |
| [11.3 Progressive](11_02-progressive-disclosure.md) | Progressive Disclosure (Zero Config to Full Control) |
| [11.4-11.5 Defaults](11_03-defaults.md) | System Defaults & App-Level Defaults |
| [11.6 Policies](11_04-policies.md) | App-Level Policies |
| [11.7-11.8 Visibility](11_05-visibility-validation.md) | Configuration Visibility & Validation |
| [11.9-11.10 Summary](11_06-named-configs-summary.md) | Named Configurations & Summary |

---

## Quick Reference

| Layer | Scope | Changeable |
|-------|-------|------------|
| Baked | All calls | No |
| System defaults | All projects | No (by design) |
| DSL defaults | Project | Yes |
| App defaults | Application | Yes |
| Call-site | Single call | Yes |
| App policy | Cross-cutting | Yes |

---

## Core Principles

- **Progressive** — Simple cases need zero config
- **Discoverable** — Easy to find what's available
- **Layered** — Baked → DSL defaults → Call-site → App policy
- **Transparent** — Always visible what's in effect

---

[← Chapter 10: Async](../10/10_-async.md) | [Chapter 12: Technical Debt →](../12/12_-debt.md)
