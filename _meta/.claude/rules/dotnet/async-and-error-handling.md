---
paths:
  - "**/*.cs"
---

# Async, Logging & Error Handling

## Async

- Suffix async methods with `Async` and return `Task` / `Task<T>`. Never
  `async void` except for framework event handlers.
- Flow a `CancellationToken cancellationToken = default` through
  long-running or cancellable operations, and honor it: call
  `cancellationToken.ThrowIfCancellationRequested()` inside loops and pass it to
  every awaited call that accepts one.
- Use `await using` for async-disposable resources and `using` for the rest.
- For user-initiated cancellation, own the `CancellationTokenSource` in the
  caller, store it so a later invocation can cancel, and clear it in a `finally`.

## Logging

Inject `ILogger<T>` via the constructor (the generic argument is the owning
class). Configure logging once, centrally.

- Use **structured logging with named placeholders** — never string
  interpolation in the message template:
  ```csharp
  _logger.LogDebug("Loaded {Item}: type={Type}, bytes={Bytes}", name, type, length);
  ```
- Choose levels deliberately: `Debug` for tracing, `Information` for notable
  operations, `Warning` for recoverable/expected failures, `Error` (with the
  exception as the first argument) for genuine faults.

## Error handling

**Throw by default; catch rarely.** Most code should let exceptions propagate
unhandled and rely on a single *topmost* boundary to handle them — typically a
shared wrapper at the command/request layer that catches, logs, and reports via
the app's notification/reporting path, backstopped by global safety nets
(unhandled-exception and unobserved-task handlers) wired at startup. Prefer
throwing a specific, actionable exception over catching locally. Do **not**
catch just to log-and-swallow — that hides the failure from the boundary that
should handle it.

Introduce a local `try/catch` only when you can do something the top level
cannot:

- **Cleanup** — use `try/finally` (not `catch`) to guarantee flags reset, temp
  resources delete, tracked state releases. Cleanup that can itself fail belongs
  in its own `try/catch` that logs a warning rather than masking the original
  error.
- **Recover / fall back** — you can meaningfully continue with a default or
  alternative.
- **Translate** — wrap a low-level exception in a more meaningful one before
  rethrowing.
- **Intentionally ignore** — only when the exception is expected and
  irrelevant; make the intent explicit (e.g. deliberately ignoring
  `OperationCanceledException`).

When you do catch, catch the **most specific** type, not bare `Exception`, and
narrow further with exception filters (`catch (SomeException ex) when (...)`).
