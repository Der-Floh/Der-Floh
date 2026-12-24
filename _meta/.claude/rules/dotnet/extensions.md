---
paths:
  - "**/Extensions/**/*.cs"
  - "**/*Extensions.cs"
---

# C# Extensions

How to organize and write extension members. For the *decision* of whether an
extension is the right tool at all, see "When to use extensions" in
`csharp-conventions.md`.

## Where extensions live

- Group extension classes under an `Extensions/` folder with a matching
  `….Extensions` namespace.
- One `public static` class per receiver type or concern, named
  `<Type>Extensions` (e.g. `ListExtensions`, `StorageFolderExtensions`). The
  containing class must be top-level, non-generic, and `static`.
- One file per extension class.

## Writing extensions (C# 14 extension members)

C# 14 has two complementary forms. Classic `this`-parameter methods still work;
the new `extension` block additionally supports properties, indexers, operators,
and **static** members. Pick whichever expresses the member most naturally.

### Classic extension methods — fine for simple instance methods

```csharp
public static class ListExtensions
{
    public static void AddRange<T>(this IList<T> collection, IEnumerable<T> items)
    {
        ArgumentNullException.ThrowIfNull(collection);
        ArgumentNullException.ThrowIfNull(items);
        foreach (var item in items)
            collection.Add(item);
    }
}
```

### Extension blocks — instance members (methods, properties, indexers)

Use the block form when you need an extension **property** or indexer, or to
group several members over one receiver. Generic type parameters go on the block:

```csharp
public static class EnumerableExtensions
{
    extension<T>(IEnumerable<T> source)
    {
        public bool IsEmpty => !source.Any();                         // property
        public IEnumerable<T> WhereNotNull() => source.Where(x => x is not null);
    }
}
```

### Static extension members — extend a type's static surface

Give the `extension` block the receiver **type only** (no parameter name) to add
`static` members. This adds static methods/properties to an existing type —
including utility/static types — which classic `this`-parameter extensions
cannot do:

```csharp
public static class StringExtensions
{
    extension(string)
    {
        public static string Repeat(char c, int count) => new(c, count);   // string.Repeat(...)
        public static bool IsBlank(string? value) => string.IsNullOrWhiteSpace(value);
    }
}
```

## Conventions

- **Guard the receiver.** The `this`/receiver value can be null at the call
  site — `ArgumentNullException.ThrowIfNull(...)` at entry, unless the extension
  is intentionally null-tolerant (then declare the receiver nullable:
  `this string?` / `extension(string? value)`).
- **Prefer interfaces as the receiver** (`IList<T>`, `IStorageFolder`) over
  concrete types for the widest reach.
- **Keep them small, pure, and stateless** — focused helpers, no business logic
  and no hidden mutable state. Anything with real logic or dependencies belongs
  in a service, not an extension.
- **Extension properties must be cheap** — no IO or heavy work behind a getter;
  if it's expensive, make it a method.
- **Async extensions** end in `Async` and honor a `CancellationToken`.
- Remember extension members resolve **statically**: they don't override
  virtuals, don't implement interfaces, and can't access the receiver's private
  members.
