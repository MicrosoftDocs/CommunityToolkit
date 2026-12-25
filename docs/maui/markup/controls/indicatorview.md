---
title: IndicatorView in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Show page dots with a .NET MAUI IndicatorView in C# Markup, connect it to a CarouselView, and change the color, shape, size and template of the dots.
ms.date: 12/25/2026
---

# IndicatorView in C# Markup

The following page shows tips that the user swipes through, with a dot for each tip:

```csharp
using System.Collections.ObjectModel;
using CommunityToolkit.Maui.Markup;

class TipsPage : ContentPage
{
    public TipsPage(TipsViewModel viewModel)
    {
        IndicatorView dots = new IndicatorView()
            .IndicatorColor(Colors.Gray)
            .IndicatorSize(10)
            .AppThemeBinding(IndicatorView.SelectedIndicatorColorProperty, Colors.Black, Colors.White)
            .CenterHorizontal();

        CarouselView carousel = new CarouselView()
            .IndicatorView(dots)
            .Loop(false)
            .ItemsSource(viewModel.Tips)
            .ItemTemplate(() => new Label()
                .Bind(Label.TextProperty, static (Tip tip) => tip.Text)
                .FontSize(24)
                .Center())
            .Height(160);

        Content = new VerticalStackLayout()
            .Spacing(16)
            .Children(carousel, dots)
            .Padding(24, 0)
            .CenterVertical();
    }
}

record Tip(string Text);

class TipsViewModel
{
    public ObservableCollection<Tip> Tips { get; } =
        [new("Swipe to learn more"), new("Save your favorites"), new("Share with friends")];
}
```

![The text Swipe to learn more with three dots below it, the first one selected](../../images/markup/indicatorview-tips.png)

Each method returns the [`IndicatorView`](xref:Microsoft.Maui.Controls.IndicatorView), so you can chain them. Properties without a method, such as `IsClippedToBounds`, go in the braces after `new IndicatorView`. [Properties](#properties) lists both kinds.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## With a CarouselView

Pass your indicator view to the `IndicatorView` method of a [`CarouselView`](carouselview.md), as in the first sample. The indicator view then gets its items and its position from the carousel. When the user taps a dot, the carousel moves to that item. On iOS and Mac Catalyst, it moves to the next or the previous item.

`LinkTo` makes the same link from the indicator view, for code that creates the carousel first:

```csharp
new VerticalStackLayout()
    .Children(
        new CarouselView()
            .Assign(out CarouselView tips)
            .ItemsSource(new[] { "Swipe to learn more", "Save your favorites" })
            .Height(160),
        new IndicatorView()
            .LinkTo(tips)
            .SelectedIndicatorColor(Colors.DodgerBlue)
            .CenterHorizontal());
```

## Without a CarouselView

`Count` sets the number of dots, and `Position` the selected one. The first dot is 0. The selected dot is black by default, so this sample also sets colors that work in the dark theme:

```csharp
new IndicatorView()
    .Count(3)
    .Position(1)
    .IndicatorColor(Colors.Gray)
    .AppThemeBinding(IndicatorView.SelectedIndicatorColorProperty, Colors.Black, Colors.White);
```

`ItemsSource` takes a collection and shows one dot for each item. It replaces the value of `Count`.

## Shape, size and number

| In C# Markup | Sets |
| ------------ | ---- |
| `IndicatorsShape(IndicatorShape.Square)` | Square dots. The default is `Circle`. |
| `IndicatorSize(10)` | The size of a dot. The default is 6. |
| `MaximumVisible(5)` | The largest number of dots to show |
| `HideSingle(false)` | Shows a dot when there is only one item. By default it's hidden. |

## Your own indicators

`IndicatorTemplate` describes one indicator. It takes a lambda or a `DataTemplate`. .NET MAUI sets the `BackgroundColor` of your view to `IndicatorColor` or `SelectedIndicatorColor`, so the template only needs a shape. This sample shows short bars:

```csharp
new IndicatorView()
    .IndicatorTemplate(() => new Border { StrokeThickness = 0 }.Size(24, 6))
    .IndicatorColor(Colors.Gray)
    .SelectedIndicatorColor(Colors.DodgerBlue);
```

A template shows only when the indicator view has items. A `CarouselView` provides them. Without one, use `ItemsSource`: with only `Count`, no indicator shows. A `DataTemplateSelector`, such as a `TemplateSelector<TItem>`, throws a `NotSupportedException` here.

For more about templates, see [Data templates](../data-templates.md).

## Bindings

`Bind` connects a property of the indicator view to a property of the view model. It changes when the view model raises `PropertyChanged`. To get the new position when the user taps the dots, pass a second lambda, the setter. Without it, the tap doesn't reach the view model:

```csharp
new IndicatorView()
    .Bind(IndicatorView.CountProperty, static (TipsViewModel vm) => vm.StepCount)
    .Bind(
        IndicatorView.PositionProperty,
        static (TipsViewModel vm) => vm.Step,
        static (TipsViewModel vm, int step) => vm.Step = step);
```

In this sample and the next ones, `TipsViewModel` stands for your own view model. It must be the binding context of the indicator view: set it as the `BindingContext` of the page.

The lambda must name a property, such as `vm.Step`. Logic, such as `vm.Step + 1`, compiles but throws an `InvalidOperationException`. To change the value, add `convert`. When the binding also writes to the view model, add `convertBack` too: without it, the user's change doesn't reach the view model.

For more, see [Bindings](../bindings.md).

## Colors

`IndicatorColor` is the color of the dots, and `SelectedIndicatorColor` the color of the selected dot. The defaults are light gray and black, and black is hard to see on a dark page. Set the selected color for both themes, as in the first sample.

```csharp
new IndicatorView()
    .IndicatorColor(Colors.LightGray)
    .SelectedIndicatorColor(Colors.SeaGreen);
```

`BackgroundColor` colors the area behind the dots.

## Size and margin

```csharp
new IndicatorView()
    .Margin(0, 12);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

`Width` and `Height` set the size of the whole indicator view. `IndicatorSize` sets the size of the dots.

## Position

An indicator view fills the space that its layout gives it, unless you position it:

```csharp
new IndicatorView()
    .CenterHorizontal()
    .Bottom();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new IndicatorView()
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. The dots change when the theme changes:

```csharp
new IndicatorView()
    .AppThemeBinding(IndicatorView.IndicatorColorProperty, Colors.LightGray, Colors.DimGray)
    .AppThemeBinding(IndicatorView.SelectedIndicatorColorProperty, Colors.Black, Colors.White);
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<IndicatorView>` holds property values that several indicator views share:

```csharp
static class IndicatorStyles
{
    public static Style<IndicatorView> Large { get; } = new Style<IndicatorView>(
            (IndicatorView.IndicatorSizeProperty, 10.0))
        .AddAppThemeBinding(
            IndicatorView.SelectedIndicatorColorProperty, Colors.Black, Colors.White);
}
```

```csharp
new IndicatorView()
    .Style(IndicatorStyles.Large);
```

For more, see [Styles](../styles.md).

## Disable or hide

`IsEnabled(false)` disables the indicator view. `IsVisible(false)` hides it. By default it also hides itself when there is only one item.

## Accessibility and UI tests

`AutomationId` is the name that UI tests use to find the indicator view:

```csharp
new IndicatorView()
    .AutomationId("TipIndicators");
```

For more, see [Accessibility](../accessibility.md).

## Properties

`IndicatorView` declares these properties or gets them from a base type. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `IndicatorView` property | Type | In C# Markup |
| ------------------------ | ---- | ------------ |
| `CascadeInputTransparent` | `bool` | `CascadeInputTransparent(false)`, but an input-transparent view still blocks input to its content |
| `ControlTemplate` | `ControlTemplate` | `ControlTemplate(...)`, but it has no effect. Use `IndicatorTemplate`. |
| `Count` | `int` | `Count(3)` |
| `HideSingle` | `bool` | `HideSingle(false)` |
| `IndicatorColor` | `Color` | `IndicatorColor(Colors.Gray)` |
| `IndicatorLayout` | `IBindableLayout` | Set by .NET MAUI when you set `IndicatorTemplate` |
| `IndicatorSize` | `double` | `IndicatorSize(10)` |
| `IndicatorsShape` | `IndicatorShape` | `IndicatorsShape(IndicatorShape.Square)` |
| `IndicatorTemplate` | `DataTemplate` | `IndicatorTemplate(...)` |
| `IsClippedToBounds` | `bool` | `new IndicatorView { IsClippedToBounds = true }` |
| `ItemsSource` | `IEnumerable` | `ItemsSource(...)`, or set by the carousel |
| `MaximumVisible` | `int` | `MaximumVisible(5)` |
| `Padding` | `Thickness` | Has no effect. Use `Margin`. |
| `Position` | `int` | `Position(1)` |
| `SelectedIndicatorColor` | `Color` | `SelectedIndicatorColor(Colors.DarkGreen)` |

## Examples

You can find an `IndicatorView` in [OnboardingPage.cs](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/Lists/OnboardingPage.cs) of the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [IndicatorView in .NET MAUI](/dotnet/maui/user-interface/controls/indicatorview)
- [CarouselView in C# Markup](carouselview.md)
