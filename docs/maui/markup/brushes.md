---
title: Brushes and gradients in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Paint .NET MAUI views with solid colors and linear or radial gradients in C# Markup, set gradient stops, and see which controls take a brush.
ms.date: 12/25/2026
---

# Brushes and gradients in C# Markup

A brush paints an area with one color or with a gradient that goes from one color to the next. With C# Markup, you create a gradient in one call. The following page shows a card with a gradient background and a gradient line, and a button with a gradient:

```csharp
using CommunityToolkit.Maui.Markup;

class PremiumPage : ContentPage
{
    public PremiumPage()
    {
        Content = new VerticalStackLayout()
            .Padding(24)
            .Spacing(16)
            .CenterVertical()
            .Children(
                new Border()
                    .RoundRectangle(16)
                    .Stroke(Gradients.Horizontal(Colors.Orange, Colors.DeepPink))
                    .StrokeThickness(3)
                    .Background(Gradients.Vertical(Colors.Purple, Colors.DarkBlue))
                    .Padding(24)
                    .Content(new VerticalStackLayout()
                        .Spacing(8)
                        .Children(
                            new Label().Text("Premium", Colors.White).Font(size: 28, bold: true),
                            new Label().Text("No ads and unlimited trips", Colors.White))),

                new Button()
                    .Text("Upgrade", Colors.White)
                    .Background(Gradients.Horizontal(Colors.DarkGreen, Colors.DarkSlateGray)));
    }
}
```

![A card with a gradient from purple to dark blue, a line around it from orange to pink, and the text Premium, above a green gradient button with the text Upgrade](../images/markup/brushes-premium.png)

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

## Where a brush goes

| Property | Paints | Method |
| -------- | ------ | ------ |
| `Background` of every view and page | The area behind it | `Background` |
| `Stroke` of a [`Border`](controls/border.md) | The line around it | `Stroke` |
| `Fill` of a [`BoxView`](controls/boxview.md) | The box | `Fill` |
| `Fill` and `Stroke` of a [shape](controls/shapes.md) | The inside and the outline | `Fill`, `Stroke` |
| `Brush` of a `Shadow` | The [shadow](appearance.md#shadow) | `Brush` |

`Background` takes a brush. `Stroke`, `Fill` of a shape or a `BoxView`, and `Brush` of a shadow also take a color:

```csharp
new Border().Stroke(Colors.Gray);

new Border().Stroke(Gradients.Horizontal(Colors.Red, Colors.Blue));
```

On Windows, the outline of a shape can't show a gradient. It has the first color of the gradient.

`Fill` without a value doesn't paint: it makes the view fill its space in a layout. You can use both, such as `.Fill().Fill(Colors.Red)`.

### Paint only under a condition

A brush can be `null`. So when a line, a fill or a shadow depends on a condition, choose between a brush and `null`:

```csharp
bool isSelected = true;

new Border()
    .Stroke(isSelected ? Brush.Red : null);
```

Don't use a color there. The result of `isSelected ? Colors.Red : null` is a `Color`, and .NET MAUI makes a brush without a color from a `Color` that is `null`:

| Method | With a `Color` that is `null` |
| ------ | ----------------------------- |
| `Stroke` of a `Border` | The app currently crashes on Windows ([dotnet/maui#42426](https://github.com/dotnet/maui/issues/42426)). |
| `Brush` of a shadow | The app currently crashes on Android ([dotnet/maui#42426](https://github.com/dotnet/maui/issues/42426)). |
| `Fill` of a shape or a `BoxView` | The inside is white. |
| `Stroke` of a shape | The outline is black. |

To remove a line or a shadow that is already on the screen, pass `Colors.Transparent`. A `null` brush doesn't remove it on every platform.

## Solid colors

For one color behind a view, use [`BackgroundColor`](appearance.md#backgroundcolor). To use the same brush in several places, create a [`SolidColorBrush`](xref:Microsoft.Maui.Controls.SolidColorBrush) and set its color with `Color`:

```csharp
SolidColorBrush accentBrush = new SolidColorBrush().Color(Colors.Teal);

new Border()
    .Stroke(accentBrush)
    .Content(new BoxView().Fill(accentBrush).Size(80, 40));
```

`Color` throws an `ArgumentNullException` for `null`. The named brushes of .NET MAUI, such as `Brush.Red`, can't change, so `Color` does nothing for them.

## Linear gradients

A linear gradient runs along a straight line. `Gradients.Horizontal` runs from left to right, and `Gradients.Vertical` from top to bottom. The colors are evenly spaced:

```csharp
new Label()
    .Text("Sunset", Colors.White)
    .Padding(24)
    .Background(Gradients.Vertical(Colors.DarkOrange, Colors.Purple, Colors.DarkBlue));
```

`Gradients.Linear` runs from one point to another. The points are relative to the area: (0, 0) is its top left corner and (1, 1) its bottom right corner. This gradient runs diagonally:

```csharp
new BoxView()
    .Fill(Gradients.Linear(
        new Point(0, 0), new Point(1, 1), Colors.Red, Colors.Yellow, Colors.Green))
    .Size(120);
```

With one color, the whole area has that color. A `null` color throws an `ArgumentNullException`. To pass a list of colors, spread it, such as `Gradients.Horizontal([.. brandColors])`.

## Radial gradients

A radial gradient runs outward from a point. `Gradients.Radial` starts in the middle of the area and reaches its edges:

```csharp
new BoxView()
    .Fill(Gradients.Radial(Colors.White, Colors.Navy))
    .Size(120);
```

To move the center or change the size, give the center and the radius first. The center is relative to the area, and a radius of 0.5 reaches from the middle to the edges:

```csharp
new BoxView()
    .Fill(Gradients.Radial(new Point(0.3, 0.3), 0.8, Colors.White, Colors.Navy))
    .Size(120);
```

### Differences between platforms

In an area that isn't square, such as a page, the gradient isn't the same shape everywhere:

| Where | Android | iOS and Mac Catalyst | Windows |
| ----- | ------- | -------------------- | ------- |
| `Background` of a view or page | Circle | Ellipse | Ellipse |
| `Background` and `Stroke` of a `Border` | Circle | Circle | Ellipse |
| `Fill` of a shape or a `BoxView` | Circle | Circle | Circle |

The radius of a circle is a fraction of the longer side. On iOS and Mac Catalyst, an ellipse ends at the right and bottom edges of the view at the latest, so a radius above 0.5 from the middle looks like 0.5. For the same look everywhere, use a square area and a gradient that ends inside it.

## Gradient stops

A gradient stop is a color and its position, from 0 at the start of the gradient to 1 at its end. When your colors aren't evenly spaced, create the brush and add the stops with `GradientStop`:

```csharp
new BoxView()
    .Fill(new LinearGradientBrush()
        .StartPoint(0, 0)
        .EndPoint(0, 1)
        .GradientStop(Colors.Orange, 0)
        .GradientStop(Colors.Purple, 0.8))
    .Size(120);
```

A `LinearGradientBrush` has `StartPoint` and `EndPoint`, and a `RadialGradientBrush` has `Center` and `Radius`. Pass a point as two numbers or as a `Point`. Without these methods, a linear gradient runs from the top left to the bottom right corner, and a radial gradient from the middle to the edges.

`GradientStop` adds a stop to the ones that the brush already has. `GradientStops` replaces all of them with the stops that you pass. To pass a list, spread it, such as `GradientStops([.. brandStops])`. Create each stop with `Color` and `Offset`:

```csharp
new BoxView()
    .Fill(new RadialGradientBrush()
        .Center(0.3, 0.3)
        .Radius(0.8)
        .GradientStops(
            new GradientStop().Color(Colors.White).Offset(0),
            new GradientStop().Color(Colors.Black).Offset(1)))
    .Size(120);
```

Add at least two stops. With only one, the app currently crashes on Android when the brush paints a background or a `Border` ([dotnet/maui#42460](https://github.com/dotnet/maui/issues/42460)). `Gradients` adds a second stop for you when you pass one color. A `null` color throws an `ArgumentNullException`.

## Light and dark theme

To use another gradient in the dark theme, pass two brushes to `Background`:

```csharp
new VerticalStackLayout()
    .Background(
        light: Gradients.Vertical(Colors.White, Colors.LightBlue),
        dark: Gradients.Vertical(Colors.Black, Colors.DarkBlue));
```

`Fill` and `Stroke` take two brushes too. For more, see [Light and dark theme](theming.md).

## Examples

You can find `Gradients` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/ShapesPage.cs).

## API

You can find the source code on GitHub: [`Gradients`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/Gradients.cs), [`GradientBrushExtensions`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/GradientBrushExtensions.cs), [`LinearGradientBrushExtensions`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/LinearGradientBrushExtensions.cs), [`RadialGradientBrushExtensions`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/RadialGradientBrushExtensions.cs), [`SolidColorBrushExtensions`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/SolidColorBrushExtensions.cs) and [`GradientStopExtensions`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/GradientStopExtensions.cs).

## See also

- [Colors, visibility and transforms in C# Markup](appearance.md)
- [Light and dark theme in C# Markup](theming.md)
- [Brushes in .NET MAUI](/dotnet/maui/user-interface/brushes/)
