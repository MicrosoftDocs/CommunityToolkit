---
title: GraphicsView in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Draw your own graphics with a .NET MAUI GraphicsView in C# Markup, redraw them when a value changes, react to touch and set the view's size and position.
ms.date: 12/25/2026
---

# GraphicsView in C# Markup

The following page draws a progress ring that follows a slider:

```csharp
using CommunityToolkit.Maui.Markup;

class GoalPage : ContentPage
{
    public GoalPage(GoalViewModel viewModel)
    {
        BindingContext = viewModel;
        RingDrawable ring = new();
        GraphicsView ringView = new GraphicsView().Drawable(ring).Size(180).CenterHorizontal();
        Slider slider = new Slider()
            .OnValueChanged(e =>
            {
                ring.Progress = (float)e.NewValue;
                ringView.Invalidate();
            })
            .BindTwoWay(Slider.ValueProperty, static (GoalViewModel vm) => vm.Progress);

        Content = new VerticalStackLayout()
            .Spacing(24)
            .Padding(24)
            .Children(
                ringView, slider);
    }
}

class RingDrawable : IDrawable
{
    public float Progress { get; set; }

    public void Draw(ICanvas canvas, RectF dirtyRect)
    {
        RectF ring = new(10, 10, dirtyRect.Width - 20, dirtyRect.Height - 20);
        canvas.StrokeSize = 16;
        canvas.StrokeColor = Colors.Gray;
        canvas.DrawEllipse(ring);
        canvas.StrokeColor = Colors.SeaGreen;
        if (Progress > 0)
            canvas.DrawArc(ring, 90, 90 - (Progress * 359.9f), true, false);
    }
}

class GoalViewModel
{
    public double Progress { get; set; } = 0.65;
}
```

![A gray ring, about two thirds of it covered in green, above a slider](../../images/markup/graphicsview-ring.png)

Each method returns the [`GraphicsView`](xref:Microsoft.Maui.Controls.GraphicsView), so you can chain them. Properties without a method go in the braces after `new GraphicsView`. [Properties](#properties) lists the view's own property.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Drawing

A `GraphicsView` shows what its `Drawable` draws. The `Drawable` method takes a lambda that draws. It gets a canvas and the area to draw in:

```csharp
new GraphicsView()
    .Drawable((canvas, dirtyRect) =>
    {
        canvas.FillColor = Colors.MediumPurple;
        canvas.FillRoundedRectangle(dirtyRect, 16);
    })
    .Size(120);
```

For a drawing that you use more than once, or that holds its own values, write a class that implements `IDrawable`, and pass an object of it:

```csharp
class LogoDrawable : IDrawable
{
    public void Draw(ICanvas canvas, RectF dirtyRect)
    {
        canvas.FillColor = Colors.MediumPurple;
        canvas.FillRoundedRectangle(dirtyRect, 16);
    }
}
```

```csharp
new GraphicsView()
    .Drawable(new LogoDrawable())
    .Size(120);
```

The `Draw...` methods draw an outline with `StrokeColor` and `StrokeSize`. The `Fill...` methods paint the inside with `FillColor`:

| On the canvas | Draws |
| ------------- | ----- |
| `canvas.DrawLine(0, 0, 100, 50)` | A line between two points |
| `canvas.DrawRectangle(dirtyRect)`, `canvas.FillRectangle(dirtyRect)` | A rectangle |
| `canvas.DrawRoundedRectangle(dirtyRect, 8)`, `canvas.FillRoundedRectangle(dirtyRect, 8)` | A rectangle with rounded corners |
| `canvas.DrawCircle(dirtyRect.Center, 20)`, `canvas.FillCircle(dirtyRect.Center, 20)` | A circle around a point, with a radius |
| `canvas.DrawEllipse(dirtyRect)`, `canvas.FillEllipse(dirtyRect)` | An ellipse |
| `canvas.DrawArc(dirtyRect, 90, 0, true, false)` | A part of an ellipse. The angles are in degrees: 0 is right, 90 is the top. |
| `canvas.DrawPath(path)`, `canvas.FillPath(path)` | Any form that you describe in a `PathF` |
| `canvas.DrawString("65 %", dirtyRect, HorizontalAlignment.Center, VerticalAlignment.Center)` | A text, with `FontColor` and `FontSize` |

For more, see [Draw graphical objects](/dotnet/maui/user-interface/graphics/draw). For standard forms, such as a circle or a line, you don't need a drawable: use [shapes](shapes.md).

### Redraw when a value changes

The view doesn't know when a value that your drawing uses changes. A lambda runs again only when the view draws again, so change the value and then call `Invalidate`.

`Assign` keeps the view in a variable while you build the page, so an event handler can use it. This page draws a bar that grows with every click:

```csharp
class UploadPage : ContentPage
{
    float progress = 0.2f;

    public UploadPage()
    {
        Content = new VerticalStackLayout()
            .Spacing(16)
            .Padding(24)
            .Children(
                new GraphicsView()
                    .Height(16)
                    .Drawable((canvas, dirtyRect) =>
                    {
                        canvas.FillColor = Colors.SeaGreen;
                        canvas.FillRectangle(0, 0, dirtyRect.Width * progress, dirtyRect.Height);
                    })
                    .Assign(out GraphicsView progressBar),
                new Button()
                    .Text("Upload the next photo")
                    .OnClicked(() =>
                    {
                        progress = Math.Min(progress + 0.2f, 1);
                        progressBar.Invalidate();
                    }));
    }
}
```

## Bindings

`Bind` connects `Drawable` to a property of the view model. The view draws the new drawable when the view model raises `PropertyChanged`:

```csharp
new GraphicsView()
    .Size(300, 150)
    .Bind(GraphicsView.DrawableProperty, static (SalesViewModel vm) => vm.Chart);
```

In this sample and the next ones, `SalesViewModel` stands for your own view model. It must be the view's binding context: set it as the `BindingContext` of the page, as in the first sample.

The lambda must name a property, such as `vm.Chart` or `vm.Report.Chart`. Logic, such as `!vm.IsBusy`, compiles but throws an `InvalidOperationException`.

To draw a value of the view model, make a drawable from it with `convert`. The view draws again each time the value changes. This sample uses the `RingDrawable` of the first sample:

```csharp
new GraphicsView()
    .Size(180)
    .Bind(
        GraphicsView.DrawableProperty,
        static (SalesViewModel vm) => vm.GoalReached,
        convert: static (double reached) => new RingDrawable { Progress = (float)reached });
```

For more, see [Bindings](../bindings.md).

## Commands

A `GraphicsView` has no `Command`, and `BindCommand` throws an `ArgumentException` on it. Run a command of the view model in an event handler:

```csharp
class ChartPage : ContentPage
{
    public ChartPage(SalesViewModel viewModel)
    {
        Content = new GraphicsView()
            .Drawable(viewModel.Chart)
            .Size(300, 150)
            .OnEndInteraction(() => viewModel.OpenCommand.Execute(null));
    }
}
```

For more, see [Commands](../commands.md).

## Events

A `GraphicsView` tells you where the user touches it:

| Event | Raised when |
| ----- | ----------- |
| `StartInteraction` | A finger or the mouse button goes down on the view |
| `DragInteraction` | The finger or the mouse moves while it's down |
| `EndInteraction` | The finger or the mouse button goes up again |
| `CancelInteraction` | Something else takes over the touch, for example because the user scrolls the page |
| `StartHoverInteraction`, `MoveHoverInteraction`, `EndHoverInteraction` | A pointer enters, moves over and leaves the view |

Each event has a method with `On` in front of its name, which adds a handler and returns the view. This page draws a dot where the user touches:

```csharp
class TouchPage : ContentPage
{
    readonly DotDrawable dot = new();

    public TouchPage()
    {
        Content = new GraphicsView()
            .Drawable(dot)
            .OnStartInteraction((view, e) =>
            {
                dot.Position = e.Touches[0];
                view.Invalidate();
            });
    }
}

class DotDrawable : IDrawable
{
    public PointF? Position { get; set; }

    public void Draw(ICanvas canvas, RectF dirtyRect)
    {
        if (Position is PointF position)
        {
            canvas.FillColor = Colors.Tomato;
            canvas.FillCircle(position, 20);
        }
    }
}
```

For more, see [Events](../events.md).

## Colors

The drawable sets the colors of the drawing. `BackgroundColor` sets the color behind it:

```csharp
new GraphicsView()
    .Drawable(new LogoDrawable())
    .BackgroundColor(Colors.Gainsboro)
    .Size(120);
```

`Opacity(0.5)` makes the whole view half transparent. For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

Give the view a size, so that the drawing has room:

```csharp
new GraphicsView()
    .Drawable(new LogoDrawable())
    .Size(120, 80)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

## Position

A view fills the space that its layout gives it, unless you position it:

```csharp
new GraphicsView()
    .Drawable(new LogoDrawable())
    .Size(64)
    .End()
    .Bottom();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new GraphicsView()
    .Drawable(new LogoDrawable())
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

For different colors in each theme, use two drawables. `AppThemeBinding` sets one for the light theme and one for the dark theme:

```csharp
new GraphicsView()
    .Size(120)
    .AppThemeBinding(GraphicsView.DrawableProperty,
        (IDrawable)new BarDrawable(Colors.Black),
        new BarDrawable(Colors.White));
```

```csharp
class BarDrawable(Color color) : IDrawable
{
    public void Draw(ICanvas canvas, RectF dirtyRect)
    {
        canvas.FillColor = color;
        canvas.FillRectangle(0, 0, dirtyRect.Width, 8);
    }
}
```

`BackgroundColor` and `Background` also take a `light` and a `dark` value, such as `BackgroundColor(light: Colors.White, dark: Colors.Black)`. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<GraphicsView>` holds property values that several views share:

```csharp
static class GraphicsViewStyles
{
    public static Style<GraphicsView> Chart { get; } = new(
        (GraphicsView.HeightRequestProperty, 150.0),
        (GraphicsView.MarginProperty, new Thickness(16)));
}
```

```csharp
new GraphicsView()
    .Drawable(new LogoDrawable())
    .Style(GraphicsViewStyles.Chart);
```

Give each value the type of its property. A value of another type can be ignored without an error.

To use the style for every `GraphicsView` of the app, add it in the constructor of your `App` class, after `InitializeComponent()`:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(GraphicsViewStyles.Chart);
    }

    // Keep the rest of your App class.
}
```

For more, see [Styles](../styles.md).

## Disable or hide

`IsEnabled(false)` stops the touch events of the view.

`IsVisible(false)` hides the view. To show it only when the view model has something to show, bind `IsVisible`:

```csharp
new GraphicsView()
    .Size(300, 150)
    .Bind(GraphicsView.DrawableProperty, static (SalesViewModel vm) => vm.Chart)
    .Bind(GraphicsView.IsVisibleProperty, static (SalesViewModel vm) => vm.HasSales);
```

## Accessibility and UI tests

A screen reader can't read a drawing. Say what it shows in a description, and keep the description up to date:

```csharp
new GraphicsView()
    .Size(300, 150)
    .Bind(GraphicsView.DrawableProperty, static (SalesViewModel vm) => vm.Chart)
    .Bind(SemanticProperties.DescriptionProperty, static (SalesViewModel vm) => vm.Summary)
    .AutomationId("SalesChart");
```

`AutomationId` is the name that UI tests use to find the view. For more, see [Accessibility](../accessibility.md).

## Properties

`GraphicsView` itself declares this property. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsVisible`, are in the sections above.

| `GraphicsView` property | Type | In C# Markup |
| ----------------------- | ---- | ------------ |
| `Drawable` | `IDrawable` | `Drawable(new LogoDrawable())`, `Drawable((canvas, dirtyRect) => canvas.DrawEllipse(dirtyRect))` |

## Examples

You can find a `GraphicsView` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/ShapesPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [GraphicsView in .NET MAUI](/dotnet/maui/user-interface/controls/graphicsview)
- [Shapes in C# Markup](shapes.md)
