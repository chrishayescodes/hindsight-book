# 11.3 Serialization Built-In

Every type knows how to serialize:

```hindsight
type Order = {
    id: OrderId,
    items: List<Item>,
    customer: CustomerId,
}

// Serialization is automatic
let json = order.toJson();
let bytes = order.toBytes();
let proto = order.toProto();

// Deserialization is typed
let parsed: Order | MappingError = Order.fromJson(jsonString);
```

---

## No Annotations Required

```hindsight
// The type IS the schema
type User = {
    name: String,
    email: Email,
    age: i32,
}

// Serialization derives from shape
// No @JsonProperty, no @Serializable
```

The type definition contains all the information needed for serialization. Field names, types, and structure are explicit. Why should the developer annotate what the compiler can already see?

---

## Why Built-In?

In enterprise applications, serialization is not optional. Data crosses boundaries constantly:
- HTTP requests and responses
- Database reads and writes
- Message queues
- Cache storage
- Log entries
- API contracts

Every boundary crossing requires serialization. If serialization is an afterthought—bolted on through annotations and reflection—it becomes a source of bugs and boilerplate.

When the type system knows about serialization:
- Schema changes cause compile errors, not runtime failures
- Missing fields are caught before deployment
- Type mismatches are impossible
- No reflection overhead at runtime

---

## Deserialization Returns Errors

```hindsight
let parsed: Order | MappingError = Order.fromJson(jsonString);

match parsed {
    Order o => process(o),
    MappingError { field, expected, actual } => {
        log("Invalid JSON: {field} expected {expected}, got {actual}")
    },
}
```

Deserialization can fail. The type system says so. The developer must handle it. No `JsonParseException` at runtime, no null fields from missing data, no silent type coercion.

---

[← Actors](10_02-actors.md) | [Next: Supervision →](10_04-supervision.md)
