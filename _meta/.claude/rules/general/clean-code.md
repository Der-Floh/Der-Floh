# Clean Code Patterns

General code-quality conventions that apply regardless of language or framework.

## Self-documenting code over comments

Prefer clear names and small functions to explanatory comments. Only add a
comment when the reasoning is genuinely non-obvious from the code itself — a
workaround for a platform/library quirk, or a constraint that cannot be
expressed in code. When in doubt, leave it out.

When a comment is warranted, keep it short — one line, two at most. State the
non-obvious fact or constraint directly; cut everything else:

- No investigation narrative ("confirmed against real dump X", "traced via
  decompiler", "verified by testing Y").
- No history of what the code used to do or why it changed ("previously this
  was Z", "this replaces the old approach", "prior version had a bug where").
  That belongs in the commit message, not the source.
- No restating what the next line already shows.

This doesn't apply to `///` doc comments (XML doc / docstrings) — those can be
as thorough as the public API warrants.

## Small, single-purpose functions

Each function does one thing. When a function grows branches for distinct cases,
extract private helpers. Keep the public surface small; make helpers private,
and static when they don't touch instance state.

## Program to interfaces

Depend on abstractions, not implementations. Collaborators that cross a
boundary (services, repositories, gateways) are consumed through an interface
and supplied via the constructor.

## Prefer immutability and explicit intent

- Don't leave types open to inheritance unless they're designed for it
  (seal/finalize concrete classes; make base types explicitly abstract).
- Make values that are set once at construction read-only / init-only, and
  require them when they're mandatory.
- Mark injected dependencies and never-reassigned fields read-only.
- Use constants / static read-only for shared configuration values.

## Guard clauses at function entry

Validate arguments up front and return or throw early instead of nesting. Use
the platform's null-check helper for arguments. Throw descriptive, specific
exceptions with a message the caller (or user) could act on.

## Consistent naming

Follow the established conventions of the language and the surrounding file:
consistent casing, an async suffix for asynchronous methods, a clear prefix for
interfaces, and intention-revealing names over abbreviations.

## Expression-bodied members for one-liners

Use expression bodies for trivial members; reserve full bodies for
multi-statement logic.
