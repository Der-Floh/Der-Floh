---
paths:
  - "**/*.axaml"
  - "**/*.axaml.cs"
---

# Avalonia Views & Building UIs

Build UIs **declaratively in XAML** with as little code as possible. Lean on
Avalonia's built-in controls, layout panels, bindings, and global styles so a
view stays small, responsive, and scalable. If something can be expressed with a
binding, a layout panel, or a style, do that instead of writing code-behind.
Styling, theming and icons have their own rules — see `styling-icons-themes.md`.

## View skeleton & compiled bindings

Every view is a `UserControl` (or `Window`) that declares its `x:DataType` so
bindings are compiled and type-checked (enable
`AvaloniaUseCompiledBindingsByDefault`):

```xml
x:Class="MyApp.Views.SomeView"
x:DataType="vm:SomeViewModel"
```

- Declare the `xmlns:` prefixes you bind against.
- When a nested element binds to a different type, set a local `x:DataType` on
  it.
- Reference named elements with `#Name`; walk the tree with `$parent[Type]` when
  a template needs an ancestor's DataContext.

## Keep views minimal — let bindings and panels do the work

Prefer XAML expressiveness over code and over per-element repetition:

- Bind directly to view-model state and commands.
- Use binding operators instead of code: negation (`{Binding !IsBusy}`),
  `StringFormat`, `#element` and `$parent[...]` references, converters.
- Toggle visibility/enabled state from bound booleans (`IsVisible`, `IsEnabled`),
  not code-behind.
- Push repeated property values (padding, cursor, colors) into a **global style**
  rather than setting them on every control (see `styling-icons-themes.md`).

## Layout: pick the right panel, avoid fixed sizes

Compose layout from panels; never hard-position elements. Match the panel to the
job:

- **`Grid`** for structure. Use shorthand definitions and proportional sizing:
  `ColumnDefinitions="*,Auto"`, `RowDefinitions="Auto,*,Auto"`. `*` takes
  remaining space, `Auto` fits content. Place children with `Grid.Row` /
  `Grid.Column` / `Grid.RowSpan` / `Grid.ColumnSpan`.
- **`StackPanel`** for a simple linear group of controls.
- **`WrapPanel`** for content that should reflow to the next line when space is
  tight — the primary tool for a responsive toolbar/form row.
- **`UniformGrid`** for evenly sized tiles.
- **`Panel`** to z-stack layers — e.g. an overlay/loading indicator drawn on top
  of content with a bound `IsVisible` and a translucent background.
- **`DockPanel`** / **`ScrollViewer`** where the layout genuinely calls for them.

Size with proportion and constraints, not absolutes: prefer
`HorizontalAlignment="Stretch"` / `VerticalAlignment="Stretch"` and
`MinWidth` / `MaxWidth` over fixed `Width` / `Height`, use `Margin` for spacing,
and reach for `Viewbox` when content should scale as a unit. This keeps the UI
scalable across window sizes and DPI.

## Data-driven lists with ItemsControl + DataTemplate

Render collections declaratively — never build item controls in code:

- Bind `ItemsSource` to an `ObservableCollection<T>`.
- Provide a typed `ItemTemplate` (`<DataTemplate x:DataType="...">`) and, when
  needed, a custom `ItemsPanel` (e.g. `<ItemsPanelTemplate><UniformGrid .../>`).
- Choose the lightest control that fits: `ItemsControl` for non-interactive
  lists, `ListBox` when selection is needed, `ItemsRepeater` for large
  virtualized sets.

## Reuse via small UserControls & data templates

Extract a repeated piece of UI into its own `UserControl` and reference it from
templates, so parent views stay small and the UI scales by composition. Match
view models to views with a `ViewLocator` / `DataTemplate` convention rather than
instantiating views by hand.

## Responsiveness

Handle small adjustments inside a view with `WrapPanel`, `*` sizing, and
`Stretch`. For large layout changes (e.g. desktop vs. compact), adapt through a
container that responds to `SizeChanged` rather than hard-coding platform or size
assumptions in individual views.

## Code-behind is for view interaction only — never business logic

Keep `.axaml.cs` limited to presentation concerns: pointer / drag-drop handling,
animation and overlays, visual-tree lifecycle, and custom-control plumbing. Real
work delegates to a service or repository; state and commands live in the view
model. If a handler genuinely needs a service and has no view-model command
(e.g. drag-drop), resolving it through the DI container is acceptable — but
prefer a bound `RelayCommand` whenever the interaction can be expressed as one.

## Subscribe and unsubscribe symmetrically

Attach event subscriptions and overlay children in `OnAttachedToVisualTree` (or
`DataContextChanged`) and **always** tear them down in
`OnDetachedFromVisualTree` to avoid leaks (unsubscribe handlers, remove overlay
children, null the references).

## Threading

Never touch the UI from a non-UI thread. Guard with
`Dispatcher.UIThread.CheckAccess()` and re-invoke via `Dispatcher.UIThread`, or
use `Dispatcher.UIThread.InvokeAsync` for updates from background continuations.

## Custom control properties

Expose bindable properties as `StyledProperty<T>` registered with
`AvaloniaProperty.Register<TOwner, T>(...)`, with a standard CLR wrapper using
`GetValue`/`SetValue`. React to changes by overriding `OnPropertyChanged` and
comparing against the `…Property` instance.
