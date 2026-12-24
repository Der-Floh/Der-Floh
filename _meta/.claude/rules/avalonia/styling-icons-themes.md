---
paths:
  - "**/*.axaml"
  - "**/Accents/**"
---

# Avalonia Styling, Icons & Themes

Define the visual language **once, centrally** and consume it by reference. Never
hard-code colors, brushes, repeated property values, or icon paths inline in a
view. This is what keeps the UI minimal (little per-view markup), consistent, and
theme-swappable.

## Where things live

Centralize shared resources under an `Accents/` folder and merge them in
`App.axaml`:

- `Accents/Styles.axaml` — a `<Styles>` document of global control styles and
  style classes → merged into `Application.Styles`.
- `Accents/Themes.axaml` — a `<ResourceDictionary>` of palette colors and
  theme-aware brushes → merged into `Application.Resources`.
- `Accents/Icons.axaml` — a `<ResourceDictionary>` of icon asset paths → merged
  into `Application.Resources`.

Add new shared colors/brushes/icons/styles to these files, not inline per view.

## Global styles & style classes (Styles.axaml)

Style controls app-wide with `Style Selector="..."` so you set a property once
instead of repeating it on every control — the core mechanism for minimal-code
UIs:

```xml
<Style Selector="Button">
    <Setter Property="Cursor" Value="Hand"/>
    <Setter Property="Padding" Value="10"/>
</Style>
```

- **Type selectors** (`Button`, `ComboBox`, …) theme every instance. Prefer
  adding/adjusting a global style over setting the same property on many
  elements.
- **Pseudo-class selectors** for state (`:disabled`, `:pointerover`,
  `:pressed`, `:checked`).
- **Style classes** for opt-in variants: define `Selector="Button.primary"` and
  apply it with `Classes="primary"` (classes can also be toggled from code). Use
  classes to express reusable visual roles instead of one-off inline styling.
- Setters reference theme resources with `{DynamicResource ...}` so styled
  controls follow the active theme.

## Icons (Icons.axaml)

Store icon asset paths (or geometries) as keyed resources and reference them by
key — never inline the path at the use site:

```xml
<x:String x:Key="ResetIcon">/Assets/reset.svg</x:String>
```
```xml
<Svg Path="{StaticResource ResetIcon}"/>
```

Make icon color theme-aware rather than baking it in: drive `Svg` fill via
theme-defined CSS strings applied through a global `Style Selector="Svg"`, or use
theme brushes for `PathIcon`/`Path` geometry, so one asset recolors
automatically for light/dark and enabled/disabled. Register icon assets as
`AvaloniaResource`.

## Themes & palette (Themes.axaml)

Use a **two-level color system** so themes stay consistent and easy to retune:

1. **Raw palette colors**, defined once as `Color` resources with explicit
   light/dark keys:
   ```xml
   <Color x:Key="Palette.Accent.Light">#00adb5</Color>
   <Color x:Key="Palette.Accent.Dark">#0d7377</Color>
   ```
2. **Semantic, theme-aware brushes** inside `ResourceDictionary.ThemeDictionaries`
   with `Light` / `Dark` keys. Name brushes by *role*, not by color (e.g.
   `AccentColor`, `RegionColor`, `FontColor`, `BorderColor`, `ErrorColor`), and
   back them by the palette:
   ```xml
   <ResourceDictionary x:Key="Dark">
       <SolidColorBrush x:Key="AccentColor" Color="{StaticResource Palette.Accent.Dark}"/>
   </ResourceDictionary>
   ```

Views consume the **semantic** brushes (`{DynamicResource AccentColor}`), so a
theme switch swaps them live and re-theming means editing one file. Wire the
`FluentTheme` palettes to the palette colors in `App.axaml`, set
`RequestedThemeVariant="Default"` to follow the system, and put any FluentTheme
override brushes there per theme too.

## DynamicResource vs StaticResource

- `{DynamicResource ...}` for anything that changes with the theme variant
  (semantic brushes) or is swapped at runtime — it re-evaluates on change.
- `{StaticResource ...}` for fixed values resolved once: palette color
  definitions and icon asset paths.

## Rule of thumb

Define a semantic resource and reference it; do not inline a literal color,
brush, size, or icon path in a view. If you're about to repeat a property value
across controls, promote it to a global style or style class instead.
