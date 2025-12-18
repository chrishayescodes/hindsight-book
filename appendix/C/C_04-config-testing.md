# C.4 Configuration & Testing

## Configuration Hell

| Approach | The Pain |
|----------|----------|
| XML | Verbose, untyped, far from code |
| Annotations | Magic strings, reflection |
| YAML | Indent-sensitive, untyped |
| Env Variables | Stringly-typed, no validation |

---

## The Configuration Spectrum

Configuration has swung between extremes.

**XML era (2000s):** Everything in XML. Spring beans, Hibernate mappings, web.xml. Verbose, far from code, no compile-time checking. Typos became runtime errors.

**Annotation era (2010s):** Move configuration to code via annotations. `@Autowired`, `@Entity`, `@RequestMapping`. Closer to code but still magic strings evaluated at runtime.

**YAML era (now):** Back to external files but different syntax. Kubernetes manifests, GitHub Actions, Docker Compose. Still untyped, still runtime-validated.

**Environment variables:** The twelve-factor app approach. Simple but stringly-typed. `PORT=8080` works until someone sets `PORT=eight-thousand`.

Each approach has tradeoffs. None provides compile-time validation of configuration correctness.

---

## What If Configuration Were Typed Code?

```hindsight
config Server {
    port: Port = 8080,
    host: Host = "localhost",
    timeout: Duration = 30s,
    maxConnections: i32 where 1..10000 = 100,
}
```

The configuration is code. The types are checked at compile time. Invalid values are compile errors, not runtime surprises.

```hindsight
// Compile error: "eight-thousand" is not a valid Port
config Server {
    port: "eight-thousand",
}
```

The twelve-factor approach works for deployment—inject values from the environment. But the schema is in the code, validated at startup, typed throughout the application.

---

## Testing Pain

| Approach | The Pain |
|----------|----------|
| Unit Tests with Mocks | Testing mocks, not code |
| Integration Tests | Slow, flaky |
| E2E Tests | Even slower, more flaky |
| Test Coverage | Rewards bad tests |

---

## The Testing Pyramid Problem

The testing pyramid says: many unit tests, fewer integration tests, even fewer E2E tests.

In practice:
- Unit tests with mocks test that mocks return what you told them to return
- Integration tests require running databases, are slow, and fail mysteriously
- E2E tests are the slowest, most brittle, and often the only tests that catch real bugs

The pyramid assumes unit tests are valuable. When business logic is tangled with I/O, unit tests require mocking everything. The tests become complex, brittle, and test the wrong things.

---

## The Deeper Problem

**If types encoded more invariants, you'd need fewer tests.**

A function that accepts `User` doesn't need tests for null users—the type prevents them. A function that accepts `PositiveInteger` doesn't need tests for negative values—the type prevents them.

Tests exist to verify behavior the type system doesn't guarantee. Richer types mean fewer tests. More precise types mean more confident code.

```hindsight
fn processOrder(order: Paid) -> Shipped {
    // No test needed for "what if order isn't paid?"
    // The type guarantees it's paid.
}
```

This doesn't eliminate testing. Business logic still needs verification. But the tests focus on business rules, not defensive checking.

---

## Property-Based Testing

When types can't encode all invariants, property-based testing helps:

```hindsight
#[property]
fn sortedListIsSorted(list: List<i32>) {
    let sorted = list.sort();
    sorted.windows(2).all(|(a, b)| a <= b)
}
```

Instead of testing specific cases, test properties that should always hold. The framework generates random inputs and finds counterexamples.

This complements strong types: types encode structure, properties encode behavior.

---

[← Enterprise Architecture](C_03-enterprise.md) | [Next: The Meta-Lesson →](C_05-meta-lesson.md)
