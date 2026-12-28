---
title: SwingAnimation - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: The SwingAnimation swings a VisualElement like a sign hanging from its top edge.
ms.date: 12/25/2026
---

# SwingAnimation

The `SwingAnimation` swings a `VisualElement` like a sign hanging from its top edge: first `RotationAngle` degrees one way, then back two-thirds the other way, a third each way, and then to rest.

## Syntax

### XAML

For use within XAML the `SwingAnimation` must be used in conjunction with the [`AnimationBehavior`](../behaviors/animation-behavior.md).

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the SwingAnimation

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
                    <toolkit:SwingAnimation RotationAngle="25" />
                </toolkit:AnimationBehavior.AnimationType>
            </toolkit:AnimationBehavior>
        </Label.Behaviors>
    </Label>

</ContentPage>
```

![The label "Tap this Label" swings like a sign that hangs from its top edge, less each time, until it is level again.](../images/animations/swing-animation.gif)

### C#

The `SwingAnimation` can be used as follows in C#, here from a `Button.Clicked` handler:

```csharp
using CommunityToolkit.Maui.Animations;

namespace MyLittleApp;

public partial class MainPage : ContentPage
{
    public MainPage() => InitializeComponent();

    async void OnAnimateClicked(object? sender, EventArgs e)
    {
        var animation = new SwingAnimation
        {
            RotationAngle = 25
        };

        await animation.Animate(TitleLabel);
    }
}
```

`TitleLabel` and `OnAnimateClicked` come from the page's XAML: a `Label` with `x:Name="TitleLabel"` and a `Button` with `Clicked="OnAnimateClicked"`, inside a layout such as `VerticalStackLayout`.

## Properties

| Property | Type | Description | Default value |
|----------|------|-------------|---------------|
| RotationAngle | `double` | The angle, in degrees, of the first swing. The next swings are -2/3, +1/3 and -1/3 of it. A positive value swings clockwise first; a negative value swings counterclockwise first. | `15` |
| Length | `uint` | The time, in milliseconds, over which to animate. | `1000` |
| Easing | [Easing](xref:Microsoft.Maui.Easing) | The easing function applied to the progress of the whole animation. See [Behavior](#behavior). | `Easing.Linear` |

Values for `double` properties must be finite numbers: `NaN` and infinity are ignored.

## Behavior

- Changes `Rotation`, relative to the view's own rotation, and sets `AnchorY` to `0` (the top edge) while it runs. Both return to their original values when it ends. If something else sets the rotation during the run, the rotation keeps that value instead (see [Behavior shared by the toolkit's animations](index.md#behavior-shared-by-the-toolkits-animations)). A view whose original `Scale` or `ScaleY` is not 1, or whose original `Rotation`, `RotationX` or `RotationY` is not 0, appears shifted while the anchor is at the top.
- A view runs only one of `BounceAnimation`, `HeartbeatAnimation`, `RubberBandAnimation`, `ShakeAnimation`, `SwingAnimation`, `TadaAnimation` and `WobbleAnimation` at a time. Starting any of them, including this one again, stops the one that is running and returns the view to its original values first. `CancelAnimations()` does not stop this animation: cancel the token or trigger an `AnimationBehavior` instead. See [Bounce, Heartbeat, RubberBand, Shake, Swing, Tada and Wobble](index.md#bounce-heartbeat-rubberband-shake-swing-tada-and-wobble).
- Calling `Animate` stops a running `RotateToAsync` of the view, including a running [`RotateAnimation`](rotate-animation.md).
- A `RotateToAsync` of yours that starts while the animation runs stops it: the animation ends in its next frame, `Animate` completes, `AnchorY` returns to its original value, and the view keeps the rotation your `RotateToAsync` reaches.
- Cancelling the token mid-run returns the view to its original values, then the awaited `Animate` throws `OperationCanceledException`. A token that is already cancelled throws before the view changes. Through `AnimationBehavior`, the command ends without an exception.
- `Easing` applies to the progress of the whole animation, not to each movement, so use one that stays within 0 to 1 and only increases, such as `Linear`, `SinInOut` or `CubicOut`. `SpringOut` plays every movement early, then holds the view still until `Length` ends. `BounceOut` runs through the movements in about the first third of `Length`, then moves the view back and forth within the last one. `SpringIn` holds the view still until late in the run. The view still ends at its original values.

## Examples

You can find an example of this animation in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Behaviors/AnimationBehaviorPage.xaml).

## API

You can find the source code for `SwingAnimation` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Animations/SwingAnimation.shared.cs).
