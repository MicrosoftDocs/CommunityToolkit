---
title: RubberBandAnimation - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: The RubberBandAnimation stretches a VisualElement wide and flat, then tall and thin, and wobbles it back to rest like a plucked rubber band.
ms.date: 12/25/2026
---

# RubberBandAnimation

The `RubberBandAnimation` stretches a `VisualElement` wide and flat, snaps it tall and thin and then wobbles it back to rest like a plucked rubber band.

## Syntax

### XAML

For use within XAML the `RubberBandAnimation` must be used in conjunction with the [`AnimationBehavior`](../behaviors/animation-behavior.md).

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the RubberBandAnimation

```xaml
<ContentPage
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
    x:Class="MyLittleApp.MainPage">

    <Label Text="Tap this Label" HorizontalOptions="Center" VerticalOptions="Center">
        <Label.Behaviors>
            <toolkit:AnimationBehavior AnimateOnTap="True">
                <toolkit:AnimationBehavior.AnimationType>
                    <toolkit:RubberBandAnimation />
                </toolkit:AnimationBehavior.AnimationType>
            </toolkit:AnimationBehavior>
        </Label.Behaviors>
    </Label>

</ContentPage>
```

![The label "Tap this Label" gets wide and flat, then tall and thin, and wobbles back to its normal shape.](../images/animations/rubber-band-animation.gif)

### C#

The `RubberBandAnimation` can be used as follows in C#, here from a `Button.Clicked` handler:

```csharp
using CommunityToolkit.Maui.Animations;

namespace MyLittleApp;

public partial class MainPage : ContentPage
{
    public MainPage() => InitializeComponent();

    async void OnAnimateClicked(object? sender, EventArgs e)
    {
        var animation = new RubberBandAnimation();

        await animation.Animate(TitleLabel);
    }
}
```

`TitleLabel` and `OnAnimateClicked` come from the page's XAML: a `Label` with `x:Name="TitleLabel"` and a `Button` with `Clicked="OnAnimateClicked"`, inside a layout such as `VerticalStackLayout`.

## Properties

| Property | Type | Description | Default value |
|----------|------|-------------|---------------|
| Length | `uint` | The time, in milliseconds, over which to animate. | `1000` |
| Easing | [Easing](xref:Microsoft.Maui.Easing) | The easing function applied to the progress of the whole animation. See [Behavior](#behavior). | `Easing.Linear` |

The animation never writes `NaN` or infinity, even when the `Easing` returns one.

## Behavior

- Changes only `ScaleX` and `ScaleY` (not `Scale`), relative to the view's own values, and returns them when it ends. If something else sets them during the run, they keep those values instead (see [Behavior shared by the toolkit's animations](index.md#behavior-shared-by-the-toolkits-animations)).
- A view runs only one of `BounceAnimation`, `HeartbeatAnimation`, `RubberBandAnimation`, `ShakeAnimation`, `SwingAnimation`, `TadaAnimation` and `WobbleAnimation` at a time. Starting any of them, including this one again, stops the one that is running and returns the view to its original values first. `CancelAnimations()` does not stop this animation: cancel the token or trigger an `AnimationBehavior` instead. See [Bounce, Heartbeat, RubberBand, Shake, Swing, Tada and Wobble](index.md#bounce-heartbeat-rubberband-shake-swing-tada-and-wobble).
- Calling `Animate` stops a running `ScaleXToAsync` or `ScaleYToAsync` of the view.
- A `ScaleXToAsync` or `ScaleYToAsync` of yours that starts while the animation runs stops it: the animation ends in its next frame, `Animate` completes, the other axis returns to its original scale, and the view keeps the scale your animation reaches.
- Cancelling the token mid-run returns the view to its original values, then the awaited `Animate` throws `OperationCanceledException`. A token that is already cancelled throws before the view changes. Through `AnimationBehavior`, the command ends without an exception.
- `Easing` applies to the progress of the whole animation, not to each movement, so use one that stays within 0 to 1 and only increases, such as `Linear`, `SinInOut` or `CubicOut`. `SpringOut` plays every movement early, then holds the view still until `Length` ends. `BounceOut` runs through the movements in about the first third of `Length`, then moves the view back and forth within the last one. `SpringIn` holds the view still until late in the run. The view still ends at its original values.

## Examples

You can find an example of this animation in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Behaviors/AnimationBehaviorPage.xaml).

## API

You can find the source code for `RubberBandAnimation` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Animations/RubberBandAnimation.shared.cs).
