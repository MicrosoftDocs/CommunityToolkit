---
title: ProgressBar in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Create a .NET MAUI ProgressBar in C# Markup, bind its progress to a view model, animate it, and set its color, size and position.
ms.date: 12/25/2026
---

# ProgressBar in C# Markup

The following page shows how far a user is in a course, with a label and a progress bar:

```csharp
using CommunityToolkit.Maui.Markup;

class CoursePage : ContentPage
{
    public CoursePage(CourseViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout()
            .Spacing(8)
            .Padding(24)
            .Children(
                new Label().FontSize(18)
                    .Bind(Label.TextProperty, static (CourseViewModel vm) => vm.Summary),

                new ProgressBar()
                    .SemanticDescription("Course progress")
                    .Bind(ProgressBar.ProgressProperty, static (CourseViewModel vm) => vm.Progress));
    }
}

class CourseViewModel
{
    public string Summary { get; } = "3 of 5 lessons done";
    public double Progress { get; } = 0.6;
}
```

![The text 3 of 5 lessons done above a progress bar that is filled a little more than halfway](../../images/markup/progressbar-course.png)

Each method returns the [`ProgressBar`](xref:Microsoft.Maui.Controls.ProgressBar), so you can chain them. Properties without a method, such as `ProgressColor`, go in the braces after `new ProgressBar`. [Properties](#properties) lists both kinds.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Progress

`Progress` is a number from 0, an empty bar, to 1, a full bar. A value below 0 counts as 0, and a value above 1 counts as 1. To show 3 of 5 lessons, set 0.6:

```csharp
new ProgressBar { Progress = 0.6 };
```

When you can't tell how far the work is, use an [`ActivityIndicator`](activityindicator.md).

## Animation

`ProgressTo` moves the bar to a new value over a time in milliseconds:

```csharp
class DownloadPage : ContentPage
{
    readonly ProgressBar progressBar = new();

    public DownloadPage()
    {
        Content = progressBar.Margin(24);
    }

    protected override async void OnAppearing()
    {
        base.OnAppearing();

        await progressBar.ProgressTo(0.75, 500, Easing.Linear);
    }
}
```

Don't call `ProgressTo` on a bar whose `Progress` is bound. The bar no longer follows the view model after that.

## Bindings

`Bind` connects `Progress` to a property of the view model. The user can't change a progress bar, so one lambda is enough:

```csharp
new ProgressBar()
    .Bind(ProgressBar.ProgressProperty, static (DownloadViewModel vm) => vm.Progress);
```

The bar moves when the view model raises `PropertyChanged`.

In this sample and the next ones, `DownloadViewModel` stands for your own view model. It must be the bar's binding context: set it as the `BindingContext` of the page, as in the first sample.

The lambda must name a property, such as `vm.Progress`. Logic, such as `vm.Percent / 100.0`, compiles but throws an `InvalidOperationException`. To change the value, add `convert`:

```csharp
new ProgressBar()
    .Bind(
        ProgressBar.ProgressProperty,
        static (DownloadViewModel vm) => vm.Percent,
        convert: static (int percent) => percent / 100.0);
```

For more, see [Bindings](../bindings.md).

## Colors

`ProgressColor` colors the filled part of the bar. Set it in the braces:

```csharp
new ProgressBar { Progress = 0.6, ProgressColor = Colors.SeaGreen };
```

`BackgroundColor` colors the area behind the bar. For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new ProgressBar()
    .Width(250)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

To draw a thicker bar, use `ScaleY(2)`. `Height` may change only the space around it.

## Position

A progress bar fills the width that its layout gives it, which is what you usually want. With `Start`, `CenterHorizontal` or `End`, also set a width:

```csharp
new ProgressBar()
    .Width(250)
    .CenterHorizontal();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new ProgressBar()
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. The bar changes when the theme changes:

```csharp
new ProgressBar { Progress = 0.6 }
    .AppThemeBinding(ProgressBar.ProgressColorProperty, Colors.DarkGreen, Colors.LightGreen);
```

`BackgroundColor` and `Background` also take a `light` and a `dark` value, such as `BackgroundColor(light: Colors.White, dark: Colors.Black)`. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<ProgressBar>` holds property values that several progress bars share:

```csharp
static class ProgressBarStyles
{
    public static Style<ProgressBar> Primary { get; } = new Style<ProgressBar>(
            (View.MarginProperty, new Thickness(0, 8)))
        .AddAppThemeBinding(ProgressBar.ProgressColorProperty, Colors.DarkGreen, Colors.LightGreen);
}
```

```csharp
new ProgressBar { Progress = 0.6 }
    .Style(ProgressBarStyles.Primary);
```

Give each value the type of its property.

To use the style for every progress bar of the app, add it in the constructor of your `App` class, after `InitializeComponent()`. It replaces the whole `ProgressBar` style in the app template's *Styles.xaml*, including the disabled look:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(ProgressBarStyles.Primary);
    }

    // Keep the rest of your App class.
}
```

To keep its values, see [Style every control of a type](../styles.md#style-every-control-of-a-type).

A second `Style` call replaces the first one.

For more, see [Styles](../styles.md).

## Disable or hide

A user can't interact with a progress bar, so you usually hide it rather than disable it. Show it while there's work to do:

```csharp
new ProgressBar()
    .Bind(ProgressBar.IsVisibleProperty, static (DownloadViewModel vm) => vm.IsDownloading);
```

For a value that doesn't change, use `IsVisible(false)`.

## Accessibility and UI tests

A progress bar has no text, so tell screen readers what it measures:

```csharp
new ProgressBar()
    .SemanticDescription("Download progress")
    .AutomationId("DownloadProgressBar");
```

`AutomationId` is the name that UI tests use to find the bar. For more, see [Accessibility](../accessibility.md).

## Properties

`ProgressBar` itself declares these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `ProgressBar` property | Type | In C# Markup |
| ---------------------- | ---- | ------------ |
| `Progress` | `double` | `Bind(ProgressBar.ProgressProperty, ...)`, or `new ProgressBar { Progress = 0.5 }` |
| `ProgressColor` | `Color` | `new ProgressBar { ProgressColor = Colors.SeaGreen }` |

## Examples

You can find more C# Markup code in the pages of the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/tree/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [ProgressBar in .NET MAUI](/dotnet/maui/user-interface/controls/progressbar)
- [ActivityIndicator in C# Markup](activityindicator.md)
- [Slider in C# Markup](slider.md)
