---
title: FlipHorizontalAnimation - .NET MAUI Community Toolkit
author: bijington
description: The FlipHorizontalAnimation flips a VisualElement horizontally and then back to its original orientation.
ms.date: 12/25/2026
---

# FlipHorizontalAnimation

The `FlipHorizontalAnimation` flips a `VisualElement` horizontally: the view rotates around its y-axis to `Rotation` and then back to the y-axis rotation it had before.

## Syntax

### XAML

For use within XAML the `FlipHorizontalAnimation` must be used in conjunction with the [`AnimationBehavior`](../behaviors/animation-behavior.md).

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the FlipHorizontalAnimation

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
                    <toolkit:FlipHorizontalAnimation Rotation="180" />
                </toolkit:AnimationBehavior.AnimationType>
            </toolkit:AnimationBehavior>
        </Label.Behaviors>
    </Label>

</ContentPage>
```

![The label "Tap this Label" turns around its vertical axis until the text is mirrored, and then turns back.](../images/animations/flip-horizontal-animation.gif)

### C#

The `FlipHorizontalAnimation` can be used as follows in C#, here from a `Button.Clicked` handler:

```csharp
using CommunityToolkit.Maui.Animations;

namespace MyLittleApp;

public partial class MainPage : ContentPage
{
    public MainPage() => InitializeComponent();

    async void OnAnimateClicked(object? sender, EventArgs e)
    {
        var animation = new FlipHorizontalAnimation
        {
            Rotation = 180
        };

        await animation.Animate(TitleLabel);
    }
}
```

`TitleLabel` and `OnAnimateClicked` come from the page's XAML: a `Label` with `x:Name="TitleLabel"` and a `Button` with `Clicked="OnAnimateClicked"`, inside a layout such as `VerticalStackLayout`.

## Properties

| Property | Type | Description | Default value |
|----------|------|-------------|---------------|
| Rotation | `double` | The angle, in degrees, about the y-axis to turn the view **to**, not by. | `90` |
| Length | `uint` | The duration of the whole animation: half out, half back, in milliseconds. | `600` |
| Easing | [Easing](xref:Microsoft.Maui.Easing) | The easing function applied to each part of the animation. | `Easing.Linear` |

Values for `double` properties must be finite numbers: `NaN` and infinity are ignored.

## Behavior

- Returns the view to its original y-axis rotation when it ends, unless something else set it during the run (see [Behavior shared by the toolkit's animations](index.md#behavior-shared-by-the-toolkits-animations)).
- When triggered again while it runs, the new run continues from where the view is and ends at the original y-axis rotation, unless something else set it during either run. The earlier run stops without returning the view.
- Cancelling the token mid-run returns the view to its original y-axis rotation, then the awaited `Animate` throws `OperationCanceledException`. A token that is already cancelled throws before the view changes. Through `AnimationBehavior`, the command ends without an exception.
- When it is stopped, for example by `CancelAnimations()` or another `AnimationBehavior` on the same view, the view returns to its original y-axis rotation right after the code that stopped it returns, on the next turn of the UI thread, and then `Animate` completes. If that code starts another animation of the y-axis rotation or sets it, the view does not return.
- If you set the y-axis rotation yourself as you stop it, the view keeps the value you set, even when it is exactly the y-axis rotation the animation had reached.
- With the system's animations off, also when they are switched off mid-run, the view ends at its original y-axis rotation.
- On Windows, a `PlaneProjection` you set yourself, or a `Clip` or `Shadow` you add or remove while the flip runs, can end differently: see [Rare setups](index.md#rare-setups).

## Examples

You can find an example of this animation in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Behaviors/AnimationBehaviorPage.xaml).

## API

You can find the source code for `FlipHorizontalAnimation` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Animations/FlipHorizontalAnimation.shared.cs).
