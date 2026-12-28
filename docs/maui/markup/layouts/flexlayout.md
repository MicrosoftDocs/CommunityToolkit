---
title: FlexLayout in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Arrange and wrap views with a .NET MAUI FlexLayout in C# Markup, and set how each view grows, shrinks, aligns and orders with AlignSelf, Basis, Grow and more.
ms.date: 12/25/2026
---

# FlexLayout in C# Markup

The following page uses a [`FlexLayout`](xref:Microsoft.Maui.Controls.FlexLayout) to show topics that wrap onto a new row when a row is full:

```csharp
using Microsoft.Maui.Layouts;
using CommunityToolkit.Maui.Markup;

class TopicsPage : ContentPage
{
    public TopicsPage(TopicsViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new FlexLayout()
            .Wrap(FlexWrap.Wrap)
            .AlignItems(FlexAlignItems.Start)
            .AlignContent(FlexAlignContent.Start)
            .ItemTemplate(() => new Label()
                .TextColor(Colors.White)
                .BackgroundColor(Colors.DarkSlateBlue)
                .Padding(16, 8)
                .Margin(4, 4)
                .Bind(Label.TextProperty, static (Topic topic) => topic.Name))
            .Bind(BindableLayout.ItemsSourceProperty, static (TopicsViewModel vm) => vm.Topics)
            .Padding(16);
    }
}

record Topic(string Name);

class TopicsViewModel
{
    public IReadOnlyList<Topic> Topics { get; } =
    [
        new("Accessibility"), new("Animations"), new("Bindings"), new("Controls"),
        new("Hot Reload"), new("Layouts"), new("Styles"), new("Themes")
    ];
}
```

![Eight dark purple labels with white topic names, from Accessibility to Themes, side by side in three rows](../../images/markup/flexlayout-topics.png)

Each method returns the view, so you can chain them. Properties without a method, such as `Color` on a `BoxView`, go in the braces after `new`. [Properties](#properties) lists the layout's own properties. `ItemTemplate` and `ItemsSource` come from [BindableLayout](bindablelayout.md).

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Child views

`Children` adds views to the layout, in the order you write them:

```csharp
new FlexLayout()
    .Children(
        new Label().Text("Total"),
        new Label().Text("$42").Bold());
```

It skips `null`, so you can write a condition such as `isAdmin ? editButton : null` in the call. To add the views of an array or a list, spread it into the call: `Children([.. views])`.

## Direction and wrapping

These methods set how the layout arranges its views. `Direction` sets the main axis: from left to right with `Row`, from top to bottom with `Column`. The cross axis is at a right angle to it:

| Method | Sets | Default |
| ------ | ---- | ------- |
| `Direction` | `Row`, `Column`, `RowReverse` or `ColumnReverse` | `Row` |
| `Wrap` | Whether views continue on a new row or column: `NoWrap`, `Wrap` or `Reverse` | `NoWrap` |
| `JustifyContent` | Where the views go on the main axis, such as `Center` or `SpaceBetween` | `Start` |
| `AlignItems` | Where each view goes on the cross axis: `Stretch`, `Start`, `Center` or `End` | `Stretch` |
| `AlignContent` | Where the rows or columns go when the views wrap | `Stretch` |

```csharp
using Microsoft.Maui.Layouts;

new FlexLayout()
    .Direction(FlexDirection.Row)
    .JustifyContent(FlexJustify.SpaceBetween)
    .AlignItems(FlexAlignItems.Center)
    .Children(
        new Label().Text("Total"),
        new Label().Text("$42").Bold());
```

A `FlexLayout` has no spacing property. Use `Margin` on its views.

A `FlexLayout` doesn't scroll. When its views can be taller than the screen, put it in a [`ScrollView`](../controls/scrollview.md).

The methods in the next sections go on the views inside a `FlexLayout`.

## AlignSelf

`AlignSelf` places one view on the cross axis. It overrides the `AlignItems` value of the layout:

```csharp
using Microsoft.Maui.Layouts;

new Button().Text("Continue").AlignSelf(FlexAlignSelf.Stretch);
```

The values are `Auto`, `Stretch`, `Start`, `Center` and `End`. `Auto`, the default, uses `AlignItems`.

## Basis

`Basis` is the size of a view on the main axis before `Grow` and `Shrink` change it. A number is a size in device-independent units:

```csharp
new BoxView { Color = Colors.Teal }.Basis(120);
```

With `true` as the second value, the number is a share of the layout, from 0 to 1. Half of the layout is `0.5f`:

```csharp
new BoxView { Color = Colors.Teal }.Basis(0.5f, true);
```

A number above 1 with `true`, or a number below 0, throws an `ArgumentException`. The default, `FlexBasis.Auto`, uses the size of the view.

`BasisPercentage` takes the share as a percentage, from 0 to 100, like `FlexLayout.Basis="50%"` in XAML. Half of the layout is `50`, not `0.5`:

```csharp
new BoxView { Color = Colors.Teal }.BasisPercentage(50);
```

A number outside that range throws an `ArgumentException`.

## Grow

`Grow` gives a view a share of the space that's left on the main axis. The default is 0: the view doesn't grow. In the following layout, the text takes all the space that the button doesn't need:

```csharp
using Microsoft.Maui.Layouts;

new FlexLayout()
    .AlignItems(FlexAlignItems.Center)
    .Children(
        new Label().Text("Notifications").Grow(1),
        new Button().Text("Edit"));
```

When several views grow, a view with `Grow(2)` gets twice as much of that space as a view with `Grow(1)`.

## Order

`Order` changes where a view appears. Views with a lower number come first. The default is 0:

```csharp
new FlexLayout()
    .Children(
        new Label().Text("Second").Order(1).Margin(8, 0),
        new Label().Text("First").Margin(8, 0));
```

## Shrink

`Shrink` says how much a view gets smaller when the views don't fit. The default is 1. With `Shrink(0)`, the view keeps its size:

```csharp
new Label().Text("$1,250.00").Shrink(0);
```

## Bindings

`Bind` connects a property of the layout to a property of the view model. The layout changes when the view model raises `PropertyChanged`:

```csharp
using Microsoft.Maui.Layouts;

new FlexLayout()
    .Bind(FlexLayout.DirectionProperty, static (GalleryViewModel vm) => vm.Direction);
```

In this sample and the next ones, `GalleryViewModel` stands for your own view model. It must be the layout's binding context: set it as the `BindingContext` of the page, as in the first sample.

For more, see [Bindings](../bindings.md).

## Commands

A `FlexLayout` has no command, and `BindCommand` throws an `ArgumentException` on it. To run a command when the layout is tapped, use `BindTapGesture`:

```csharp
new FlexLayout()
    .BindTapGesture(static (GalleryViewModel vm) => vm.OpenCommand);
```

For more, see [Commands](../commands.md) and [Gestures](../gestures.md).

## Colors

`BackgroundColor` sets one color. `Background` takes a brush, for example a gradient:

```csharp
new FlexLayout()
    .Children(
        new Label().Text("Premium", Colors.White))
    .Background(new LinearGradientBrush(
        [new GradientStop(Colors.Purple, 0), new GradientStop(Colors.DarkBlue, 1)],
        new Point(0, 0),
        new Point(1, 0)));
```

For a border or rounded corners around the layout, put it in a [`Border`](../controls/border.md).

For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

A `FlexLayout` that's the content of a page fills it. To give it a smaller size or space around it:

```csharp
new FlexLayout()
    .Height(120)
    .Margin(16, 8)
    .Padding(12);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin-padding.md)]

## Position

A layout fills the space that its parent gives it, unless you position it:

```csharp
new FlexLayout()
    .Height(120)
    .Bottom();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](grid.md), choose the cell with `Row` and `Column`:

```csharp
new FlexLayout()
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`BackgroundColor` and `Background` take a `light` and a `dark` value:

```csharp
new FlexLayout()
    .BackgroundColor(light: Colors.WhiteSmoke, dark: Colors.Black);
```

For a property without such a method, use `AppThemeBinding`. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<FlexLayout>` holds property values that several layouts share:

```csharp
using Microsoft.Maui.Layouts;

static class FlexStyles
{
    public static Style<FlexLayout> Tags { get; } = new(
        (FlexLayout.WrapProperty, FlexWrap.Wrap),
        (FlexLayout.AlignItemsProperty, FlexAlignItems.Start),
        (FlexLayout.PaddingProperty, new Thickness(12)));
}
```

```csharp
new FlexLayout()
    .Style(FlexStyles.Tags);
```

For more, see [Styles](../styles.md).

## Disable or hide

`IsEnabled(false)` disables the layout and the views in it. `IsVisible(false)` hides them:

```csharp
new FlexLayout()
    .IsVisible(false);
```

## Accessibility and UI tests

Don't set a `SemanticDescription` on the layout: on iOS, screen readers then can't reach the views in it. `AutomationId` is the name that UI tests use to find the layout:

```csharp
new FlexLayout()
    .AutomationId("TopicList");
```

For more, see [Accessibility](../accessibility.md).

## Properties

`FlexLayout` and its base type `Layout` declare these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `FlexLayout` property | Type | In C# Markup |
| --------------------- | ---- | ------------ |
| `AlignContent` | `FlexAlignContent` | `AlignContent(Microsoft.Maui.Layouts.FlexAlignContent.Start)` |
| `AlignItems` | `FlexAlignItems` | `AlignItems(Microsoft.Maui.Layouts.FlexAlignItems.Center)` |
| `CascadeInputTransparent` | `bool` | `CascadeInputTransparent(false)` |
| `Direction` | `FlexDirection` | `Direction(Microsoft.Maui.Layouts.FlexDirection.Column)` |
| `IsClippedToBounds` | `bool` | `IsClippedToBounds(true)` |
| `JustifyContent` | `FlexJustify` | `JustifyContent(Microsoft.Maui.Layouts.FlexJustify.Center)` |
| `Padding` | `Thickness` | `Padding(12)`, `Paddings(left: 12)` |
| `Position` | `FlexPosition` | No method. .NET MAUI currently ignores a value that you set before the layout has a parent ([dotnet/maui#42256](https://github.com/dotnet/maui/issues/42256)). |
| `SafeAreaEdges` | `SafeAreaEdges` | `SafeAreaEdges(SafeAreaEdges.All)` |
| `Wrap` | `FlexWrap` | `Wrap(Microsoft.Maui.Layouts.FlexWrap.Wrap)` |

The views in a `FlexLayout` have these attached properties:

| Attached property | In C# Markup |
| ----------------- | ------------ |
| `FlexLayout.AlignSelf` | `AlignSelf(...)` |
| `FlexLayout.Basis` | `Basis(...)`, `BasisPercentage(50)` |
| `FlexLayout.Grow` | `Grow(1)` |
| `FlexLayout.Order` | `Order(1)` |
| `FlexLayout.Shrink` | `Shrink(0)` |

## Examples

You can find a `FlexLayout` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/NewsDetailPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [FlexLayout in .NET MAUI](/dotnet/maui/user-interface/layouts/flexlayout)
- [BindableLayout in C# Markup](bindablelayout.md)
