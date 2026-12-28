---
title: Shapes in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Draw .NET MAUI rectangles, ellipses, lines, polygons and paths in C# Markup, set their fill and stroke, bind them to a view model and react to taps.
ms.date: 12/25/2026
---

# Shapes in C# Markup

The following page draws a small chart of the steps of a week with a `Polyline`, a `Line` under it and an `Ellipse` as a marker:

```csharp
using CommunityToolkit.Maui.Markup;
using Microsoft.Maui.Controls.Shapes;

class ActivityPage : ContentPage
{
    public ActivityPage(ActivityViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout()
            .Spacing(8)
            .Padding(24)
            .Children(
                new Label().Text("Steps this week").FontSize(20).Bold(),
                new Polyline { Stroke = Colors.SeaGreen, StrokeThickness = 4 }
                    .Size(300, 100)
                    .Start()
                    .Bind(Polyline.PointsProperty, static (ActivityViewModel vm) => vm.Steps),
                new Line { X2 = 300, Stroke = Colors.Gray, StrokeThickness = 1 },
                new HorizontalStackLayout()
                    .Spacing(8)
                    .Children(
                        new Ellipse { Fill = Colors.SeaGreen }.Size(12).CenterVertical(),
                        new Label().Text("Daily steps")));
    }
}

class ActivityViewModel
{
    public PointCollection Steps { get; } =
        [new(0, 80), new(50, 60), new(100, 70), new(150, 30), new(200, 45), new(250, 10),
            new(300, 25)];
}
```

![A green line chart under the bold title Steps this week, with a gray line below it and a green dot beside the text Daily steps](../../images/markup/shapes-chart.png)

The shapes are [`Rectangle`](xref:Microsoft.Maui.Controls.Shapes.Rectangle), [`RoundRectangle`](xref:Microsoft.Maui.Controls.Shapes.RoundRectangle), [`Ellipse`](xref:Microsoft.Maui.Controls.Shapes.Ellipse), [`Line`](xref:Microsoft.Maui.Controls.Shapes.Line), [`Polygon`](xref:Microsoft.Maui.Controls.Shapes.Polygon), [`Polyline`](xref:Microsoft.Maui.Controls.Shapes.Polyline) and [`Path`](xref:Microsoft.Maui.Controls.Shapes.Path). They're in the `Microsoft.Maui.Controls.Shapes` namespace.

Each method returns the shape, so you can chain them. Properties without a method, such as `Fill` and `Stroke`, go in the braces. [Properties](#properties) lists them.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Rectangles and ellipses

A `Rectangle`, a `RoundRectangle` and an `Ellipse` fill the size that you give them. `Fill` paints the inside:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Rectangle { Fill = Colors.CornflowerBlue, RadiusX = 8, RadiusY = 8 }
    .Size(120, 80);
```

A `RoundRectangle` can round each corner by itself. The four values are the top left, top right, bottom left and bottom right corners:

```csharp
using Microsoft.Maui.Controls.Shapes;

new RoundRectangle { Fill = Colors.CornflowerBlue, CornerRadius = new CornerRadius(16, 16, 0, 0) }
    .Size(120, 80);
```

An `Ellipse` with the same width and height is a circle:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Ellipse { Fill = Colors.SeaGreen }
    .Size(48);
```

## Lines and polygons

A `Line` goes from the point `X1`, `Y1` to the point `X2`, `Y2`. Set a `Stroke`, or the line doesn't show:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Line { X1 = 0, Y1 = 0, X2 = 120, Y2 = 60, Stroke = Colors.Gray, StrokeThickness = 2 };
```

A `Polygon` connects its `Points` and closes the shape. This one is a triangle:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Polygon { Points = [new(40, 0), new(80, 70), new(0, 70)], Fill = Colors.Orange };
```

A `Polyline` also connects its points, but it doesn't connect the last point to the first one:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Polyline
{
    Points = [new(0, 40), new(30, 10), new(60, 30), new(90, 0)],
    Stroke = Colors.SeaGreen,
    StrokeThickness = 3
};
```

The points are positions from the top left corner of the shape. To stretch a drawing to the size of the shape, set `Aspect`:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Polygon
{
    Points = [new(40, 0), new(80, 70), new(0, 70)],
    Fill = Colors.Orange,
    Aspect = Stretch.Uniform
}
.Size(200, 160);
```

`Uniform` keeps the proportions, `Fill` doesn't, and `UniformToFill` keeps them and cuts off what doesn't fit. `None` doesn't stretch.

## Paths

A `Path` draws curves and other forms. Its `Data` is a geometry. You can write it in [path markup syntax](/dotnet/maui/user-interface/controls/shapes/path-markup-syntax):

```csharp
using Microsoft.Maui.Controls.Shapes;
using Path = Microsoft.Maui.Controls.Shapes.Path;

new Path
{
    Data = (Geometry?)new PathGeometryConverter()
        .ConvertFromInvariantString("M 0,60 C 30,0 70,0 100,60 Z"),
    Fill = Colors.MediumPurple
};
```

The second `using` line says which `Path` you mean, because `System.IO` has a `Path` too.

## Bindings

`Bind` connects a property of the shape to a property of the view model. The shape changes when the view model raises `PropertyChanged`:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Ellipse()
    .Size(12)
    .Bind(
        Ellipse.FillProperty,
        static (ContactViewModel vm) => vm.IsOnline,
        convert: static (bool isOnline) => isOnline ? Colors.SeaGreen : Colors.Gray);
```

In this sample and the next ones, `ContactViewModel` stands for your own view model. It must be the shape's binding context: set it as the `BindingContext` of the page, as in the first sample.

The lambda must name a property, such as `vm.IsOnline` or `vm.Contact.IsOnline`. Logic, such as `!vm.IsBusy`, compiles but throws an `InvalidOperationException`. To change the value, add `convert`.

To draw new data in a `Polygon` or a `Polyline`, bind `PointsProperty` to a `PointCollection`, as in the first sample.

For more, see [Bindings](../bindings.md).

## Commands

A shape has no `Command`, and `BindCommand` throws an `ArgumentException` on it. To run a command when the user taps the shape, use `BindTapGesture`:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Ellipse { Fill = Colors.Tomato }
    .Size(44)
    .SemanticDescription("Tomato red")
    .BindTapGesture(static (ContactViewModel vm) => vm.ChooseColorCommand);
```

To run your own code without a command, use `TapGesture(HandleColorTapped)`. `HandleColorTapped` is a method without parameters.

For more, see [Gestures](../gestures.md).

## Stroke

`Stroke` is the brush of the outline, and `StrokeThickness` is its width, 1 by default:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Ellipse { Stroke = Colors.SeaGreen, StrokeThickness = 4 }
    .Size(80);
```

For a dashed outline, set `StrokeDashArray`. The numbers are the lengths of the dashes and the gaps, as multiples of `StrokeThickness`. Here, a dash is 8 long and a gap is 4:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Rectangle { Stroke = Colors.Gray, StrokeThickness = 2, StrokeDashArray = [4, 2] }
    .Size(160, 80);
```

Give at least two numbers. With one number, the app currently crashes on Android ([dotnet/maui#42459](https://github.com/dotnet/maui/issues/42459)).

`StrokeLineCap` sets the look of the ends of a line, and `StrokeLineJoin` the look of its corners:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Polyline
{
    Points = [new(10, 50), new(50, 10), new(90, 50)],
    Stroke = Colors.Gray,
    StrokeThickness = 10,
    StrokeLineCap = PenLineCap.Round,
    StrokeLineJoin = PenLineJoin.Round
};
```

## Colors

`Fill` and `Stroke` take a color or a brush, for example a gradient:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Rectangle
{
    Fill = new LinearGradientBrush(
        [new GradientStop(Colors.Purple, 0), new GradientStop(Colors.DeepPink, 1)],
        new Point(0, 0),
        new Point(1, 0))
}
.Size(200, 12);
```

Set the color of a shape with `Fill`, not with `BackgroundColor`. When a shape has a `Fill`, `BackgroundColor` paints the rectangle behind it. A `Line` has no inside, so it shows only its `Stroke`. `Opacity(0.5)` makes the shape half transparent. For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
using Microsoft.Maui.Controls.Shapes;

new Ellipse { Fill = Colors.SeaGreen }
    .Size(48, 48)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

## Position

A shape gets the space that its layout gives it. To place it in that space, position it:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Ellipse { Fill = Colors.SeaGreen }
    .Size(48)
    .End()
    .Bottom();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Ellipse { Fill = Colors.SeaGreen }
    .Size(48)
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. The shape changes when the theme changes:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Rectangle()
    .Size(120, 80)
    .AppThemeBinding(Rectangle.FillProperty, Colors.Gainsboro, Colors.DarkSlateGray);
```

`BackgroundColor` and `Background` also take a `light` and a `dark` value, such as `BackgroundColor(light: Colors.White, dark: Colors.Black)`. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<Ellipse>` holds property values that several ellipses share. Use the type of your shape:

```csharp
using Microsoft.Maui.Controls.Shapes;

static class ShapeStyles
{
    public static Style<Ellipse> Dot { get; } = new Style<Ellipse>(
            (Ellipse.WidthRequestProperty, 12.0),
            (Ellipse.HeightRequestProperty, 12.0))
        .AddAppThemeBinding(Ellipse.FillProperty, Colors.SeaGreen, Colors.LightGreen);
}
```

```csharp
using Microsoft.Maui.Controls.Shapes;

new Ellipse()
    .Style(ShapeStyles.Dot);
```

Give each value the type of its property. A value of another type can be ignored without an error.

To use the style for every ellipse of the app, add it in the constructor of your `App` class, after `InitializeComponent()`:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(ShapeStyles.Dot);
    }

    // Keep the rest of your App class.
}
```

For more, see [Styles](../styles.md).

## Disable or hide

`IsVisible(false)` hides the shape. To show it only when the view model has something to show, bind `IsVisible`:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Ellipse { Fill = Colors.Red }
    .Size(12)
    .Bind(Ellipse.IsVisibleProperty, static (ContactViewModel vm) => vm.HasNewMessage);
```

## Accessibility and UI tests

A screen reader can't tell what a shape means. When the shape means something, say it in a text near it, or add a description:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Ellipse { Fill = Colors.SeaGreen }
    .Size(12)
    .SemanticDescription("Online")
    .AutomationId("OnlineMarker");
```

When the shape is only decoration, hide it from screen readers with `HideFromScreenReader()`.

`AutomationId` is the name that UI tests use to find the shape. For more, see [Accessibility](../accessibility.md).

## Properties

Every shape has these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsVisible`, are in the sections above.

| `Shape` property | Type | In C# Markup |
| ---------------- | ---- | ------------ |
| `Aspect` | `Stretch` | `new Polygon { Aspect = Stretch.Uniform }` |
| `Fill` | `Brush` | `new Ellipse { Fill = Colors.SeaGreen }` |
| `Stroke` | `Brush` | `new Ellipse { Stroke = Colors.Gray }` |
| `StrokeDashArray` | `DoubleCollection` | `new Rectangle { StrokeDashArray = [4, 2] }` |
| `StrokeDashOffset` | `double` | `new Rectangle { StrokeDashOffset = 1 }` |
| `StrokeLineCap` | `PenLineCap` | `new Line { StrokeLineCap = PenLineCap.Round }` |
| `StrokeLineJoin` | `PenLineJoin` | `new Polyline { StrokeLineJoin = PenLineJoin.Round }` |
| `StrokeMiterLimit` | `double` | `new Polyline { StrokeMiterLimit = 4 }` |
| `StrokeThickness` | `double` | `new Ellipse { StrokeThickness = 2 }` |

The `Aspect` method is for images. On a shape, set `Aspect` in the braces. `Rectangle`, `RoundRectangle` and `Ellipse` use `Stretch.Fill` unless you change it, the other shapes `Stretch.None`.

Some shapes have their own properties. `Ellipse` has none.

| Shape | Property | Type | In C# Markup |
| ----- | -------- | ---- | ------------ |
| `Line` | `X1`, `Y1`, `X2`, `Y2` | `double` | `new Line { X1 = 0, Y1 = 0, X2 = 100, Y2 = 0 }` |
| `Path` | `Data` | `Geometry` | `new Path { Data = new EllipseGeometry(new Point(20, 20), 20, 20) }` |
| `Path` | `RenderTransform` | `Transform` | `new Path { RenderTransform = new RotateTransform { Angle = 45 } }` |
| `Polygon`, `Polyline` | `FillRule` | `FillRule` | `new Polygon { FillRule = FillRule.Nonzero }` |
| `Polygon`, `Polyline` | `Points` | `PointCollection` | `new Polygon { Points = [new(0, 0), new(40, 40)] }` |
| `Rectangle` | `RadiusX`, `RadiusY` | `double` | `new Rectangle { RadiusX = 8, RadiusY = 8 }` |
| `RoundRectangle` | `CornerRadius` | `CornerRadius` | `new RoundRectangle { CornerRadius = 8 }` |

## Examples

The sample application doesn't use a shape. You can find pages built with C# Markup in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/tree/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [Shapes in .NET MAUI](/dotnet/maui/user-interface/controls/shapes/)
- [Border in C# Markup](border.md)
- [BoxView in C# Markup](boxview.md)
- [GraphicsView in C# Markup](graphicsview.md)
