# Chapter 4: Type System

## 4.3 Named Types (Distinct Wrappers)

Wrap primitives with domain meaning:

```hindsight
named OrderId = UUID;
named CustomerId = UUID;
named Email = String;
named Quantity = i32;
```

---

### Sidebar: $125 Million in Type Safety

In 1999, NASA's Mars Climate Orbiter disintegrated in the Martian atmosphere. The cause: one team sent thrust data in pound-seconds, another expected newton-seconds. Both were just numbers. The software couldn't tell them apart.

```
// What they had (effectively)
type Thrust = f64;  // Pounds? Newtons? Who knows.

calculateTrajectory(thrustData);  // Compiles fine. Spacecraft crashes.
```

This is the cost of treating semantically distinct values as the same type. `f64` doesn't know it represents force. `String` doesn't know it's an email address. `UUID` doesn't know it's an order ID versus a customer ID.

Named types prevent this class of bug entirely:

```hindsight
named PoundSeconds = f64;
named NewtonSeconds = f64;

fn calculateTrajectory(thrust: NewtonSeconds) { ... }

let data: PoundSeconds = readFromLockheed();
calculateTrajectory(data);  // ERROR: Expected NewtonSeconds, got PoundSeconds
```

The compiler catches it. The spacecraft survives.

This is why Hindsight has `named` types instead of transparent aliases. An alias would let `PoundSeconds` and `NewtonSeconds` be used interchangeably—exactly the bug that cost $125 million. Named types are distinct. The name means something. The compiler enforces it.

---

### The DDD Connection

Named types are Hindsight's implementation of **Value Objects** from Domain-Driven Design.

Eric Evans introduced the concept in 2003: objects defined by their attributes rather than identity, immutable, and interchangeable only when their values match. A `Money` value of $10 USD is equal to another `Money` value of $10 USD—but not to the integer `10` or the string `"$10"`.

DDD practitioners have implemented value objects for decades, but most languages make it tedious:

```csharp
// C# — 30+ lines for a simple wrapper
public class OrderId : IEquatable<OrderId> {
    public Guid Value { get; }
    public OrderId(Guid value) => Value = value;
    public bool Equals(OrderId other) => Value == other?.Value;
    public override bool Equals(object obj) => obj is OrderId o && Equals(o);
    public override int GetHashCode() => Value.GetHashCode();
    public override string ToString() => Value.ToString();
    // ... operators, validation, etc.
}
```

```hindsight
// Hindsight — one line
named OrderId = UUID;
```

When the right thing is easy, people do it. When it takes 30 lines of boilerplate, people pass raw GUIDs and hope for the best.

Named types make DDD's Value Objects a first-class language feature. The domain model becomes the code.

---

### Sidebar: The Economics of Boilerplate

Why do developers pass raw strings instead of creating an `EmailAddress` type? Why do they use `int` for everything instead of `OrderId` and `CustomerId`?

It's not ignorance. It's economics.

Creating a proper value type in most languages costs 30-50 lines of boilerplate: constructor, equality, hash code, toString, maybe serialization. That cost is paid once per type, but it's paid *before* any benefit is seen. The benefit—compile-time safety, self-documenting code, impossible invalid states—accrues slowly over the life of the codebase.

Humans discount future benefits. The immediate cost is visible (write 40 lines). The future benefit is invisible (bugs that *didn't* happen). So developers cut corners, use primitives, and pay later in debugging time, production incidents, and maintenance burden.

This is why syntax matters. Not for aesthetics—for economics. When the right thing costs one line and the wrong thing also costs one line, people do the right thing.

But there's a deeper insight here: **what if the one-liner expands to those 40 lines?**

The spread operator isn't magic. It's sugar. When you write:

```hindsight
let updated = { ..user, email: newEmail };
```

The compiler generates the equivalent of:

```hindsight
let updated = User {
    id: user.id,
    name: user.name,
    email: newEmail,
    createdAt: user.createdAt,
    // ... every field
};
```

You write terse. The compiler writes verbose. The generated code is correct, complete, and handles every field. You don't pay the boilerplate tax, but you get the boilerplate's correctness.

This only works if code generation is foundational—built into the language, not bolted on. Languages that add codegen later (C# source generators, Java annotation processors, TypeScript transformers) always feel like second-class citizens. The syntax doesn't know about the generation. The tooling doesn't integrate cleanly. The errors are confusing.

When codegen is foundational, the language can provide terse syntax that expands to correct verbose code everywhere:

- `named Email = String` → full wrapper type with equality, hashing, construction
- `{ ..record, field: value }` → complete field-by-field copy with modification
- `type Order = | Draft | Paid | Shipped` → tagged union with exhaustive matching
- DSL blocks → validated, type-safe boundary code

The verbosity doesn't disappear. It moves. The compiler writes what you'd write if you had infinite patience and never made typos.

And crucially: **you can see what it wrote.**

Sugar is just code generation. If a developer wants to understand what `{ ..user, email: newEmail }` actually does, they ask:

```bash
$ hindsight expand src/users.hs --line 42
```

And the CLI shows the expansion. No magic. No hidden behavior. The terse syntax is a compression of explicit code, and that explicit code is always inspectable.

---

### Properties

- **Zero runtime cost**: Just the wrapped type at runtime
- **Compile-time distinction**: Can't pass `OrderId` where `CustomerId` expected
- **The name teaches**: `OrderId` tells you what it is

```hindsight
fn processOrder(orderId: OrderId, customerId: CustomerId) { ... }

let order = OrderId("abc-123");
let customer = CustomerId("xyz-789");

processOrder(order, customer);    // OK
processOrder(customer, order);    // ERROR: types don't match
```

### With Constraints (where clauses)

```hindsight
named PositiveInt = i32 where . > 0;
named Percentage = f64 where 0.0..=100.0;
named Email = String where .contains("@") && .length <= 254;
named USZipCode = String where .matches(r"^\d{5}(-\d{4})?$");
```

The `where` clause runs at construction. Invalid values cannot exist.

```hindsight
let x = PositiveInt(5);   // OK
let y = PositiveInt(-3);  // ERROR at compile-time (if known)
                          // Or ERROR at runtime (if dynamic)
```

### Parameterized Constraints (Functions as Dependencies)

Some validation can't happen with just the field value. Is the username taken? Is the email in a blocklist? Does this coupon code exist in the database?

Hindsight's approach: **pass the validation function to `where`**.

```hindsight
type User = {
    id: String,
    firstName: String,
    username: String,
} where (isUsernameAvailable: (String) => bool) {
    username.length() >= 3,           // Field-only constraint
    isUsernameAvailable(username),    // External constraint
}
```

Construction must provide the validator:

```hindsight
// Production — checks database
let user = User {
    id: "123",
    firstName: "Chris",
    username: "csmith",
} where (db.isUsernameAvailable);    // Returns User | None

// Test — always passes
let user = User {
    id: "123",
    firstName: "Test",
    username: "testuser",
} where ((s) => true);               // Returns User | None
```

---

### Sidebar: Dependency Injection Is Just Functions

Someone once said that dependency injection is for people who don't know math. It's provocative, but there's a point buried in there.

In pure functional programming, if a function needs some behavior, you just pass it a function. That's it. Higher-order functions are the primitive. Lambda calculus handles this naturally.

What DI frameworks do in OO languages:
1. Define an interface
2. Create an implementation
3. Register it in a container
4. Configure lifetimes
5. Let the framework wire it all up

All of this ceremony accomplishes what a functional programmer calls "passing a function as an argument."

Hindsight makes the functional approach the default. When a type needs external validation:

```hindsight
type User = { ... } where (validate: (String) => bool) { ... }
```

When a function needs a dependency:

```hindsight
fn processOrder(
    order: Order,
    calculateTax: (Order) => Money,
    sendNotification: (User, Order) => None,
) -> Receipt { ... }
```

No interfaces. No containers. No lifetime configuration. Just functions passed to functions.

---

### Sidebar: Where Clauses — Novel Territory

Named types with constraints (`where` clauses) extend a familiar pattern into less-proven territory.

The familiar part: newtypes, wrapper types, branded types—these exist in Haskell, TypeScript, and elsewhere. The idea that `OrderId` and `CustomerId` should be distinct types even though both wrap `UUID` is well-established.

The extension: embedding validation logic directly in the type definition. `named PositiveInt = i32 where . > 0` goes beyond tagging; it claims the type *proves* the constraint.

Questions that remain open:

- **Compile-time vs runtime clarity**: When constraints are statically knowable, the compiler can check them. When they depend on runtime values or external functions, validation happens at construction. Is this distinction clear enough to developers?
- **Error messages**: When construction fails, how does the developer know which constraint failed and why?
- **Async validation**: What if `isUsernameAvailable` needs to call a database? Does construction become async?

The reasoning is sound. The design questions remain open.

---

[← Introduction](04_00-intro.md) | [Next: Records →](04_02-records.md)
