# Chapter 10: Boundaries & DSLs

> *"The keyboard is physics. The user is not."*

---

## 10.16 The Input Boundary

The previous sections established that boundaries touch physics: network cards, disks, remote machines. User input is also a boundary—but a strange one.

```
Boundary          Physics
─────────────────────────────
HTTP              Network card, cables, latency
File              Disk, permissions, inodes
Database          Remote machine, query engine
User Input        Keyboard, mouse, touchscreen
```

The hardware is physics. But the *meaning* of what the user types isn't physics—it's intention. And intention is messy.

When an HTTP request times out, the protocol defines what happened. When a user types "john@gmial.com", what happened? A typo? A valid email at a domain we don't recognize? A test entry? The *boundary* (keyboard) worked perfectly. The *data* might be wrong. And "wrong" is a product decision, not a protocol fact.

This section explores how Hindsight might handle user input as a DSL boundary—and where the boundary metaphor breaks down.

---

## 10.17 Why WASM Changes Everything

Hindsight compiles to WASM. This means the same code, the same types, the same validation can run in both browser and server.

This eliminates the traditional duplication problem:

```
Traditional Stack:
┌─────────────────────────────────────────────────┐
│ Browser (TypeScript)                            │
│   validate(email) { return EMAIL_REGEX.test(e) }│
└─────────────────────────────────────────────────┘
                    │
                    │ HTTP (serialized JSON)
                    ▼
┌─────────────────────────────────────────────────┐
│ Server (Different Language)                     │
│   def validate_email(e): re.match(REGEX, e)     │
└─────────────────────────────────────────────────┘

Two implementations. Two regex patterns. Two chances to diverge.
```

```
Hindsight Stack:
┌─────────────────────────────────────────────────┐
│ Browser (Hindsight → WASM)                      │
│   named Email = String where is_valid_email(.); │
└─────────────────────────────────────────────────┘
                    │
                    │ HTTP (typed boundary)
                    ▼
┌─────────────────────────────────────────────────┐
│ Server (Hindsight → WASM/Native)                │
│   // Same type. Same constraint. Same code.     │
└─────────────────────────────────────────────────┘

One implementation. One constraint. One source of truth.
```

The named type with its `where` clause IS the validation. It runs wherever the type is constructed—browser or server. The browser construction is for UX. The server construction is for trust.

---

## 10.18 The Three Validation Questions

Every input validation involves three questions:

| Question | Domain |
|----------|--------|
| **Is this valid?** | Type system (objective) |
| **When do I check?** | UX policy (product decision) |
| **What do I tell the user?** | Feedback (product decision) |

Traditional systems conflate these. A React form validation library handles all three in one place. Hindsight's position: only the first is the language's job.

### Question 1: Is This Valid?

This is what types answer. A named type with constraints defines validity:

```hindsight
named Email = String where {
    contains(., "@"),
    length(.) >= 5,
    length(.) <= 254,
};

named Password = String where {
    length(.) >= 8,
    any(., is_uppercase),
    any(., is_digit),
};

named Age = i32 where . >= 0 && . <= 150;
```

Construction fails if constraints aren't met. This is binary: valid or invalid.

### Question 2: When Do I Check?

This is NOT a language concern. It's UX:

- **On change**: Immediate feedback, can be noisy
- **On blur**: Wait until field loses focus
- **On submit**: Traditional form behavior
- **Debounced**: Wait for typing to pause
- **Progressive**: Check simple constraints first, complex ones later

The language doesn't know which is right. That's application code.

### Question 3: What Do I Tell the User?

This is also NOT a language concern. The same invalid email might warrant:

- "Invalid email" (terse)
- "Please enter a valid email address" (polite)
- "Email must contain @" (specific)
- "Did you mean gmail.com?" (smart)
- Red border, no text (minimal)
- Nothing until submit (patient)

These are product decisions. The type system says "invalid." The application decides how to communicate that.

---

## 10.19 Option A: Input as Pure Types

The simplest approach: input validation is just type construction. No special DSL.

```hindsight
// Domain types with constraints
named Email = String where is_valid_email(.);
named Password = String where meets_password_policy(.);

// Construction can fail
fn handleEmailChange(raw: String) -> Email | ConstraintError {
    Email(raw)  // Returns Email or ConstraintError
}
```

The `ConstraintError` contains information about which constraint failed:

```hindsight
type ConstraintError = {
    type_name: String,      // "Email"
    value: String,          // "john@"
    constraint: String,     // "is_valid_email"
    message: String,        // "Email must contain @ followed by domain"
};
```

### Pros
- No new concepts. Types are types.
- Same validation everywhere (browser, server, CLI).
- Constraints are the single source of truth.

### Cons
- `ConstraintError.message` is technical, not user-friendly.
- No concept of partial validity ("email has @ but no domain yet").
- Doesn't help with *when* to validate.

---

## 10.20 Option B: A `@form` DSL

Following the DSL pattern, we could treat forms as boundaries with their own DSL.

```hindsight
dsl form {
    returns: T | ValidationErrors,

    errors: {
        ValidationErrors: List<FieldError>,
        FieldError: { field: String, constraint: String, message: String },
    },

    config: [validate_on, debounce_ms, show_errors_on],
}
```

Usage:

```hindsight
let registration = @form CreateUser {
    fields: {
        email: Email,
        password: Password,
        age: Age?,
    },

    validate_on: blur,
    show_errors_on: blur | submit,
}
```

The DSL would handle:
- Partial state (fields not yet touched)
- Validation timing
- Error accumulation
- Field-to-error mapping

### Pros
- Forms are genuinely a boundary (user input devices).
- DSL can encode UX best practices.
- Type-safe field references.

### Cons
- **Is validation timing really protocol?** HTTP timeout semantics are protocol. "Validate on blur" is product preference.
- Forms vary wildly. A DSL that fits signup forms may not fit spreadsheet editing.
- Risks encoding specific UI patterns as language features.

---

## 10.21 Option C: Types + Feedback Metadata

A middle path: types define validity, but can carry feedback metadata.

```hindsight
named Email = String
    where is_valid_email(.)
    feedback {
        is_valid_email: "Please enter a valid email address",
    };

named Password = String
    where {
        length(.) >= 8,
        any(., is_uppercase),
        any(., is_digit),
    }
    feedback {
        "length(.) >= 8": "Password must be at least 8 characters",
        "any(., is_uppercase)": "Password must contain an uppercase letter",
        "any(., is_digit)": "Password must contain a number",
    };
```

The `feedback` block maps constraints to user-facing messages. The type system uses these when construction fails:

```hindsight
match Email(rawInput) {
    Email e => Success(e),
    ConstraintError err => {
        // err.feedback is "Please enter a valid email address"
        showError(err.field, err.feedback)
    },
}
```

### Pros
- Keeps feedback close to constraint definition.
- Single source of truth for both validation AND messaging.
- Application still controls *when* and *how* to show.

### Cons
- Mixes type definition with presentation concerns.
- Feedback may need localization—types probably shouldn't handle i18n.
- What about context-dependent feedback? ("Email already taken" needs DB check.)

---

## 10.22 Option D: Separate Feedback Layer

Keep types pure. Define feedback separately.

```hindsight
// Types are pure validity
named Email = String where is_valid_email(.);
named Password = String where meets_password_policy(.);

// Feedback is application concern
feedback EmailFeedback for Email {
    is_valid_email: "Please enter a valid email address",
}

feedback PasswordFeedback for Password {
    "length(.) >= 8": msg("password.min_length", { min: 8 }),
    "any(., is_uppercase)": msg("password.uppercase"),
    "any(., is_digit)": msg("password.digit"),
}
```

The `feedback` declaration is in application code, not the type definition. It can reference i18n functions, be context-specific, vary by form.

```hindsight
// Different feedback for different contexts
feedback AdminPasswordFeedback for Password {
    "length(.) >= 8": "Admin passwords must be 8+ characters (consider 16+)",
    // ... more stringent messaging
}
```

### Pros
- Types stay pure (no presentation concerns).
- Feedback can vary by context.
- i18n is natural.

### Cons
- Feedback is disconnected from constraints—can drift.
- More boilerplate for simple cases.

---

## 10.23 The Async Validation Problem

Some validations require I/O:

```hindsight
// Can't be a type constraint—requires database
fn isEmailTaken(email: Email) -> bool | DbError {
    @sql { SELECT EXISTS(SELECT 1 FROM users WHERE email = {email}) }
}
```

"Email already taken" isn't a type constraint. It's a business rule that requires external state.

This maps to Chapter 9's distinction:

| Validation Type | Constraint Location | Failure Visible |
|-----------------|---------------------|-----------------|
| Format | Type (`where` clause) | Construction |
| Business rule (sync) | Domain function | Call site |
| Business rule (async) | Boundary (DSL) | Call site |

```hindsight
// Type constraint: immediate
named Email = String where is_valid_email(.);

// Business rule: explicit I/O boundary
fn validateRegistration(form: RegistrationForm) -> ValidRegistration | ValidationErrors {
    // Type constraints already passed (Email constructed successfully)
    // Now check business rules that require I/O

    let emailTaken = @sql {
        SELECT EXISTS(SELECT 1 FROM users WHERE email = {form.email})
    };

    match emailTaken {
        true => ValidationErrors([FieldError("email", "Email already registered")]),
        false => ValidRegistration(form),
    }
}
```

The type system handles format. Domain functions handle business rules. The boundary (DSL) handles I/O. Three layers, each doing its job.

---

## 10.24 Partial Validity and Progressive Feedback

Users type incrementally. "j" → "jo" → "joh" → "john" → "john@" → "john@g" → ...

At what point is the email "invalid"? The type says: always, until it's valid. But UX says: don't show an error while they're still typing.

This is fundamentally a UI timing concern, not a validation concern. The type doesn't know about partial validity. The application does.

```hindsight
// Application layer handles timing
type FieldState<T> = {
    raw: String,           // What user typed
    parsed: T | None,      // Valid parse, if any
    error: String | None,  // Error to show, if any
    touched: bool,         // Has field been interacted with
    dirty: bool,           // Has value changed from initial
};

fn updateField<T>(
    state: FieldState<T>,
    newValue: String,
    parse: fn(String) -> T | ConstraintError,
    showErrorsWhen: ShowErrorsPolicy,
) -> FieldState<T> {
    let parsed = parse(newValue);
    let error = match (parsed, showErrorsWhen, state.touched) {
        (ConstraintError e, OnChange, _) => Some(e.feedback),
        (ConstraintError e, OnBlur, true) => Some(e.feedback),
        (ConstraintError e, OnSubmit, _) => None,
        (_, _, _) => None,
    };

    { ..state, raw: newValue, parsed: parsed.ok(), error: error }
}
```

The `ShowErrorsPolicy` is application configuration, not language feature:

```hindsight
type ShowErrorsPolicy = OnChange | OnBlur | OnSubmit | Debounced { ms: i32 };
```

---

## 10.25 The Form as State Machine

A form isn't just fields—it's a state machine:

```hindsight
type FormState<T> =
    | Pristine { initial: T }
    | Editing { current: T, errors: List<FieldError> }
    | Submitting { data: T }
    | Submitted { result: SubmitResult }
    | Failed { error: SubmitError, recoverable: T };
```

This is exactly the union-type pattern from Chapter 4. A form in `Submitting` state can't be edited. A form in `Failed` state has recoverable data. The type makes invalid states unrepresentable.

```hindsight
fn handleSubmit(form: FormState<Registration>) -> FormState<Registration> {
    match form {
        Editing { current, errors } => {
            match errors {
                [] => Submitting { data: current },
                _ => form,  // Can't submit with errors
            }
        },
        _ => form,  // Can only submit from Editing state
    }
}
```

---

## 10.26 Where The Boundary Metaphor Breaks

DSLs for HTTP, SQL, and files work because those protocols are specified. The failure modes are enumerable. A DSL can declare them.

User input is different:

| HTTP | User Input |
|------|------------|
| Timeout is protocol-defined | "Too slow" is UX preference |
| Status codes are specified | Error display is product decision |
| Retry semantics are standards | Re-validation timing is arbitrary |
| Connection failure is physics | Typo is human |

A `@form` DSL would need to answer: "What are ALL the failure modes?" But user input failure modes include human factors that aren't protocol:

- User is confused by the label
- User copy-pasted with invisible characters
- User is testing with fake data
- User has a name that doesn't fit our regex

These aren't boundary failures. They're impedance mismatches between our model and reality. A DSL can't enumerate them.

---

## 10.27 Recommendation: Types + Application Layer

Given Hindsight's WASM compilation model, the cleanest approach is:

**The language provides:**
1. Named types with constraints for validity
2. `ConstraintError` with structured information
3. The same validation runs everywhere (WASM portability)

**The application provides:**
1. When to validate (timing policy)
2. How to display errors (feedback mapping)
3. Form state machine (UI state)

```hindsight
// === Language/Domain Layer ===

named Email = String where is_valid_email(.);
named Password = String where meets_password_policy(.);

type Registration = {
    email: Email,
    password: Password,
    name: String,
};


// === Application Layer ===

// Feedback mapping (could be i18n-aware)
let emailFeedback = constraintFeedback(Email, {
    is_valid_email: t("validation.email.invalid"),
});

// Form configuration (UX policy)
let registrationForm = Form<Registration> {
    validate_on: Blur,
    feedback: {
        email: emailFeedback,
        password: passwordFeedback,
    },
};

// State machine (UI state)
type RegistrationState = FormState<Registration>;
```

The language owns validity. The application owns experience.

---

## 10.28 Open Questions

1. **Should `feedback` be a language feature?** It keeps messages near constraints, but mixes concerns.

2. **Is `@form` a DSL or a library?** It doesn't touch physics directly. But keyboards *are* physics. Where's the line?

3. **How do async validations compose?** "Email format" (sync) + "Email taken" (async) need unified feedback. Who owns that?

4. **Does WASM change the trust boundary?** Client-side validation in WASM is still client-side. Server must re-validate. But if it's the same code, is there a simpler model?

5. **What about optimistic validation?** "Assume valid, correct if wrong" is a UX pattern. Does Hindsight's strict typing allow it?

---

## 10.29 Input Validation Summary

| Concern | Owner | Mechanism |
|---------|-------|-----------|
| Validity | Type system | Named types with `where` constraints |
| Feedback text | Application | Feedback mappings (i18n-aware) |
| Validation timing | Application | Policy configuration |
| Form state | Application | Union types (state machine) |
| Async validation | Domain/Boundary | Functions + DSLs for I/O |

**Key insight:** User input is a boundary, but not a protocol boundary. The keyboard is physics. The semantics of what's typed are not. Hindsight should own the physics (type construction) and let applications own the semantics (UX, timing, feedback).

**WASM advantage:** Same types validate on both client and server. One source of truth for validity. The duplication problem traditional stacks have is eliminated—not by a DSL, but by portable compilation.

---

[← Ecosystem](10_05-ecosystem.md) | [Chapter 11: Async & Actors →](11-async.md)
