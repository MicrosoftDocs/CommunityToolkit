---
title: BoolToObjectConverter - .NET MAUI Community Toolkit
author: bijington
description: "The BoolToObjectConverter is a converter that allows users to convert a bool value binding to a specific object."
ms.date: 12/25/2026
---

# BoolToObjectConverter

The `BoolToObjectConverter` is a converter that allows users to convert a `bool` value binding to a specific object. By providing both a TrueObject and a FalseObject in the converter the appropriate object will be returned depending on the value of the binding.

The `Convert` method returns the `TrueObject` if the supplied `value` is `true` or the `FalseObject` otherwise.

The `ConvertBack` method returns `true` if the supplied `value` is equal to the `TrueObject` or `false` otherwise.

[!INCLUDE [common converter properties](../includes/communitytoolkit-converter.md)]

## Syntax

The following examples will show how to use the `BoolToObjectConverter` to change the background of an `Entry` control based on the specific value of a bound property `IsValid` is `true` or `false`.

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the BoolToObjectConverter

In these samples, the page's `BindingContext` is a `ViewModel` with a `bool` property named `IsValid`.

The `BoolToObjectConverter` can be used as follows in XAML:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
             xmlns:vm="clr-namespace:MyLittleApp.ViewModels"
             x:DataType="vm:ViewModel"
             x:Class="CommunityToolkit.Maui.Sample.Pages.Converters.BoolToObjectConverterPage">

    <ContentPage.Resources>
        <ResourceDictionary>
            <SolidColorBrush x:Key="TrueColorBrush">Green</SolidColorBrush>
            <SolidColorBrush x:Key="FalseColorBrush">Red</SolidColorBrush>

            <toolkit:BoolToObjectConverter x:Key="IsValidConverter" 
                TrueObject="{StaticResource TrueColorBrush}" 
                FalseObject="{StaticResource FalseColorBrush}"/>
        </ResourceDictionary>
    </ContentPage.Resources>

    <Entry Background="{Binding IsValid, Converter={StaticResource IsValidConverter}}"
           Margin="20"
           VerticalOptions="Center" />

</ContentPage>
```

![The background of the entry changes from red to green when IsValid becomes true.](../images/converters/bool-to-object-converter-valid.gif)

### C#

The `BoolToObjectConverter` can be used as follows in C#:

```csharp
using CommunityToolkit.Maui.Converters;

class BoolToObjectConverterPage : ContentPage
{
    public BoolToObjectConverterPage()
    {
        var entry = new Entry { Margin = 20, VerticalOptions = LayoutOptions.Center };

        entry.SetBinding(
            Entry.BackgroundProperty,
            static (ViewModel vm) => vm.IsValid,
            converter: new BoolToObjectConverter
            {
                TrueObject = new SolidColorBrush(Colors.Green),
                FalseObject = new SolidColorBrush(Colors.Red)
            });

        Content = entry;
    }
}
```

### C# Markup

Our [`CommunityToolkit.Maui.Markup`](../markup/markup.md) package provides a much more concise way to use this converter in C#.

```csharp
using CommunityToolkit.Maui.Converters;
using CommunityToolkit.Maui.Markup;

class BoolToObjectConverterPage : ContentPage
{
    public BoolToObjectConverterPage()
    {
        Content = new Entry()
            .Margin(20)
            .CenterVertical()
            .Bind<Entry, ViewModel, bool, Brush>(
                Entry.BackgroundProperty,
                static (ViewModel vm) => vm.IsValid,
                converter: new BoolToObjectConverter
                {
                    TrueObject = new SolidColorBrush(Colors.Green),
                    FalseObject = new SolidColorBrush(Colors.Red)
                });
    }
}
```

## Examples

You can find an example of this converter in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Converters/BoolToObjectConverterPage.xaml).

## API

You can find the source code for `BoolToObjectConverter` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Converters/BoolToObjectConverter.shared.cs).
