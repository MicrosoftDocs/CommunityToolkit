---
title: RangeSlider - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: "The RangeSlider is a slider with two thumbs that lets the user select a range of numbers, such as a lowest and a highest price."
ms.date: 12/23/2026
---

# RangeSlider

The `RangeSlider` is a slider with two thumbs that lets the user select a range of numbers, such as a lowest and a highest price. The whole line is the track. The part between the two thumbs is the selected range.

| Platform | Control |
| --- | --- |
| Android | The Material `RangeSlider` |
| iOS and Mac Catalyst | A view with two `UISlider`s |
| Windows | A view with two WinUI `Slider`s |

## Basic usage

The following examples create a price filter from 0 to 500, in steps of 5. It runs a search when the user releases a thumb.

Both examples use this view model:

```csharp
using System.Windows.Input;

namespace MyProject.ViewModels;

public class SearchViewModel
{
    public SearchViewModel() => SearchCommand = new Command(Search);

    public double LowestPrice { get; set; }

    public double HighestPrice { get; set; } = 500;

    public ICommand SearchCommand { get; }

    void Search()
    {
        // Search for items priced from LowestPrice to HighestPrice
    }
}
```

`HighestPrice` starts at 500 because a bound value doesn't follow `Maximum`.

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the RangeSlider

```xaml
<ContentPage
    x:Class="MyProject.Pages.SearchPage"
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
    xmlns:viewModels="clr-namespace:MyProject.ViewModels"
    x:DataType="viewModels:SearchViewModel">

    <VerticalStackLayout Padding="20" Spacing="12">
        <toolkit:RangeSlider
            x:Name="PriceSlider"
            Minimum="0"
            Maximum="500"
            StepSize="5"
            LowerValue="{Binding LowestPrice}"
            UpperValue="{Binding HighestPrice}"
            DragCompletedCommand="{Binding SearchCommand}"
            SemanticProperties.Description="Price"
            LowerThumbDescription="Lowest price"
            UpperThumbDescription="Highest price" />

        <Label Text="{Binding LowerValue, Source={x:Reference PriceSlider}, x:DataType=toolkit:RangeSlider, StringFormat='From {0:C0}'}" />
        <Label Text="{Binding UpperValue, Source={x:Reference PriceSlider}, x:DataType=toolkit:RangeSlider, StringFormat='To {0:C0}'}" />
    </VerticalStackLayout>
</ContentPage>
```

### C#

```csharp
using CommunityToolkit.Maui.Views;
using MyProject.ViewModels;

namespace MyProject.Pages;

public class SearchPage : ContentPage
{
    public SearchPage(SearchViewModel viewModel)
    {
        var priceSlider = new RangeSlider
        {
            Minimum = 0,
            Maximum = 500,
            StepSize = 5,
            LowerThumbDescription = "Lowest price",
            UpperThumbDescription = "Highest price"
        };
        SemanticProperties.SetDescription(priceSlider, "Price");

        priceSlider.SetBinding(RangeSlider.LowerValueProperty, static (SearchViewModel vm) => vm.LowestPrice);
        priceSlider.SetBinding(RangeSlider.UpperValueProperty, static (SearchViewModel vm) => vm.HighestPrice);
        priceSlider.SetBinding(RangeSlider.DragCompletedCommandProperty, static (SearchViewModel vm) => vm.SearchCommand);

        var lowestPriceLabel = new Label();
        lowestPriceLabel.SetBinding(Label.TextProperty, static (RangeSlider slider) => slider.LowerValue, source: priceSlider, stringFormat: "From {0:C0}");

        var highestPriceLabel = new Label();
        highestPriceLabel.SetBinding(Label.TextProperty, static (RangeSlider slider) => slider.UpperValue, source: priceSlider, stringFormat: "To {0:C0}");

        BindingContext = viewModel;
        Content = new VerticalStackLayout
        {
            Padding = 20,
            Spacing = 12,
            Children = { priceSlider, lowestPriceLabel, highestPriceLabel }
        };
    }
}
```

## How values behave

- `LowerValue` and `UpperValue` bind `TwoWay` by default.
- Until something sets them, `LowerValue` equals `Minimum` and `UpperValue` equals `Maximum`, and they follow them. A value set in XAML, code, a `Style`, a binding or by the user stops that. When what set it goes away, for example because a `DataTrigger` ends, the value follows again.
- The control never changes a value that your app set, even one outside the range. Only the thumb is drawn at the nearest valid place.
- A value changes when the user moves a thumb.

The control doesn't correct values because, with two-way bindings, a corrected value would overwrite the view model while a page loads or a list row is reused.

For example, with `Minimum` 0 and `Maximum` 500:

| Your app sets `LowerValue`, `UpperValue` | The thumbs show | The properties read |
| --- | --- | --- |
| 100, 900 | 100, 500 | 100, 900 |
| 400, 300 | 300, 300 | 400, 300 |

When the user moves a thumb, both properties get the values that the thumbs show. A tap on a thumb that doesn't move it changes nothing.

If your app needs a value in range, set it yourself:

```csharp
priceSlider.UpperValue = Math.Min(priceSlider.UpperValue, priceSlider.Maximum);
```

While `Minimum` isn't below `Maximum`, as when a range hasn't loaded yet, the user can't move the thumbs.

## Step size

By default, `StepSize` is `null` and the user can select any value. When you set it, the user can select `Minimum`, every `StepSize` counted from `Minimum`, and `Maximum`. The thumb sits on a step during the drag.

`Maximum` can always be selected, also when `StepSize` doesn't divide the range evenly:

| `Minimum` to `Maximum` | `StepSize` | The user can select |
| --- | --- | --- |
| 0 to 10 | 3 | 0, 3, 6, 9, 10 |
| 1 to 10 | 2 | 1, 3, 5, 7, 9, 10 |

A value that your app sets isn't rounded to a step. A `StepSize` that isn't finite and greater than 0 is ignored, and .NET MAUI logs a warning.

## Events and commands

`LowerValueChanged` and `UpperValueChanged` are raised after the value changed: when the user moved the thumb, when your app set the property, and when a value that nothing has set followed `Minimum` or `Maximum`.

A drag runs in this order:

1. `DragStarted`
1. `DragStartedCommand`
1. The value changes
1. `DragCompleted`
1. `DragCompletedCommand`

The commands have no parameter. A command isn't executed when its `CanExecute` returns `false`.

- A tap on a thumb or on the track counts as a short drag.
- A tap on two thumbs that are at the same place raises nothing.
- When the system cancels a drag, both values from before the drag come back, and the drag completes.
- When the control is disabled or its handler disconnects during a drag, the drag completes and the values stay.

If the user moves one thumb while the other value can't be shown, the other value changes first. A handler of the moved value then reads a correct pair.

### Keyboard and screen readers

Keyboard and screen reader changes raise only the value changed events. They don't raise `DragStarted` or `DragCompleted`, and don't run the commands. If those users need the same result, add a button for it, or also handle `LowerValueChanged` and `UpperValueChanged`.

| Key or action | Result |
| --- | --- |
| Tab | Moves from the lower thumb to the upper thumb, then to the next control |
| Left, `-` | Decreases the value. Left increases it in right-to-left |
| Right, `+` | Increases the value. Right decreases it in right-to-left |
| Up, Down | Increases or decreases the value. On Android, they move the focus |
| Page Up, Page Down | Large step |
| Home, End | Moves the thumb as far as it can go toward `Minimum` or `Maximum` |
| Screen reader up and down | Large step on Android, iOS and Mac Catalyst. On Windows, the screen reader chooses the step |

A small step goes to the next step, or is 1% of the range without `StepSize`. A large step is 5% of the range without `StepSize`. With `StepSize`, it's one step when the range has at most 20 steps, and otherwise about a twentieth of the number of steps.

## Appearance

Every color and size property is `null` by default, which gives the platform's own look, also in light, dark and high contrast. Set a property back to `null` to restore it.

```xaml
<toolkit:RangeSlider
    Minimum="100"
    Maximum="200"
    LowerThumbColor="Red"
    UpperThumbColor="Green"
    TrackColor="DarkGray"
    TrackThickness="14"
    TrackCornerRadius="7"
    SelectedRangeColor="Orange"
    SelectedRangeThickness="10"
    SelectedRangeCornerRadius="5" />
```

### Colors

`LowerThumbColor` and `UpperThumbColor` color the thumbs. `TrackColor` colors the track outside the thumbs, and `SelectedRangeColor` colors the selected range.

A thumb whose color you don't set keeps the platform's color. On Windows the color fills the dot inside the thumb, as on `Slider`.

While the control is disabled, it has the platform's disabled look, so the colors that a `Disabled` visual state sets have no effect. Only iOS and Mac Catalyst keep the track colors, at half strength.

### Thickness and corner radius

`SelectedRangeThickness` and `SelectedRangeCornerRadius` use the track's value when you don't set them.

- Sizes are in device-independent units.
- A corner radius of 0 gives straight ends. More than half of the thickness counts as half, which is fully round.
- A negative or non-finite size is ignored, and .NET MAUI logs a warning.
- The thumbs keep their size. The control grows when the track or the selected range needs more height, unless you set `HeightRequest`.

The thumbs hide the ends of the selected range, unless the track is thicker than they are. With Material 3 the ends show beside the gap, and on iOS 26 and later they show through a pressed thumb.

### Size and position

The `RangeSlider` uses all the width that its parent offers. When the parent sets no limit, such as a `HorizontalStackLayout` or an `Auto` column, it's 200 wide.

The thumbs can share a place, but they never cross or push each other. A press on the track moves the nearest thumb there.

## Accessibility

A screen reader names each thumb with `SemanticProperties.Description` followed by the thumb's description, such as "Price, Lowest price". `SemanticProperties.Hint` applies to both thumbs. The screen reader reads the value as a number, not as a percentage.

`LowerThumbDescription` and `UpperThumbDescription` default to "Range start" and "Range end". Only Android translates these defaults. In an app with more than one language, add `xmlns:strings="clr-namespace:MyProject.Resources.Strings"` to the page and set both from your localized resources:

```xaml
<toolkit:RangeSlider
    SemanticProperties.Description="{x:Static strings:AppResources.Price}"
    LowerThumbDescription="{x:Static strings:AppResources.LowestPrice}"
    UpperThumbDescription="{x:Static strings:AppResources.HighestPrice}" />
```

## High to low

To show the highest value on the left, set `FlowDirection` to `RightToLeft`. Drawing, touch and the arrow keys mirror, and `LowerThumbColor` follows the lower thumb to the right.

```xaml
<toolkit:RangeSlider
    Minimum="0"
    Maximum="500"
    FlowDirection="RightToLeft" />
```

`Minimum` must be lower than `Maximum`. Otherwise the user can't move the thumbs. Analyzer `MCT006` warns when both are numbers in XAML or in a C# object initializer. For other values, such as bindings, the control writes one trace warning when the range stays reversed for five seconds.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `Minimum` | `double` | The lowest value the user can select. The default value is 0. |
| `Maximum` | `double` | The highest value the user can select. The default value is 1. |
| `LowerValue` | `double` | The value of the lower thumb. Uses the `TwoWay` binding mode. Follows `Minimum` until set. |
| `UpperValue` | `double` | The value of the upper thumb. Uses the `TwoWay` binding mode. Follows `Maximum` until set. |
| `StepSize` | `double?` | The distance between two values the user can select, counted from `Minimum`. The default, `null`, allows any value. |
| `TrackColor` | `Color?` | The color of the track outside the thumbs. The default, `null`, is the platform's color. |
| `SelectedRangeColor` | `Color?` | The color of the selected range. The default, `null`, is the platform's color. |
| `LowerThumbColor` | `Color?` | The color of the lower thumb. The default, `null`, is the platform's color. |
| `UpperThumbColor` | `Color?` | The color of the upper thumb. The default, `null`, is the platform's color. |
| `TrackThickness` | `double?` | The thickness of the track. The default, `null`, is the platform's thickness. |
| `SelectedRangeThickness` | `double?` | The thickness of the selected range. The default, `null`, is the same as the track. |
| `TrackCornerRadius` | `double?` | The corner radius of both ends of the track. The default, `null`, is the platform's fully round ends. |
| `SelectedRangeCornerRadius` | `double?` | The corner radius of both ends of the selected range. The default, `null`, is `TrackCornerRadius`, or the platform's shape when neither is set. |
| `LowerThumbDescription` | `string?` | What a screen reader calls the lower thumb. The default, `null`, says "Range start". |
| `UpperThumbDescription` | `string?` | What a screen reader calls the upper thumb. The default, `null`, says "Range end". |
| `DragStartedCommand` | `ICommand?` | Executes when the user starts to drag a thumb. |
| `DragCompletedCommand` | `ICommand?` | Executes when the user releases a thumb. |

## Events

| Event | Type | Description |
| --- | --- | --- |
| `LowerValueChanged` | `EventHandler<ValueChangedEventArgs>` | Raised after `LowerValue` changed. |
| `UpperValueChanged` | `EventHandler<ValueChangedEventArgs>` | Raised after `UpperValue` changed. |
| `DragStarted` | `EventHandler` | Raised once when the user starts to drag a thumb, before the values change. |
| `DragCompleted` | `EventHandler` | Raised once when the user releases a thumb, after the last change of the values. |

[`ValueChangedEventArgs`](xref:Microsoft.Maui.Controls.ValueChangedEventArgs) is the .NET MAUI type with the `OldValue` and `NewValue` properties.

## Platform differences

- **Android:** The control looks like the Material slider: Material 2 by default, and Material 3 with `UseMaterial3`. The default .NET MAUI `Slider` is a `SeekBar`, so the two look a little different.
- **Android:** A press on a thumb centers the thumb under the finger. On other platforms, nothing moves until the finger does.
- **Android:** In a page that scrolls, a drag starts at the first sideways movement, or for a tap, when the finger lifts.
- **Android with Material 3:** The gaps beside the thumbs stay, and so do the small corners at the inner ends of the track.
- **Android:** A translucent `SelectedRangeColor` shows the track through it only when the selected range is thinner than the track.
- **Android:** The track keeps its length when you change its thickness. So the thicker the track is, the further from its ends the thumbs stop.
- **Android:** When the track is thicker than a thumb, a thumb at an end has no track beyond it, and the ends of the selected range stay straight unless you set a radius.
- **Android:** When the control is higher than the slider needs, `BackgroundColor` and touch cover only the slider's own height, in the middle.
- **iOS and Mac Catalyst:** Holding a key moves the thumb once. Press the key again for the next step.
- **iOS and Mac Catalyst:** When you set a thumb color back to `null`, the thumb returns to the system's color, not to a color set with `UISlider.Appearance`.

## Coming from the Xamarin Community Toolkit

| Xamarin Community Toolkit | .NET MAUI Community Toolkit |
| --- | --- |
| `MinimumValue`, `MaximumValue` | `Minimum`, `Maximum` |
| `StepValue` (0 for no steps) | `StepSize` (`null` for no steps) |
| `LowerValue`, `UpperValue` | `LowerValue`, `UpperValue` |
| `TrackColor` | `TrackColor` |
| `TrackHighlightColor` | `SelectedRangeColor` |
| `TrackSize` | `TrackThickness`, `SelectedRangeThickness` |
| `TrackRadius` | `TrackCornerRadius`, `SelectedRangeCornerRadius` |
| `ThumbColor` | `LowerThumbColor`, `UpperThumbColor` |
| `LowerThumbColor`, `UpperThumbColor` | `LowerThumbColor`, `UpperThumbColor` |
| `ValueChanged` | `LowerValueChanged`, `UpperValueChanged` |
| `LowerValueChanged`, `UpperValueChanged` | `LowerValueChanged`, `UpperValueChanged` |
| `DragStarted`, `LowerDragStarted`, `UpperDragStarted` | `DragStarted` |
| `DragCompleted`, `LowerDragCompleted`, `UpperDragCompleted` | `DragCompleted` |

The thumb size, thumb radius, thumb view, border color and value label properties have no equivalent.

The Xamarin control also changes the values that your app sets, so that they are in range and on a step. This control never changes them, as described in [How values behave](#how-values-behave).

## Examples

You can find an example of this feature in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Views/RangeSlider/).

## API

You can find the source code for `RangeSlider` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Views/RangeSlider).
