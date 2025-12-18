# 16.4 Namespacing

<!-- TODO: This section needs to be written -->

## Qualified Names

When two modules export the same name, how is ambiguity resolved?

```hindsight
import { parse } from Json
import { parse } from Xml

// Ambiguous - which parse?
let result = parse(input)

// Qualified - explicit
let result = Json.parse(input)
```

---

## Name Resolution Rules

1. Local bindings shadow imports
2. Explicit imports shadow wildcard imports
3. Qualified names are always unambiguous

```hindsight
import { parse } from Json
import * from Xml  // Also has parse

fn example() {
    let parse = "local"  // Shadows import

    let a = parse        // "local" (local binding)
    let b = Json.parse   // Json's parse (qualified)
    let c = Xml.parse    // Xml's parse (qualified)
}
```

---

## Module Aliasing

Long module paths need aliases:

```hindsight
import Company.Products.Orders.Processing as Orders

let result = Orders.process(order)
```

---

## Open Questions

- [ ] Automatic aliases for deeply nested modules?
- [ ] Can module names conflict with type names?
- [ ] Global namespace items (prelude)?

---

**Status:** Stub - Needs specification

---

[← Visibility](16_03-visibility.md) | [Next: Summary →](16_05-summary.md)
