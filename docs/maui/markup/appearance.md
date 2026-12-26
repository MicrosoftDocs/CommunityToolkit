---
title: Colors, visibility and transforms in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Set the background, shadow, opacity, clip, visibility and drawing order of .NET MAUI views in C# Markup, and rotate, scale or move them.
ms.date: 12/25/2026
---

# Colors, visibility and transforms in C# Markup

C# Markup sets how a view looks: its background, whether you see it, and whether it's turned, scaled or moved. The following page shows a faded picture of a sold-out product with a tilted red **Sold out** badge on top:

```csharp
using CommunityToolkit.Maui.Markup;

class ProductPage : ContentPage
{
    public ProductPage()
    {
        Content = new Grid()
            .Children(
                new Image()
                    .Source("photo.png")
                    .Row(0)
                    .Column(0)
                    .Size(280, 180)
                    .Opacity(0.4),

                new Label()
                    .Text("Sold out", Colors.White)
                    .Row(0)
                    .Column(0)
                    .FontSize(24)
                    .Bold()
                    .BackgroundColor(Colors.DarkRed)
                    .Padding(16, 8)
                    .Rotation(-12)
                    .Center());
    }
}
```

![A faded landscape photo with a tilted dark red badge that says Sold out in white](../images/markup/appearance-soldout.png)

The methods work on every control, unless this page says otherwise. Each one returns the object that you call it on, so you can chain them.

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

## Colors

### BackgroundColor

`BackgroundColor` sets one color behind a view:

```csharp
new Label().Text("New", Colors.White).BackgroundColor(Colors.DarkGreen);
```

For the color of text, see [TextColor](text-and-fonts.md#textcolor).

### Background

`Background` takes a brush, so it can also show a gradient:

```csharp
new Label()
    .Text("Premium", Colors.White)
    .Padding(16, 8)
    .Background(Gradients.Horizontal(Colors.Purple, Colors.DeepPink));
```

For one color, `Background(new SolidColorBrush(Colors.Blue))` and `BackgroundColor(Colors.Blue)` look the same. When a view has both, `Background` wins. For more about gradients, see [Brushes and gradients](brushes.md).

### Colors for the light and dark theme

`AppThemeBinding` sets one value for each theme. Give both values the type of the property:

```csharp
new VerticalStackLayout()
    .AppThemeBinding(VisualElement.BackgroundColorProperty, Colors.LightGray, Colors.DimGray);
```

For more, see [Light and dark theme](theming.md).

### Shadow

The `Shadow` property of a view has no method, so set it in the braces. Create the shadow with its own methods. A black shadow doesn't show on a black background, so this one is gray:

```csharp
new Button
{
    CornerRadius = 8,
    Shadow = new Shadow().Brush(Colors.Gray).Offset(4, 4).Opacity(0.8)
}
.Text("Pay", Colors.White)
.BackgroundColor(Colors.DarkGreen);
```

| Method | Sets | Default |
| ------ | ---- | ------- |
| `Brush` | The color or [brush](brushes.md) of the shadow | Black |
| `Offset` | How far the shadow is moved to the right and down, as two numbers or a `Point` | (0, 0) |
| `Radius` | How far the edge of the shadow is blurred | 10 |
| `Opacity` | How opaque the shadow is, from 0 to 1 | 1 |

For no shadow, pass `Colors.Transparent` to `Brush`. When the color depends on a condition, choose between two colors, or between a brush and `null`, such as `isRaised ? Brush.Gray : null`. With a `Color` that is `null`, the app currently crashes on Android ([dotnet/maui#42426](https://github.com/dotnet/maui/issues/42426)).

## Visibility and input

### IsVisible

`IsVisible(false)` hides a view. In a stack layout, a hidden view takes no space:

```csharp
new Label().Text("No connection").IsVisible(false);
```

To show and hide a view while the app runs, bind the property:

```csharp
new ActivityIndicator { IsRunning = true }
    .Bind(VisualElement.IsVisibleProperty, static (SearchViewModel vm) => vm.IsBusy);
```

`SearchViewModel` stands for your own view model.

### Opacity

`Opacity` makes a view see-through, from 1 (solid) to 0 (invisible). The view keeps its space:

```csharp
new Image().Source("photo.png").Opacity(0.5);
```

### IsEnabled

`IsEnabled(false)` disables a view, so the user can't use it. On a layout, it also disables every view in the layout:

```csharp
new Button().Text("Pay").IsEnabled(false);
```

A `Button` with a command is also disabled while the `CanExecute` of the command returns `false`. For more, see [Commands](commands.md).

### InputTransparent

`InputTransparent(true)` lets taps and clicks go through a view to the view behind it:

```csharp
new Label()
    .Text("Preview", Colors.Gray)
    .InputTransparent(true);
```

On a layout, it also applies to the views in the layout. To keep those views usable, call `CascadeInputTransparent(false)` on the layout.

## Drawing order and clip

### ZIndex

Views that overlap are drawn in the order that you add them. `ZIndex` changes that order: a view with a higher number is drawn on top:

```csharp
new Grid()
    .Center()
    .Children(
        new Label()
            .Text("New", Colors.White)
            .BackgroundColor(Colors.DarkRed)
            .Padding(8, 4)
            .ZIndex(1)
            .Row(0)
            .Column(0)
            .End()
            .Top(),
        new Image()
            .Source("photo.png")
            .Size(150, 100)
            .Row(0)
            .Column(0));
```

### ClipToEllipse

`ClipToEllipse` cuts a view to an ellipse that fills it, so a square view becomes a circle. The clip follows the size of the view:

```csharp
new Image()
    .Source("photo.png")
    .Aspect(Aspect.AspectFill)
    .Size(100)
    .ClipToEllipse();
```

### ClipToRoundRectangle

`ClipToRoundRectangle` rounds the corners of a view. The clip follows the size of the view:

```csharp
new Image()
    .Source("photo.png")
    .Aspect(Aspect.AspectFill)
    .Size(160, 90)
    .ClipToRoundRectangle(12);
```

To give each corner its own radius, pass four numbers: top left, top right, bottom left and bottom right:

```csharp
new Image()
    .Source("photo.png")
    .Aspect(Aspect.AspectFill)
    .Size(160, 90)
    .ClipToRoundRectangle(12, 12, 0, 0);
```

### Clip

`Clip` cuts a view to any geometry, such as a triangle. `Geometries.Path` reads the shape from path markup. Its points are measured from the top left corner of the view:

```csharp
new Image()
    .Source("photo.png")
    .Aspect(Aspect.AspectFill)
    .Size(100)
    .Clip(Geometries.Path("M0,0 L100,0 L50,100 Z"));
```

`ClipToEllipse`, `ClipToRoundRectangle` and `Clip` all set the `Clip` property, so the last one wins. A clip doesn't always cut the view's own background color, which can keep its square corners. For a round background, or for a line around a view, put it in a [`Border`](controls/border.md) with `RoundRectangle`.

### IsClippedToBounds

`IsClippedToBounds(true)` on a layout cuts off everything that its views draw outside the layout. Here, the photo is enlarged, but it stays inside the grid:

```csharp
new Grid()
    .Size(160, 90)
    .IsClippedToBounds(true)
    .Children(new Image().Source("photo.png").Row(0).Column(0).Scale(1.5));
```

## Transforms

A transform turns, scales or moves what you see. It doesn't change the layout: the other views stay where they are.

### Rotation

`Rotation` turns a view clockwise, in degrees:

```csharp
new Image().Source("heart.png").Rotation(45);
```

### RotationX

`RotationX` turns a view around its horizontal middle line, in degrees:

```csharp
new Image().Source("photo.png").RotationX(30);
```

### RotationY

`RotationY` turns a view around its vertical middle line, in degrees:

```csharp
new Image().Source("photo.png").RotationY(30);
```

### Scale

`Scale` makes a view larger or smaller. With two values, the first is for the width and the second for the height:

```csharp
new Label().Text("Big news").Scale(1.5);

new BoxView().Color(Colors.Gray).Size(40).Scale(2, 0.5);
```

`Scale` sets the properties `ScaleX` and `ScaleY`. The .NET MAUI method `ScaleToAsync` animates another property, `Scale`. To start such an animation with a view that you can't see, set that property in the braces: `new Image { Scale = 0 }`.

### ScaleX

`ScaleX` changes the width only:

```csharp
new Image().Source("heart.png").ScaleX(1.5);
```

### ScaleY

`ScaleY` changes the height only:

```csharp
new Image().Source("heart.png").ScaleY(2);
```

### Translation

`TranslationX` moves a view to the side and `TranslationY` moves it up or down. Positive values move it to the right and down:

```csharp
new Label().Text("Nudged").TranslationX(12).TranslationY(-4);
```

### Anchor

The anchor is the point that a view turns and scales around. It goes from 0 to 1 in each direction, and it's the middle, 0.5 and 0.5, when you don't set it. `Anchor` sets both values, and `AnchorX` and `AnchorY` set one:

```csharp
new Image().Source("photo.png").Anchor(0, 0).Rotation(15);

new BoxView().Color(Colors.Gray).Size(100, 8).AnchorX(0).ScaleX(0.6);

new BoxView().Color(Colors.Gray).Size(8, 100).AnchorY(1).ScaleY(0.6);
```

## Examples

You can find `Opacity` and `BackgroundColor` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/SettingsPage.cs).

## API

You can find the source code for these methods on GitHub: [`VisualElementExtensions`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/VisualElementExtensions.cs), and [`BindableObjectExtensions`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/BindableObjectExtensions.cs) for `AppThemeBinding`. `ClipToEllipse` and `ClipToRoundRectangle` are in [`VisualElementClipExtensions`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/VisualElementClipExtensions.cs).

## See also

- [Size, margin and position in C# Markup](size-and-position.md)
- [Light and dark theme in C# Markup](theming.md)
- [Styles in C# Markup](styles.md)
- [Brushes and gradients in C# Markup](brushes.md)
- [Brushes in .NET MAUI](/dotnet/maui/user-interface/brushes/)
