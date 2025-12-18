# Appendix F: Standard Library

## F.3 Core Types

<!-- TODO: This section needs to be written -->

### Result Type

```hindsight
type Result<T, E> = Ok { value: T } | Err { error: E }

fn (self: Result<T, E>) map<U>(f: fn(T) -> U) -> Result<U, E>
fn (self: Result<T, E>) mapErr<F>(f: fn(E) -> F) -> Result<T, F>
fn (self: Result<T, E>) andThen<U>(f: fn(T) -> Result<U, E>) -> Result<U, E>
```

---

### Option Type

The `T?` syntax desugars to `T | None`:

```hindsight
// These are equivalent:
let maybeUser: User? = ...
let maybeUser: User | None = ...
```

---

### Domain Primitives

Types that enterprise code needs but most languages lack:

#### Money

```hindsight
type Money = {
    amount: Decimal,
    currency: Currency,
}

// Prevents mixed-currency arithmetic
fn (self: Money) add(other: Money) -> Money | CurrencyMismatch
```

#### DateTime Types

```hindsight
type Instant = ...        // Point in time (UTC)
type LocalDate = ...      // Date without timezone
type LocalTime = ...      // Time without timezone
type ZonedDateTime = ...  // Full date-time with zone

// Literals
let date = #2024-03-15
let time = #14:30:00
let instant = #2024-03-15T14:30:00Z
```

#### Email, URL, etc.

```hindsight
named Email = String where isValidEmail(.)
named Url = String where isValidUrl(.)
named PhoneNumber = String where isValidPhone(.)
```

---

**Status:** Stub - Needs specification

---

[← Collections](F_02-collections.md) | [Next: Built-in Functions →](F_04-functions.md)
