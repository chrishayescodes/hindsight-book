# Chapter 7: Functions

> *"Functions seem simple. A name, some parameters, a body, a return value. Yet the history of programming languages reveals that functions are where complexity hides."*

---

## 7.1 What History Teaches

JavaScript's `this` remains one of the language's most documented pain points. Whether `this` refers to the global object, the calling context, or `undefined` depends on how the function was called—not how it was defined. Brendan Eich has acknowledged this was a consequence of the ten-day design sprint. Decades of blog posts, Stack Overflow questions, and framework workarounds trace back to this single decision.

Python's explicit `self` generates recurring debate. Every method must declare `self` as its first parameter, then callers must ignore it at call sites. This was deliberate—explicit is better than implicit—but it creates visual noise that other languages avoid.

C++ function overloading enables powerful generic programming but introduces resolution rules complex enough to fill chapters in language specification documents. "Which overload was called?" becomes a debugging question, not an obvious fact. The complexity compounds when templates enter the picture.

Go placed the receiver outside the parameter list: `func (p *Person) Name() string`. This creates a visual distinction between methods and functions. The choice was controversial—some found it clear, others found it inconsistent with how methods are called.

These are not theoretical concerns. They are documented, measured, and in some cases publicly regretted. A language designed with hindsight might learn from them.

---

## 7.2 Function Declaration

Functions require explicit types for parameters and return values:

```hindsight
fn add(a: i32, b: i32) -> i32 {
    a + b
}

fn greet(name: String) -> String {
    "Hello, {name}!"
}

fn log(message: String) -> () {
    print(message);
}
```

The syntax follows a consistent pattern: `fn name(param: Type, ...) -> ReturnType { body }`. Parameters require type annotations—no inference at function boundaries. Return types are explicit, with `()` indicating functions that return nothing. The last expression is returned, or `return` enables early exit.

The types at the boundary tell the story: what goes in, what comes out. When a signature includes a union type like `i32 | CalculationError`, the function's failure modes become part of its contract rather than a surprise buried in documentation or discovered at runtime.

```hindsight
fn calculateOrderTotal(
    items: List<LineItem>,
    discounts: List<Discount>,
) -> Money | CalculationError {
    let subtotal = items
        |> map(item => item.price * item.quantity)
        |> sum();
    
    let discountAmount = discounts
        |> filter(d => d.appliesTo(items))
        |> map(d => d.calculate(subtotal))
        |> sum();
    
    match subtotal - discountAmount {
        result where result >= Money.zero() => result,
        _ => CalculationError.NegativeTotal,
    }
}
```

---

## 7.3 Methods as Syntax

An early question in this exploration was whether methods should be a separate concept from functions. Languages handle this differently. Java makes methods the primary unit; standalone functions don't exist. Haskell treats everything as functions; methods are implemented through type classes. Go splits the difference with receiver syntax.

The simplest answer might be: methods are just functions with a convenient calling convention.

```hindsight
// These are equivalent:
fn fullName(p: Person) -> String {
    "{p.firstName} {p.lastName}"
}

fn (self: Person) fullName() -> String {
    "{self.firstName} {self.lastName}"
}
```

The second form places the first parameter before the function name, enabling dot-call syntax:

```hindsight
let name = person.fullName();
```

The compiler treats `person.fullName()` identically to `fullName(person)`. No new concept is introduced. No separate method resolution system exists. It is functions all the way down.

### Mutable Receivers

When a method modifies its receiver, `mut` makes this explicit:

```hindsight
fn (self: mut Counter) increment() {
    self.value = self.value + 1;
}
```

Without `mut`, the receiver is borrowed immutably. The signature communicates intent: calling `increment` will change state.

---

## 7.4 Methods on States

Something interesting emerges when methods target specific union variants rather than entire types. Consider an order workflow:

```hindsight
type Order = 
    | Draft { items: List<Item>, customer: Customer }
    | Submitted { items: List<Item>, customer: Customer, submittedAt: Instant }
    | Paid { items: List<Item>, customer: Customer, submittedAt: Instant, payment: PaymentInfo }
```

Methods can attach to specific states:

```hindsight
fn (self: Draft) submit() -> Submitted {
    Submitted { ..self, submittedAt: Instant.now() }
}

fn (self: Submitted) pay(info: PaymentInfo) -> Paid {
    Paid { ..self, paidAt: Instant.now(), payment: info }
}

fn (self: Paid) refund() -> Refunded {
    Refunded { ..self, refundedAt: Instant.now() }
}
```

The type system now encodes state machine transitions. Calling `submit()` on a `Paid` order doesn't just fail at runtime—it fails to compile. Calling `pay()` on a `Draft` is not a logic error to catch in testing; it's a type error caught before the code runs.

This pattern appears in academic literature under names like "typestate" or "session types." The observation here is that no special machinery is required. Union types combined with variant-specific methods produce the behavior naturally.

---

> **A Rust community member might ask:**
>
> *"How are lifetimes handled? What about borrowing semantics?"*
>
> This is a fair question that exposes a scope limitation. The exploration targets WebAssembly with garbage collection, where ownership and lifetimes have different characteristics than systems programming contexts. Rust's borrow checker solves real problems in memory-unsafe environments; whether the same complexity is justified when targeting WASM-GC remains an open question this exploration does not fully resolve.

---

## 7.5 Why Not Extension Methods?

Enterprise codebases often want to add methods to types they don't control. C# provides extension methods for this. Kotlin has the same feature. The appeal is clear: `myString.validate()` reads more naturally than `validate(myString)`.

But consider what happens with a type as common as `String`. Every function in a codebase that takes a `String` as its first parameter could become a method on `String`. Autocomplete becomes overwhelming. Name collisions multiply. Resolution rules grow complex.

```hindsight
fn validate(s: String) -> bool { ... }
fn sanitize(s: String) -> String { ... }
fn parse(s: String) -> i32 { ... }
fn log(s: String) -> () { ... }
fn hash(s: String) -> u64 { ... }
fn encrypt(s: String, key: Key) -> Bytes { ... }
// ... hundreds more in any real codebase
```

C# requires explicit `this` declarations to limit the problem. Go restricts methods to types in the same package. Rust uses impl blocks with orphan rules. Each solution adds complexity to manage a feature that seemed simple.

The observation that emerges: pipes might be simpler.

```hindsight
input
    |> validate
    |> sanitize
    |> save
```

The pipe operator inserts the left side as the first argument of the right side. No resolution rules. No collision management. No new concepts. The rule is exhaustive: `x |> f` becomes `f(x)`, and `x |> f(y)` becomes `f(x, y)`.

A clean separation emerges. Dot syntax accesses methods built into types—operations that are fundamental to the type's identity, defined by the standard library. Pipe syntax applies functions to values—operations defined in application code.

```hindsight
// Built-in methods (dot)
let len = myString.length();
let upper = myString.toUpperCase();

// Your functions (pipe)
let result = myString 
    |> validate 
    |> sanitize 
    |> save;
```

The syntax itself communicates provenance. No mental lookup required.

---

## 7.6 Closures

Anonymous functions capture their environment:

```hindsight
let multiplier = 3;
let multiply = (x: i32) => x * multiplier;

multiply(5);  // 15
```

The closure borrows `multiplier` from its enclosing scope. Captures are immutable by default—the closure can read the value but not modify it.

Type annotations on closure parameters can often be inferred from context:

```hindsight
let numbers = [1, 2, 3, 4, 5];

let doubled = numbers.map(x => x * 2);
let evens = numbers.filter(x => x % 2 == 0);
```

Multi-line closures use braces:

```hindsight
let process = (x: i32) => {
    let y = x * 2;
    let z = y + 1;
    z
};
```

### No Special Partial Application

Some languages provide special syntax for partial application—applying some arguments now, the rest later. Haskell curries by default. Scala offers placeholder syntax. These features add convenience but introduce questions: What's the function's actual arity? Which arguments are applied?

The observation here is that closures already handle partial application explicitly:

```hindsight
fn add(a: i32, b: i32) -> i32 { a + b }

// Partial application via closure
let add5 = (b: i32) => add(5, b);

add5(3);  // 8
```

The closure makes the mechanism visible. No special rules about currying. No ambiguity about arity. The trade-off is verbosity; the benefit is clarity.

---

## 7.7 Higher-Order Functions

Functions that take or return other functions appear frequently in functional programming:

```hindsight
fn applyTwice(f: fn(i32) -> i32, x: i32) -> i32 {
    f(f(x))
}

let double = (x: i32) => x * 2;
applyTwice(double, 5);  // 20
```

Functions can return functions:

```hindsight
fn makeMultiplier(n: i32) -> fn(i32) -> i32 {
    (x: i32) => x * n
}

let triple = makeMultiplier(3);
triple(5);  // 15
```

Function types are written as `fn(ParamTypes) -> ReturnType`:

```hindsight
type UnaryOp = fn(i32) -> i32;
type BinaryOp = fn(i32, i32) -> i32;
type Effect = fn() -> ();

type Handler = {
    name: String,
    process: fn(Event) -> Response,
}
```

---

## 7.8 Generic Functions

Functions can be parameterized over types:

```hindsight
fn identity<T>(x: T) -> T {
    x
}

fn first<T>(list: List<T>) -> T | None {
    match list {
        Cons { head, .. } => head,
        Empty => None,
    }
}

fn map<A, B>(list: List<A>, f: fn(A) -> B) -> List<B> {
    match list {
        Empty => Empty,
        Cons { head, tail } => Cons { 
            head: f(head), 
            tail: map(tail, f) 
        },
    }
}
```

The type parameters appear in angle brackets after the function name. Constraints on type parameters—requiring that `T` supports certain operations—would use a mechanism explored in a later chapter.

---

## 7.9 Named and Default Parameters

Parameters can have default values:

```hindsight
fn createUser(
    name: String,
    email: Email,
    role: Role = Role.User,
    active: bool = true,
) -> User {
    User { name, email, role, active }
}
```

Call sites can use names for clarity:

```hindsight
let user1 = createUser("Alice", "alice@example.com");
let user2 = createUser("Bob", "bob@example.com", role: Role.Admin);
let user3 = createUser("Carol", "carol@example.com", active: false);
```

Named parameters at call sites improve readability, particularly for boolean arguments where `true` or `false` alone offers no context.

---

## 7.10 Multiple Return Values

Functions returning multiple values use tuples or records:

```hindsight
fn divmod(a: i32, b: i32) -> (i32, i32) | DivisionError {
    match b {
        0 => DivisionError,
        _ => (a / b, a % b),
    }
}

let (quotient, remainder) = divmod(17, 5)?;
```

Named records improve clarity when the meaning isn't obvious from position:

```hindsight
type DivModResult = { quotient: i32, remainder: i32 };

fn divmod(a: i32, b: i32) -> DivModResult | DivisionError {
    match b {
        0 => DivisionError,
        _ => DivModResult { quotient: a / b, remainder: a % b },
    }
}
```

---

## 7.11 No Function Overloading

Function overloading—multiple functions with the same name but different signatures—does not appear in this exploration.

The appeal of overloading is clear. A single `add` function could work on integers, floats, strings, and vectors. The compiler selects the right implementation based on argument types. Convenience.

But the cost emerges in complex codebases. "Which `add` am I calling?" becomes a question that requires reading multiple files, understanding implicit conversions, and reasoning about overload resolution rules. C++ programmers learn these rules as a specialized skill. IDE tooling exists specifically to answer "which overload was selected?"

```hindsight
// Instead of overloading:
fn add(a: i32, b: i32) -> i32
fn add(a: f64, b: f64) -> f64  // NOT ALLOWED

// Explicit alternatives:
fn addInt(a: i32, b: i32) -> i32
fn addFloat(a: f64, b: f64) -> f64

// Or a generic with constraints:
fn add<T: Numeric>(a: T, b: T) -> T
```

The generic version serves most legitimate use cases. When different types genuinely require different implementations, different names make the distinction visible.

---

> **A Casey Muratori fan might ask:**
>
> *"Show me the assembly. What's the actual cost of these generics versus hand-specialized code?"*
>
> Performance characteristics depend heavily on the compilation target—here, WebAssembly. Monomorphization (generating specialized code for each type) eliminates runtime dispatch but increases code size. The trade-offs differ from native x86 compilation. This exploration does not yet include benchmark data; the question deserves concrete answers before the approach could be recommended for performance-sensitive contexts.

---

## 7.12 What This Enables

The pieces connect in ways that may not be immediately obvious.

Union types mean functions declare their failure modes: `fn parse(s: String) -> i32 | ParseError`. Pattern matching means callers must handle those modes. Methods on variants mean state machines are checked at compile time. Pipes mean function composition without naming collision complexity.

An enterprise workflow might look like:

```hindsight
fn processOrder(request: OrderRequest) -> OrderConfirmation | OrderError {
    request
        |> validateItems
        |> checkInventory
        |> calculatePricing
        |> match {
            ValidOrder order => order
                |> createOrder
                |> chargePayment
                |> sendConfirmation,
            ValidationError e => OrderError.Invalid(e),
            InventoryError e => OrderError.OutOfStock(e),
            PricingError e => OrderError.PricingFailed(e),
        }
}
```

Each function in the pipeline declares its possible outcomes. The match handles them. The types flow through. Nothing is hidden.

Whether this scales to large codebases, whether the verbosity becomes burdensome, whether the approach holds up under real production pressure—these remain open questions. The exploration continues.

---

> **On Overloading and Indecision**
>
> Overloading is, in a sense, a form of indecision. Rather than choosing one implementation or giving different operations different names, the language accepts all options and resolves them implicitly.
>
> This connects to a pattern observed earlier. Indecision feels safe—it avoids the discomfort of commitment, the vulnerability of choosing wrong. But it accumulates. Each implicit resolution is a question future readers must answer. Each "the compiler figures it out" is cognitive load deferred.
>
> The observation, perhaps wrong, is that explicit choices compound into clarity the same way implicit choices compound into confusion.

---

## Summary

Functions in this exploration follow a principle: make the behavior visible. Types at boundaries declare contracts. Pipes show data flow direction. Explicit names distinguish operations that implicit resolution would blur.

A function has one signature. A method is just syntax for a function's first parameter. Methods on variants encode state machine rules in the type system. Closures handle partial application explicitly.

Whether these choices produce better outcomes than familiar alternatives—overloaded methods, extension syntax, implicit currying—remains to be seen in practice. The exploration proceeds from documented problems to possible responses, not from authority to prescription.

---

[← Chapter 6: Control Flow](06-control-flow.md) | [Chapter 8: Pattern Matching →](08-pattern-matching.md)
