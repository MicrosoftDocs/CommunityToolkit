---
title: ShakeAnimation - .NET MAUI Community Toolkit
author: bijington
description: The ShakeAnimation shakes a VisualElement sideways around its original position, with each swing smaller than the last.
ms.date: 12/25/2026
---

# ShakeAnimation

The `ShakeAnimation` shakes a `VisualElement` sideways around its original position. The first swing moves the view `StartFactor` units either way and each following swing is `ReducingAmount` smaller, until the view is back at rest.

## Syntax

### XAML

For use within XAML the `ShakeAnimation` must be used in conjunction with the [`AnimationBehavior`](../behaviors/animation-behavior.md).

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the ShakeAnimation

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
                    <toolkit:ShakeAnimation StartFactor="20" ReducingAmount="4" />
                </toolkit:AnimationBehavior.AnimationType>
            </toolkit:AnimationBehavior>
        </Label.Behaviors>
    </Label>

</ContentPage>
```

![The label "Tap this Label" shakes from side to side with smaller and smaller moves, until it is back in its place.](../images/animations/shake-animation.gif)

### C#

The `ShakeAnimation` can be used as follows in C#, here from a `Button.Clicked` handler:

```csharp
using CommunityToolkit.Maui.Animations;

namespace MyLittleApp;

public partial class MainPage : ContentPage
{
    public MainPage() => InitializeComponent();

    async void OnAnimateClicked(object? sender, EventArgs e)
    {
        var animation = new ShakeAnimation
        {
            StartFactor = 20,
            ReducingAmount = 4
        };

        await animation.Animate(TitleLabel);
    }
}
```

`TitleLabel` and `OnAnimateClicked` come from the page's XAML: a `Label` with `x:Name="TitleLabel"` and a `Button` with `Clicked="OnAnimateClicked"`, inside a layout such as `VerticalStackLayout`.

## Properties

| Property | Type | Description | Default value |
|----------|------|-------------|---------------|
| StartFactor | `double` | The biggest movement of the shake, in device-independent units. A value of `0` or less does not move the view. | `15` |
| ReducingAmount | `double` | The amount each swing is smaller than the previous one. Must be greater than `0`, otherwise `Animate` throws an `ArgumentOutOfRangeException`. Called off the UI thread, `Animate` faults the returned `Task` with it instead. | `5` |
| Length | `uint` | The time, in milliseconds, over which to animate. | `300` |
| Easing | [Easing](xref:Microsoft.Maui.Easing) | The easing function applied to each movement of the shake. | `Easing.Linear` |

Values for `double` properties must be finite numbers: `NaN` and infinity are ignored.

## Behavior

- Changes only `TranslationX`, around the view's own value, and returns it when it ends. If something else sets it during the run, it keeps that value instead (see [Behavior shared by the toolkit's animations](index.md#behavior-shared-by-the-toolkits-animations)).
- A view runs only one of `BounceAnimation`, `HeartbeatAnimation`, `RubberBandAnimation`, `ShakeAnimation`, `SwingAnimation`, `TadaAnimation` and `WobbleAnimation` at a time. Starting any of them, including this one again, stops the one that is running and returns the view to its original values first. `CancelAnimations()` does not stop this animation: cancel the token or trigger an `AnimationBehavior` instead. See [Bounce, Heartbeat, RubberBand, Shake, Swing, Tada and Wobble](index.md#bounce-heartbeat-rubberband-shake-swing-tada-and-wobble).
- Calling `Animate` does not stop a running `TranslateToAsync`, because `TranslateToAsync` moves both axes as one animation, and stopping it would also stop the other axis partway. The translation still reaches its target, with the shake on top of it, and the view stays at the target when the animation ends. A `TranslateToAsync` that starts while the animation runs also gets the shake on top of it. `AnimationBehavior` does stop it; see [AnimationBehavior](../behaviors/animation-behavior.md).
- A `TranslateToAsync` that begins mid-shake starts from the view's current `TranslationX`, which already includes the shake, so the shake's offset shows twice at first. The extra offset shrinks as the translation moves and is gone when it reaches its target, where the view ends. Likewise, a `TranslationX` you read while the animation runs includes the shake's offset, so a target built from it keeps that offset in the view's final position. To avoid both, start the `TranslateToAsync`, and read any `TranslationX` its target uses, before the animation or after it ends.
- Cancelling the token mid-run returns the view to its original values, then the awaited `Animate` throws `OperationCanceledException`. A token that is already cancelled throws before the view changes. Through `AnimationBehavior`, the command ends without an exception.
- `Easing` shapes each movement on a linear timeline, so an overshooting easing overshoots within each movement and never across the whole shake.
- The shake has at most 100 swings; after the 100th the view moves straight back to rest.

## Examples

You can find an example of this animation in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Behaviors/AnimationBehaviorPage.xaml).

## API

You can find the source code for `ShakeAnimation` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Animations/ShakeAnimation.shared.cs).
