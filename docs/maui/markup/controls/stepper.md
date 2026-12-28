---
title: Stepper in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Create a .NET MAUI Stepper in C# Markup, set its range and step, show and bind its value, react when it changes, and set its position and look.
ms.date: 12/25/2026
---

# Stepper in C# Markup

The following page shows a stepper for the number of guests, with a label next to it that shows the current value:

```csharp
using System.ComponentModel;
using CommunityToolkit.Maui.Markup;
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

class BookingPage : ContentPage
{
    public BookingPage(BookingViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new Grid
        {
            ColumnDefinitions = Columns.Define(Star, Auto),
            Children =
            {
                new Label().FontSize(18).Row(0).Column(0).CenterVertical()
                    .Bind(
                        Label.TextProperty,
                        static (BookingViewModel vm) => vm.Guests,
                        stringFormat: "Guests: {0}"),

                new Stepper { Maximum = 12, Minimum = 1 }
                    .Row(0).Column(1)
                    .Bind(
                        Stepper.ValueProperty,
                        static (BookingViewModel vm) => vm.Guests,
                        static (BookingViewModel vm, int guests) => vm.Guests = guests)
            }
        }.Padding(24).Top();
    }
}

class BookingViewModel : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler? PropertyChanged;

    public int Guests
    {
        get;
        set { field = value; PropertyChanged?.Invoke(this, new(nameof(Guests))); }
    } = 4;
}
```

![A row with the text Guests: 4 on the left and a stepper with a minus and a plus button on the right](../../images/markup/stepper-guests.png)

Each method returns the [`Stepper`](xref:Microsoft.Maui.Controls.Stepper), so you can chain them. Properties without a method, such as `Maximum`, go in the braces after `new Stepper`. [Properties](#properties) lists both kinds.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Range and step

A stepper goes from `Minimum` to `Maximum`, by default from 0 to 100. Each tap changes `Value` by `Increment`, by default 1:

```csharp
new Stepper { Maximum = 500, Minimum = 150, Increment = 50 };
```

The order matters. `Minimum` can't be above `Maximum` at any moment, and a value that breaks this rule is ignored without an error. Set `Maximum` first. When `Maximum` is below 0, set `Minimum` first.

`Value` always stays in the range. A value outside it moves to the nearest end.

## Current value

A `Stepper` shows only its two buttons, so show the value in a label. To do that without a view model, bind the label to the stepper itself. `Assign` keeps the stepper in a variable, and `source` makes it the source of the binding:

```csharp
new HorizontalStackLayout()
    .Children(
        new Stepper { Maximum = 10 }.CenterVertical().Assign(out Stepper stepper),

        new Label().CenterVertical().Bind(
            Label.TextProperty,
            static (Stepper control) => control.Value,
            source: stepper,
            stringFormat: "{0} items"));
```

## Bindings

`Bind` connects `Value` to a property of the view model. The second lambda saves the user's choice:

```csharp
new Stepper()
    .Bind(
        Stepper.ValueProperty,
        static (CartViewModel vm) => vm.Quantity,
        static (CartViewModel vm, int quantity) => vm.Quantity = quantity);
```

Without the second lambda, the user's change doesn't reach the view model. The stepper's value changes when the view model raises `PropertyChanged`.

`Value` is a `double`. The property of the view model can be a `double` or an `int`.

In this sample and the next ones, `CartViewModel` stands for your own view model. It must be the stepper's binding context: set it as the `BindingContext` of the page, as in the first sample.

The lambda must name a property, such as `vm.Quantity`. Logic, such as `vm.Quantity + 1`, compiles but throws an `InvalidOperationException`. To change the value, add `convert`. When the binding also writes to the view model, add `convertBack` too: without it, the user's change doesn't reach the view model.

`Maximum` can come from the view model too. Bind it before `Value`:

```csharp
new Stepper()
    .Bind(Stepper.MaximumProperty, static (CartViewModel vm) => vm.Stock)
    .Bind(
        Stepper.ValueProperty,
        static (CartViewModel vm) => vm.Quantity,
        static (CartViewModel vm, int quantity) => vm.Quantity = quantity);
```

The stepper lowers a value above `Maximum` and writes the lowered value to the view model. So when both change, change `Stock` first.

When your view model limits the number, set `Maximum` too. For the reason, see [When the view model changes the value](../bindings.md#when-the-view-model-changes-the-value).

For more, see [Bindings](../bindings.md).

## Events

A `Stepper` raises `ValueChanged` when `Value` changes, whether the user, your code or a binding changes it. `Invoke` gives you the stepper, so you can subscribe in the same chain:

```csharp
class FontSizePage : ContentPage
{
    readonly Label preview = new Label().Text("Preview").FontSize(16);

    public FontSizePage()
    {
        Content = new VerticalStackLayout()
            .Padding(24)
            .Children(
                preview,
                new Stepper { Maximum = 40, Minimum = 10, Value = 16 }
                    .Invoke(stepper => stepper.ValueChanged += HandleFontSizeChanged));
    }

    void HandleFontSizeChanged(object? sender, ValueChangedEventArgs e)
    {
        preview.FontSize = e.NewValue;
    }
}
```

`e.OldValue` and `e.NewValue` are the values before and after the change.

A `Stepper` has no command, and `BindCommand` throws an `ArgumentException` on it. With a view model, bind `Value` and do the work in the setter of the property.

For more, see [Events](../events.md).

## Colors

A `Stepper` has no color properties for its buttons. `BackgroundColor` colors the area behind them. On iOS, the signs are black in the light theme and white in the dark theme, so pick a color that shows both, such as sea green:

```csharp
new Stepper()
    .BackgroundColor(Colors.SeaGreen);
```

For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new Stepper()
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

## Position

A stepper can fill the space that its layout gives it, so position it where you want it:

```csharp
new Stepper()
    .End()
    .CenterVertical();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new Stepper()
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. The stepper changes when the theme changes:

```csharp
new Stepper()
    .AppThemeBinding(Stepper.BackgroundColorProperty, Colors.LightGray, Colors.DimGray);
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<Stepper>` holds property values that several steppers share:

```csharp
static class StepperStyles
{
    public static Style<Stepper> Quantity { get; } = new(
        (Stepper.MaximumProperty, 20.0),
        (Stepper.MinimumProperty, 1.0),
        (View.VerticalOptionsProperty, LayoutOptions.Center));
}
```

```csharp
new Stepper()
    .Style(StepperStyles.Quantity);
```

Give each value the type of its property. List `Maximum` before `Minimum`, as in the braces.

If you also bind `Value`, call `Style` before `Bind`. A style that sets `Maximum` or `Minimum` after `Bind` can come too late: the stepper has then already moved the value into its old range and written it to the view model. A style in the `Resources` of a page is also applied after `Bind`. With such a style, set the range in the braces of the stepper.

To use the style for every stepper of the app, add it in the constructor of your `App` class, after `InitializeComponent()`:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(StepperStyles.Quantity);
    }

    // Keep the rest of your App class.
}
```

A second `Style` call replaces the first one.

For more, see [Styles](../styles.md).

## Disable or hide

To disable a stepper while a value can't be changed, bind `IsEnabled`:

```csharp
new Stepper()
    .Bind(Stepper.IsEnabledProperty, static (CartViewModel vm) => vm.CanChangeQuantity);
```

For a value that doesn't change, use `IsEnabled(false)`. `IsVisible(false)` hides the stepper.

A disabled stepper that sets its own colors can look like an enabled one. To give it a different look, use [visual states](../styles.md#visual-states).

## Accessibility and UI tests

A stepper has no text, so say what it changes in a label next to it, as in the first sample. Don't set `SemanticDescription` or `SemanticHint` on the stepper: on iOS, a screen reader currently can't reach its two buttons then ([dotnet/maui#11762](https://github.com/dotnet/maui/issues/11762)).

`AutomationId` is the name that UI tests use to find the stepper:

```csharp
new Stepper()
    .AutomationId("QuantityStepper");
```

For more, see [Accessibility](../accessibility.md).

## Properties

`Stepper` itself declares these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `Stepper` property | Type | In C# Markup |
| ------------------ | ---- | ------------ |
| `Increment` | `double` | `new Stepper { Increment = 5 }` |
| `Maximum` | `double` | `new Stepper { Maximum = 20 }` |
| `Minimum` | `double` | `new Stepper { Minimum = 1 }` |
| `Value` | `double` | `Bind(Stepper.ValueProperty, ...)`, or `new Stepper { Value = 2 }` |

## Examples

You can find more C# Markup code in the pages of the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/tree/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [Stepper in .NET MAUI](/dotnet/maui/user-interface/controls/stepper)
- [Slider in C# Markup](slider.md)
