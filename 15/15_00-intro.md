# 16.1-16.2 Package Ecosystem Tradeoffs & Core Principles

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

[← Chapter 16: Package Management](15_-packages.md) | [Next: The Blessed Collection →](15_01-blessed.md)
