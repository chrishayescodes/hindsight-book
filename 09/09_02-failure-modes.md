# Chapter 10: Boundaries & DSLs

## 10.6 The Developer Doesn't Decide Failure Modes

The protocol decides:

```hindsight
// You can't do this:
let customer = @http {
    GET "/customers/{id}"
} as Customer  // INVALID — can't opt out of physics
              // Return type is ALWAYS Customer | HttpError | MappingError
```

The DSL defines what can fail. You handle what the DSL says can fail. No more, no less.

---

## 10.7 If The Boundary Lies, It's A Bug

```hindsight
// If http DSL says it returns T | HttpError | MappingError
// And something else happens
// That's a BUG in the DSL, not a reason for try/catch

// Fix the DSL once → everyone benefits
// No "defensive programming" for unknowns
```

Three categories of failure:
1. **Known failure** → In DSL types, must handle
2. **DSL bug** → Fix the DSL
3. **Truly exceptional** → Hardware on fire, process dies

No middle ground of "might throw something, who knows."

---

[← DSLs, Not Libraries](10_01-dsls-not-libraries.md) | [Next: Standards & Portability →](10_03-standards-portability.md)
