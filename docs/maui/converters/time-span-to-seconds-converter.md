---
title: TimeSpanToSecondsConverter - .NET MAUI Community Toolkit
author: bijington
description: "The TimeSpanToSecondsConverter is a converter that allows users to convert a TimeSpan to a number of seconds and back."
ms.date: 12/25/2026
---

# TimeSpanToSecondsConverter

The `TimeSpanToSecondsConverter` is a converter that allows users to convert a `TimeSpan` to a `double` number of seconds and back. It is useful when binding a `TimeSpan` to a control that works with numbers, such as a `Slider`.

The `Convert` method returns the total number of seconds of the supplied `TimeSpan`.

The `ConvertBack` method returns the `TimeSpan` for the supplied number of seconds.

[!INCLUDE [common converter properties](../includes/communitytoolkit-converter.md)]

## Syntax

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the TimeSpanToSecondsConverter

In these samples, the page's `BindingContext` is a `ViewModel` with a `TimeSpan` property named `Duration`.

The `TimeSpanToSecondsConverter` can be used as follows in XAML:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
             xmlns:vm="clr-namespace:MyLittleApp.ViewModels"
             x:DataType="vm:ViewModel"
             x:Class="MyLittleApp.MainPage">

    <ContentPage.Resources>
        <ResourceDictionary>
            <toolkit:TimeSpanToSecondsConverter x:Key="TimeSpanToSecondsConverter" />
        </ResourceDictionary>
    </ContentPage.Resources>

    <Slider Maximum="3600"
            Value="{Binding Duration, Converter={StaticResource TimeSpanToSecondsConverter}}" />

</ContentPage>
```

### C#

The `TimeSpanToSecondsConverter` can be used as follows in C#:

```csharp
using CommunityToolkit.Maui.Converters;

class TimeSpanToSecondsConverterPage : ContentPage
{
    public TimeSpanToSecondsConverterPage()
    {
        var slider = new Slider { Maximum = 3600 };

        slider.SetBinding(
            Slider.ValueProperty,
            static (ViewModel vm) => vm.Duration,
            converter: new TimeSpanToSecondsConverter());

        Content = slider;
    }
}
```

### C# Markup

Our [`CommunityToolkit.Maui.Markup`](../markup/markup.md) package provides a much more concise way to use this converter in C#.

```csharp
using CommunityToolkit.Maui.Converters;
using CommunityToolkit.Maui.Markup;

class TimeSpanToSecondsConverterPage : ContentPage
{
    public TimeSpanToSecondsConverterPage()
    {
        Content = new Slider { Maximum = 3600 }
            .Bind<Slider, ViewModel, TimeSpan, double>(
                Slider.ValueProperty,
                static (ViewModel vm) => vm.Duration,
                static (ViewModel vm, TimeSpan duration) => vm.Duration = duration,
                converter: new TimeSpanToSecondsConverter());
    }
}
```

## API

You can find the source code for `TimeSpanToSecondsConverter` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Converters/TimeSpanToSecondsConverter.shared.cs).
