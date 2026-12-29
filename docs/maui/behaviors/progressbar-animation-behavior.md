---
title: ProgressBarAnimationBehavior - .NET MAUI Community Toolkit
author: cliffagius
description: "The ProgressBar Animation Behavior animates a ProgressBar from its current Progress value to a provided value over time."
ms.date: 12/25/2026
---

# ProgressBarAnimationBehavior

The ProgressBar Animation Behavior animates a `ProgressBar` from its current Progress value to a provided value over time. The method accepts a `Double` progress value, a `uint` duration in milliseconds and an `Easing` value. The behavior animates only when `Progress` changes while it is attached to the `ProgressBar`.

[!INCLUDE [important note on bindings within behaviors](../includes/behavior-bindings.md)]

## Syntax

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the ProgressBarAnimationBehavior

The `ProgressBarAnimationBehavior` can be used as follows in XAML. `Progress` is a `double` property of your view model:

```xaml
<ContentPage 
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
    x:Class="MyLittleApp.MainPage"
    xmlns:vm="clr-namespace:MyLittleApp.ViewModels"
    x:DataType="vm:ViewModel">
     
    <VerticalStackLayout Padding="20" Spacing="10">
        <Label Text="The ProgressBarAnimationBehavior is a behavior that animates a ProgressBar" />

        <ProgressBar x:Name="MyProgressBar">
            <ProgressBar.Behaviors>
                <toolkit:ProgressBarAnimationBehavior
                    x:Name="ProgressBarAnimationBehavior"
                    BindingContext="{Binding Path=BindingContext, Source={x:Reference MyProgressBar}, x:DataType=ProgressBar}"
                    Progress="{Binding Progress}"
                    Length="250"/>
            </ProgressBar.Behaviors>
        </ProgressBar>
    </VerticalStackLayout>
</ContentPage>
```

![A progress bar on iOS that moves to 25, 50 and 75 percent, each time with a short animation.](../images/behaviors/progressbar-animation-behavior-progress.gif)

### C#

The `ProgressBarAnimationBehavior` can be used as follows in C#. The sample sets `Progress` when the page is loaded, so that the user sees the animation:

```csharp
using CommunityToolkit.Maui.Behaviors;

class ProgressBarAnimationBehaviorPage : ContentPage
{
    public ProgressBarAnimationBehaviorPage()
    {
        var progressBar = new ProgressBar();

        var behavior = new ProgressBarAnimationBehavior()
        {
            Length = 250
        };

        progressBar.Behaviors.Add(behavior);

        Loaded += (sender, e) => behavior.Progress = 0.75;

        Padding = 20;
        Content = progressBar;
    }
}
```

### C# Markup

Our [`CommunityToolkit.Maui.Markup`](../markup/markup.md) package provides a much more concise way to use this `Behavior` in C#.

```csharp
using CommunityToolkit.Maui.Behaviors;
using CommunityToolkit.Maui.Markup;

class ProgressBarAnimationBehaviorPage : ContentPage
{
    public ProgressBarAnimationBehaviorPage()
    {
        var behavior = new ProgressBarAnimationBehavior
        {
            Length = 250
        };

        Padding = 20;
        Content = new ProgressBar()
        .Behaviors(behavior);

        Loaded += (sender, e) => behavior.Progress = 0.75;
    }
}
```

## Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| Progress | Double  | New Progress value to animate to as a percentage with 1 being 100% so 0.75 is 75%. Must be from 0 to 1; another value throws an `ArgumentOutOfRangeException`. |
| Length | uint | Duration in milliseconds. The default is `500`. |
| Easing | `Easing` | The easing function of the animation. The default is `Easing.Linear`. See [Easing](/dotnet/maui/user-interface/animation/easing). |

## Events

|Event | Description  |
|---------|---------|
| `AnimationCompleted` | Occurs when the animation to the new `Progress` has finished. |

## Examples

You can find an example of this behavior in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Behaviors/ProgressBarAnimationBehaviorPage.xaml).

## API

You can find the source code for `ProgressBarAnimationBehavior` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Behaviors/ProgressBarAnimationBehavior.shared.cs).
