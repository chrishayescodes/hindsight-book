# Chapter 4: Type System

## 4.4 Records (Product Types)

Group related fields:

```hindsight
type Address = {
    street: String,
    city: String,
    state: State,
    zip: ZipCode,
}

type Person = {
    name: String,
    email: Email,
    address: Address,
}
```

---

### Sidebar: Syntax as Ergonomics

The record syntax borrows from TypeScript and Rust—curly braces, field: Type pairs, trailing commas allowed. This isn't novel; it's deliberately familiar.

But familiarity serves a purpose beyond comfort. The goal is to make *correct* code as easy to write as *incorrect* code. Compare defining a proper domain type:

```java
// Java — 40+ lines for a simple record with validation
public final class Person {
    private final String name;
    private final Email email;
    private final Phone phone;  // nullable

    public Person(String name, Email email, Phone phone) {
        Objects.requireNonNull(name);
        Objects.requireNonNull(email);
        this.name = name;
        this.email = email;
        this.phone = phone;
    }

    public String getName() { return name; }
    public Email getEmail() { return email; }
    public Optional<Phone> getPhone() { return Optional.ofNullable(phone); }

    // equals, hashCode, toString...
}
```

```hindsight
// Hindsight — 5 lines
type Person = {
    name: String,
    email: Email,
    phone: Phone?,
}
```

When the right thing takes 40 lines and the wrong thing takes 1 line, people do the wrong thing. Java developers pass raw strings because defining proper types is tedious. The boilerplate isn't just annoying—it's a tax on correctness.

The `?` suffix for optional fields (`Phone?` meaning `Phone | None`) exists because optionality is so common that forcing `Phone | None` everywhere would add friction. It's sugar, but justified sugar—the expanded form is always available, and both are semantically identical.

Construction mirrors declaration because the two should feel connected:

```hindsight
// Declaration
type Person = { name: String, email: Email }

// Construction — same shape
let p = Person { name: "Chris", email: Email("chris@example.com") }
```

No `new` keyword. No factory methods. The type name followed by the field values. What you see in the definition is what you write at construction.

---

### Optional Fields

```hindsight
type Person = {
    name: String,
    email: Email,
    phone: Phone?,      // Phone | None
}
```

### Construction

```hindsight
let addr = Address {
    street: "123 Main St",
    city: "Springfield",
    state: State.IL,
    zip: ZipCode("62701"),
};
```

### Record Constraints

```hindsight
type DateRange = {
    start: Date,
    end: Date,
} where start <= end;

type PasswordChange = {
    current: String,
    new: String,
    confirm: String,
} where new == confirm && new != current;
```

---

[← Named Types](04_01-named-types.md) | [Next: Sum Types →](04_03-sum-types.md)
