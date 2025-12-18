# Chapter 10: Boundaries & DSLs

## 10.8 Standards vs Proprietary

Protocol boundaries have standards and proprietary options:

```hindsight
// Standard — portable
use dsl http.v3;        // HTTP/3
use dsl sql.iso;        // ISO SQL
use dsl amqp;           // AMQP protocol

// Proprietary — vendor lock-in
use dsl sql.sqlserver;  // T-SQL (Microsoft)
use dsl sql.postgres;   // PL/pgSQL (Postgres)
use dsl azure.servicebus;
use dsl aws.sqs;
```

**The name tells the truth.** `sql.iso` is portable. `sql.sqlserver` is not.

### Lock-In Visibility

```bash
$ hindsight portability

Portability Report
==================

Fully Portable:
  src/core/domain.hs         100% ISO SQL

Vendor-Specific:
  src/data/orders.hs         sql.sqlserver (T-SQL)
    Line 47: WITH (NOLOCK)
    Line 89: CROSS APPLY

Migration Cost Estimate:
  SQL Server → Postgres:      47 changes
  Azure Service Bus → Rabbit: 12 changes
```

---

## 10.9 Schema Sources

Schemas are separate from DSLs:

```hindsight
// Import schema from external source
schema stripe from "https://api.stripe.com/openapi/spec.json";
schema internal from "./schemas/internal.json";

// Use schema in DSL
let customer = @http {
    GET "/v1/customers/{id}"
} as stripe.Customer
```

Schema tells you the shape. DSL tells you the protocol.

---

[← Failure Modes](10_02-failure-modes.md) | [Next: Governance →](10_04-governance.md)
