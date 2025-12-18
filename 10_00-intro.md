# Chapter 10: Boundaries & DSLs

> *"A string is never just a string. HTML is DOM hierarchy. SQL is relational algebra. They're already compiled—just too late, at runtime."*

---

## 10.0 Boundaries Already Speak Different Languages

Every interesting program talks to something else. Databases. APIs. Browsers. File systems. And at every one of these boundaries, you're already using a domain-specific language—whether you acknowledge it or not.

```
Boundary          Language
─────────────────────────────
Database          SQL
Browser           HTML, CSS, JavaScript
API contracts     JSON Schema, OpenAPI
Configuration     YAML, TOML, JSON
Build systems     Make, Gradle, custom DSLs
```

These aren't arbitrary choices. SQL exists because set-based relational operations don't map cleanly to imperative code. HTML exists because document structure isn't the same as program logic. Each boundary language evolved to express something that general-purpose languages express poorly.

Current approaches to this reality:

| Approach | Problem |
|----------|---------|
| Strings | No compile-time validation. SQL injection. Typos become runtime errors. |
| ORMs/Builders | Verbose. Leak abstractions. Can't express everything the underlying language can. |
| Code generation | Build complexity. Stale artifacts. Two sources of truth. |
| External tools | Separate compilation step. Integration friction. |

These tools add value, but they're working around a fundamental mismatch: the host language wasn't designed to embed other languages.

The question isn't whether to use DSLs at boundaries—you already do. The question is whether the language acknowledges this or forces you to pretend otherwise.

Why should the language at a boundary be the same as the main language? It shouldn't. SQL is better at expressing queries than method chains. HTML is better at expressing document structure than nested function calls. The specialized language exists because it's the right tool for that problem.

What's missing isn't a way to avoid DSLs—it's a way to *embed them safely*. Type-checked. Validated at compile time. With the host language's type system reaching into the embedded language and vice versa.

```hindsight
// The SQL is SQL. The type system ensures it matches.
let users = @sql {
    SELECT id, email, name
    FROM users
    WHERE active = true
} as List<User>
```

This isn't about replacing SQL with a Hindsight equivalent. It's about acknowledging that boundaries speak different languages and providing first-class support for that reality. The embedded language stays expressive. The host language provides safety.

---

## 10.1 What Are Boundaries?

Boundaries are where your code touches physics:

| Boundary | Physics |
|----------|---------|
| HTTP | Network cards, cables, remote machines |
| File | Disks, permissions, inodes |
| Database | Remote machines, query engines |
| Queue | Message brokers, network |
| Time | System clocks, NTP |
| Random | Hardware entropy |

These aren't abstractions. They're physics. You can't swap them out with mocks and expect the same behavior.

---

## 10.2 The Core Insight

```
Internal code:   Types eliminate errors (certainty)
Boundary code:   Types surface errors (honesty)
```

Your pure functions with correct types cannot fail — they're just math. Boundaries touch physics, which can always fail.

---

[← Chapter 9: Errors & Faults](09-errors-and-faults.md) | [Next: DSLs, Not Libraries →](10_01-dsls-not-libraries.md)
