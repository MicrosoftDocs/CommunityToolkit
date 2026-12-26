---
title: LazyView - .NET MAUI Community Toolkit
author: kphillpotts
description: The LazyView control allows you to delay the initialization of a View.
ms.date: 12/25/2026
---

# LazyView

The `LazyView` control allows you to delay the initialization of a `View`. You need to provide the type of the `View` that you want to be rendered, using the `x:TypeArguments` XAML namespace attribute, and handle its initialization using the `LoadViewAsync` method. The `HasLazyViewLoaded` property can be examined to determine when the `LazyView` is loaded.

## Syntax

### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

### Using the LazyView

```xaml
<ContentPage
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
    x:Class="CommunityToolkit.Maui.Sample.Pages.Views.LazyViewPage"
    xmlns:local="clr-namespace:MyProject"
    Title="Lazy View">

    <StackLayout Padding="20">
        <toolkit:LazyView x:Name="LazyUserAction" x:TypeArguments="local:LazyTestView" />
        <Button Text="Load View Now" Clicked="LoadLazyView_Clicked" />
    </StackLayout>

</ContentPage>
```

`LazyTestView` is a `View` of your own. It needs a public parameterless constructor, because the `LazyView` creates it.

In your code behind, you can make the view load by calling the `LoadViewAsync` method.

```csharp
async void LoadLazyView_Clicked(object? sender, EventArgs e)
{
    await LazyUserAction.LoadViewAsync();
}
```

## Custom loading

To do your own work while the view loads, derive from `LazyView`. Override `LoadViewAsync`, set `Content`, and call `SetHasLazyViewLoaded(true)`. This example shows an `ActivityIndicator` while it waits:

```csharp
using CommunityToolkit.Maui.Views;

namespace MyProject;

public partial class CustomLazyView<TView> : LazyView where TView : View, new()
{
    public override async ValueTask LoadViewAsync(CancellationToken token = default)
    {
        Content = new ActivityIndicator { IsRunning = true, HorizontalOptions = LayoutOptions.Center };

        // Replace this delay with your own loading work
        await Task.Delay(3000, token);

        Content = new TView { BindingContext = BindingContext };

        SetHasLazyViewLoaded(true);
    }
}
```

In XAML, use `local:CustomLazyView` in place of `toolkit:LazyView`, with the same `x:TypeArguments`.

## Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| HasLazyViewLoaded | bool| Gets the loaded status of the `LazyView`. This property is read-only, and its default binding mode is `BindingMode.OneWayToSource`. A binding without a `Mode` copies its value to the binding source. |


## Methods

|Property  |Return Type  |Description  |
|---------|---------|---------|
| LoadViewAsync | ValueTask| Initialize the `View`. |

## Examples

You can find an example of this feature in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Views/LazyView/).

## API

You can find the source code for `LazyView` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/tree/main/src/CommunityToolkit.Maui/Views/LazyView).
