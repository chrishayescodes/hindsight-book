# Chapter 10: Boundaries & DSLs

## 10.13 Boundaries vs Libraries

```
Boundary:    Touches physics         → Language-level DSL
Library:     Pure computation        → Import

HTTP:        Network card            → DSL (@http { })
Sort:        Just math               → Library (list.sort())
JSON parse:  Just transformation     → Library (Json.parse())
File read:   Disk access             → DSL (@file { })
Regex:       Just pattern matching   → Library (Regex.match())
Database:    Remote machine          → DSL (@sql { })
```

You can't `npm install` physics. Boundaries are built into the language.

---

## 10.14 What Disappears

```
npm: 2 million packages
├── HTTP wrappers (axios, fetch, got)      → http DSL
├── File utilities (fs-extra)              → file DSL
├── Database adapters (pg, mysql)          → sql DSL
├── Queue clients (amqplib, bull)          → amqp DSL
└── All wrapping the same boundaries

Hindsight:
  Boundaries → Built into language
  Libraries  → Pure logic only
```

---

## 10.15 Summary

| Principle | Implementation |
|-----------|----------------|
| Boundaries touch physics | DSLs are language-level |
| Failures are typed | `T \| HttpError \| MappingError` |
| Developer doesn't decide | DSL declares failure modes |
| If DSL lies, it's a bug | Fix once, everyone benefits |
| Standards vs proprietary | Name tells the truth |
| Domain expertise required | DSLs are encoded expertise |
| Lock-in is visible | Portability report |

**Key Principle:** Boundaries can always fail. DSLs make failure types explicit and inescapable.

---

[← Governance](10_04-governance.md) | [Next: User Input & Validation →](10_06-input-validation.md)
