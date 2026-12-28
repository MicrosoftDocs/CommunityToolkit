---
title: WobbleAnimation - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: The WobbleAnimation sways a VisualElement from side to side with a matching tilt, each sway smaller than the last.
ms.date: 12/25/2026
---

# WobbleAnimation

The `WobbleAnimation` sways a `VisualElement` from side to side with a matching tilt. Each sway is smaller than the last, until the view settles.

## Syntax

### XAML

For use within XAML the `WobbleAnimation` must be used in conjunction with the [`AnimationBehavior`](../behaviors/animation-behavior.md).

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the WobbleAnimation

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
                    <toolkit:WobbleAnimation Distance="40" RotationAngle="8" />
                </toolkit:AnimationBehavior.AnimationType>
            </toolkit:AnimationBehavior>
        </Label.Behaviors>
    </Label>

</ContentPage>
```

![The label "Tap this Label" sways to the left and right and tilts, less each time, until it is back in its place.](../images/animations/wobble-animation.gif)

### C#

The `WobbleAnimation` can be used as follows in C#, here from a `Button.Clicked` handler:

```csharp
using CommunityToolkit.Maui.Animations;

namespace MyLittleApp;

public partial class MainPage : ContentPage
{
    public MainPage() => InitializeComponent();

    async void OnAnimateClicked(object? sender, EventArgs e)
    {
        var animation = new WobbleAnimation
        {
            Distance = 40,
            RotationAngle = 8
        };

        await animation.Animate(TitleLabel);
    }
}
```

`TitleLabel` and `OnAnimateClicked` come from the page's XAML: a `Label` with `x:Name="TitleLabel"` and a `Button` with `Clicked="OnAnimateClicked"`, inside a layout such as `VerticalStackLayout`.

## Properties

| Property | Type | Description | Default value |
|----------|------|-------------|---------------|
| Distance | `double` | The distance of the first sway, in device-independent units. Later sways are 0.8, 0.6, 0.4 and 0.2 of it. A negative value sways to the right first. | `25` |
| RotationAngle | `double` | The angle, in degrees, of the first tilt. Later tilts are 0.6, 0.6, 0.4 and 0.2 of it. A positive value tilts counterclockwise first, matching the sway to the left; a negative value tilts clockwise first. | `5` |
| Length | `uint` | The time, in milliseconds, over which to animate. | `1000` |
| Easing | [Easing](xref:Microsoft.Maui.Easing) | The easing function applied to the progress of the whole animation. See [Behavior](#behavior). | `Easing.Linear` |

Values for `double` properties must be finite numbers: `NaN` and infinity are ignored.

## Behavior

- Changes only `TranslationX` and `Rotation`, relative to the view's own values, and returns them when it ends. If something else sets them during the run, they keep those values instead (see [Behavior shared by the toolkit's animations](index.md#behavior-shared-by-the-toolkits-animations)).
- A view runs only one of `BounceAnimation`, `HeartbeatAnimation`, `RubberBandAnimation`, `ShakeAnimation`, `SwingAnimation`, `TadaAnimation` and `WobbleAnimation` at a time. Starting any of them, including this one again, stops the one that is running and returns the view to its original values first. `CancelAnimations()` does not stop this animation: cancel the token or trigger an `AnimationBehavior` instead. See [Bounce, Heartbeat, RubberBand, Shake, Swing, Tada and Wobble](index.md#bounce-heartbeat-rubberband-shake-swing-tada-and-wobble).
- Calling `Animate` stops a running `RotateToAsync` of the view, including a running [`RotateAnimation`](rotate-animation.md), but not a running `TranslateToAsync`, because `TranslateToAsync` moves both axes as one animation, and stopping it would also stop the other axis partway. The translation still reaches its target, with the sways on top of it, and the view stays at the target when the animation ends. A `TranslateToAsync` that starts while the animation runs also gets the sways on top of it. `AnimationBehavior` does stop it; see [AnimationBehavior](../behaviors/animation-behavior.md).
- A `TranslateToAsync` that begins mid-sway starts from the view's current `TranslationX`, which already includes the sway, so the sway shows twice at first. The extra offset shrinks as the translation moves and is gone when it reaches its target, where the view ends. Likewise, a `TranslationX` you read while the animation runs includes the sway, so a target built from it keeps the sway's offset in the view's final position. To avoid both, start the `TranslateToAsync`, and read any `TranslationX` its target uses, before the animation or after it ends.
- A `RotateToAsync` of yours that starts while the animation runs stops it: the animation ends in its next frame, `Animate` completes, `TranslationX` returns to its original value, and the view keeps the rotation your `RotateToAsync` reaches.
- Cancelling the token mid-run returns the view to its original values, then the awaited `Animate` throws `OperationCanceledException`. A token that is already cancelled throws before the view changes. Through `AnimationBehavior`, the command ends without an exception.
- `Easing` applies to the progress of the whole animation, not to each movement, so use one that stays within 0 to 1 and only increases, such as `Linear`, `SinInOut` or `CubicOut`. `SpringOut` plays every movement early, then holds the view still until `Length` ends. `BounceOut` runs through the movements in about the first third of `Length`, then moves the view back and forth within the last one. `SpringIn` holds the view still until late in the run. The view still ends at its original values.

## Examples

You can find an example of this animation in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Behaviors/AnimationBehaviorPage.xaml).

## API

You can find the source code for `WobbleAnimation` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Animations/WobbleAnimation.shared.cs).
