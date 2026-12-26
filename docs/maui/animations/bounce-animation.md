---
title: BounceAnimation - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: The BounceAnimation hops a VisualElement up and down, with two smaller hops after the first.
ms.date: 12/25/2026
---

# BounceAnimation

The `BounceAnimation` hops a `VisualElement` up, lets it fall and then repeats with two smaller hops. The view slows down on the way up and speeds up on the way down.

## Syntax

### XAML

For use within XAML the `BounceAnimation` must be used in conjunction with the [`AnimationBehavior`](../behaviors/animation-behavior.md).

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the BounceAnimation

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
                    <toolkit:BounceAnimation Distance="50" />
                </toolkit:AnimationBehavior.AnimationType>
            </toolkit:AnimationBehavior>
        </Label.Behaviors>
    </Label>

</ContentPage>
```

![The label "Tap this Label" hops up, falls back and makes two smaller hops.](../images/animations/bounce-animation.gif)

### C#

The `BounceAnimation` can be used as follows in C#, here from a `Button.Clicked` handler:

```csharp
using CommunityToolkit.Maui.Animations;

namespace MyLittleApp;

public partial class MainPage : ContentPage
{
    public MainPage() => InitializeComponent();

    async void OnAnimateClicked(object? sender, EventArgs e)
    {
        var animation = new BounceAnimation
        {
            Distance = 50
        };

        await animation.Animate(TitleLabel);
    }
}
```

`TitleLabel` and `OnAnimateClicked` come from the page's XAML: a `Label` with `x:Name="TitleLabel"` and a `Button` with `Clicked="OnAnimateClicked"`, inside a layout such as `VerticalStackLayout`.

## Properties

| Property | Type | Description | Default value |
|----------|------|-------------|---------------|
| Distance | `double` | The height of the first hop, in device-independent units. A negative value bounces downward. | `30` |
| Length | `uint` | The time, in milliseconds, over which to animate. | `800` |
| Easing | [Easing](xref:Microsoft.Maui.Easing) | The easing function applied to the progress of the whole animation. See [Behavior](#behavior). | `Easing.Linear` |

Values for `double` properties must be finite numbers: `NaN` and infinity are ignored.

## Behavior

- Changes only `TranslationY`, relative to the view's own value, and returns it when it ends. If something else sets it during the run, it keeps that value instead (see [Behavior shared by the toolkit's animations](index.md#behavior-shared-by-the-toolkits-animations)). The second hop is half and the third two-fifteenths of `Distance`.
- A view runs only one of `BounceAnimation`, `HeartbeatAnimation`, `RubberBandAnimation`, `ShakeAnimation`, `SwingAnimation`, `TadaAnimation` and `WobbleAnimation` at a time. Starting any of them, including this one again, stops the one that is running and returns the view to its original values first. `CancelAnimations()` does not stop this animation: cancel the token or trigger an `AnimationBehavior` instead. See [Bounce, Heartbeat, RubberBand, Shake, Swing, Tada and Wobble](index.md#bounce-heartbeat-rubberband-shake-swing-tada-and-wobble).
- Calling `Animate` does not stop a running `TranslateToAsync`, because `TranslateToAsync` moves both axes as one animation, and stopping it would also stop the other axis partway. The translation still reaches its target, with the hops on top of it, and the view stays at the target when the animation ends. A `TranslateToAsync` that starts while the animation runs also gets the hops on top of it. `AnimationBehavior` does stop it; see [AnimationBehavior](../behaviors/animation-behavior.md).
- A `TranslateToAsync` that begins mid-hop starts from the view's current `TranslationY`, which already includes the hop, so the hop shows twice at first. The extra height shrinks as the translation moves and is gone when it reaches its target, where the view ends. Likewise, a `TranslationY` you read while the animation runs includes the hop, so a target built from it keeps the hop's height in the view's final position. To avoid both, start the `TranslateToAsync`, and read any `TranslationY` its target uses, before the animation or after it ends.
- Cancelling the token mid-run returns the view to its original values, then the awaited `Animate` throws `OperationCanceledException`. A token that is already cancelled throws before the view changes. Through `AnimationBehavior`, the command ends without an exception.
- `Easing` applies to the progress of the whole animation, not to each movement, so use one that stays within 0 to 1 and only increases, such as `Linear`, `SinInOut` or `CubicOut`. `SpringOut` plays every movement early, then holds the view still until `Length` ends. `BounceOut` runs through the movements in about the first third of `Length`, then moves the view back and forth within the last one. `SpringIn` holds the view still until late in the run. The view still ends at its original values.

## Examples

You can find an example of this animation in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Behaviors/AnimationBehaviorPage.xaml).

## API

You can find the source code for `BounceAnimation` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Animations/BounceAnimation.shared.cs).
