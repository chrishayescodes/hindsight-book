# Chapter 11: Async & Actors

> *"Async is state, not syntax. State machines are explicit, not hidden."*

---

## 11.1 The Problem With async/await

```typescript
async function process() {
    const a = await step1();
    const b = await step2(a);
    const c = await step3(b);
    return c;
}
```

The state machine is hidden:
- What happens if there's a crash between step1 and step2?
- Can it resume?
- What state was reached?
- Where are the suspension points?

---

## 11.2 Async as Explicit State Machine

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
            let a = step1();
            Step1Complete { a }
        },
        Step1Complete { a } => {
            let b = step2(a);
            Step2Complete { a, b }
        },
        Step2Complete { a, b } => {
            let c = step3(b);
            Finished { result: c }
        },
        Finished f => f,
        Failed f => f,
    }
}
```

The state machine is explicit. You can:
- See all states
- Persist any state
- Resume from any state
- Know exactly where failure occurred

---

## 11.3 Actor Systems

Long-running processes as state machines:

```hindsight
actor OrderProcessor(id: OrderId) {
    state: OrderProcessState,
    
    fn receive(msg: OrderMessage) -> OrderProcessState {
        match (state, msg) {
            (Pending, ItemsReceived items) => 
                Validating { items },
                
            (Validating { items }, ValidationPassed) =>
                ReadyToCharge { items },
                
            (ReadyToCharge { items }, PaymentReceived payment) =>
                Charged { items, payment },
                
            (Charged { items, payment }, ShipmentConfirmed tracking) =>
                Shipped { items, payment, tracking },
                
            (_, Cancel reason) =>
                Cancelled { reason, at: state },
                
            _ => state,  // Invalid transition ignored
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

## 11.4 Messages

Everything at boundaries is messages:

```hindsight
type OrderMessage =
    | ItemsReceived { items: List<Item> }
    | ValidationPassed
    | ValidationFailed { reason: String }
    | PaymentReceived { payment: PaymentInfo }
    | ShipmentConfirmed { tracking: TrackingNumber }
    | Cancel { reason: String }
```

Messages are union types. Same type system. Same pattern matching.

---

## 11.5 Serialization Built-In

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

### No Annotations Required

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

---

## 11.6 Supervision Trees

Actors supervise other actors:

```hindsight
actor OrderSystem {
    children: {
        processor: OrderProcessor,
        inventory: InventoryManager,
        payments: PaymentProcessor,
    },
    
    supervision: {
        OrderProcessor: restart_on_failure { max: 3, window: 60s },
        InventoryManager: restart_on_failure { max: 5, window: 30s },
        PaymentProcessor: stop_on_failure,  // Critical — escalate
    },
    
    fn onChildFailure(child: ActorRef, error: Error) {
        match child {
            payments => escalate(error),
            _ => restart(child),
        }
    }
}
```

---

## 11.7 Async Return Types

```hindsight
fn fetchAndProcess(id: Id) -> AsyncResult<Processed, Error> {
    // Returns one of:
    // - Pending { state: FetchState }
    // - Complete { value: Processed }
    // - Failed { error: Error, at: FetchState }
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
// Failure includes which step failed
```

---

## 11.8 Timeouts on Async

```hindsight
let result = async {
    fetch(id)
    timeout: 30s
};

match result {
    Complete { value } => use(value),
    Timeout { after, state } => {
        // state tells how far execution got
    },
    Failed { error, at } => handleError(error),
}
```

---

## 11.9 Parallelism

```hindsight
// Parallel execution
let (a, b, c) = parallel {
    fetchA(id),
    fetchB(id),
    fetchC(id),
};
// All run concurrently
// Returns when all complete

// Race
let first = race {
    primaryApi(id),
    fallbackApi(id),
};
// Returns first to complete
// Cancels others
```

---

## 11.10 Event Sourcing

State machines + messages = natural event sourcing:

```hindsight
actor Account(id: AccountId) {
    state: AccountState,
    events: List<AccountEvent>,
    
    fn receive(cmd: AccountCommand) -> AccountState {
        let event = match (state, cmd) {
            (Active { balance }, Deposit amount) =>
                Deposited { amount, newBalance: balance + amount },
            (Active { balance }, Withdraw amount) where balance >= amount =>
                Withdrawn { amount, newBalance: balance - amount },
            _ => NoOp,
        };
        
        events.append(event);
        apply(state, event)
    }
    
    fn rebuild() -> AccountState {
        events.fold(Initial, apply)
    }
}
```

---

## 11.11 Summary

| Concept | Implementation |
|---------|----------------|
| Async is state | Explicit state machines |
| Actors process messages | Single-threaded, supervised |
| Messages are unions | Same type system |
| Serialization automatic | Types know their shape |
| Supervision handles failure | Parents decide recovery |
| State can persist | Survive restarts |

**Key Principle:** Async is state, not syntax. State machines are explicit, not hidden.

---

[← Chapter 10: Boundaries](10_-boundaries.md) | [Chapter 12: Configuration →](12-configuration.md)
