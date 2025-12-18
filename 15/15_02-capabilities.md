# 16.4-16.5 Capability System & WASM Sandbox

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

The default changes based on risk. Pure computation defaults to yes. Network + filesystem defaults to no.

---

## 16.5 WASM Sandbox

Packages run in WASM sandbox:

- No filesystem access (unless capability granted)
- No network access (unless capability granted)
- Memory isolated
- Can't escape sandbox

Even if malicious code gets in, it can't do much damage without capabilities. The sandbox is the last line of defense—capabilities are the first.

---

[← The Blessed Collection](15_01-blessed.md) | [Next: Trust Hierarchy →](15_03-trust.md)
