# 12.1 Configuration Philosophy

Configuration should be:

- **Progressive**: Simple cases need zero config
- **Discoverable**: Easy to find what's available
- **Layered**: Baked → DSL defaults → Call-site → App policy
- **Transparent**: Always visible what's in effect

The goal is to eliminate configuration decisions for the 80% of cases where sensible defaults apply, while providing full control for the 20% that need it.

---

[← Chapter 12: Configuration](11_-configuration.md) | [Next: Configuration Layers →](11_01-layers.md)
