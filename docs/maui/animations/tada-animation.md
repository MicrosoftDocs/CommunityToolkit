---
title: TadaAnimation - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: The TadaAnimation shrinks a VisualElement with a tilt, grows it while it wiggles and then settles it back to rest.
ms.date: 12/25/2026
---

# TadaAnimation

The `TadaAnimation` shrinks a `VisualElement` with a small tilt, grows it while it wiggles four times and then settles it back to rest.

## Syntax

### XAML

For use within XAML the `TadaAnimation` must be used in conjunction with the [`AnimationBehavior`](../behaviors/animation-behavior.md).

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the TadaAnimation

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
                    <toolkit:TadaAnimation MaximumScale="1.2" RotationAngle="5" />
                </toolkit:AnimationBehavior.AnimationType>
            </toolkit:AnimationBehavior>
        </Label.Behaviors>
    </Label>

</ContentPage>
```

![The label "Tap this Label" shrinks and tilts a little, then grows and wiggles, and returns to its normal size.](../images/animations/tada-animation.gif)

### C#

The `TadaAnimation` can be used as follows in C#, here from a `Button.Clicked` handler:

```csharp
using CommunityToolkit.Maui.Animations;

namespace MyLittleApp;

public partial class MainPage : ContentPage
{
    public MainPage() => InitializeComponent();

    async void OnAnimateClicked(object? sender, EventArgs e)
    {
        var animation = new TadaAnimation
        {
            MaximumScale = 1.2,
            RotationAngle = 5
        };

        await animation.Animate(TitleLabel);
    }
}
```

`TitleLabel` and `OnAnimateClicked` come from the page's XAML: a `Label` with `x:Name="TitleLabel"` and a `Button` with `Clicked="OnAnimateClicked"`, inside a layout such as `VerticalStackLayout`.

## Properties

| Property | Type | Description | Default value |
|----------|------|-------------|---------------|
| MinimumScale | `double` | The factor of the view's scale when it shrinks. | `0.9` |
| MaximumScale | `double` | The factor of the view's scale while it wiggles. | `1.1` |
| RotationAngle | `double` | The angle, in degrees, each wiggle tilts either way. | `3` |
| Length | `uint` | The time, in milliseconds, over which to animate. | `1000` |
| Easing | [Easing](xref:Microsoft.Maui.Easing) | The easing function applied to the progress of the whole animation. See [Behavior](#behavior). | `Easing.Linear` |

Values for `double` properties must be finite numbers: `NaN` and infinity are ignored.

## Behavior

- Changes only `Scale` and `Rotation`, relative to the view's own values, and returns them when it ends. If something else sets them during the run, they keep those values instead (see [Behavior shared by the toolkit's animations](index.md#behavior-shared-by-the-toolkits-animations)).
- A view runs only one of `BounceAnimation`, `HeartbeatAnimation`, `RubberBandAnimation`, `ShakeAnimation`, `SwingAnimation`, `TadaAnimation` and `WobbleAnimation` at a time. Starting any of them, including this one again, stops the one that is running and returns the view to its original values first. `CancelAnimations()` does not stop this animation: cancel the token or trigger an `AnimationBehavior` instead. See [Bounce, Heartbeat, RubberBand, Shake, Swing, Tada and Wobble](index.md#bounce-heartbeat-rubberband-shake-swing-tada-and-wobble).
- Calling `Animate` stops a running `RotateToAsync` or `ScaleToAsync` of the view, including a running [`RotateAnimation`](rotate-animation.md) or [`ScaleAnimation`](scale-animation.md).
- A `ScaleToAsync` or `RotateToAsync` of yours that starts while the animation runs stops it: the animation ends in its next frame, `Animate` completes, whichever of the scale and rotation your animation does not animate returns to its original value, and the view keeps the value your animation reaches.
- Cancelling the token mid-run returns the view to its original values, then the awaited `Animate` throws `OperationCanceledException`. A token that is already cancelled throws before the view changes. Through `AnimationBehavior`, the command ends without an exception.
- `Easing` applies to the progress of the whole animation, not to each movement, so use one that stays within 0 to 1 and only increases, such as `Linear`, `SinInOut` or `CubicOut`. `SpringOut` plays every movement early, then holds the view still until `Length` ends. `BounceOut` runs through the movements in about the first third of `Length`, then moves the view back and forth within the last one. `SpringIn` holds the view still until late in the run. The view still ends at its original values.

## Examples

You can find an example of this animation in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Behaviors/AnimationBehaviorPage.xaml).

## API

You can find the source code for `TadaAnimation` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Animations/TadaAnimation.shared.cs).
