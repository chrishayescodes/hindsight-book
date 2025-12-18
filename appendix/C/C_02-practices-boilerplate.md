# C.2 Practices & Boilerplate

## Best Practices and Their Origins

Best practices often emerge when developers collectively solve similar problems.

| Best Practice | Actually Means | Root Cause |
|---------------|----------------|------------|
| "Prefer composition" | Don't use inheritance | Inheritance has tradeoffs |
| "Program to interfaces" | Don't depend on concrete | Nominal typing too rigid |
| "Dependency Injection" | Don't hardcode dependencies | No language support |
| "Fail fast" | Check early, crash early | No types to prevent |
| "Defensive programming" | Assume callers are idiots | Types don't enforce |
| "Make illegal states unrepresentable" | Types should prevent bugs | Languages allow too much |

---

## Reading Between the Lines

Best practices are workarounds encoded as wisdom.

**"Prefer composition over inheritance"** wouldn't need saying if inheritance didn't cause problems. The advice exists because inheritance creates tight coupling, fragile base classes, and rigid hierarchies. Composition avoids these issues—but if inheritance weren't in the language, the advice would be unnecessary.

**"Program to interfaces, not implementations"** addresses nominal typing's rigidity. If types were structural—if anything with the right shape could be used—the distinction between interface and implementation would matter less.

**"Make illegal states unrepresentable"** is advice to use the type system fully. It exists because most languages allow types that can represent invalid states. The advice is "fight against the language's defaults."

---

## Boilerplate That Spawned Code Generation

Code generators (Lombok, AutoMapper) exist because languages create busywork.

| Boilerplate | Language Fix |
|-------------|--------------|
| Getters/Setters | Public fields / records |
| Equals/HashCode | Value types / records |
| ToString | Auto-derive |
| Builders | Named params + defaults |
| DTOs | Type aliases / mapping |
| Mappers | Spread operator |
| JSON serializers | Built-in serialization |

---

## The Lombok Phenomenon

Java's Lombok library generates getters, setters, equals, hashCode, toString, builders, and constructors from annotations. It's wildly popular.

```java
@Data
@Builder
public class User {
    private String name;
    private String email;
}
```

This generates hundreds of lines of boilerplate. The annotation processor creates what the language should have provided.

**Records** in Java 16 partially addressed this—a `record` automatically gets equals, hashCode, toString, and accessors. But it took 25 years for the language to provide what developers needed from day one.

---

## The Spread Operator Gap

Object mapping is tedious:

```javascript
// Without spread
const updated = {
    id: original.id,
    name: original.name,
    email: newEmail,
    address: original.address,
    // ... every field
};

// With spread
const updated = { ...original, email: newEmail };
```

Languages without spread operators spawn mapping libraries. AutoMapper in C#, MapStruct in Java, dozer in older Java—all exist because copying objects with changes is common and tedious.

The spread operator makes a library unnecessary.

---

## Built-In vs. Bolt-On

When a capability is built into the language:
- It works consistently everywhere
- Everyone learns it once
- Tooling supports it natively
- No dependency to manage

When a capability is bolted on via libraries:
- Different projects use different libraries
- New developers must learn each project's choices
- Tooling support varies
- Dependencies accumulate

Hindsight asks: what belongs in the language versus the ecosystem?

---

[← Frameworks & Tools](C_01-frameworks-tools.md) | [Next: Enterprise Architecture →](C_03-enterprise.md)
