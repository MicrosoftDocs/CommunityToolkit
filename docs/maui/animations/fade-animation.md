---
title: FadeAnimation - .NET MAUI Community Toolkit
author: bijington
description: The FadeAnimation provides the ability to animate the opacity of a VisualElement from its original opacity to a specified new opacity and then back to the original.
ms.date: 12/25/2026
---

# FadeAnimation

The `FadeAnimation` provides the ability to animate the opacity of a `VisualElement` from its original opacity to a specified new opacity and then back to the original.

## Syntax

### XAML

For use within XAML the `FadeAnimation` must be used in conjunction with the [`AnimationBehavior`](../behaviors/animation-behavior.md).

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the FadeAnimation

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
                    <toolkit:FadeAnimation Opacity="0.5" />
                </toolkit:AnimationBehavior.AnimationType>
            </toolkit:AnimationBehavior>
        </Label.Behaviors>
    </Label>

</ContentPage>
```

![The label "Tap this Label" fades to half of its opacity and back.](../images/animations/fade-animation.gif)

### C#

The `FadeAnimation` can be used as follows in C#, here from a `Button.Clicked` handler:

```csharp
using CommunityToolkit.Maui.Animations;

namespace MyLittleApp;

public partial class MainPage : ContentPage
{
    public MainPage() => InitializeComponent();

    async void OnAnimateClicked(object? sender, EventArgs e)
    {
        var fadeAnimation = new FadeAnimation
        {
            Opacity = 0.5
        };

        await fadeAnimation.Animate(TitleLabel);
    }
}
```

`TitleLabel` and `OnAnimateClicked` come from the page's XAML: a `Label` with `x:Name="TitleLabel"` and a `Button` with `Clicked="OnAnimateClicked"`, inside a layout such as `VerticalStackLayout`.

## Properties

| Property | Type | Description | Default value |
|----------|------|-------------|---------------|
| Opacity | `double` | The opacity to fade to before returning to the view's original opacity. | `0.3` |
| Length | `uint` | The duration of the whole animation, in milliseconds: half to reach `Opacity`, half to return. | `300` |
| Easing | [Easing](xref:Microsoft.Maui.Easing) | The easing function applied to each part of the animation. | `Easing.Linear` |

> [!NOTE]
> From CommunityToolkit.Maui v18.0.0, `Length` covers the whole animation. Through v17.0.0, the animation took twice `Length`. For more information, see [the discussion on GitHub](https://github.com/CommunityToolkit/Maui/discussions/1231).

> [!NOTE]
> From CommunityToolkit.Maui v18.0.0, `Opacity` binds `OneWay` by default. Through v17.0.0, it was `TwoWay`.

Values for `double` properties must be finite numbers: `NaN` and infinity are ignored.

> [!NOTE]
> From CommunityToolkit.Maui v18.0.0, the fade no longer runs `FadeToAsync`, but it uses the same animation name as `FadeToAsync`. So `CancelAnimations()` and your own `FadeToAsync` still stop it, and `AnimationIsRunning` still reports it. What changed from v17.0.0:
>
> - A OneWay binding or a Style on `Opacity` applies again after the fade. Through v17.0.0, the fade left a local value that kept them from applying again.
> - If anything else sets `Opacity` during the fade, the fade ends at that value. Through v17.0.0, the fade overwrote it.
> - The fade shows even while a VisualState or Trigger setter on `Opacity` is active. Through v17.0.0, the fade didn't show while the setter was active.
> - A `PropertyChanged` handler or an `Easing` that throws faults the returned `Task`. Through v17.0.0, the exception was not caught and crashed the app by default.
> - If a fade's token is cancelled before its `Task` ends, the `Task` ends as canceled, even when something else already stopped the fade or it already reached its end. In v17.0.0, it ended as completed.
> - The fade reads `Opacity`, `Length` and `Easing` once, when it starts. Through v17.0.0, a `Length` or `Easing` changed during the fade applied to the fade back.

## Behavior

- Returns the view to its original opacity when it ends, unless something else set it during the run (see [Behavior shared by the toolkit's animations](index.md#behavior-shared-by-the-toolkits-animations)).
- When triggered again while it runs, the new run continues from where the view is and ends at the original opacity, unless something else set it during either run. The earlier run stops without returning the view.
- Cancelling the token mid-run returns the view to its original opacity, then the awaited `Animate` throws `OperationCanceledException`. In v17.0.0, `Animate` returned without an exception and left the view partly faded. A token that is already cancelled throws before the view changes. Through `AnimationBehavior`, the command ends without an exception.
- When it is stopped, for example by `CancelAnimations()` or another `AnimationBehavior` on the same view, the view returns to its original opacity right after the code that stopped it returns, on the next turn of the UI thread, and then `Animate` completes. If that code starts another animation of the opacity or sets it, the view does not return. Through v17.0.0, the view stayed partly faded.
- If you set the opacity yourself as you stop it, the view keeps the value you set, even when it is exactly the opacity the animation had reached.
- With the system's animations off, also when they are switched off mid-run, the view ends at its original opacity.

## Examples

You can find an example of this animation in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Behaviors/AnimationBehaviorPage.xaml).

## API

You can find the source code for `FadeAnimation` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Animations/FadeAnimation.shared.cs).
