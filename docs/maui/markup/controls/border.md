---
title: Border in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Draw a .NET MAUI Border in C# Markup around any view, round its corners, set its line and background, bind it to a view model and react to taps.
ms.date: 12/25/2026
---

# Border in C# Markup

The following page shows the next delivery as a card with rounded corners:

```csharp
using CommunityToolkit.Maui.Markup;

class OrderPage : ContentPage
{
    public OrderPage(OrderViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new Border()
            .RoundRectangle(12)
            .Stroke(Colors.Gray)
            .StrokeThickness(2)
            .Padding(16, 12)
            .Margin(16)
            .CenterVertical()
            .Content(new VerticalStackLayout()
                .Spacing(4)
                .Children(
                    new Label()
                        .FontSize(18)
                        .Bold()
                        .Bind(Label.TextProperty, static (OrderViewModel vm) => vm.Title),
                    new Label()
                        .Bind(Label.TextProperty, static (OrderViewModel vm) => vm.Delivery)));
    }
}

class OrderViewModel
{
    public string Title { get; } = "Coffee beans, 1 kg";
    public string Delivery { get; } = "Arrives Tuesday, December 29";
}
```

![A card with a gray line and rounded corners around a bold product name and a delivery date](../../images/markup/border-card.png)

Each method returns the [`Border`](xref:Microsoft.Maui.Controls.Border), so you can chain them. Properties without a method, such as `Shadow`, go in the braces after `new Border`. [Properties](#properties) lists the methods of the border.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Content

A `Border` holds one view, which the `Content` method sets. To put a border around several views, use a layout as the content:

```csharp
new Border()
    .Stroke(Colors.Gray)
    .Padding(12, 8)
    .Content(new HorizontalStackLayout()
        .Spacing(8)
        .Children(
            new Image().Source("heart.png").Size(24),
            new Label().Text("Favorite").CenterVertical()));
```

A `Border` also cuts its content to its shape. A picture in a border with rounded corners gets rounded corners.

## Bindings

`Bind` connects a property of the border to a property of the view model. The border changes when the view model raises `PropertyChanged`. This border is red when a payment is late:

```csharp
new Border()
    .StrokeThickness(2)
    .Bind(
        Border.StrokeProperty,
        static (InvoiceViewModel vm) => vm.IsLate,
        convert: static (bool isLate) => isLate ? Colors.Red : Colors.Gray);
```

In this sample and the next ones, `InvoiceViewModel` stands for your own view model. It must be the border's binding context: set it as the `BindingContext` of the page, as in the first sample. The views in the border get the same binding context.

The lambda must name a property, such as `vm.IsLate` or `vm.Invoice.IsLate`. Logic, such as `!vm.IsPaid`, compiles but throws an `InvalidOperationException`. To change the value, add `convert`.

For more, see [Bindings](../bindings.md).

## Commands

A border has no `Command`, and `BindCommand` throws an `ArgumentException` on it. To run a command when the user taps the border, use `BindTapGesture`:

```csharp
new Border()
    .Stroke(Colors.Gray)
    .Padding(16, 12)
    .Content(new Label().Text("Invoice 1024"))
    .BindTapGesture(static (InvoiceViewModel vm) => vm.OpenCommand);
```

To run your own code without a command, use `TapGesture(HandleCardTapped)`. `HandleCardTapped` is a method without parameters.

For more, see [Gestures](../gestures.md).

## Stroke and corners

`Stroke` sets the brush of the line around the border, and `StrokeThickness` its width, 1 by default:

```csharp
new Border()
    .Stroke(Colors.DarkGreen)
    .StrokeThickness(4);
```

For no line, use `StrokeThickness(0)`. It isn't enough to leave out `Stroke`, because the *Styles.xaml* of the .NET MAUI app template gives every border a gray line. When the line depends on a condition, choose between a brush and `null`, such as `isLate ? Brush.Red : null`. With a `Color` that is `null`, the app currently crashes on Windows ([dotnet/maui#42426](https://github.com/dotnet/maui/issues/42426)).

`RoundRectangle` rounds the corners. One number rounds all four:

```csharp
new Border()
    .RoundRectangle(16)
    .Stroke(Colors.Gray);
```

To give each corner its own radius, pass four numbers. They are the top left, top right, bottom left and bottom right corners:

```csharp
new Border()
    .RoundRectangle(16, 16, 0, 0)
    .Stroke(Colors.Gray);
```

`RoundRectangle` sets the `StrokeShape` of the border, which is a rectangle if you don't set it. For another shape, use `StrokeShape`. For a circle, pass an `Ellipse` and give the border the same width and height:

```csharp
using Microsoft.Maui.Controls.Shapes;

new Border()
    .StrokeShape(new Ellipse())
    .Stroke(Colors.Gray)
    .StrokeThickness(2)
    .Size(96)
    .Content(new Image().Source("photo.png").Aspect(Aspect.AspectFill));
```

For a dashed line, use `StrokeDashArray`. The numbers are the lengths of the dashes and the gaps, as multiples of the stroke thickness. With a thickness of 2, a dash here is 8 long and a gap is 4:

```csharp
new Border()
    .Stroke(Colors.Gray)
    .StrokeThickness(2)
    .StrokeDashArray(4, 2)
    .Padding(24, 16)
    .Content(new Label().Text("Drop a file here"));
```

An odd number of lengths is used twice: `StrokeDashArray(4)` means a dash of 4 and a gap of 4. To pass a list, write `StrokeDashArray([.. lengths])`. A `DoubleCollection` isn't changed, so give it an even number of lengths: with only one, the line is currently solid on Android ([dotnet/maui#42459](https://github.com/dotnet/maui/issues/42459)).

`StrokeDashOffset` moves the start of the dashes. `StrokeLineCap` sets the look of the ends of each dash, and `StrokeLineJoin` and `StrokeMiterLimit` the look of the corners:

```csharp
new Border()
    .Stroke(Colors.Gray)
    .StrokeThickness(6)
    .StrokeDashArray(3, 2)
    .StrokeLineCap(PenLineCap.Round)
    .StrokeLineJoin(PenLineJoin.Round)
    .Size(160, 80);
```

## Shadow

`Shadow` has no method on the border, so set it in the braces. The [`Shadow`](xref:Microsoft.Maui.Controls.Shadow) itself has methods: `Brush`, `Offset`, `Radius` and `Opacity`. A black shadow doesn't show on a black background, so this one is gray:

```csharp
new Border { Shadow = new Shadow().Brush(Colors.Gray).Offset(0, 4).Radius(8).Opacity(0.8) }
    .RoundRectangle(12)
    .StrokeThickness(0)
    .Padding(16)
    .BackgroundColor(Colors.White)
    .Content(new Label().Text("Order 1024", Colors.Black));
```

`Offset(0, 4)` moves the shadow 4 down. `Radius` sets how far its edge is blurred. For more, see [Shadow](../appearance.md#shadow).

## Colors

`BackgroundColor` sets one color inside the border. `Background` takes a brush, for example a gradient. `Gradients.Horizontal` makes one from left to right:

```csharp
new Border()
    .Padding(16, 8)
    .Background(Gradients.Horizontal(Colors.Purple, Colors.DeepPink))
    .Content(new Label().Text("Premium", Colors.White));
```

`Stroke` takes a color or a brush, so the line can have a gradient too. For other gradients, see [Brushes and gradients](../brushes.md). `Opacity(0.5)` makes the border and its content half transparent. For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new Border()
    .Stroke(Colors.Gray)
    .Size(200, 80)
    .Padding(16, 8)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin-padding.md)]

## Position

A border fills the space that its layout gives it, unless you position it:

```csharp
new Border()
    .Stroke(Colors.Gray)
    .Padding(8, 4)
    .End()
    .Top()
    .Content(new Label().Text("New"));
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new Border()
    .Stroke(Colors.Gray)
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. The border changes when the theme changes:

```csharp
new Border()
    .Content(new Label().Text("Draft"))
    .Padding(16, 8)
    .AppThemeBinding(Border.StrokeProperty, Colors.DarkGray, Colors.LightGray)
    .AppThemeBinding(Border.BackgroundColorProperty, Colors.White, Colors.Black);
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<Border>` holds property values that several borders share:

```csharp
using Microsoft.Maui.Controls.Shapes;

static class BorderStyles
{
    public static Style<Border> Card { get; } = new Style<Border>(
            (Border.StrokeThicknessProperty, 1.0),
            (Border.StrokeShapeProperty, new RoundRectangle().CornerRadius(12)),
            (Border.PaddingProperty, new Thickness(16)))
        .AddAppThemeBinding(Border.StrokeProperty, Colors.DarkGray, Colors.LightGray);
}
```

```csharp
new Border()
    .Content(new Label().Text("Order 1024"))
    .Style(BorderStyles.Card);
```

Give each value the type of its property. A value of another type can be ignored without an error.

To use the style for every border of the app, add it in the constructor of your `App` class, after `InitializeComponent()`. It replaces the whole `Border` style in the app template's *Styles.xaml*:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(BorderStyles.Card);
    }

    // Keep the rest of your App class.
}
```

To keep its values, see [Style every control of a type](../styles.md#style-every-control-of-a-type).

For more, see [Styles](../styles.md).

## Disable or hide

`IsVisible(false)` hides the border and its content. To show it only when the view model has something to show, bind `IsVisible`:

```csharp
new Border()
    .Stroke(Colors.Red)
    .Padding(16, 8)
    .Content(new Label().Text("Your payment is late"))
    .Bind(Border.IsVisibleProperty, static (InvoiceViewModel vm) => vm.IsLate);
```

## Accessibility and UI tests

Screen readers read the text of the views in the border. They say nothing about a line or a background color, so put its meaning in a text too:

```csharp
new Border()
    .Stroke(Colors.Red)
    .Padding(16, 8)
    .AutomationId("LateInvoice")
    .Content(new Label().Text("Late: invoice 1024"));
```

`AutomationId` is the name that UI tests use to find the border. For more, see [Accessibility](../accessibility.md).

## Properties

`Border` itself declares these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsVisible`, are in the sections above.

| `Border` property | Type | In C# Markup |
| ----------------- | ---- | ------------ |
| `Content` | `View` | `Content(new Label())` |
| `Padding` | `Thickness` | `Padding(16, 8)`, `Paddings(left: 16)` |
| `SafeAreaEdges` | `SafeAreaEdges` | `SafeAreaEdges(SafeAreaEdges.All)` |
| `Stroke` | `Brush` | `Stroke(Colors.Gray)` |
| `StrokeDashArray` | `DoubleCollection` | `StrokeDashArray(4, 2)` |
| `StrokeDashOffset` | `double` | `StrokeDashOffset(1)` |
| `StrokeLineCap` | `PenLineCap` | `StrokeLineCap(PenLineCap.Round)` |
| `StrokeLineJoin` | `PenLineJoin` | `StrokeLineJoin(PenLineJoin.Round)` |
| `StrokeMiterLimit` | `double` | `StrokeMiterLimit(4)` |
| `StrokeShape` | `IShape` | `RoundRectangle(12)`, `RoundRectangle(12, 12, 0, 0)`, `StrokeShape(new Rectangle())` |
| `StrokeThickness` | `double` | `StrokeThickness(2)` |

`SafeAreaEdges` sets on which sides the content stays clear of the system bars, the notch and the keyboard.

## Examples

You can find a `Border` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/ShapesPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [Border in .NET MAUI](/dotnet/maui/user-interface/controls/border)
- [Shapes in C# Markup](shapes.md)
- [Brushes and gradients](../brushes.md)
- [BoxView in C# Markup](boxview.md)
