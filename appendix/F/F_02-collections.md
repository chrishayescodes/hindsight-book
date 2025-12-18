# Appendix F: Standard Library

## F.2 Collections

<!-- TODO: This section needs to be written -->

### List

```hindsight
type List<T> = Empty | Cons { head: T, tail: List<T> }

// Or a more practical implementation?
type List<T> = { elements: [T] }  // backed by array
```

**Methods:**
```hindsight
fn (self: List<T>) map<U>(f: fn(T) -> U) -> List<U>
fn (self: List<T>) filter(f: fn(T) -> Bool) -> List<T>
fn (self: List<T>) fold<U>(init: U, f: fn(U, T) -> U) -> U
fn (self: List<T>) first() -> T | None
fn (self: List<T>) length() -> i32
```

---

### Map

```hindsight
type Map<K, V> = ...

fn (self: Map<K, V>) get(key: K) -> V | None
fn (self: Map<K, V>) set(key: K, value: V) -> Map<K, V>  // Returns new map
fn (self: Map<K, V>) keys() -> List<K>
fn (self: Map<K, V>) values() -> List<V>
```

---

### Set

```hindsight
type Set<T> = ...

fn (self: Set<T>) contains(value: T) -> Bool
fn (self: Set<T>) add(value: T) -> Set<T>  // Returns new set
fn (self: Set<T>) remove(value: T) -> Set<T>
```

---

## Mutability

Are collections immutable by default?

```hindsight
let list = [1, 2, 3]
let newList = list |> append(4)  // Returns new list, original unchanged

// Or mutable variant?
let mut list = [1, 2, 3]
list.push(4)  // Mutates in place
```

---

**Status:** Stub - Needs specification

---

[← Primitives](F_01-primitives.md) | [Next: Core Types →](F_03-core-types.md)
