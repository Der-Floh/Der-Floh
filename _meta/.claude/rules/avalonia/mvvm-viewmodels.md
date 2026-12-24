---
paths:
  - "**/ViewModels/**/*.cs"
  - "**/Data/**/*.cs"
---

# MVVM & ViewModels (CommunityToolkit.Mvvm)

Conventions for MVVM view models built with **CommunityToolkit.Mvvm** source
generators (Avalonia, WPF, MAUI, WinUI). Bindable types are `partial` classes
deriving from `ObservableObject`.

## Observable properties (generator syntax)

Prefer the partial-property form over manual `SetProperty` backing fields:

```csharp
[ObservableProperty]
public partial bool IsLoading { get; set; } = true;
```

The containing class must be `partial`. Models that participate in bindings use
the same pattern.

- React to changes with the generated partial hooks, e.g.
  `partial void OnIsLoadingChanged(bool value)` — use them to raise dependent
  computed properties via `OnPropertyChanged(nameof(...))`.
- Static, never-changing display text can be plain get-only auto-properties;
  values derived from state are get-only computed properties.
- Bound lists are `ObservableCollection<T>` exposed get-only.

## Commands

Expose user actions as `[RelayCommand]` methods; the generator produces a
`XxxCommand` property that the view binds to.

- For gated actions use `[RelayCommand(CanExecute = nameof(CanX))]` and call
  `XxxCommand.NotifyCanExecuteChanged()` when the guard state changes (inside a
  `try/finally`). For per-item concurrent work, allow concurrent executions and
  track in-flight items explicitly.

## Centralize command error handling

Don't wrap every command body in ad-hoc `try/catch`. Route command exceptions
through a shared error boundary (typically a method on a view-model base class)
that reports failures via the app's notification service. Throw specific,
user-readable exceptions for validation failures and let the boundary turn them
into notifications.

## Dependencies & boundaries

- Inject services/repositories (and child view models) via the constructor as
  interfaces; register the view model in the composition root.
- A view model **never** references a view, a UI control, or a static service
  locator. Compose child view models rather than views.
- Marshal to the UI thread (e.g. `Dispatcher.UIThread.InvokeAsync`) when
  updating bound state from a background continuation.
