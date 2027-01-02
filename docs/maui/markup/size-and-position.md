---
title: Size, margin and position in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Set the width, height, margin and padding of a .NET MAUI view in C# Markup, and place it at the start, center or end of its layout.
ms.date: 12/25/2026
---

# Size, margin and position in C# Markup

C# Markup sets the size of a view, the space around it and its place in a layout, all in one chain. The following page shows a picture and a button in the middle of the screen, with a **Help** link at the bottom right:

```csharp
using CommunityToolkit.Maui.Markup;

class WelcomePage : ContentPage
{
    public WelcomePage()
    {
        Content = new Grid()
            .Children(
                new VerticalStackLayout()
                    .Spacing(16)
                    .Row(0)
                    .Column(0)
                    .Center()
                    .Children(
                        new Image().Source("dotnet_bot.png").Size(160),
                        new Button()
                            .Text("Get started", Colors.White)
                            .BackgroundColor(Colors.DarkGreen)
                            .MinWidth(200)
                            .CenterHorizontal()),

                new Label()
                    .Text("Help")
                    .Row(0)
                    .Column(0)
                    .Margin(16, 8)
                    .End()
                    .Bottom());
    }
}
```

![A robot picture with a green Get started button below it in the middle of the screen, and the word Help in the bottom right corner](../images/markup/size-and-position-welcome.png)

The methods work on every control, unless this page says otherwise. Each one returns the view, so you can chain them.

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

## Set the size

These methods set the size that you ask for. The layout can give a view a different size, for example when there isn't enough space. A view with a width or a height doesn't fill its space: it sits in the middle, unless you [position it](#position).

| In C# Markup | Sets |
| ------------ | ---- |
| `Height(44)` | `HeightRequest` |
| `Width(120)` | `WidthRequest` |
| `Size(120, 44)` | `WidthRequest` and `HeightRequest` |
| `MinHeight(44)` | `MinimumHeightRequest` |
| `MinWidth(120)` | `MinimumWidthRequest` |
| `MinSize(120, 44)` | `MinimumWidthRequest` and `MinimumHeightRequest` |
| `MaxHeight(320)` | `MaximumHeightRequest` |
| `MaxWidth(480)` | `MaximumWidthRequest` |
| `MaxSize(480, 320)` | `MaximumWidthRequest` and `MaximumHeightRequest` |

These methods work on views. A window has its own `Size`, `MinSize` and `MaxSize`, see [Window](pages/window.md).

### Height

`Height` sets `HeightRequest`:

```csharp
new Entry().Height(44);
```

### Width

`Width` sets `WidthRequest`:

```csharp
new Entry().Width(240);
```

### Size

`Size` sets the width and the height. With one value, both are the same:

```csharp
new Image().Source("photo.png").Size(160, 90);

new Image().Source("heart.png").Size(24);
```

### MinHeight

`MinHeight` sets `MinimumHeightRequest`, the smallest height:

```csharp
new Editor().MinHeight(120);
```

### MinWidth

`MinWidth` sets `MinimumWidthRequest`, the smallest width:

```csharp
new Button().Text("OK").MinWidth(120);
```

### MinSize

`MinSize` sets the smallest width and height. With one value, both are the same:

```csharp
new Button().Text("+").MinSize(44);

new Button().Text("Save").MinSize(120, 44);
```

### MaxHeight

`MaxHeight` sets `MaximumHeightRequest`, the largest height:

```csharp
new Editor().MaxHeight(200);
```

### MaxWidth

`MaxWidth` sets `MaximumWidthRequest`, the largest width. For example, a form stays narrow on a tablet:

```csharp
new Entry().MaxWidth(400);
```

### MaxSize

`MaxSize` sets the largest width and height. With one value, both are the same:

```csharp
new Image().Source("photo.png").MaxSize(400, 300);

new Image().Source("dotnet_bot.png").MaxSize(64);
```

A view has no largest size until you set one.

## Margin and padding

The margin is the space around a view. The padding is the space between the edge of a control and its content.

### Margin

`Margin` sets the space around a view. With two values, the first is for the left and right, and the second for the top and bottom. With four values, they're for the left, top, right and bottom, as in XAML. Pages have no margin.

```csharp
new Label().Text("Total").Margin(16, 8);

new Label().Text("Total").Margin(0, 8, 0, 0);

new Label().Text("Total").Margin(new Thickness(16));
```

### Margins

`Margins` sets the sides that you name. It sets every side that you leave out to 0:

```csharp
new Label().Text("Total").Margins(left: 16, top: 8);
```

### Padding

`Padding` takes one `Thickness`, a horizontal and a vertical value, or the left, top, right and bottom. `Paddings` sets the sides that you name, and every other side to 0:

```csharp
new Button().Text("Save").Padding(24, 12);

new Button().Text("Next").Padding(16, 8, 24, 8);

new Label().Text("Total").Paddings(bottom: 20);
```

| `Padding` and `Paddings` work on |
| -------------------------------- |
| `Border`, `Button`, `ContentPresenter`, `ContentView`, `ImageButton`, `Label`, `ScrollView` |
| Layouts: `AbsoluteLayout`, `FlexLayout`, `Grid`, `HorizontalStackLayout`, `StackLayout`, `VerticalStackLayout` |
| `RadioButton`, `RefreshView`, `SwipeItemView`, `SwipeView`, `TemplatedView` |
| Pages, such as `ContentPage` |

An `Entry` and an `Editor` have no padding.

### Spacing

`Spacing` sets the space between the views of a `VerticalStackLayout`, `HorizontalStackLayout` or `StackLayout`:

```csharp
new VerticalStackLayout()
    .Spacing(8)
    .Children(
        new Entry().Placeholder("Street"),
        new Entry().Placeholder("City"));
```

## Safe area

`SafeAreaEdges` sets on which sides the content stays clear of the notch, the system bars and the keyboard. It works on `ContentPage`, layouts, `ContentView`, `RefreshView`, `SwipeView`, `SwipeItemView`, `Border` and `ScrollView`. This grid stays clear of the notch on the left and right, and reaches the edges of the screen at the top and bottom:

```csharp
new Grid()
    .SafeAreaEdges(SafeAreaRegions.Container, SafeAreaRegions.None);
```

| Values | Sides |
| ------ | ----- |
| One `SafeAreaRegions` | All four |
| Two `SafeAreaRegions` | Left and right, then top and bottom |
| Four `SafeAreaRegions` | Left, top, right and bottom |
| `SafeAreaEdges.All`, `SafeAreaEdges.None` or another `SafeAreaEdges` | The sides in the value |

In your own page or view class, write `this.SafeAreaEdges(...)`. For what each value does, see [Safe area layout](/dotnet/maui/user-interface/safe-area).

## Position

A view without a size of its own fills the space that its layout gives it, unless you position it. The horizontal methods set `HorizontalOptions` and the vertical methods set `VerticalOptions`. They work on views, not on pages.

| In C# Markup | `HorizontalOptions` | `VerticalOptions` |
| ------------ | ------------------- | ----------------- |
| `Start()` | `Start` | |
| `CenterHorizontal()` | `Center` | |
| `End()` | `End` | |
| `FillHorizontal()` | `Fill` | |
| `Top()` | | `Start` |
| `CenterVertical()` | | `Center` |
| `Bottom()` | | `End` |
| `FillVertical()` | | `Fill` |
| `Center()` | `Center` | `Center` |
| `Fill()` | `Fill` | `Fill` |

In a `VerticalStackLayout` only the horizontal methods have an effect, and in a `HorizontalStackLayout` only the vertical ones.

### Start

`Start` places the view at the start of the line. In a left-to-right app, that's the left:

```csharp
new Label().Text("Name").Start();
```

### CenterHorizontal

`CenterHorizontal` places the view in the middle, from left to right:

```csharp
new Label().Text("Welcome").CenterHorizontal();
```

### End

`End` places the view at the end of the line. In a left-to-right app, that's the right:

```csharp
new Button().Text("Next").End();
```

### FillHorizontal

`FillHorizontal` makes the view as wide as the space that it gets:

```csharp
new Button().Text("Continue").FillHorizontal();
```

### Top

`Top` places the view at the top:

```csharp
new Label().Text("Today").Top();
```

### CenterVertical

`CenterVertical` places the view in the middle, from top to bottom:

```csharp
new Label().Text("Loading").CenterVertical();
```

### Bottom

`Bottom` places the view at the bottom:

```csharp
new Button().Text("Done").Bottom();
```

### FillVertical

`FillVertical` makes the view as tall as the space that it gets:

```csharp
new BoxView().Color(Colors.Gray).Width(1).FillVertical();
```

### Center

`Center` centers the view in both directions:

```csharp
new ActivityIndicator().IsRunning(true).Center();
```

### Fill

`Fill` fills the space in both directions:

```csharp
new CollectionView().Fill();
```

`Fill` with a color or a brush is another method: it paints a [BoxView](controls/boxview.md#colors) or a [shape](controls/shapes.md#colors).

### HorizontalOptions and VerticalOptions

`HorizontalOptions` and `VerticalOptions` take a `LayoutOptions` value. Use them for a value that your code computes. For a fixed value, the methods above are shorter.

```csharp
new Border()
    .HorizontalOptions(DeviceInfo.Idiom == DeviceIdiom.Phone
        ? LayoutOptions.Fill
        : LayoutOptions.Center);

new Label().Text("Total").VerticalOptions(LayoutOptions.Start);
```

## LeftToRight

`Left` and `Right` are in two separate namespaces, because what they do depends on the direction of your app. In an app that reads from left to right, add this `using`:

```csharp
using CommunityToolkit.Maui.Markup.LeftToRight;
```

### Left

In this namespace, `Left` does the same as `Start`:

```csharp
using CommunityToolkit.Maui.Markup.LeftToRight;

new Label().Text("Back").Left();
```

### Right

In this namespace, `Right` does the same as `End`:

```csharp
using CommunityToolkit.Maui.Markup.LeftToRight;

new Label().Text("Next").Right();
```

## RightToLeft

In a layout whose `FlowDirection` is `RightToLeft`, the start is on the right. Add this `using` instead, so that `Left` still means left:

```csharp
using CommunityToolkit.Maui.Markup.RightToLeft;
```

Use only one of the two namespaces in a file. With both, a call to `Left` or `Right` doesn't compile.

### Left

In this namespace, `Left` does the same as `End`:

```csharp
using CommunityToolkit.Maui.Markup.RightToLeft;

new Label().Text("Next").Left();
```

### Right

In this namespace, `Right` does the same as `Start`:

```csharp
using CommunityToolkit.Maui.Markup.RightToLeft;

new Label().Text("Back").Right();
```

## FlowDirection

`FlowDirection` sets the direction of a view and of the views in it. Set it on a page or on the root layout for a language that reads from right to left:

```csharp
new ContentPage().FlowDirection(FlowDirection.RightToLeft);
```

To set it for all pages of a window, call it on the [`Window`](pages/window.md).

## Rows, columns and other layouts

Some layouts have their own methods to place a view:

| Layout | Methods |
| ------ | ------- |
| [`Grid`](layouts/grid.md) | `Row`, `Column`, `RowSpan`, `ColumnSpan` |
| [`FlexLayout`](layouts/flexlayout.md) | `Grow`, `Shrink`, `Basis`, `BasisPercentage`, `Order`, `AlignSelf` |
| [`AbsoluteLayout`](layouts/absolutelayout.md) | `LayoutBounds`, `LayoutFlags` |

```csharp
new Button()
    .Text("Next")
    .Row(1)
    .Column(0);
```

To give a view the space that the other views leave, put it in a `Star` row or column of a [`Grid`](layouts/grid.md). `RowDefinitions` and `ColumnDefinitions` set the sizes of the rows and columns, and `Spacing` sets the space between them. Here, the `Star` row takes the height that the `Auto` row leaves:

```csharp
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

new Grid()
    .RowDefinitions(Auto, Star)
    .Spacing(12)
    .Children(
        new Label().Text("Notes").Row(0).Column(0),
        new Editor().Row(1).Column(0));
```

To move, turn or scale a view without changing the layout, see [Colors, visibility and transforms](appearance.md).

## Different values for each platform or device

`OnPlatform` and `OnIdiom` choose a value for the current platform or type of device. They work in every method on this page that takes a value:

```csharp
using static CommunityToolkit.Maui.Markup.MarkupValues;

new Button()
    .Text("Save")
    .Height(OnPlatform(44.0, android: 48))
    .Margin(OnIdiom(8, tablet: 24));
```

For more, see [Platform differences](platform-differences.md).

## Examples

You can find these methods in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Views/News/StoryDataTemplate.cs).

## API

You can find the source code for these methods on GitHub: [`ViewExtensions`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/ViewExtensions.cs) for margin and position, [`VisualElementExtensions`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/VisualElementExtensions.cs) for size and flow direction, [`ElementExtensions`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/ElementExtensions.cs) for padding, and [`SafeAreaElementMarkupExtensions`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/SafeAreaElementMarkupExtensions.cs) for the safe area.

## See also

- [Align and position .NET MAUI controls](/dotnet/maui/user-interface/align-position)
- [Colors, visibility and transforms in C# Markup](appearance.md)
- [Grid in C# Markup](layouts/grid.md)

## Moved from this page

<a id="style"></a>
<a id="behaviors"></a>
<a id="automationid"></a>

- `Style` is in [Styles](styles.md).
- `Behaviors` is in [Assign, Invoke and Behaviors](assign-and-invoke.md).
- `AutomationId` is in [Accessibility](accessibility.md).

<a id="anchorx"></a>
<a id="anchory"></a>
<a id="anchor"></a>
<a id="background"></a>
<a id="backgroundcolor"></a>
<a id="clip"></a>
<a id="inputtransparent"></a>
<a id="isenabled"></a>
<a id="isvisible"></a>
<a id="opacity"></a>
<a id="rotation"></a>
<a id="rotationx"></a>
<a id="rotationy"></a>
<a id="scale"></a>
<a id="scalex"></a>
<a id="scaley"></a>
<a id="translationx"></a>
<a id="translationy"></a>
<a id="zindex"></a>

`Anchor`, `Background`, `BackgroundColor`, `Clip`, `InputTransparent`, `IsEnabled`, `IsVisible`, `Opacity`, `Rotation`, `Scale`, `Translation` and `ZIndex` are in [Colors, visibility and transforms](appearance.md).
