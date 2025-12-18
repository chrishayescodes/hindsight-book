# Chapter 16: Package Management

> *"If a pattern needs tooling, consider language support."*

---

## 16.1 Package Ecosystem Tradeoffs

Open registries like NPM have enabled tremendous innovation—2 million packages represent a massive amount of shared work. But openness comes with tradeoffs:

```
Tradeoffs of open registries:
  - Scale brings discovery challenges
  - Supply chain security requires vigilance  
  - Dependency trees can grow large
  - Maintenance status isn't always clear
  - Quality varies widely
```

Hindsight explores a different tradeoff: less openness, more curation.

---

## 16.2 Core Principles

### No Public Registry

There is no npmjs.com equivalent. Packages come from:

1. **Standard Library** — Core functionality, maintained by Hindsight team
2. **Blessed Collection** — Curated, audited, maintained packages
3. **Named Sources** — Explicit trust in specific maintainers

### Trust Is Explicit

```hindsight
// hindsight.toml

[dependencies]
# From standard library
std = "1.0"

# From blessed collection
json = "blessed:json/2.0"

# From specific maintainer you trust
charts = "github:trusteduser/charts@1.2.3"
```

You don't install from "the internet." You install from sources you've explicitly trusted.

---

## 16.3 The Blessed Collection

Curated packages that meet quality standards:

- **Maintained**: Active maintainer, responds to issues
- **Tested**: Comprehensive test coverage
- **Documented**: Clear API docs and examples
- **Audited**: Security review
- **Stable**: Follows semantic versioning

### BDFL Model

Each blessed package has a Benevolent Dictator For Life:
- Final say on API decisions
- Responsible for maintenance
- Can be replaced if they disappear

---

## 16.4 Capability System (Draft)

Packages declare what they need:

```hindsight
// package.toml
[capabilities]
requires = []  # Pure computation, no capabilities needed

[capabilities]
requires = ["network"]  # Needs HTTP

[capabilities]
requires = ["filesystem", "network"]  # Needs both
```

### At Installation

```bash
$ hindsight add charts

Package 'charts' requires capabilities:
  - none (pure computation)

Install? [Y/n]
```

```bash
$ hindsight add sketchy-analytics

Package 'sketchy-analytics' requires capabilities:
  - network
  - filesystem

⚠️  This package can access the network and filesystem.
Install? [y/N]
```

---

## 16.5 WASM Sandbox

Packages run in WASM sandbox:
- No filesystem access (unless capability granted)
- No network access (unless capability granted)
- Memory isolated
- Can't escape sandbox

Even if malicious code gets in, it can't do much damage without capabilities.

---

## 16.6 Trust Hierarchy

```
Most Trusted
─────────────────────
Standard Library     (hindsight team)
Blessed Collection   (curated, audited)
Named Sources        (you decide to trust)
─────────────────────
Least Trusted
```

No anonymous packages. No "just published yesterday by unknown123."

---

## 16.7 What This Prevents

| Attack Vector | How Prevented |
|---------------|---------------|
| Typosquatting | No public registry |
| Supply chain | Explicit trust, capabilities |
| Malicious updates | Pinned versions, audited |
| Abandoned packages | BDFL model, blessed curation |
| Dependency confusion | Named sources only |

---

## 16.8 What Boundaries Replace

Remember: boundaries are DSLs, not packages.

```
npm packages that disappear:
  axios, fetch, got       → http DSL (built-in)
  fs-extra, graceful-fs   → file DSL (built-in)
  pg, mysql, sequelize    → sql DSL (built-in)
  amqplib, bull           → amqp DSL (built-in)

What remains as packages:
  Pure computation libraries
  Domain-specific logic
  UI components
  Algorithms
```

The attack surface shrinks dramatically.

---

## 16.9 Open Questions

| Question | Status |
|----------|--------|
| How does blessed curation work? | TBD |
| What's the vetting process? | TBD |
| How are transitive deps handled? | TBD |
| Version conflict resolution? | TBD |
| Migration from npm ecosystem? | TBD |

This chapter is marked DRAFT for a reason.

---

## 16.10 Summary

| Principle | Implementation |
|-----------|----------------|
| No public registry | Blessed + named sources only |
| Explicit trust | You choose who to trust |
| Capabilities | Packages declare what they need |
| WASM sandbox | Can't escape without capability |
| Boundaries are built-in | Most "packages" are DSLs |

**Key Principle:** You don't trust "the internet." You trust specific sources explicitly.

---

[← Chapter 15: Toolchain](15-toolchain.md) | [Appendix A: Grammar Reference →](appendix-a-grammar.md)
