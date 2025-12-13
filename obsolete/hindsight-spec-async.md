# Hindsight Async Specification

**Date:** December 2025  
**Status:** Design Document  
**Parent:** [Hindsight Philosophy](hindsight-philosophy.md)

---

## Overview

Async is state, not syntax. `async/await` hides the state machine. Hindsight makes it explicit.

---

## The Problem With async/await

```typescript
async function process() {
    const a = await step1();  // Where are we?
    const b = await step2(a); // What state?
    const c = await step3(b); // Hidden.
    return c;
}
```

The state machine is implicit:
- What happens if we crash between step1 and step2?
- Can we resume?
- What state did we reach?
- Where are the suspension points?

All hidden. All implicit.

---

## Async as State Machine

```hindsight
type ProcessState =
    | NotStarted
    | Step1Complete { a: A }
    | Step2Complete { a: A, b: B }
    | Finished { result: C }
    | Failed { error: Error, at: ProcessState }

fn process(state: ProcessState) -> ProcessState {
    match state {
        NotStarted => {
            let a = step1();  // Might return Step1Complete or Failed
        },
        Step1Complete { a } => {
            let b = step2(a); // Might return Step2Complete or Failed
        },
        Step2Complete { a, b } => {
            let c = step3(b);
            Finished { result: c }
        },
        Finished f => f,      // Already done
        Failed f => f,        // Already failed
    }
}
```

The state machine is explicit. You can:
- See all states
- Persist any state
- Resume from any state
- Know exactly where failure occurred

---

## Actor Systems

Long-running processes as state machines:

```hindsight
actor OrderProcessor(id: OrderId) {
    state: OrderProcessState,
    
    fn receive(msg: OrderMessage) -> OrderProcessState {
        match (state, msg) {
            (Pending, ItemsReceived items) => 
                Validating { items: items },
                
            (Validating { items }, ValidationPassed) =>
                ReadyToCharge { items: items },
                
            (ReadyToCharge { items }, PaymentReceived payment) =>
                Charged { items: items, payment: payment },
                
            (Charged { items, payment }, ShipmentConfirmed tracking) =>
                Shipped { items: items, payment: payment, tracking: tracking },
                
            (_, Cancel reason) =>
                Cancelled { reason: reason, at: state },
                
            _ => state,  // Ignore invalid transitions
        }
    }
}
```

### Actor Properties

- **Single-threaded**: One message at a time
- **State persisted**: After each transition
- **Location transparent**: Could be local or remote
- **Supervision**: Parent actors handle child failures
- **Crash recovery**: Restart from persisted state

---

## Messages

Everything at boundaries is messages:

```hindsight
type OrderMessage =
    | ItemsReceived { items: List<Item> }
    | ValidationPassed
    | ValidationFailed { reason: String }
    | PaymentReceived { payment: PaymentInfo }
    | PaymentFailed { reason: String }
    | ShipmentConfirmed { tracking: TrackingNumber }
    | Cancel { reason: String }
```

Messages are just union types. Same type system. Same pattern matching.

---

## Serialization Built-In

Every type knows how to serialize:

```hindsight
type Order = {
    id: OrderId,
    items: List<Item>,
    customer: CustomerId,
}

// Serialization is automatic
let json = order.toJson();       // Built-in
let bytes = order.toBytes();     // Built-in (MessagePack, etc.)
let proto = order.toProto();     // Built-in (if proto schema exists)

// Deserialization is typed
let parsed: Order | MappingError = Order.fromJson(jsonString);
```

### No Annotation Required

```hindsight
// Hindsight knows the shape
type User = {
    name: String,
    email: Email,
    age: i32,
}

// Serialization derives from shape
// No @JsonProperty, no @Serializable, no decorators
// The type IS the schema
```

### Custom Serialization

When defaults aren't enough:

```hindsight
type LegacyUser = {
    name: String,
    email: Email,
    
    serialize {
        json: { userName: name, emailAddress: email },
        proto: { user_name: name, email_address: email },
    }
}
```

---

## Boundary-Specific Serialization

```hindsight
// HTTP boundary uses JSON by default
let user = http {
    GET "/users/{id}"
    expect: User
};
// Automatic JSON → User mapping

// gRPC boundary uses protobuf
let user = grpc {
    call UserService.GetUser(id)
    expect: User
};
// Automatic protobuf → User mapping

// Queue might use MessagePack
let event = amqp {
    receive "order-events"
    expect: OrderEvent
};
// Automatic bytes → OrderEvent mapping
```

The DSL knows the serialization format. You don't specify it repeatedly.

---

## Event Sourcing

State machines + messages = natural event sourcing:

```hindsight
actor Account(id: AccountId) {
    state: AccountState,
    events: List<AccountEvent>,  // Event log
    
    fn receive(cmd: AccountCommand) -> AccountState {
        let event = match (state, cmd) {
            (Active { balance }, Deposit amount) =>
                Deposited { amount: amount, newBalance: balance + amount },
                
            (Active { balance }, Withdraw amount) where balance >= amount =>
                Withdrawn { amount: amount, newBalance: balance - amount },
                
            (Active { balance }, Withdraw amount) =>
                WithdrawalRejected { amount: amount, reason: "Insufficient funds" },
                
            _ => NoOp,
        };
        
        events.append(event);  // Log the event
        apply(state, event)    // Update state
    }
    
    fn apply(state: AccountState, event: AccountEvent) -> AccountState {
        match event {
            Deposited { newBalance } => Active { balance: newBalance },
            Withdrawn { newBalance } => Active { balance: newBalance },
            _ => state,
        }
    }
    
    fn rebuild() -> AccountState {
        events.fold(Initial, apply)  // Rebuild from event log
    }
}
```

---

## Supervision Trees

Actors supervise other actors:

```hindsight
actor OrderSystem {
    children: {
        processor: OrderProcessor,
        inventory: InventoryManager,
        payments: PaymentProcessor,
    },
    
    supervision: {
        OrderProcessor: restart_on_failure { max_restarts: 3, window: 60s },
        InventoryManager: restart_on_failure { max_restarts: 5, window: 30s },
        PaymentProcessor: stop_on_failure,  // Critical — escalate
    },
    
    fn onChildFailure(child: ActorRef, error: Error) {
        match child {
            payments => escalate(error),     // Can't recover payments
            _ => restart(child),
        }
    }
}
```

---

## Async Return Types

Async operations return explicit state:

```hindsight
fn fetchAndProcess(id: Id) -> AsyncResult<Processed, FetchError | ProcessError> {
    // Returns one of:
    // - Pending { state: FetchState }
    // - Complete { value: Processed }
    // - Failed { error: FetchError | ProcessError, at: FetchState }
}
```

### Composition

```hindsight
fn pipeline(id: Id) -> AsyncResult<Final, Error> {
    fetch(id)
        .then(validate)
        .then(transform)
        .then(save)
}

// Each step is a state
// Pipeline failure includes which step failed
// Can resume from any step
```

---

## Timeouts on Async

```hindsight
let result = async {
    fetch(id)
    timeout: 30s
};

match result {
    Complete { value } => use(value),
    Timeout { after, state } => {
        // state tells us how far we got
        // Can decide to resume or abandon
    },
    Failed { error, at } => handleError(error),
}
```

---

## Parallelism

```hindsight
// Parallel execution
let (a, b, c) = parallel {
    fetchA(id),
    fetchB(id),
    fetchC(id),
};
// All three run concurrently
// Returns when all complete (or first failure)

// Race
let first = race {
    primaryApi(id),
    fallbackApi(id),
};
// Returns first to complete
// Cancels others
```

---

## Cancellation

```hindsight
let handle = async {
    longRunningOperation()
};

// Later...
handle.cancel();

match handle.state {
    Cancelled { at } => {
        // at tells us where we cancelled
        // Can clean up appropriately
    },
    Complete { value } => {
        // Completed before cancel arrived
    },
}
```

---

## Process State vs Actor State

| Concept | Scope | Lifetime |
|---------|-------|----------|
| Async state | Single operation | Until complete |
| Actor state | Single actor | Until actor dies |
| Persistent state | Across restarts | Until explicitly deleted |

```hindsight
// Async state — temporary
let result = async { fetch(id) };

// Actor state — survives messages, not restarts
actor Counter { state: i32 }

// Persistent actor state — survives restarts
actor Order(id: OrderId) {
    #[persist]
    state: OrderState,
}
```

---

## Summary

| Principle | Implementation |
|-----------|----------------|
| Async is state | Explicit state machines, not hidden |
| Actors are state machines | Messages trigger transitions |
| Messages are union types | Same type system throughout |
| Serialization is automatic | Types know their shape |
| Events are messages | Event sourcing is natural |
| Supervision handles failure | Parents decide recovery strategy |
| Cancellation is explicit | Know where you stopped |
| State can persist | Survive restarts when needed |
