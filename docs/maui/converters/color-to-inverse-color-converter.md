---
title: ColorToInverseColorConverter - .NET MAUI Community Toolkit
author: bijington
description: "The ColorToInverseColorConverter is a one way converter that allows users to convert an incoming Color to its inverse."
ms.date: 12/25/2026
---

# ColorToInverseColorConverter

The `ColorToInverseColorConverter` is a one way converter that allows users to convert an incoming `Color` to its inverse.

The `Convert` method returns the supplied `value` converted to its inverse.

The `ConvertBack` method is not supported.

[!INCLUDE [common converter properties](../includes/communitytoolkit-converter.md)]

## Syntax

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the ColorToInverseColorConverter

The `ColorToInverseColorConverter` can be used as follows in XAML:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
             x:Class="CommunityToolkit.Maui.Sample.Pages.Converters.ColorToInverseColorConverterPage"
             BackgroundColor="Navy">

    <ContentPage.Resources>
        <ResourceDictionary>
            <toolkit:ColorToInverseColorConverter x:Key="ColorToInverseColorConverter" />
        </ResourceDictionary>
    </ContentPage.Resources>

    <Label Text="This Text is the inverse of the Background"
           TextColor="{Binding Source={RelativeSource AncestorType={x:Type ContentPage}}, Path=BackgroundColor, x:DataType=ContentPage, Converter={StaticResource ColorToInverseColorConverter}}"
           Padding="20"
           VerticalOptions="Center" />

</ContentPage>
```

![Light yellow text on the dark blue background of the page.](../images/converters/color-to-inverse-color-converter-navy.png)

### C#

The `ColorToInverseColorConverter` can be used as follows in C#:

```csharp
using CommunityToolkit.Maui.Converters;

class ColorToInverseColorConverterPage : ContentPage
{
    public ColorToInverseColorConverterPage()
    {
        BackgroundColor = Colors.Navy;

        var label = new Label
        {
            Text = "This Text is the inverse of the Background",
            Padding = 20,
            VerticalOptions = LayoutOptions.Center
        };

        label.SetBinding(
            Label.TextColorProperty,
            static (ContentPage page) => page.BackgroundColor,
            converter: new ColorToInverseColorConverter(),
            source: this);

        Content = label;
    }
}
```

### C# Markup

Our [`CommunityToolkit.Maui.Markup`](../markup/markup.md) package provides a much more concise way to use this converter in C#.

```csharp
using CommunityToolkit.Maui.Converters;
using CommunityToolkit.Maui.Markup;

class ColorToInverseColorConverterPage : ContentPage
{
    public ColorToInverseColorConverterPage()
    {
        BackgroundColor = Colors.Navy;

        Content = new Label { Text = "This Text is the inverse of the Background" }
            .Bind<Label, ContentPage, Color, Color>(
                Label.TextColorProperty,
                getter: static (ContentPage page) => page.BackgroundColor,
                converter: new ColorToInverseColorConverter(),
                source: this)
            .Padding(20)
            .CenterVertical();
    }
}
```

## Examples

You can find an example of this converter in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Converters/ColorsConverterPage.xaml).

## API

You can find the source code for `ColorToInverseColorConverter` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Converters/ColorToColorConverters.shared.cs).
