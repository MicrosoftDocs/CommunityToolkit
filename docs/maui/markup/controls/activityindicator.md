---
title: ActivityIndicator in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Show a .NET MAUI ActivityIndicator in C# Markup while your app loads, start and stop it from a view model, and set its color, size and position.
ms.date: 12/25/2026
---

# ActivityIndicator in C# Markup

The following page shows a spinning indicator and a text while the news loads:

```csharp
using System.ComponentModel;
using CommunityToolkit.Maui.Markup;

class LoadingPage : ContentPage
{
    public LoadingPage(LoadingViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout()
            .Spacing(12)
            .Center()
            .Children(
                new ActivityIndicator()
                    .SemanticDescription("Loading")
                    .Bind(
                        ActivityIndicator.IsRunningProperty,
                        static (LoadingViewModel vm) => vm.IsLoading),

                new Label().Text("Loading your news").FontSize(18).CenterHorizontal()
                    .Bind(Label.IsVisibleProperty, static (LoadingViewModel vm) => vm.IsLoading));
    }
}

class LoadingViewModel : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler? PropertyChanged;

    public bool IsLoading
    {
        get;
        set { field = value; PropertyChanged?.Invoke(this, new(nameof(IsLoading))); }
    } = true;
}
```

![A gray activity indicator in the middle of the page, above the text Loading your news](../../images/markup/activityindicator-loading.png)

Each method returns the [`ActivityIndicator`](xref:Microsoft.Maui.Controls.ActivityIndicator), so you can chain them. Properties without a method, such as `IsRunning`, go in the braces after `new ActivityIndicator`. [Properties](#properties) lists both kinds.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Start and stop

An activity indicator shows and spins only while `IsRunning` is `true`. By default it's `false`, so you see nothing:

```csharp
new ActivityIndicator { IsRunning = true };
```

It shows that work is going on, not how far it is. To show how far, use a [`ProgressBar`](progressbar.md).

## Bindings

`Bind` connects `IsRunning` to a property of the view model. The user can't change the indicator, so one lambda is enough:

```csharp
new ActivityIndicator()
    .Bind(ActivityIndicator.IsRunningProperty, static (FeedViewModel vm) => vm.IsBusy);
```

The indicator starts and stops when the view model raises `PropertyChanged`.

In this sample and the next ones, `FeedViewModel` stands for your own view model. It must be the indicator's binding context: set it as the `BindingContext` of the page, as in the first sample.

The lambda must name a property, such as `vm.IsBusy`. Logic, such as `!vm.HasLoaded`, compiles but throws an `InvalidOperationException`. To change the value, add `convert`:

```csharp
new ActivityIndicator()
    .Bind(
        ActivityIndicator.IsRunningProperty,
        static (FeedViewModel vm) => vm.HasLoaded,
        convert: static (bool hasLoaded) => !hasLoaded);
```

For more, see [Bindings](../bindings.md).

## Colors

`Color` colors the indicator. Set it in the braces:

```csharp
new ActivityIndicator { IsRunning = true, Color = Colors.SeaGreen };
```

`BackgroundColor` colors the area behind it. For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new ActivityIndicator { IsRunning = true }
    .Scale(2)
    .Margin(24);
```

`Scale` draws a larger indicator. The space for it stays the same, so add a margin. On iOS, `Width`, `Height` and `Size` change only the space.

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

## Position

An activity indicator can fill the space that its layout gives it, so position it where you want it:

```csharp
new ActivityIndicator { IsRunning = true }
    .Center();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`. To show the indicator on top of your content while it loads, put both in the same cell, the indicator last:

```csharp
new Grid()
    .Children(
        new CollectionView()
            .Row(0)
            .Column(0)
            .Bind(CollectionView.ItemsSourceProperty, static (FeedViewModel vm) => vm.Headlines),

        new ActivityIndicator()
            .Row(0)
            .Column(0)
            .Center()
            .Bind(ActivityIndicator.IsRunningProperty, static (FeedViewModel vm) => vm.IsBusy));
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. The indicator changes when the theme changes:

```csharp
new ActivityIndicator { IsRunning = true }
    .AppThemeBinding(ActivityIndicator.ColorProperty, Colors.DarkGreen, Colors.LightGreen);
```

`BackgroundColor` and `Background` also take a `light` and a `dark` value, such as `BackgroundColor(light: Colors.White, dark: Colors.Black)`. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<ActivityIndicator>` holds property values that several indicators share:

```csharp
static class ActivityIndicatorStyles
{
    public static Style<ActivityIndicator> Primary { get; } = new Style<ActivityIndicator>(
            (View.HorizontalOptionsProperty, LayoutOptions.Center))
        .AddAppThemeBinding(ActivityIndicator.ColorProperty, Colors.DarkGreen, Colors.LightGreen);
}
```

```csharp
new ActivityIndicator { IsRunning = true }
    .Style(ActivityIndicatorStyles.Primary);
```

Give each value the type of its property.

To use the style for every activity indicator of the app, add it in the constructor of your `App` class, after `InitializeComponent()`. It replaces the whole `ActivityIndicator` style in the app template's *Styles.xaml*:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(ActivityIndicatorStyles.Primary);
    }

    // Keep the rest of your App class.
}
```

To keep its values, see [Style every control of a type](../styles.md#style-every-control-of-a-type).

A second `Style` call replaces the first one.

For more, see [Styles](../styles.md).

## Disable or hide

To hide the indicator, set `IsRunning` to `false`, usually with a binding as in [Bindings](#bindings). `IsVisible(false)` hides it even while `IsRunning` is `true`.

## Accessibility and UI tests

An activity indicator has no text, so tell screen readers what it means:

```csharp
new ActivityIndicator { IsRunning = true }
    .SemanticDescription("Loading your messages")
    .AutomationId("LoadingIndicator");
```

`AutomationId` is the name that UI tests use to find the indicator. For more, see [Accessibility](../accessibility.md).

## Properties

`ActivityIndicator` itself declares these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `ActivityIndicator` property | Type | In C# Markup |
| ---------------------------- | ---- | ------------ |
| `Color` | `Color` | `new ActivityIndicator { Color = Colors.SeaGreen }` |
| `IsRunning` | `bool` | `Bind(ActivityIndicator.IsRunningProperty, ...)`, or `new ActivityIndicator { IsRunning = true }` |

## Examples

You can find more C# Markup code in the pages of the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/tree/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [ActivityIndicator in .NET MAUI](/dotnet/maui/user-interface/controls/activityindicator)
- [ProgressBar in C# Markup](progressbar.md)
