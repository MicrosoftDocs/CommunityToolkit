---
title: AbsoluteLayout in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Place views at exact or proportional positions in a .NET MAUI AbsoluteLayout with the C# Markup methods LayoutBounds, LayoutFlags and ClearLayoutFlags.
ms.date: 12/25/2026
---

# AbsoluteLayout in C# Markup

The following page uses an [`AbsoluteLayout`](xref:Microsoft.Maui.Controls.AbsoluteLayout) to show a photo with a **New** badge in its top right corner and a caption along its bottom edge:

```csharp
using CommunityToolkit.Maui.Markup;
using Microsoft.Maui.Layouts;

class PhotoPage : ContentPage
{
    public PhotoPage()
    {
        Content = new AbsoluteLayout()
            .Size(320, 240)
            .Center()
            .Children(
                new Image()
                    .Source("photo.png")
                    .Aspect(Aspect.AspectFill)
                    .LayoutFlags(AbsoluteLayoutFlags.All)
                    .LayoutBounds(0, 0, 1, 1),

                new Label()
                    .Text("New", Colors.White)
                    .BackgroundColor(Colors.DarkRed)
                    .TextCenter()
                    .LayoutFlags(AbsoluteLayoutFlags.PositionProportional)
                    .LayoutBounds(1, 0, 64, 32),

                new Label()
                    .Text("Mountains at sunrise", Colors.White)
                    .BackgroundColor(Colors.Black.WithAlpha(0.6f))
                    .TextCenter()
                    .LayoutFlags(
                        AbsoluteLayoutFlags.PositionProportional,
                        AbsoluteLayoutFlags.WidthProportional)
                    .LayoutBounds(0, 1, 1, 56));
    }
}
```

![A landscape photo with a red New label in its top right corner and a dark caption bar at its bottom](../../images/markup/absolutelayout-photo.png)

Each method returns the view, so you can chain them. Later views are drawn on top of earlier ones. Properties without a method, such as `Shadow`, go in the braces after `new AbsoluteLayout`. [Properties](#properties) lists the layout's own properties.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Child views

`Children` adds views to the layout:

```csharp
new AbsoluteLayout()
    .Children(
        new Image().Source("photo.png").LayoutBounds(0, 0, 320, 240),
        new Button().Text("Share").LayoutBounds(20, 180));
```

It skips `null`, so you can write a condition such as `isNew ? newLabel : null` in the call. To add the views of an array or a list, spread it into the call: `Children([.. views])`.

## LayoutBounds

`LayoutBounds` sets the position and size of a view in an `AbsoluteLayout`: x, y, width and height.

```csharp
new BoxView { Color = Colors.Teal }.LayoutBounds(20, 40, 100, 50);
```

Without a width and height, the view has the size that its content needs, or the size that you request with `Size`:

```csharp
new Label().Text("Hello").LayoutBounds(20, 40);
```

To let only the width or the height follow the content, pass `AbsoluteLayout.AutoSize` for it: `LayoutBounds(20, 40, AbsoluteLayout.AutoSize, 50)`.

Place the views with `LayoutBounds`. `Center`, `End` and `Bottom` only move a view inside its own bounds, not inside the layout.

## LayoutFlags

Without flags, the four values are device-independent units. `LayoutFlags` makes some of them proportional to the size of the layout. A proportional value goes from 0 to 1:

- A width of 0.5 is half the width of the layout.
- An x of 0 places the view at the left edge, 0.5 in the middle and 1 at the right edge. The view stays inside the layout.
- Height and y work the same way, from top to bottom.

| Flag | Proportional values |
| ---- | ------------------- |
| `AbsoluteLayoutFlags.None` | None, the default |
| `AbsoluteLayoutFlags.XProportional` | x |
| `AbsoluteLayoutFlags.YProportional` | y |
| `AbsoluteLayoutFlags.WidthProportional` | Width |
| `AbsoluteLayoutFlags.HeightProportional` | Height |
| `AbsoluteLayoutFlags.PositionProportional` | x and y |
| `AbsoluteLayoutFlags.SizeProportional` | Width and height |
| `AbsoluteLayoutFlags.All` | All four |

To use more than one flag, pass them all in one call:

```csharp
using Microsoft.Maui.Layouts;

new BoxView { Color = Colors.Teal }
    .LayoutFlags(AbsoluteLayoutFlags.XProportional, AbsoluteLayoutFlags.WidthProportional)
    .LayoutBounds(0.5, 20, 0.8, 40);
```

A second `LayoutFlags` call replaces the flags of the first one. `ClearLayoutFlags()` sets the flags back to `None`:

```csharp
new BoxView { Color = Colors.Teal }
    .ClearLayoutFlags()
    .LayoutBounds(20, 40, 100, 50);
```

## Syntax

`LayoutBounds` takes the position and size as numbers, or as a `Point`, `Size` or `Rect`:

| In C# Markup | Sets |
| ------------ | ---- |
| `LayoutBounds(20, 40)` | Position |
| `LayoutBounds(new Point(20, 40))` | Position |
| `LayoutBounds(20, 40, 100, 50)` | Position and size |
| `LayoutBounds(20, 40, new Size(100, 50))` | Position and size |
| `LayoutBounds(new Point(20, 40), new Size(100, 50))` | Position and size |
| `LayoutBounds(new Point(20, 40), 100, 50)` | Position and size |
| `LayoutBounds(new Rect(20, 40, 100, 50))` | Position and size |

## Bindings

`Bind` moves a view when a value of the view model changes. Bind `AbsoluteLayout.LayoutBoundsProperty` on the view in the layout:

```csharp
new BoxView { Color = Colors.Red }
    .Size(16)
    .Bind(AbsoluteLayout.LayoutBoundsProperty, static (MapViewModel vm) => vm.PinBounds);
```

In this sample and the next one, `MapViewModel` stands for your own view model. It must be the view's binding context: set it as the `BindingContext` of the page. `PinBounds` is a `Rect`, and the view model raises `PropertyChanged` when it changes.

For more, see [Bindings](../bindings.md).

## Commands

An `AbsoluteLayout` has no command, and `BindCommand` throws an `ArgumentException` on it. To run a command when the layout is tapped, use `BindTapGesture`:

```csharp
new AbsoluteLayout()
    .BindTapGesture(static (MapViewModel vm) => vm.CloseDetailsCommand);
```

For more, see [Commands](../commands.md) and [Gestures](../gestures.md).

## Colors

`BackgroundColor` sets one color. `Background` takes a brush, for example a gradient:

```csharp
new AbsoluteLayout()
    .Children(
        new Label().Text("Premium", Colors.White).LayoutBounds(16, 16))
    .Background(new LinearGradientBrush(
        [new GradientStop(Colors.Purple, 0), new GradientStop(Colors.DarkBlue, 1)],
        new Point(0, 0),
        new Point(0, 1)));
```

For a border or rounded corners around the layout, put it in a [`Border`](../controls/border.md).

For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

An `AbsoluteLayout` that's the content of a page fills it. To give it a smaller size or space around it:

```csharp
new AbsoluteLayout()
    .Size(320, 240)
    .Margin(16, 8)
    .Padding(12);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin-padding.md)]

## Position

A layout fills the space that its parent gives it, unless you position it:

```csharp
new AbsoluteLayout()
    .Size(320, 240)
    .Center();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](grid.md), choose the cell with `Row` and `Column`:

```csharp
new AbsoluteLayout()
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`BackgroundColor` and `Background` take a `light` and a `dark` value:

```csharp
new AbsoluteLayout()
    .BackgroundColor(light: Colors.WhiteSmoke, dark: Colors.Black);
```

For a property without such a method, use `AppThemeBinding`. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<AbsoluteLayout>` holds property values that several layouts share:

```csharp
static class CanvasStyles
{
    public static Style<AbsoluteLayout> Card { get; } = new(
        (AbsoluteLayout.HeightRequestProperty, 240.0),
        (AbsoluteLayout.PaddingProperty, new Thickness(12)));
}
```

```csharp
new AbsoluteLayout()
    .Style(CanvasStyles.Card);
```

For more, see [Styles](../styles.md).

## Disable or hide

`IsEnabled(false)` disables the layout and the views in it. `IsVisible(false)` hides them:

```csharp
new AbsoluteLayout()
    .IsVisible(false);
```

## Accessibility and UI tests

Screen readers go through the views in the order that you add them. Don't set a `SemanticDescription` on the layout: on iOS, screen readers then can't reach the views in it. `AutomationId` is the name that UI tests use to find the layout:

```csharp
new AbsoluteLayout()
    .AutomationId("PhotoCard");
```

For more, see [Accessibility](../accessibility.md).

## Properties

`AbsoluteLayout` gets these properties from its base type `Layout`. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `AbsoluteLayout` property | Type | In C# Markup |
| ------------------------- | ---- | ------------ |
| `CascadeInputTransparent` | `bool` | `CascadeInputTransparent(false)` |
| `IsClippedToBounds` | `bool` | `IsClippedToBounds(true)` |
| `Padding` | `Thickness` | `Padding(12)`, `Paddings(left: 12)` |
| `SafeAreaEdges` | `SafeAreaEdges` | `SafeAreaEdges(SafeAreaEdges.All)` |

The views in an `AbsoluteLayout` have these attached properties:

| Attached property | In C# Markup |
| ----------------- | ------------ |
| `AbsoluteLayout.LayoutBounds` | `LayoutBounds(...)` |
| `AbsoluteLayout.LayoutFlags` | `LayoutFlags(...)`, `ClearLayoutFlags()` |

An `AbsoluteLayout` can also create its views from a list. See [BindableLayout](bindablelayout.md).

## Examples

You can find an `AbsoluteLayout` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/SettingsPage.cs).

## API

You can find the source code for the `AbsoluteLayout` methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/AbsoluteLayoutExtensions.cs).

## See also

- [AbsoluteLayout in .NET MAUI](/dotnet/maui/user-interface/layouts/absolutelayout)
- [Grid in C# Markup](grid.md)
