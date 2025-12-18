# Chapter 4: Type System

> *"A string is never just a string. Names carry meaning."*

---

The type system is where Hindsight's philosophy becomes concrete. Most of what follows is borrowed—union types from ML, pattern matching from Haskell, named wrappers from domain-driven design. These are battle-tested ideas with decades of production use.

Some pieces are more experimental. The `where` clause for constrained types extends familiar patterns into less-proven territory. The claim that types can encode business rules at construction time is logical but not yet validated at scale.

This chapter presents both: the borrowed foundations and the novel extensions. Where something is established, it's noted. Where something is experimental, that's noted too.

---

## 4.1 Design Philosophy: Types as Constraints

Types aren't just labels — they're constraints that prove properties about your data.

**Traditional thinking:** "This variable holds an integer."
**Hindsight thinking:** "This variable holds a value that is proven to be an integer, proven to be positive, and proven to fit in 32 bits."

The type system is the first line of defense. If a value has a type, the type's constraints are proven. No runtime checks needed.

---

## 4.2 Primitive Types

| Type | Description | Range |
|------|-------------|-------|
| `i8`, `i16`, `i32`, `i64` | Signed integers | -2^(n-1) to 2^(n-1)-1 |
| `u8`, `u16`, `u32`, `u64` | Unsigned integers | 0 to 2^n-1 |
| `f32`, `f64` | Floating point | IEEE 754 |
| `bool` | Boolean | `true`, `false` |
| `char` | Unicode scalar | Single Unicode codepoint |
| `String` | UTF-8 text | Growable string |

These are the raw materials. They exist because computation ultimately operates on bits, bytes, and sequences.

But here's the thing: **you should rarely see them in application code.**

An `i32` doesn't know if it's a quantity, an age, a year, or a port number. A `String` doesn't know if it's an email, a password, a SQL query, or a person's name. The primitive carries no meaning. It can't protect you from mixing up an order ID with a customer ID—they're both just `UUID`.

Primitives are for libraries, algorithms, and the rare case where you genuinely need "just a number." Domain code should wrap them. That's what named types are for.

---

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

And the CLI shows the expansion:

```hindsight
// { ..user, email: newEmail } expands to:
User {
    id: user.id,
    name: user.name,
    email: newEmail,
    createdAt: user.createdAt,
}
```

No magic. No hidden behavior. The terse syntax is a compression of explicit code, and that explicit code is always inspectable. This is "Simple, Not Easy" applied to syntax: the complexity isn't hidden, it's generated—and the generation is transparent.

**Errors show both layers.** When something fails, the compiler shows your code *and* what it expanded to:

```
Error: Failed to construct User — missing fields

  Your code (src/mapping.hs:42):
    let user = User { ..vm, id: UserId(vm.id) };

  Spread expansion:
    let user = User { 
        id: UserId(vm.id),
        // ..vm contributed no fields (no name+type matches)
    };

  Missing:
    firstName: String
    email: Email
```

You see immediately: the spread didn't match anything. The types in `vm` don't align with `User`. No guessing. No "why didn't that work?"

**Stack traces mark expansions.** Runtime errors show where sugar expanded:

```
Error: None value in non-nullable context

  at UserId::new (src/types.hs:15)
  at <desugared spread> (src/mapping.hs:42)
  at processRequest (src/handler.hs:28)
```

The `<desugared spread>` marker tells you: this stack frame came from sugar expansion. The debugger isn't lying about where you are.

The developer who wants to understand the system can always interrogate it. The developer who trusts the expansion can write terse code and move on. Both paths are available.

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

Traditional approaches: inject a service, call a repository, hope someone validated before you. The validation logic scatters across the codebase. The type itself doesn't know what makes it valid.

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

C# has had this ability since 2007 (`Func<>`, `Action<>`). Java has had it since Java 8 (lambdas). But the ecosystems still reach for DI containers because the *idiom* is objects, not functions.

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

The type signature tells you exactly what's needed. Tests pass mock functions directly. Production passes real functions. The "framework" is just... calling functions.

This isn't novel—it's how ML, Haskell, and F# have worked for decades. The novelty is making it the default path in a language that targets the enterprise web development space, where DI containers have become unquestioned infrastructure.

---

### Sidebar: Where Clauses — Novel Territory

Named types with constraints (`where` clauses) extend a familiar pattern into less-proven territory.

The familiar part: newtypes, wrapper types, branded types—these exist in Haskell, TypeScript, and elsewhere. The idea that `OrderId` and `CustomerId` should be distinct types even though both wrap `UUID` is well-established.

The extension: embedding validation logic directly in the type definition. `named PositiveInt = i32 where . > 0` goes beyond tagging; it claims the type *proves* the constraint.

This is logical. If a value must always be positive, why not encode that in the type? If an email must contain `@`, why check it repeatedly instead of once at construction?

**Parameterized `where` addresses external dependencies.** Database lookups, service calls, blocklist checks—these become function parameters passed at construction. The type declares *what* validation it needs; the caller provides *how*.

Questions that remain open:

- **Compile-time vs runtime clarity**: When constraints are statically knowable, the compiler can check them. When they depend on runtime values or external functions, validation happens at construction. Is this distinction clear enough to developers?
- **Error messages**: When construction fails, how does the developer know which constraint failed and why? Multiple constraints in one `where` clause need individual error reporting.
- **Async validation**: What if `isUsernameAvailable` needs to call a database? Does construction become async? This is unexplored territory.

The reasoning is sound. The design questions remain open. This is an area where Hindsight imagines something beyond what's been proven elsewhere.

---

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

## 4.5 Sum Types (Discriminated Unions)

---

### The Core Insight

Types are not data buckets. They are representations of states.

Once this clicks, everything else follows:

- **Validation at the type level makes sense** — if a type represents a specific state, construction must prove you're actually in that state
- **Union types model processes** — a process isn't one object with nullable fields and a status enum; it's a set of distinct shapes, each representing a different state
- **Spread enables transitions** — moving from one state to another means constructing a new shape, carrying forward what's still relevant
- **OOP's approach is backwards** — modeling an entire process lifecycle in one class with optional fields for every possible state conflates "might be here" with "is here"

The shift is from asking "what fields might this object have?" to asking "what shape is this value right now?"

When you see a `Draft`, you know exactly what's there. When you see a `Shipped`, you know exactly what's there—and it's *different* from what's in a `Draft`. The type doesn't describe what *could* be; it describes what *is*.

This is why spread matters. This is why construction-as-validation matters. This is why named types matter. They're not separate features—they're all consequences of taking seriously the idea that a type is a statement about the shape of reality at this moment.

---

### Sidebar: "Make Illegal States Unrepresentable"

This insight has a name. Yaron Minsky, in a 2010 guest lecture at Harvard, coined the phrase: **"Make illegal states unrepresentable."**

The idea is deceptively simple: model your data so that nonsensical values can't be expressed. If an order can't be shipped without a tracking number, don't model it as "status = shipped, tracking = maybe null." Model it as a `Shipped` variant that *contains* the tracking number. The invalid state—shipped but no tracking—literally can't be constructed.

But the history goes deeper. Robin Milner developed ML at the University of Edinburgh in the 1970s as the "Meta Language" for the LCF theorem prover. The entire point of LCF's design was that theorems were an abstract type—you could only construct a value of type `theorem` by applying valid inference rules to axioms or other theorems. Invalid proofs weren't just wrong; they were *unconstructable*.

This is construction-as-validation at its most rigorous. The type system didn't check if your proof was valid after the fact. It made invalid proofs impossible to express. The compiler was the proof checker.

ML's algebraic data types—what we now call sum types or discriminated unions—emerged from this context. They weren't invented for convenience. They were invented for correctness in a domain where correctness was non-negotiable.

The HOPE language, developed by Rod Burstall at Edinburgh alongside ML, added pattern matching and helped establish the idiom: define your states as variants, let the compiler enforce exhaustive handling. Rust, Swift, TypeScript, and F# all inherited this pattern.

Scott Wlaschin's "Domain Modeling Made Functional" (2018) brought these ideas to the enterprise development world, showing how F#'s type system could encode business rules directly. His blog series "Designing with Types" walks through exactly this principle: if your types can represent invalid states, you'll spend your career writing code to check for them.

The functional programming community has known this for fifty years. The insight is finally crossing over.

---

Sum types—also called discriminated unions, tagged unions, or algebraic data types—trace back to Tony Hoare's 1966 work on ALGOL and were made foundational by ML in 1973 at the University of Edinburgh. The ML family (which includes OCaml and F#) built pattern matching around them. Rust, Swift, and TypeScript have since adopted variants of this pattern.

The key insight from fifty years of use: **enums that carry data are fundamentally different from enums that don't**.

---

### Sidebar: The Status Field Graveyard

Every enterprise codebase has a graveyard of status fields.

```csharp
public class Order {
    public string Status { get; set; }  // "draft", "submitted", "paid", "shipped", "cancelled"
    public DateTime? SubmittedAt { get; set; }
    public DateTime? PaidAt { get; set; }
    public PaymentInfo? Payment { get; set; }
    public DateTime? ShippedAt { get; set; }
    public string? TrackingNumber { get; set; }
    public DateTime? CancelledAt { get; set; }
    public string? CancellationReason { get; set; }
}
```

This is familiar. This is everywhere. And this is the source of endless bugs.

What happens when `Status` is "shipped" but `TrackingNumber` is null? The data model permits it. The code has to defend against it. Somewhere, a developer wrote `if (order.Status == "shipped" && order.TrackingNumber != null)` and somewhere else, another developer forgot.

What happens when someone typos "shiped" instead of "shipped"? It compiles. It runs. It breaks in production at 3am.

The pattern scales poorly. Each new status adds nullable fields. Each nullable field requires defensive checks everywhere it's accessed. The combinations multiply. The bugs multiply faster.

This isn't a tooling problem. Linters can't save you. Code review catches some of it. The fundamental issue is that the data model *permits invalid states*. The code must constantly guard against states the business logic says are impossible but the type system says are fine.

Functional programmers solved this decades ago. ML had it in 1973. Haskell refined it. The pattern has a name: **make invalid states unrepresentable**.

The insight: if a shipped order *must* have a tracking number, then the type for "shipped order" should *require* a tracking number. Not as a validation rule. Not as a comment. As structure.

---

The idea: model "one of these" with states, not status fields:

```hindsight
type Order = 
    | Draft { items: List<Item>, customer: CustomerId }
    | Submitted { items: List<Item>, customer: CustomerId, submittedAt: Instant }
    | Paid { items: List<Item>, customer: CustomerId, submittedAt: Instant, paidAt: Instant, payment: PaymentInfo }
    | Shipped { items: List<Item>, customer: CustomerId, submittedAt: Instant, paidAt: Instant, payment: PaymentInfo, shippedAt: Instant, tracking: TrackingNumber }
    | Cancelled { items: List<Item>, customer: CustomerId, cancelledAt: Instant, reason: String }
```

### The Shape IS The State

No status field. No invalid combinations. The variant determines what data exists.

```hindsight
// These are IMPOSSIBLE to represent:
// - Shipped order without tracking number
// - Paid order without payment info  
// - Draft order with shipped date
```

---

### Sidebar: The Desk Insight

There is no process where every state of an object is exactly the same.

Think of a desk. At any moment, you're working with some grouping of things:

- **Writing**: laptop, coffee, notes
- **Meeting**: laptop, camera, headphones
- **Packaging**: tape, scissors, labels

These aren't "desk states." They're different compositions for different activities. The desk isn't mutating—you're working with different sets of things.

OOP forces you to model this as:

```java
class Desk {
    Laptop laptop;           // sometimes used
    Coffee coffee;           // sometimes present
    Notes notes;             // sometimes present
    Camera camera;           // sometimes used
    Headphones headphones;   // sometimes used
    Tape tape;               // sometimes used
    DeskActivity activity;   // tells you which nulls are "valid"
}
```

Absurd. But this is how enterprise code actually looks.

Hindsight models reality:

```hindsight
type DeskActivity = 
    | Writing { laptop: Laptop, coffee: Coffee, notes: Notes }
    | Meeting { laptop: Laptop, camera: Camera, headphones: Headphones }
    | Packaging { tape: Tape, scissors: Scissors, labels: Labels }
```

Each state is exactly what you're working with. No more. No less. No nulls. No "which fields are valid right now?" The shape *is* the activity.

---

### Simple Enums

```hindsight
type Color = Red | Green | Blue;
type Direction = North | South | East | West;
type Month = Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec;
```

### Pattern Matching

```hindsight
match order {
    Draft d => "Order is draft with {d.items.length} items",
    Submitted s => "Submitted at {s.submittedAt}",
    Paid p => "Paid via {p.payment.method}",
    Shipped s => "Track at {s.tracking}",
    Cancelled c => "Cancelled: {c.reason}",
}
```

Exhaustive. Compiler enforces all cases handled.

---

## 4.6 State Machine Transitions

Section 4.5 made invalid *states* unrepresentable. But what about invalid *transitions*?

---

### Sidebar: Why Not Just Enums?

A reasonable question: "My language has enums. Can't I just use those for states?"

```csharp
public enum OrderStatus { Draft, Submitted, Paid, Shipped, Cancelled }

public class Order {
    public OrderStatus Status { get; set; }
    // ... still need all the nullable fields
}
```

The problem: traditional enums are just labels. They carry no semantic meaning. They enforce nothing.

The `Shipped` label doesn't *hold* the tracking number—it just says "this order is shipped, trust me." The tracking number still lives in a nullable field on the Order class. The enum doesn't know about it. The enum can't require it. You can set `Status = Shipped` and leave `TrackingNumber = null` and the compiler says nothing.

Enums are vocabulary without grammar. They give you words for states but no rules about what those states mean.

Sum types are **enums that carry data and enforce structure**. Each variant isn't just a label—it's a contract:

```hindsight
type Order = 
    | Draft { items: List<Item>, customer: CustomerId }
    | Shipped { items: List<Item>, customer: CustomerId, ..., tracking: TrackingNumber }
```

`Shipped` isn't a label attached to an Order. `Shipped` *is* an Order—one that structurally requires a tracking number. The compiler enforces it. You cannot construct a `Shipped` without providing the tracking number. The type *means* something.

Some languages call these "enums with associated values" (Swift), "tagged unions" (TypeScript), or "algebraic data types" (ML/Haskell). The name varies; the insight is the same: **the variant carries its requirements, not just its name**.

---

A Draft order can be submitted. A Submitted order can be paid. But can a Cancelled order be shipped? Can a Draft be shipped directly without payment? The states are valid individually—the question is which paths between them are allowed.

Traditional code handles this with guard clauses:

```csharp
public void Ship(Order order, TrackingNumber tracking) {
    if (order.Status != "paid") 
        throw new InvalidOperationException("Can only ship paid orders");
    // ... shipping logic
}
```

The same problem as before: the guard is a runtime check, easily forgotten, tested only if someone writes a test for that path. The type system doesn't help.

In Hindsight, methods attach to specific variants. The type signature *is* the guard:

```hindsight
fn (d: Draft) submit() -> Submitted {
    Submitted { ..d, submittedAt: Instant.now() }
}

fn (s: Submitted) pay(payment: PaymentInfo) -> Paid {
    Paid { ..s, paidAt: Instant.now(), payment: payment }
}

fn (p: Paid) ship(tracking: TrackingNumber) -> Shipped {
    Shipped { ..p, shippedAt: Instant.now(), tracking: tracking }
}

// Can't call ship() on Draft — won't compile
// Can't call pay() on Shipped — won't compile
// The type system IS the state machine
```

---

## 4.7 Construction as Validation

Types validate at construction, not usage:

```hindsight
named PositiveInt = i32 where . > 0;

fn double(p: PositiveInt) -> PositiveInt {
    // Inside here, p is GUARANTEED positive
    // No validation needed
    // The type already proved it
}
```

**Validate once, trust forever:**

```
Traditional:  Validate at every function entry
Hindsight:    Validate at construction, trust the type everywhere
```

If you have a `PositiveInt`, it's positive. Period.

---

### Sidebar: The Value Arrives Valid

This is perhaps the most practical benefit of type-level validation: **function bodies become simpler.**

Consider traditional defensive programming:

```
fn calculateDiscount(price: number, percentage: number): number {
    if (price < 0) throw new Error("price must be positive");
    if (percentage < 0 || percentage > 100) throw new Error("invalid percentage");
    // ... finally, the actual logic
    return price * (1 - percentage / 100);
}
```

Every function that deals with prices repeats the price validation. Every function that deals with percentages repeats the percentage validation. The validation logic is scattered, duplicated, and easy to forget.

Now consider:

```hindsight
named Price = f64 where . >= 0;
named Percentage = f64 where 0.0..=100.0;

fn calculateDiscount(price: Price, percentage: Percentage) -> Price {
    Price(price.value * (1 - percentage.value / 100))
}
```

No validation in the function body. The function just does the calculation. The values arrive already proven valid.

This is the Domain-Driven Design insight about value objects taken to its logical conclusion. When the type encodes the constraint, the constraint is checked once—at construction—and then *trusted everywhere the value travels*.

The business logic becomes visible. The defensive checks disappear. Not because validation stopped happening, but because it moved to the boundary where data enters the system. Inside the system, types carry proof.

---

### Sidebar: Most Processes Are State Machines

A deeper insight emerged from exploring type-level validation: **most business processes are state machines, and most "logic" is just compensating for weak types.**

Consider an order in a typical enterprise system:

```
Traditional:
type Order = {
    status: String,           // "draft", "submitted", "paid", "shipped"
    submittedAt: Date | null,
    paidAt: Date | null,
    paymentInfo: PaymentInfo | null,
    shippedAt: Date | null,
    trackingNumber: String | null,
}
```

Then the code fills with defensive checks: "if status is 'shipped' but trackingNumber is null, something is wrong." The data model *permits* invalid states, so every function must guard against them.

Hindsight's approach: **the shape IS the state.**

```hindsight
type Order = 
    | Draft { customer: CustomerId, items: List<Item> }
    | Submitted { customer: CustomerId, items: List<Item>, submittedAt: Instant }
    | Paid { customer: CustomerId, items: List<Item>, submittedAt: Instant, paidAt: Instant, payment: PaymentInfo }
    | Shipped { customer: CustomerId, items: List<Item>, submittedAt: Instant, paidAt: Instant, payment: PaymentInfo, shippedAt: Instant, tracking: TrackingNumber }
```

A `Shipped` order *cannot exist* without a tracking number. The invalid state is unrepresentable.

**Transitions use spread:**

```hindsight
fn (d: Draft) submit() -> Submitted {
    Submitted { ..d, submittedAt: Instant.now() }
}

fn (s: Submitted) pay(payment: PaymentInfo) -> Paid {
    Paid { ..s, paidAt: Instant.now(), payment: payment }
}

fn (p: Paid) ship(tracking: TrackingNumber) -> Shipped {
    Shipped { ..p, shippedAt: Instant.now(), tracking: tracking }
}
```

The spread operator carries forward the validated fields. The new fields are added. The return type *is* the new state. Invalid transitions don't compile—you can't call `ship()` on a `Draft`.

**This replaces defensive logic with type structure:**

| Traditional | Hindsight |
|-------------|-----------|
| Status field + null checks | Union variants with required fields |
| Runtime validation | Compile-time state machine |
| "if status == X && field != null" | Pattern match on variant |
| Comments explaining valid states | Types that make invalid states unrepresentable |

The spread operator isn't just syntactic convenience—it's the transition mechanism between states. Combined with construction-as-validation, you get a system where:

1. Values enter the system through construction (validated)
2. Values transition between states through spread (carrying proof forward)
3. Functions receive values that are *already* in a known valid state
4. No defensive logic needed inside the system

---

### Sidebar: Spread Across Bounded Contexts

The state machine insight extends further: **different layers of an enterprise application are different bounded contexts with different types for the same conceptual entity.**

```
API Layer        →   Domain Layer      →   Persistence Layer
(what clients     (business rules      (what the database
 send/receive)     and state machine)   stores)
```

Each layer has its own shapes. The pain in every enterprise codebase is managing these translations—AutoMapper configs, manual mapping functions, DTO factories. All of it is runtime (errors happen in production), stringly-typed (field name typos compile fine), and disconnected from the types (mapping config drifts from actual fields).

Spread makes this a compile-time, type-checked operation:

```hindsight
// API boundary type
type CreateOrderRequest = {
    customerId: String,
    items: List<{ productId: String, quantity: i32 }>,
}

// Boundary crossing: API → Domain
fn (req: CreateOrderRequest) toDraft() -> Draft | ValidationError {
    let customer = CustomerId(req.customerId) ?? give ValidationError("invalid customer");
    let items = req.items |> map(i => LineItem { 
        product: ProductId(i.productId) ?? give ValidationError("invalid product"),
        quantity: Quantity(i.quantity),
    });
    
    Draft { customer: customer, items: items }
}

// Domain → Persistence (when types align, spread handles it)
fn (order: Paid) toRow() -> OrderRow {
    OrderRow { ..order, id: order.id.value }
}
```

The mapping is explicit. The validation is at construction. **The boundary is visible in the code.**

This replaces AutoMapper entirely—and it's compile-time checked, visible in the code (no magic config), and explicit about transformations. When a field is renamed, the compiler catches it. When types don't align, you see exactly what needs manual handling.

*Chapter 10: Boundaries explores this in depth—why each layer needs different types, how DSLs speak each boundary's native protocol, what happens when external data doesn't match expectations, and how to model data that lives across multiple systems.*

---

### Sidebar: Parse, Don't Validate

This pattern has a name in the functional programming community: "parse, don't validate."

The phrase comes from Alexis King's influential 2019 blog post, though the idea predates it. The insight: validation that returns a boolean (`isValid(x)`) is weaker than parsing that returns a new type (`parse(x) -> T | Error`).

Why? Because validation doesn't change the type. After `if (isValidEmail(s))`, the variable `s` is still a `String`. The compiler doesn't know it's been checked. Every function that receives it must either trust the caller or validate again.

Parsing changes the type. `Email.parse(s)` returns `Email | ParseError`. If you have an `Email`, the parsing already happened. The type carries proof of validity.

Hindsight's `where` clauses are this idea made syntax. Instead of:

```
fn validateEmail(s: String) -> bool
fn sendEmail(to: String) { /* hope it's valid */ }
```

You write:

```hindsight
named Email = String where .contains("@") && .length <= 254;
fn sendEmail(to: Email) { /* guaranteed valid */ }
```

The construction *is* the parsing. The type *is* the proof.

This isn't Hindsight's invention—it's Hindsight recognizing what functional programming got right and making it syntactically first-class.

---

## 4.8 Spread Operator for Types

Universal mechanism for object transformation:

### Same-Type Updates

```hindsight
let updated = { ..order, status: "shipped" };
```

### Projections (Subset of Fields)

```hindsight
let summary: OrderSummary = { ..order };
// Takes only fields that exist in OrderSummary
```

### Boundary Mapping

```hindsight
// External DTO → Internal domain
let user: User = { ..dto, id: UserId(dto.id) };

// Internal domain → External DTO
let response: UserResponse = { ..user, id: user.id.value };
```

### State Transitions

```hindsight
fn (s: Submitted) pay(payment: PaymentInfo) -> Paid {
    Paid { ..s, paidAt: Instant.now(), payment: payment }
}
```

---

## 4.9 Domain Primitives

Expert-built types in standard library:

### Money

```hindsight
type Money = {
    cents: i64,          // Never floating point
    currency: Currency,
}

fn (m: Money) add(other: Money) -> Money | CurrencyMismatch
fn (m: Money) multiply(factor: i32) -> Money | OverflowError
fn (m: Money) display(locale: Locale) -> String
```

### Date and Time

```hindsight
type Date = { year: i32, month: Month, day: i8 }
type Time = { hour: i8, minute: i8, second: i8, nano: i32 }
type DateTime = { date: Date, time: Time }
type Instant = { epochNanos: i64 }  // UTC, no timezone
type ZonedDateTime = { instant: Instant, zone: TimeZone }

// Month is enum, not integer
type Month = Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec

// Arithmetic is type-safe
fn (d: Date) plus(period: Period) -> Date
fn (i: Instant) plus(duration: Duration) -> Instant
```

### Date/Time Literals

```hindsight
let date = #2025-12-11;           // Date
let time = #14:30:00;             // Time
let datetime = #2025-12-11T14:30; // DateTime
let instant = #2025-12-11T14:30Z; // Instant (UTC)

// Interpolated (runtime values)
let d = #{year}-{month}-{day};    // Validated at compile time
```

---

### Sidebar: Why Ship Money and DateTime?

Money and time are notoriously hard domains. Entire libraries exist just to handle them correctly—Joda-Time, java.time, Moment.js, date-fns, NodaMoney. Why would a language claim to ship these as primitives?

Two reasons:

**First: these domains are universal in enterprise software.** Almost every business application deals with money. Almost every application deals with time. If the language doesn't provide correct primitives, every team reinvents them—usually incorrectly. Floating-point money. Integer months. Timezone-naive timestamps. The bugs are predictable because the mistakes are predictable.

**Second: the patterns are actually known.** Money should be integer cents (or smaller units), not floating point. Instants should be UTC; local times need explicit zones. Months should be enums, not integers that accept 13. These aren't novel insights—they're the distilled wisdom of decades of library development.

Hindsight's position: when a domain is both universal and well-understood, the language should provide correct primitives rather than leaving teams to rediscover the same lessons.

This is scoped expertise in action. Hindsight doesn't ship medical codes or aviation standards—those require domain experts. But Money and DateTime? Those are well-documented enough that getting them right is tractable.

Whether the specific API designs here are correct is a different question. But the decision to include these domains is deliberate: some wheels are worth providing.

---

## 4.10 Generics

```hindsight
type List<T> = Empty | Cons { head: T, tail: List<T> };

type Result<T, E> = Ok { value: T } | Err { error: E };

type Map<K, V> = { entries: List<(K, V)> };

fn first<T>(list: List<T>) -> T | None {
    match list {
        Cons { head, .. } => head,
        Empty => None,
    }
}
```

---

## 4.11 Naming Convention

Bad names lie. Good names teach.

| Bad Name | Lie | Good Name | Truth |
|----------|-----|-----------|-------|
| `Address` | All addresses are the same | `USPostalAddress` | Addresses are locale-specific |
| `String` | Any text is fine | `EmailAddress` | Not all strings are emails |
| `number` | Just a number | `Money` | Currency math has rules |
| `Date` | Time is simple | `Instant` / `ZonedDateTime` | Time has different concepts |
| `Error` | Something went wrong | `HttpError` / `SqlError` | Errors have sources |

When the language provides `USPostalAddress`, developers learn to write `CompanyAddress` with their own constraints. The name teaches the pattern.

---

### Sidebar: A String Is Never Just a String

This chapter's opening line—"A string is never just a string"—is perhaps Hindsight's most fundamental claim about types.

Consider what gets stored as strings in typical enterprise code:

- Email addresses
- Phone numbers
- URLs
- SQL queries
- JSON payloads
- User IDs
- API keys
- File paths
- Currency amounts (the horror)

Each of these has structure. Each has validation rules. Each has operations that make sense for it and operations that don't. But when they're all `String`, the type system can't help. A function that expects an email can receive a phone number. A SQL query can be concatenated with user input. An API key can be logged to stdout.

"A string is never just a string" means: if data has meaning, the type should reflect that meaning. Not because abstraction is good, but because abstraction that matches reality prevents bugs.

The named types throughout this chapter—`Email`, `OrderId`, `USPostalAddress`—are this principle in action. They're not bureaucratic ceremony. They're encoding knowledge into the type system so the compiler can enforce it.

---

## 4.12 Summary

| Concept | Implementation |
|---------|----------------|
| Named types | `named OrderId = UUID` — domain meaning, zero cost |
| Records | `type Person = { name: String }` — product types |
| Unions | `type Result = Ok \| Err` — sum types |
| Constraints | `where . > 0` — validation at construction |
| State machines | Methods on variants — valid transitions only |
| Spread | `{ ..source, field: value }` — transformation |
| Generics | `List<T>`, `Result<T, E>` — parameterized types |

**Key Principle:** The type proves properties. If you have the type, the properties are guaranteed.

---

[← Chapter 3: Variables](03_-variables.md) | [Chapter 5: Operators →](05-operators.md)
