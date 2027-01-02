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

`BackgroundColor` and `Background` also take a value for the light theme and one for the dark theme:

```csharp
new VerticalStackLayout()
    .BackgroundColor(light: Colors.LightGray, dark: Colors.DimGray);

new Label()
    .Text("Premium", Colors.White)
    .Background(
        light: new SolidColorBrush(Colors.Purple),
        dark: new SolidColorBrush(Colors.DeepPink));
```

Other methods that set a color or a brush, such as `TextColor`, `BorderColor` and `Stroke`, also take these two values. For a property without such a method, use `AppThemeBinding`. For more, see [Light and dark theme](theming.md).

### Shadow

`Shadow` adds a shadow. A black shadow doesn't show on a black background, so this one is gray:

```csharp
new Button()
    .Text("Pay", Colors.White)
    .CornerRadius(8)
    .BackgroundColor(Colors.DarkGreen)
    .Shadow(Colors.Gray, offsetX: 4, offsetY: 4, opacity: 0.8);
```

Only the first value is required. It's a color or a `SolidColorBrush`. .NET MAUI supports no other brush for a shadow.

| Parameter | What it sets | Default |
| --------- | ------------ | ------- |
| `offsetX` | How far the shadow moves to the right | 0 |
| `offsetY` | How far the shadow moves down | 0 |
| `radius` | How blurred the shadow is | 10 |
| `opacity` | From 0 (invisible) to 1 (solid) | 1 |

`Shadow(null)` removes a shadow, and so does a color or brush that is `null`.

To use one shadow for several views, create it with its own methods, `Brush`, `Offset`, `Radius` and `Opacity`, and pass it:

```csharp
Shadow cardShadow = new Shadow()
    .Brush(Colors.Gray)
    .Offset(0, 4)
    .Opacity(0.8);

new Border().BackgroundColor(Colors.White).Shadow(cardShadow);
```

When the color that you pass to `Brush` depends on a condition, choose between two colors, or between a brush and `null`, such as `isRaised ? Brush.Gray : null`. With a `Color` that is `null`, the app currently crashes on Android ([dotnet/maui#42426](https://github.com/dotnet/maui/issues/42426)).

A shadow follows what the view draws. On iOS, a `Border` without a background casts a shadow only around its content, such as its text. Give a card a background.

## Visibility and input

### IsVisible

`IsVisible(false)` hides a view. In a stack layout, a hidden view takes no space:

```csharp
new Label().Text("No connection").IsVisible(false);
```

To show and hide a view while the app runs, bind the property:

```csharp
new ActivityIndicator()
    .IsRunning(true)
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

On a layout, it also applies to the views in the layout. To keep those views usable, call `CascadeInputTransparent(false)` on the layout. In .NET MAUI 11, a `ContentView` or a `ScrollView` with `InputTransparent(true)` blocks input to its content, even with `CascadeInputTransparent(false)`. Use a layout instead.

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

`TranslationX` moves a view to the side and `TranslationY` moves it up or down. `Translation` sets both. Positive values move the view to the right and down:

```csharp
new Label().Text("Nudged").Translation(12, -4);

new Label().Text("Lower").TranslationY(8);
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

You can find the source code for these methods on GitHub: [`VisualElementExtensions`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/VisualElementExtensions.cs), and [`BindableObjectExtensions`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/BindableObjectExtensions.cs) for `AppThemeBinding`. `ClipToEllipse` and `ClipToRoundRectangle` are in [`VisualElementClipExtensions`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/VisualElementClipExtensions.cs). The [source generator](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup.SourceGenerators) creates the color methods with two values.

## See also

- [Size, margin and position in C# Markup](size-and-position.md)
- [Light and dark theme in C# Markup](theming.md)
- [Styles in C# Markup](styles.md)
- [Brushes and gradients in C# Markup](brushes.md)
- [Brushes in .NET MAUI](/dotnet/maui/user-interface/brushes/)
