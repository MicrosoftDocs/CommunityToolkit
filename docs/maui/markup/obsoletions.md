---
title: Obsolete APIs in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: The obsolete APIs of the C# Markup package, with the warning that each one reports and what to use instead.
ms.date: 12/31/2026
---

# Obsolete APIs in C# Markup

Each obsolete API reports a warning that names what to use instead. The APIs on this page will be removed in the .NET 12 release, so change your code before you move to it.

| ID | Obsolete | Use instead |
| -- | -------- | ----------- |
| [MCTM101](#MCTM101) | `AppThemeColorBinding` | `TextColor(light, dark)` and other color methods, or `AppThemeBinding` |
| [MCTM102](#MCTM102) | Text alignment calls by class name, such as `TextAlignmentExtensions_Label.TextCenter(label)` | `label.TextCenter()` |
| [MCTM103](#MCTM103) | Text alignment methods for `EntryCell` | An `Entry` in a `CollectionView` |
| [MCTM104](#MCTM104) | A lambda without a parameter type in a binding with a `source` | `static (MyViewModel vm) => vm.Name` |

`#pragma warning disable CS0618` and `<NoWarn>CS0618</NoWarn>` don't hide these warnings. Use their own ids.

<a id="MCTM101"></a>

## MCTM101

`AppThemeColorBinding` sets a color for the light theme and one for the dark theme. Use the color method with two values. For a property without such a method, use `AppThemeBinding`, which takes the same arguments:

| Instead of | Write |
| ---------- | ----- |
| `AppThemeColorBinding(Label.TextColorProperty, light, dark)` | `TextColor(light, dark)` |
| `AppThemeColorBinding(RefreshView.RefreshColorProperty, light, dark)` | `AppThemeBinding(RefreshView.RefreshColorProperty, light, dark)` |

```csharp
new Label().TextColor(light: Colors.Black, dark: Colors.White);

new RefreshView()
    .AppThemeBinding(RefreshView.RefreshColorProperty, Colors.Black, Colors.LightGray);
```

The code fix **Use AppThemeBinding** changes one call or all of them. See [Light and dark theme](theming.md).

<a id="MCTM102"></a>

## MCTM102

Text alignment methods such as `TextCenter` are extension methods: call them on the control. A call with the class name, such as `TextAlignmentExtensions_Label`, still compiles, with this warning. The classes `TextAlignmentExtensions_Editor`, `_Entry`, `_EntryCell`, `_Label`, `_Picker` and `_SearchBar` are affected:

```csharp
Label label = new Label();

// Obsolete
TextAlignmentExtensions_Label.TextCenter(label);

// Use
label.TextCenter();
```

A file that imports one of these classes with `using static` also needs `using CommunityToolkit.Maui.Markup;` to call `label.TextCenter()`. Without it, the call reports CS1061.

The classes that the build generates for your own controls that implement `ITextAlignment` aren't obsolete.

<a id="MCTM103"></a>

## MCTM103

The text alignment methods for `EntryCell` are obsolete, because .NET MAUI's `ListView` and `TableView`, which show an `EntryCell`, are obsolete. Use a [`CollectionView`](controls/collectionview.md) with an [`Entry`](controls/entry.md) in its item template:

```csharp
// Obsolete
new EntryCell().TextCenter();

// Use
new CollectionView()
    .ItemTemplate(() => new Entry().TextCenter());
```

<a id="MCTM104"></a>

## MCTM104

A `Bind`, `BindCommand`, `BindTapGesture` or `BindSwipeGesture` call that passes a `source` or a `parameterSource` with a lambda that has no parameter type, such as `static vm => vm.Title`, uses an obsolete method. Write the type of the parameter:

```csharp
SettingsViewModel viewModel = new();

// Obsolete
new Label().Bind(Label.TextProperty, static vm => vm.Title, source: viewModel);

// Use
new Label().Bind(Label.TextProperty, static (SettingsViewModel vm) => vm.Title, source: viewModel);
```

The code fix **Give the getter's parameter a type** changes one call or all of them. It isn't offered when an argument without a name would then go to another parameter. Name such arguments first, for example `stringFormat: "{0}"`. In a project that treats warnings as errors, this warning stops the build.

In F#, `source = viewModel` gets this warning, as FS0044, also when the getter has its type. Write `source = BindingSource<MyViewModel>(viewModel)`. When the call has a `converter`, also pass a `converterParameter`, such as `converterParameter = null`.

## See also

- [Relative bindings](relative-bindings.md)
- [Light and dark theme](theming.md)
- [Generate methods for any control](generate-markup-extensions.md)
- [Text and fonts in C# Markup](text-and-fonts.md#text-alignment)
