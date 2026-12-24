---
paths:
  - "**/*.cs"
---

# C# / .NET Conventions

Write modern C#. Prefer projects that enable `Nullable`, `ImplicitUsings`, and a
current `LangVersion`, and write code that takes advantage of them.

## Nullability

When nullable reference types are enabled, be deliberate:

- Annotate nullable return/parameter types.
- Avoid the null-forgiving `!` operator; use it only where invariants genuinely
  guarantee non-null (e.g. after an explicit null filter, or a DI-assigned field
  initialized before first use).
- Prefer `is null` / `is not null` over `== null`.

## Using directives

With implicit usings enabled, don't re-import common namespaces. For explicit
usings, keep a consistent, grouped order — framework/BCL first, then
third-party, then project namespaces — and use file-scoped namespaces.

## Modern language features

- **Collection expressions & spread**: prefer `[]`, `[a, b]`, and
  `[.. source]` over `new List<T>()` + `Add`/`ToArray` where it reads cleanly.
- **`field` keyword** for lazy/backed properties instead of a hand-written
  backing field.
- **Switch expressions** for value mapping, with a throwing default arm for
  unhandled cases:
  ```csharp
  var result = value switch
  {
      Foo => ...,
      Bar => ...,
      _ => throw new NotSupportedException($"Unsupported value: {value}"),
  };
  ```
- **Target-typed `new`** where the type is obvious from context.
- **Primary constructors** for small classes whose constructor only assigns
  fields; use an explicit constructor when there's meaningful setup logic.

## When to use extensions

Reach for an extension member to add a focused helper to a type you **don't own**
(BCL/framework types like `IList<T>`, `IStorageFolder`, `string`) or to keep a
thin type thin — without subclassing or a wrapper. Good fits: fluent helpers,
adapters over an interface, null-tolerant utilities, and (with C# 14) extension
properties or static factory/parse members on an existing type.

Prefer a regular instance method when the behavior belongs to a type you own —
put it on the type. Avoid extensions that carry business logic, hold state, or
exist only for IntelliSense discoverability; those belong in a service. See
`extensions.md` for how to organize and write them.

## Strings, comparison & globalization

Never rely on the ambient culture for machine-readable text.

- **Always pass a `StringComparison`.** Use `StringComparison.Ordinal` /
  `OrdinalIgnoreCase` for non-linguistic text (keys, paths, file extensions,
  identifiers); reserve culture-aware comparison for user-facing display text.
- **Build lookups with an explicit comparer:**
  `new Dictionary<string, ...>(StringComparer.OrdinalIgnoreCase)`.
- **Use `CultureInfo.InvariantCulture` and fixed formats** for parsing/formatting
  values that go to or come from files, wire formats, or other machine-readable
  I/O, so output does not shift with the user's locale.
- Prefer `ToLowerInvariant()` / `ToUpperInvariant()` over `ToLower()` /
  `ToUpper()` when normalizing for comparison.

## Domain models & polymorphism

Keep domain types grouped in one layer (e.g. a `Data` / `Models` folder) with a
consistent shape:

- Plain models are `sealed` classes; make bindable models observable via the
  MVVM toolkit.
- Values set once at construction use `required` + `init`.
- For polymorphic types, pair an **interface + abstract base + concrete
  subtypes**, and construct them through a **factory** (e.g. a `switch` in the
  owning repository/service) rather than scattering `new` at call sites. Put
  shared state/behavior on the base and leave subtype-specific work abstract.
- Override `ToString()` on models for readable diagnostics and logging.
- Keep implementation-only DTOs `private sealed` and nested in their consumer.

## Equality & value semantics

When a type needs identity or ordering, implement it fully and consistently:
`IEquatable<T>` / `IComparable<T>`, override `Equals` and `GetHashCode`
together, and add matching operators. Base equality on a stable key, never on
mutable display fields.

## Enums & consistency

Default to PascalCase enum members per .NET convention. Above all, match the
casing and style already established in a file rather than "fixing" it in an
unrelated change.
