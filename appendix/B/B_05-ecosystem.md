# Package & Toolchain Decisions

## Package Management

| Decision | Date | Rationale |
|----------|------|-----------|
| No public registry | 2025-12 | Exploring curation tradeoffs |
| BDFL governance | 2025-12 | Faster decisions, clearer ownership |
| Git-based dependencies | 2025-12 | Decentralized |
| Pinned + signed packages | 2025-12 | Cryptographic verification |
| WASM sandbox | 2025-12 | Capabilities explicit |

---

## Toolchain

| Decision | Date | Rationale |
|----------|------|-----------|
| Sugar shows expansion | 2025-12 | Convenience, not concealment |
| Compiler `--emit` flags | 2025-12 | Inspect any stage |
| Stack traces show desugar | 2025-12 | Both original and expansion |
| Compile-time AOP | 2025-12 | Zero runtime cost |

---

[← Operators](B_04-operators.md) | [Next: Rejected Features →](B_06-rejected.md)
