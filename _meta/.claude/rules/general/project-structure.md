# Project Structure & Architecture

Preferences for how a codebase should be organized. Apply them proportionally —
a small script doesn't need layers; a real application does.

## Layered architecture with one-way dependencies

Separate concerns into layers with clear responsibilities, and keep
dependencies pointing in a single direction (presentation → application/business
→ domain/data). Typical layers:

- **Presentation** (UI, views, controllers) — no business logic.
- **Application / services** — orchestration and business rules.
- **Data / repositories** — IO, persistence, external systems.
- **Domain / models** — plain types with no dependency on outer layers.

Hard rules:

- Lower layers never reference upper layers.
- Presentation never contains business logic; domain/data never contain UI
  concerns.
- Cross-layer collaboration goes through interfaces, not concrete types.

## Namespaces mirror folders

The namespace should match the folder path so the physical and logical
structure stay in sync. Use file-scoped namespaces. Group files by feature or
layer, not by incidental type.

## One composition root for dependency injection

Wire up dependencies in a single place (the composition root) rather than
scattering `new` across the code. Prefer **constructor injection**; treat a
static service locator as a last resort for contexts where constructor
injection is impossible.

Register with lifetimes that match usage:

- Stateless, shared collaborators → singleton.
- Short-lived / per-request / per-view objects → transient (or scoped).

## No magic strings or numbers

Hoist shared literals (names, paths, keys, limits) into a constants type or
configuration rather than inlining them at each use site.
