# Chapter 10: Boundaries & DSLs

## 10.3 Boundaries Are DSLs, Not Libraries

Libraries can obscure failure modes. DSLs make them explicit.

```hindsight
// DSL — failure modes are BAKED into the language
let customer = @http {
    GET "/customers/{id}"
} as Customer | HttpError | MappingError
// You MUST handle these. Cannot hide them.

// Library (typical approach in other languages)
let customer = httpClient.get("/customers/" + id);
// Returns: Customer (failures not visible in type)
// Or throws (hidden control flow)
```

---

## 10.4 DSL Definition

Each DSL declares what can go wrong:

```hindsight
dsl http {
    returns: T | HttpError | MappingError,

    errors: {
        HttpError: Timeout | ConnectionRefused | DnsError | TlsError | StatusError,
        MappingError: { expected: Type, received: String, path: String },
    },

    baked: [jitter_on_retry, error_types_visible],

    config: [timeout, retries, backoff, circuit_breaker],
}

dsl sql {
    returns: T | SqlError,

    errors: {
        SqlError: ConnectionError | QueryError | DeadlockError | ConstraintViolation,
    },
}

dsl file {
    returns: T | FileError,

    errors: {
        FileError: NotFound | PermissionDenied | DiskFull | IsDirectory | IoError,
    },
}
```

---

## 10.5 Usage

```hindsight
// HTTP
let customer = @http {
    GET "/customers/{id}"
} as Customer

// SQL
let orders = @sql {
    SELECT * FROM orders WHERE customer_id = {customerId}
} as List<Order>

// File
let config = @file {
    read "/etc/app/config.json"
} as Config
```

Each returns its declared error types. No surprises.

---

[← Introduction](10_00-intro.md) | [Next: Failure Modes →](10_02-failure-modes.md)
