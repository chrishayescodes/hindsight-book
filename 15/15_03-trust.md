# 16.6-16.7 Trust Hierarchy & What This Prevents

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

Each prevention mechanism reinforces the others. Typosquatting requires a public registry—there isn't one. Supply chain attacks require implicit trust—trust is explicit. Malicious updates require automatic upgrades—versions are pinned.

---

[← Capabilities & Sandbox](15_02-capabilities.md) | [Next: Boundaries & Summary →](15_04-boundaries-summary.md)
