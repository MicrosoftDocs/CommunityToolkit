---
title: Shapes in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Draw .NET MAUI rectangles, ellipses, lines, polygons and paths in C# Markup, set their fill, stroke and geometry, turn them, bind them and react to taps.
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
                new Polyline()
                    .Stroke(Colors.SeaGreen)
                    .StrokeThickness(4)
                    .Size(300, 100)
                    .Start()
                    .Bind(Polyline.PointsProperty, static (ActivityViewModel vm) => vm.Steps),
                new Line().X2(300).Stroke(Colors.Gray).StrokeThickness(1),
                new HorizontalStackLayout()
                    .Spacing(8)
                    .Children(
                        new Ellipse().Fill(Colors.SeaGreen).Size(12).CenterVertical(),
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

Each method returns the shape, so you can chain them. Properties without a method go in the braces. [Properties](#properties) lists the methods of the shapes.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Rectangles and ellipses

A `Rectangle`, a `RoundRectangle` and an `Ellipse` fill the size that you give them. `Fill` paints the inside:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Rectangle()
    .Fill(Colors.CornflowerBlue)
    .Size(120, 80);
```

`Fill(brush)` paints the shape. `Fill()` without a value is another method: it makes the shape fill its space in a layout.

`RadiusX` rounds the corners of a `Rectangle`. The corners are always circular: when you set `RadiusX` and `RadiusY`, the larger value is used for both.

```csharp
using Microsoft.Maui.Controls.Shapes;

new Rectangle()
    .RadiusX(8)
    .Fill(Colors.CornflowerBlue)
    .Size(120, 80);
```

`CornerRadius` rounds the corners of a `RoundRectangle`. One number rounds all four:

```csharp
using Microsoft.Maui.Controls.Shapes;

new RoundRectangle()
    .CornerRadius(20)
    .Fill(Colors.CornflowerBlue)
    .Size(120, 40);
```

To give each corner its own radius, pass four numbers. They are the top left, top right, bottom left and bottom right corners:

```csharp
using Microsoft.Maui.Controls.Shapes;

new RoundRectangle()
    .CornerRadius(16, 16, 0, 0)
    .Fill(Colors.CornflowerBlue)
    .Size(120, 80);
```

An `Ellipse` with the same width and height is a circle:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Ellipse()
    .Fill(Colors.SeaGreen)
    .Size(48);
```

## Lines and polygons

A `Line` goes from the point `X1`, `Y1` to the point `X2`, `Y2`. Set a `Stroke`, or the line doesn't show:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Line()
    .X1(0)
    .Y1(0)
    .X2(120)
    .Y2(60)
    .Stroke(Colors.Gray)
    .StrokeThickness(2);
```

A `Polygon` connects its `Points` and closes the shape. This one is a triangle:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Polygon()
    .Points(new Point(40, 0), new Point(80, 70), new Point(0, 70))
    .Fill(Colors.Orange);
```

A `Polyline` also connects its points, but it doesn't connect the last point to the first one:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Polyline()
    .Points(new Point(0, 40), new Point(30, 10), new Point(60, 30), new Point(90, 0))
    .Stroke(Colors.SeaGreen)
    .StrokeThickness(3);
```

To make the points from your data, spread a list into `Points`:

```csharp
using Microsoft.Maui.Controls.Shapes;

int[] visitors = [12, 18, 15, 24, 32];

new Polyline()
    .Points([.. visitors.Select((count, day) => new Point(day * 40, 40 - count))])
    .Stroke(Colors.SeaGreen)
    .StrokeThickness(3);
```

`FillRule` sets which areas of a `Polygon` or a `Polyline` are filled where its lines cross: `FillRule.EvenOdd`, the default, or `FillRule.Nonzero`.

The points are positions from the top left corner of the shape. To stretch a drawing to the size of the shape, use `Aspect`:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Polygon()
    .Points(new Point(40, 0), new Point(80, 70), new Point(0, 70))
    .Fill(Colors.Orange)
    .Aspect(Stretch.Uniform)
    .Size(200, 160);
```

`Stretch.Uniform` keeps the proportions, `Stretch.Fill` doesn't, and `Stretch.UniformToFill` keeps them and cuts off what doesn't fit. `Stretch.None` doesn't stretch.

## Paths

A `Path` draws curves and other forms. `Data` takes [path markup syntax](/dotnet/maui/user-interface/controls/shapes/path-markup-syntax) as text:

```csharp
using Microsoft.Maui.Controls.Shapes;
using Path = Microsoft.Maui.Controls.Shapes.Path;

new Path()
    .Data("M 0,60 C 30,0 70,0 100,60 Z")
    .Fill(Colors.MediumPurple);
```

The second `using` line says which `Path` you mean, because `System.IO` has a `Path` too.

Numbers in path text always have a decimal point. Don't build the text from numbers: `$"L{x},{y}"` writes a decimal comma in some languages. Use a [geometry](#geometries) for that. Text that isn't valid throws a `FormatException`, and .NET MAUI ignores the fill rule (`F0` or `F1`) at its start.

### Geometries

`Data` also takes a geometry. `Geometries.Circle` makes a circle from its center and radius, and `Geometries.Group` combines several geometries:

```csharp
using Microsoft.Maui.Controls.Shapes;
using Path = Microsoft.Maui.Controls.Shapes.Path;

new Path()
    .Data(Geometries.Group(
        FillRule.Nonzero,
        Geometries.Circle(new Point(20, 20), 20),
        Geometries.Circle(new Point(40, 20), 20)))
    .Fill(Colors.SeaGreen);
```

`FillRule.Nonzero` fills the area where the two circles overlap. Without a fill rule, that area stays empty.

To build a form from lines and arcs, use `Geometries.Figure`. It takes the start point and the segments. `PathSegments.Arc` makes an arc from its end point and its two radii. The arc runs counterclockwise unless you pass `SweepDirection.Clockwise`. `IsClosed(true)` connects the end to the start. This path is a slice of a pie chart:

```csharp
using Microsoft.Maui.Controls.Shapes;
using Path = Microsoft.Maui.Controls.Shapes.Path;

new Path()
    .Data(new PathGeometry
    {
        Figures =
        {
            Geometries.Figure(
                    new Point(50, 50),
                    new LineSegment(new Point(100, 50)),
                    PathSegments.Arc(
                        new Point(50, 100),
                        new Size(50, 50),
                        SweepDirection.Clockwise))
                .IsClosed(true)
        }
    })
    .Fill(Colors.Orange);
```

For a slice that is larger than half the circle, also pass `isLargeArc: true` to `PathSegments.Arc`.

`Geometries.Path` makes a geometry from path text. You can use a geometry to [clip](../appearance.md#clip) a view too.

### Transforms

`RenderTransform` turns, scales, moves or skews what a `Path` draws. It doesn't change the size of the view, and what the path draws outside the view is cut off. So give the path a size that the result fits in.

A `CompositeTransform` does several of these at once. Its methods are `Rotation`, `ScaleX`, `ScaleY`, `SkewX`, `SkewY`, `TranslateX`, `TranslateY`, `CenterX` and `CenterY`:

```csharp
using Microsoft.Maui.Controls.Shapes;
using Path = Microsoft.Maui.Controls.Shapes.Path;

new Path()
    .Data("M0,0 L40,0 L40,20 Z")
    .Fill(Colors.Tomato)
    .Size(100, 90)
    .RenderTransform(new CompositeTransform().ScaleX(2).ScaleY(2).Rotation(45).TranslateX(30));
```

`Transforms.Group` combines transforms, and applies them in the order that you give them. `Transforms.Matrix` makes a transform from a `Matrix` or its six numbers:

```csharp
using Microsoft.Maui.Controls.Shapes;
using Path = Microsoft.Maui.Controls.Shapes.Path;

new Path()
    .Data("M0,0 L40,0 L40,20 Z")
    .Fill(Colors.Tomato)
    .Size(90, 40)
    .RenderTransform(Transforms.Group(
        new ScaleTransform(2, 2),
        Transforms.Matrix(1, 0, 0, 1, 10, 0)));
```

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

new Ellipse()
    .Fill(Colors.Tomato)
    .Size(44)
    .SemanticDescription("Tomato red")
    .BindTapGesture(static (ContactViewModel vm) => vm.ChooseColorCommand);
```

To run your own code without a command, use `TapGesture(HandleColorTapped)`. `HandleColorTapped` is a method without parameters.

For more, see [Gestures](../gestures.md).

## Stroke

`Stroke` sets the brush of the outline, and `StrokeThickness` its width, 1 by default:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Ellipse()
    .Stroke(Colors.SeaGreen)
    .StrokeThickness(4)
    .Size(80);
```

For a dashed outline, use `StrokeDashArray`. The numbers are the lengths of the dashes and the gaps, as multiples of the stroke thickness. With a thickness of 2, a dash here is 8 long and a gap is 4:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Rectangle()
    .Stroke(Colors.Gray)
    .StrokeThickness(2)
    .StrokeDashArray(4, 2)
    .Size(160, 80);
```

An odd number of lengths is used twice: `StrokeDashArray(4)` means a dash of 4 and a gap of 4. To pass a list, write `StrokeDashArray([.. lengths])`. A `DoubleCollection` isn't changed, so give it an even number of lengths: with only one, the app currently crashes on Android ([dotnet/maui#42459](https://github.com/dotnet/maui/issues/42459)).

`StrokeDashOffset` moves the start of the dashes.

`StrokeLineCap` sets the look of the ends of a line, and `StrokeLineJoin` and `StrokeMiterLimit` the look of its corners:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Polyline()
    .Points(new Point(10, 50), new Point(50, 10), new Point(90, 50))
    .Stroke(Colors.Gray)
    .StrokeThickness(10)
    .StrokeLineCap(PenLineCap.Round)
    .StrokeLineJoin(PenLineJoin.Round);
```

## Colors

`Fill` and `Stroke` take a color or a brush, for example a gradient:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Rectangle()
    .Fill(Gradients.Horizontal(Colors.Purple, Colors.DeepPink))
    .Size(200, 12);
```

On Windows, `Stroke` shows only the first color of a gradient. For other gradients, see [Brushes and gradients](../brushes.md).

Set the color of a shape with `Fill`, not with `BackgroundColor`. When a shape has a `Fill`, `BackgroundColor` paints the rectangle behind it. A `Line` has no inside, so it shows only its `Stroke`. `Opacity(0.5)` makes the shape half transparent. For more, see [Colors, visibility and transforms](../appearance.md).

`Stroke(null)` draws no outline, and `Fill(null)` paints no inside. While `Fill` is `null`, the `BackgroundColor` paints the shape, if it has one. For a shape without a fill, don't set a `BackgroundColor`.

To paint only under a condition, choose between a brush and `null`:

```csharp
using Microsoft.Maui.Controls.Shapes;

bool isOnline = true;

new Ellipse()
    .Fill(isOnline ? Brush.SeaGreen : null)
    .Stroke(Colors.Gray)
    .Size(12);
```

Don't use a color there: a `Color` that is `null` paints the inside white and the outline black. For more, see [Paint only under a condition](../brushes.md#paint-only-under-a-condition).

## Size and margin

```csharp
using Microsoft.Maui.Controls.Shapes;

new Ellipse()
    .Fill(Colors.SeaGreen)
    .Size(48, 48)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

## Position

A shape gets the space that its layout gives it. To place it in that space, position it:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Ellipse()
    .Fill(Colors.SeaGreen)
    .Size(48)
    .End()
    .Bottom();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Ellipse()
    .Fill(Colors.SeaGreen)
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

new Ellipse()
    .Fill(Colors.Red)
    .Size(12)
    .Bind(Ellipse.IsVisibleProperty, static (ContactViewModel vm) => vm.HasNewMessage);
```

## Accessibility and UI tests

A screen reader can't tell what a shape means. When the shape means something, say it in a text near it, or add a description:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Ellipse()
    .Fill(Colors.SeaGreen)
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
| `Aspect` | `Stretch` | `Aspect(Stretch.Uniform)` |
| `Fill` | `Brush` | `Fill(Colors.SeaGreen)` |
| `Stroke` | `Brush` | `Stroke(Colors.Gray)` |
| `StrokeDashArray` | `DoubleCollection` | `StrokeDashArray(4, 2)` |
| `StrokeDashOffset` | `double` | `StrokeDashOffset(1)` |
| `StrokeLineCap` | `PenLineCap` | `StrokeLineCap(PenLineCap.Round)` |
| `StrokeLineJoin` | `PenLineJoin` | `StrokeLineJoin(PenLineJoin.Round)` |
| `StrokeMiterLimit` | `double` | `StrokeMiterLimit(4)` |
| `StrokeThickness` | `double` | `StrokeThickness(2)` |

`Rectangle`, `RoundRectangle` and `Ellipse` use `Stretch.Fill` unless you change it, the other shapes `Stretch.None`.

Some shapes have their own properties. `Ellipse` has none.

| Shape | Property | Type | In C# Markup |
| ----- | -------- | ---- | ------------ |
| `Line` | `X1`, `Y1`, `X2`, `Y2` | `double` | `new Line().X1(0).Y1(0).X2(100).Y2(0)` |
| `Path` | `Data` | `Geometry` | `new Path().Data("M0,0 L10,5 L0,10 Z")` |
| `Path` | `RenderTransform` | `Transform` | `new Path().RenderTransform(new RotateTransform(45))` |
| `Polygon`, `Polyline` | `FillRule` | `FillRule` | `new Polygon().FillRule(FillRule.Nonzero)` |
| `Polygon`, `Polyline` | `Points` | `PointCollection` | `new Polygon().Points(new Point(0, 0), new Point(40, 40))` |
| `Rectangle` | `RadiusX`, `RadiusY` | `double` | `new Rectangle().RadiusX(8).RadiusY(8)` |
| `RoundRectangle` | `CornerRadius` | `CornerRadius` | `new RoundRectangle().CornerRadius(8)` |

## Examples

You can find a `Path` and a `Polyline` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/ShapesPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [Shapes in .NET MAUI](/dotnet/maui/user-interface/controls/shapes/)
- [Border in C# Markup](border.md)
- [BoxView in C# Markup](boxview.md)
- [Brushes and gradients](../brushes.md)
- [GraphicsView in C# Markup](graphicsview.md)
