---
title: Slider in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Create a .NET MAUI Slider in C# Markup, set its range, show and bind its value, react when the user drags it, and set its colors, size and position.
ms.date: 12/25/2026
---

# Slider in C# Markup

The following page shows a volume setting: a slider, with a label above it that shows the current value:

```csharp
using System.ComponentModel;
using CommunityToolkit.Maui.Markup;

class VolumePage : ContentPage
{
    public VolumePage(VolumeViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout()
            .Padding(24)
            .Children(
                new Label().FontSize(18).Bind(
                    Label.TextProperty,
                    static (VolumeViewModel vm) => vm.Volume,
                    stringFormat: "Volume: {0:P0}"),

                new Slider()
                    .SemanticDescription("Volume")
                    .BindTwoWay(Slider.ValueProperty, static (VolumeViewModel vm) => vm.Volume));
    }
}

class VolumeViewModel : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler? PropertyChanged;

    public double Volume
    {
        get;
        set { field = value; PropertyChanged?.Invoke(this, new(nameof(Volume))); }
    } = 0.7;
}
```

![The text Volume: 70% above a slider whose white handle is at about two thirds of its width](../../images/markup/slider-volume.png)

Each method returns the [`Slider`](xref:Microsoft.Maui.Controls.Slider), so you can chain them. Properties without a method go in the braces after `new Slider`. [Properties](#properties) lists the slider's own properties.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Range

A slider goes from `Minimum` to `Maximum`, by default from 0 to 1. `Range` sets both:

```csharp
new Slider()
    .Range(10, 30)
    .Value(21);
```

`Minimum` and `Maximum` set only one of them. `Value` always stays in the range. A value outside it moves to the nearest end. `Range` throws an `ArgumentOutOfRangeException` when the minimum is above the maximum, and the slider doesn't change.

Call `Range`, `Minimum` and `Maximum` before you bind `Value`. When one of them comes after the binding:

- A binding without a second lambda currently stops. The slider no longer follows the view model, and there's no error ([dotnet/maui#42442](https://github.com/dotnet/maui/issues/42442)).
- A binding with a second lambda that already has its view model currently moves the value into the old range first, and writes it to the view model. A volume of 50 becomes 1 ([dotnet/maui#42334](https://github.com/dotnet/maui/issues/42334)).

When you learn the range only later, such as the length of a video, call `Range` and then bind `Value` again.

In a class that derives from `Slider`, write `this.Range(0, 100)` and `this.Value(40)`. Without `this.`, the code doesn't compile.

A `Slider` has no step size. For whole numbers, bind `Value` to an `int` property: the view model gets the rounded value. For fixed steps with a plus and a minus button, use a [`Stepper`](stepper.md).

For fixed steps on a slider, such as 0, 5 and 10, round the value in `OnValueChanged`. Call it last, after `Range`, `Value` and `Bind`:

```csharp
new Slider()
    .Range(0, 100)
    .Value(40)
    .OnValueChanged(static (slider, e) => slider.Value = Math.Round(e.NewValue / 5) * 5);
```

When `Value` is bound with a second lambda, the view model can get two values for one move: first the exact one, then the rounded one.

## Current value

To show the value of a slider that isn't bound to a view model, bind a label to the slider itself. `Assign` keeps the slider in a variable, and `source` makes it the source of the binding:

```csharp
new VerticalStackLayout()
    .Children(
        new Slider().Maximum(10).Assign(out Slider slider),

        new Label().Bind(
            Label.TextProperty,
            static (Slider control) => control.Value,
            source: slider,
            stringFormat: "{0:F1}"));
```

## Bindings

`BindTwoWay` connects `Value` to a property of the view model, and saves the user's choice:

```csharp
new Slider()
    .BindTwoWay(Slider.ValueProperty, static (PlayerViewModel vm) => vm.Volume);
```

The slider moves when the view model raises `PropertyChanged`.

In this sample and the next ones, `PlayerViewModel` stands for your own view model. It must be the slider's binding context: set it as the `BindingContext` of the page, as in the first sample.

The lambda must name a property, such as `vm.Volume`. Logic, such as `vm.Volume * 100`, is a [build error](../diagnostics.md#mctm008). To change the value, add `convert` and `convertBack`.

To do more with the user's choice than save it, use `Bind` with [a second lambda](../bindings.md#bind-with-a-second-lambda).

Use `BindTwoWay` also for a slider that only shows a value, such as the position of a song. With `Bind` and `mode: BindingMode.OneWay`, the slider currently stops following the view model when `Minimum` or `Maximum` is bound, or after the user drags the slider ([dotnet/maui#42442](https://github.com/dotnet/maui/issues/42442)).

Set a fixed range with `Range` before you bind `Value`:

```csharp
new Slider()
    .Range(0, 100)
    .Bind(
        Slider.ValueProperty,
        static (PlayerViewModel vm) => vm.Volume,
        static (PlayerViewModel vm, double volume) => vm.Volume = volume);
```

`Maximum` can come from the view model too, such as the length of a song. Bind it before `Value`:

```csharp
new Slider()
    .Bind(Slider.MaximumProperty, static (PlayerViewModel vm) => vm.Duration)
    .BindTwoWay(Slider.ValueProperty, static (PlayerViewModel vm) => vm.Position);
```

The slider lowers a value above `Maximum` and writes the lowered value to the view model. So when both change, such as for the next song, change `Duration` first.

Keep the second lambda for `Value`, also for a slider that only shows the position. Without it, the slider currently doesn't follow the view model when `Maximum` is bound, or after the user drags the slider ([dotnet/maui#42442](https://github.com/dotnet/maui/issues/42442)).

For more, see [Bindings](../bindings.md).

## Commands

A `Slider` runs `DragStartedCommand` when the user starts to drag it, and `DragCompletedCommand` when the user lets go. `BindCommand` throws an `ArgumentException` on a `Slider`, so bind the command property. Use `DragCompletedCommand` for work that shouldn't run for every small move, such as saving:

```csharp
new Slider()
    .Bind(Slider.DragCompletedCommandProperty, static (PlayerViewModel vm) => vm.SaveVolumeCommand);
```

`DragStartedCommand` and `DragCompletedCommand` set a command that you already have, such as `saveCommand` here:

```csharp
new Slider()
    .DragCompletedCommand(saveCommand);
```

For more, see [Commands](../commands.md).

## Events

A `Slider` raises `ValueChanged` when `Value` changes, whether the user, your code or a binding changes it. `DragStarted` and `DragCompleted` are raised only when the user drags it. `OnValueChanged`, `OnDragStarted` and `OnDragCompleted` add a handler and return the slider:

```csharp
class BrightnessPage : ContentPage
{
    readonly Label preview = new Label().Text("Preview");

    public BrightnessPage()
    {
        Content = new VerticalStackLayout()
            .Padding(24)
            .Children(
                preview,
                new Slider()
                    .Value(1)
                    .OnValueChanged(e => preview.Opacity = e.NewValue));
    }
}
```

`e.OldValue` and `e.NewValue` are the values before and after the change.

For more, see [Events](../events.md).

## Thumb image

To show an image instead of the handle, set `ThumbImageSource`. Put the image in the *Resources/Images* folder of your project. For an SVG file, use the `.png` extension in your code. On iOS and Mac Catalyst, `ThumbColor` paints over the image, and the app template's *Styles.xaml* sets one for every slider. To keep the colors of the image, set `ThumbColor` to `null`:

```csharp
new Slider()
    .ThumbImageSource("heart.png")
    .ThumbColor(null);
```

## Colors

`MinimumTrackColor` colors the line before the handle, `MaximumTrackColor` the line after it, and `ThumbColor` the handle:

```csharp
new Slider()
    .Value(0.7)
    .MinimumTrackColor(Colors.SeaGreen)
    .MaximumTrackColor(Colors.Gray)
    .ThumbColor(Colors.SeaGreen);
```

`BackgroundColor` colors the area behind the slider. For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new Slider()
    .Width(250)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

## Position

A slider fills the width that its layout gives it, which is what you usually want. With `Start`, `CenterHorizontal` or `End`, also set a width:

```csharp
new Slider()
    .Width(250)
    .CenterHorizontal();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`. Don't put a slider in a column of width `Auto`:

```csharp
new Slider()
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. The slider changes when the theme changes:

```csharp
new Slider()
    .Value(0.7)
    .AppThemeBinding(Slider.MinimumTrackColorProperty, Colors.DarkGreen, Colors.LightGreen)
    .AppThemeBinding(Slider.ThumbColorProperty, Colors.DarkGreen, Colors.LightGreen);
```

`BackgroundColor` and `Background` also take a `light` and a `dark` value, such as `BackgroundColor(light: Colors.White, dark: Colors.Black)`. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<Slider>` holds property values that several sliders share:

```csharp
static class SliderStyles
{
    public static Style<Slider> Percent { get; } = new Style<Slider>(
            (Slider.MaximumProperty, 100.0))
        .AddAppThemeBinding(Slider.MinimumTrackColorProperty, Colors.DarkGreen, Colors.LightGreen)
        .AddAppThemeBinding(Slider.ThumbColorProperty, Colors.DarkGreen, Colors.LightGreen);
}
```

```csharp
new Slider()
    .Style(SliderStyles.Percent);
```

Give each value the type of its property.

If you also bind `Value`, call `Style` before `BindTwoWay` or `Bind`. A style that sets `Maximum` or `Minimum` after `BindTwoWay` can currently come too late: the slider has then already moved the value into its old range and written it to the view model ([dotnet/maui#42334](https://github.com/dotnet/maui/issues/42334)). A style in the `Resources` of a page is also applied after `BindTwoWay`. With such a style, set the range on the slider itself, with `Range` before `BindTwoWay` or `Bind`.

To use the style for every slider of the app, add it in the constructor of your `App` class, after `InitializeComponent()`. It replaces the whole `Slider` style in the app template's *Styles.xaml*, including the disabled look:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(SliderStyles.Percent);
    }

    // Keep the rest of your App class.
}
```

To keep its values, see [Style every control of a type](../styles.md#style-every-control-of-a-type).

A second `Style` call replaces the first one.

For more, see [Styles](../styles.md).

## Disable or hide

To disable a slider while a value can't be changed, bind `IsEnabled`:

```csharp
new Slider()
    .Bind(Slider.IsEnabledProperty, static (PlayerViewModel vm) => vm.CanChangeVolume);
```

For a value that doesn't change, use `IsEnabled(false)`. `IsVisible(false)` hides the slider.

In the app template's *Styles.xaml*, a disabled slider is gray, also when you set your own colors. If you replace that style, use [visual states](../styles.md#visual-states) to give a disabled slider its own look.

## Accessibility and UI tests

A slider has no text, so tell screen readers what it changes:

```csharp
new Slider()
    .SemanticDescription("Playback speed")
    .SemanticHint("Drag right to play faster")
    .AutomationId("SpeedSlider");
```

`AutomationId` is the name that UI tests use to find the slider. For more, see [Accessibility](../accessibility.md).

## Properties

`Slider` itself declares these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `Slider` property | Type | In C# Markup |
| ----------------- | ---- | ------------ |
| `DragCompletedCommand` | `ICommand` | `Bind(Slider.DragCompletedCommandProperty, ...)`, or `DragCompletedCommand(saveCommand)` |
| `DragStartedCommand` | `ICommand` | `Bind(Slider.DragStartedCommandProperty, ...)`, or `DragStartedCommand(saveCommand)` |
| `Maximum` | `double` | `Range(0, 100)`, or `Maximum(100)` |
| `MaximumTrackColor` | `Color` | `MaximumTrackColor(Colors.Gray)` |
| `Minimum` | `double` | `Range(0, 100)`, or `Minimum(0.5)` |
| `MinimumTrackColor` | `Color` | `MinimumTrackColor(Colors.SeaGreen)` |
| `ThumbColor` | `Color` | `ThumbColor(Colors.SeaGreen)` |
| `ThumbImageSource` | `ImageSource` | `ThumbImageSource("heart.png")` |
| `Value` | `double` | `BindTwoWay(Slider.ValueProperty, ...)`, or `Value(0.5)` |

## Examples

You can find a `Slider` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/TogglesAndRangesPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [Slider in .NET MAUI](/dotnet/maui/user-interface/controls/slider)
- [Stepper in C# Markup](stepper.md)
- [ProgressBar in C# Markup](progressbar.md)
