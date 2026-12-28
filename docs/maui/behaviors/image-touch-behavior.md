---
title: ImageTouchBehavior - .NET MAUI Community Toolkit
author: bijington
description: The ImageTouchBehavior extends the TouchBehavior by providing the ability to customize Image elements based on touch, mouse click and hover events.
ms.date: 12/25/2026
---

# ImageTouchBehavior

The `ImageTouchBehavior` extends the `TouchBehavior` by providing the ability to customize `Image` elements based on touch, mouse click and hover events. The `ImageTouchBehavior` implementation makes it possible to customize the `Source` property of the `Image` element that it is attached to.

> [!NOTE]
> For further customization options in the `ImageTouchBehavior` please refer to the [`TouchBehavior`](./touch-behavior.md) implementation that this `Behavior` extends.

[!INCLUDE [important note on bindings within behaviors](../includes/behavior-bindings.md)]

## Syntax

The following examples show how to add the `ImageTouchBehavior` to an `Image` and toggle between the `DefaultImageSource`, `HoveredImageSource` and the `PressedImageSource` when the users interacts with the image by either touch based or mouse based interactions.

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the ImageTouchBehavior

In the samples, `TouchBehaviorBehaviorViewModel` is your view model, which has an `ICommand` property `IncreaseTouchCountCommand`:

```xaml
<ContentPage 
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
    x:Class="CommunityToolkit.Maui.Sample.Pages.Behaviors.TouchBehaviorPage"
    xmlns:vm="clr-namespace:MyLittleApp.ViewModels"
    x:DataType="vm:TouchBehaviorBehaviorViewModel">

    <Image x:Name="TouchImage" HeightRequest="100" WidthRequest="100">
        <Image.Behaviors>
            <toolkit:ImageTouchBehavior
                BindingContext="{Binding Path=BindingContext, Source={x:Reference TouchImage}, x:DataType=Image}"
                Command="{Binding IncreaseTouchCountCommand}"
                DefaultImageSource="button.png"
                HoveredImageSource="button_hovered.png"
                PressedImageSource="button_pressed.png" />
        </Image.Behaviors>
    </Image>

</ContentPage>
```

![An image of a red button on iOS that changes to the image of a pressed button while it is touched.](../images/behaviors/image-touch-behavior-press.gif)

### C#

The `ImageTouchBehavior` can be used as follows in C#:

```csharp
using CommunityToolkit.Maui.Behaviors;

class TouchBehaviorPage : ContentPage
{
    public TouchBehaviorPage(TouchBehaviorBehaviorViewModel viewModel)
    {
        BindingContext = viewModel;

        var image = new Image
        {
            HeightRequest = 100,
            WidthRequest = 100
        };

        var imageTouchBehavior = new ImageTouchBehavior
        {
            Command = viewModel.IncreaseTouchCountCommand,
            DefaultImageSource = "button.png",
            HoveredImageSource = "button_hovered.png",
            PressedImageSource = "button_pressed.png"
        };

        image.Behaviors.Add(imageTouchBehavior);

        Content = image;
    }
}
```

### C# Markup

Our [`CommunityToolkit.Maui.Markup`](../markup/markup.md) package provides a much more concise way to use this `Behavior` in C#.

```csharp
using CommunityToolkit.Maui.Behaviors;
using CommunityToolkit.Maui.Markup;

class TouchBehaviorPage : ContentPage
{
    public TouchBehaviorPage(TouchBehaviorBehaviorViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new Image()
            .Size(100, 100)
            .Behaviors(new ImageTouchBehavior
            {
                Command = viewModel.IncreaseTouchCountCommand,
                DefaultImageSource = "button.png",
                HoveredImageSource = "button_hovered.png",
                PressedImageSource = "button_pressed.png"
            });
    }
}
```

## Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| DefaultImageAspect | [`Aspect`](xref:Microsoft.Maui.Aspect) | Gets or sets the [`Aspect`](xref:Microsoft.Maui.Aspect) in the default mode of interaction - which is essentially no interaction. |
| DefaultImageSource | [`ImageSource`](xref:Microsoft.Maui.Controls.ImageSource) | Gets or sets the [`ImageSource`](xref:Microsoft.Maui.Controls.ImageSource) in the default mode of interaction - which is essentially no interaction. |
| HoveredImageAspect | [`Aspect`](xref:Microsoft.Maui.Aspect) | Gets or sets the [`Aspect`](xref:Microsoft.Maui.Aspect) when the mouse is hovering over the `VisualElement` this `Behavior` is attached to. |
| HoveredImageSource | [`ImageSource`](xref:Microsoft.Maui.Controls.ImageSource) | Gets or sets the [`ImageSource`](xref:Microsoft.Maui.Controls.ImageSource) when the mouse is hovering over the `VisualElement` this `Behavior` is attached to. |
| PressedImageAspect | [`Aspect`](xref:Microsoft.Maui.Aspect) | Gets or sets the [`Aspect`](xref:Microsoft.Maui.Aspect) when the user has pressed down with touch or the mouse on the `VisualElement` this `Behavior` is attached to. |
| PressedImageSource | [`ImageSource`](xref:Microsoft.Maui.Controls.ImageSource) | Gets or sets the [`ImageSource`](xref:Microsoft.Maui.Controls.ImageSource) when the user has pressed down with touch or the mouse on the `VisualElement` this `Behavior` is attached to. |
| ShouldSetImageOnAnimationEnd | `bool` | Gets or sets a value indicating whether the image should be set when the animation ends. |

For the rest of the available properties please refer to the [TouchBehavior properties](./touch-behavior.md#properties) section.

## Examples

You can find an example of this behavior in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Behaviors/TouchBehavior/TouchBehaviorPage.xaml).

## API

You can find the source code for `ImageTouchBehavior` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Behaviors/PlatformBehaviors/ImageTouch/ImageTouchBehavior.shared.cs).
