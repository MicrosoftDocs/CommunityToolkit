---
title: BoxView in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Draw lines, color bars and rectangles with a .NET MAUI BoxView in C# Markup, round its corners, fill it with a color or a gradient and bind it.
ms.date: 12/25/2026
---

# BoxView in C# Markup

The following page shows a calendar entry with a color bar at its side and a dividing line below it:

```csharp
using CommunityToolkit.Maui.Markup;
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

class EventPage : ContentPage
{
    public EventPage(EventViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new Grid()
            .Padding(16)
            .RowDefinitions(Auto, Auto, 1)
            .ColumnDefinitions(6, Star)
            .RowSpacing(6)
            .ColumnSpacing(12)
            .Children(
                new BoxView()
                    .CornerRadius(3)
                    .BackgroundColor(Colors.Transparent)
                    .Row(0).RowSpan(2).Column(0)
                    .Bind(BoxView.ColorProperty, static (EventViewModel vm) => vm.CategoryColor),
                new Label().Text("Design review").FontSize(18).Bold().Row(0).Column(1),
                new Label().Text("Monday, 10:00 to 11:00").Row(1).Column(1),
                new BoxView().Color(Colors.Gray).Row(2).Column(0).ColumnSpan(2));
    }
}

class EventViewModel
{
    public Color CategoryColor { get; } = Colors.MediumPurple;
}
```

![A purple bar with rounded ends beside the bold title Design review and its time, above a thin gray line](../../images/markup/boxview-event.png)

Each method returns the [`BoxView`](xref:Microsoft.Maui.Controls.BoxView), so you can chain them. Properties without a method go in the braces after `new BoxView`. [Properties](#properties) lists the methods of the box.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Lines and rectangles

A `BoxView` draws a filled rectangle. Set its color with `Color`, and its size with `Size`:

```csharp
new BoxView()
    .Color(Colors.CornflowerBlue)
    .Size(120, 80);
```

For a horizontal dividing line, set only the height. For a vertical line, set only the width:

```csharp
new BoxView()
    .Color(Colors.Gray)
    .Height(1);
```

## Bindings

`Bind` connects a property of the box to a property of the view model. The box changes when the view model raises `PropertyChanged`:

```csharp
new BoxView()
    .Bind(BoxView.ColorProperty, static (TaskViewModel vm) => vm.PriorityColor);
```

In this sample and the next ones, `TaskViewModel` stands for your own view model. It must be the box's binding context: set it as the `BindingContext` of the page, as in the first sample.

The lambda must name a property, such as `vm.PriorityColor` or `vm.Task.Color`. Logic, such as `!vm.IsDone`, compiles but throws an `InvalidOperationException`. To change the value, add `convert`:

```csharp
new BoxView()
    .Bind(
        BoxView.ColorProperty,
        static (TaskViewModel vm) => vm.IsDone,
        convert: static (bool isDone) => isDone ? Colors.SeaGreen : Colors.Orange);
```

For a bar that shows a value, such as used storage, bind the width:

```csharp
new BoxView()
    .Color(Colors.SeaGreen)
    .Height(8)
    .Start()
    .Bind(BoxView.WidthRequestProperty, static (TaskViewModel vm) => vm.BarWidth);
```

For more, see [Bindings](../bindings.md).

## Commands

A box has no `Command`, and `BindCommand` throws an `ArgumentException` on it. To run a command when the user taps the box, such as a color to choose, use `BindTapGesture`:

```csharp
new BoxView()
    .Color(Colors.Tomato)
    .Size(44)
    .SemanticDescription("Tomato red")
    .BindTapGesture(static (TaskViewModel vm) => vm.ChooseColorCommand);
```

To run your own code without a command, use `TapGesture(HandleColorTapped)`. `HandleColorTapped` is a method without parameters.

For more, see [Gestures](../gestures.md).

## Corners

`CornerRadius` rounds the corners. One number rounds all four:

```csharp
new BoxView()
    .Color(Colors.CornflowerBlue)
    .CornerRadius(16)
    .BackgroundColor(Colors.Transparent)
    .Size(120, 80);
```

The *Styles.xaml* of the .NET MAUI app template gives every `BoxView` a background color. It shows behind rounded corners, so set `BackgroundColor(Colors.Transparent)` as in the sample.

To give each corner its own radius, pass four numbers. They are the top left, top right, bottom left and bottom right corners:

```csharp
new BoxView()
    .Color(Colors.CornflowerBlue)
    .CornerRadius(16, 16, 0, 0)
    .BackgroundColor(Colors.Transparent)
    .Size(120, 80);
```

A square with a radius of half its side is a circle:

```csharp
new BoxView()
    .Color(Colors.SeaGreen)
    .CornerRadius(8)
    .BackgroundColor(Colors.Transparent)
    .Size(16);
```

`Shadow(Colors.Gray, offsetY: 4)` adds a shadow, see [Shadow](../appearance.md#shadow).

## Colors

`Color` sets the color of the box. `Fill` takes a brush, for example a gradient, and has priority over `Color`:

```csharp
new BoxView()
    .Fill(Gradients.Horizontal(Colors.Purple, Colors.DeepPink))
    .Height(8);
```

`Fill(brush)` paints the box. `Fill()` without a value is another method: it makes the box fill its space in a layout. With `Fill(null)`, the box has its `Color` again. For other gradients, see [Brushes and gradients](../brushes.md).

When `Fill` depends on a condition, choose between a brush and `null`, such as `isSelected ? Brush.Orange : null`. A `Color` that is `null` paints the box white.

When the box has a `Color` or a `Fill`, `BackgroundColor` paints the rectangle behind it, which shows at rounded corners. `Opacity(0.5)` makes the box half transparent. For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new BoxView()
    .Color(Colors.Gray)
    .Height(1)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

## Position

A box fills the space that its layout gives it, unless you position it:

```csharp
new BoxView()
    .Color(Colors.CornflowerBlue)
    .Size(40)
    .End()
    .Bottom();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new BoxView()
    .Color(Colors.Gray)
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. The box changes when the theme changes:

```csharp
new BoxView()
    .Height(1)
    .AppThemeBinding(BoxView.ColorProperty, Colors.LightGray, Colors.DimGray);
```

`BackgroundColor` and `Background` also take a `light` and a `dark` value, such as `BackgroundColor(light: Colors.White, dark: Colors.Black)`. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<BoxView>` holds property values that several boxes share:

```csharp
static class BoxViewStyles
{
    public static Style<BoxView> Divider { get; } = new Style<BoxView>(
            (BoxView.HeightRequestProperty, 1.0))
        .AddAppThemeBinding(BoxView.ColorProperty, Colors.LightGray, Colors.DimGray);
}
```

```csharp
new BoxView()
    .Style(BoxViewStyles.Divider);
```

Give each value the type of its property. A value of another type can be ignored without an error.

To use a style for every box of the app, add it in the constructor of your `App` class, after `InitializeComponent()`. It replaces the whole `BoxView` style in the app template's *Styles.xaml*:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(BoxViewStyles.Divider);
    }

    // Keep the rest of your App class.
}
```

To keep its values, see [Style every control of a type](../styles.md#style-every-control-of-a-type).

For more, see [Styles](../styles.md).

## Disable or hide

`IsVisible(false)` hides the box. To show it only when the view model has something to show, bind `IsVisible`:

```csharp
new BoxView()
    .Color(Colors.Red)
    .Size(12)
    .Bind(BoxView.IsVisibleProperty, static (TaskViewModel vm) => vm.IsOverdue);
```

## Accessibility and UI tests

A screen reader can't tell what a color means. When the box means something, say it in a text near it, or add a description:

```csharp
new BoxView()
    .Color(Colors.Red)
    .Size(12)
    .SemanticDescription("Overdue")
    .AutomationId("OverdueMarker");
```

When the box is only decoration, such as a divider, hide it from screen readers:

```csharp
new BoxView { Color = Colors.Gray }
    .Height(1)
    .HideFromScreenReader();
```

`AutomationId` is the name that UI tests use to find the box. For more, see [Accessibility](../accessibility.md).

## Properties

`BoxView` itself declares these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsVisible`, are in the sections above.

| `BoxView` property | Type | In C# Markup |
| ------------------ | ---- | ------------ |
| `Color` | `Color` | `Color(Colors.Gray)` |
| `CornerRadius` | `CornerRadius` | `CornerRadius(8)`, `CornerRadius(8, 8, 0, 0)` |
| `Fill` | `Brush` | `Fill(Brush.SeaGreen)` |

## Examples

You can find a `BoxView` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/ShapesPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [BoxView in .NET MAUI](/dotnet/maui/user-interface/controls/boxview)
- [Shapes in C# Markup](shapes.md)
- [Border in C# Markup](border.md)
- [Brushes and gradients](../brushes.md)
