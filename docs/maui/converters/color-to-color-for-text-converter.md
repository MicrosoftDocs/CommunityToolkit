---
title: ColorToColorForTextConverter - .NET MAUI Community Toolkit
author: bijington
description: "The ColorToColorForTextConverter is a one way converter that allows users to convert an incoming Color to a monochrome value of either Colors.Black or Colors.White based on whether it is determined as being dark for the human eye."
ms.date: 12/25/2026
---

# ColorToColorForTextConverter

The `ColorToColorForTextConverter` is a one way converter that allows users to convert an incoming `Color` to a monochrome value of either `Colors.Black` or `Colors.White` based on whether it is determined as being dark for the human eye.

The `Convert` method returns `Colors.White` when the supplied `value` is dark for the human eye, otherwise `Colors.Black`, so that text is readable on it.

The `ConvertBack` method is not supported.

[!INCLUDE [common converter properties](../includes/communitytoolkit-converter.md)]

## Syntax

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the ColorToColorForTextConverter

The `ColorToColorForTextConverter` can be used as follows in XAML:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
             x:Class="CommunityToolkit.Maui.Sample.Pages.Converters.ColorToColorForTextConverterPage"
             BackgroundColor="Navy">

    <ContentPage.Resources>
        <ResourceDictionary>
            <toolkit:ColorToColorForTextConverter x:Key="ColorToColorForTextConverter" />
        </ResourceDictionary>
    </ContentPage.Resources>

    <Label Text="The Text is showing in an optimum color against the background"
           TextColor="{Binding Source={RelativeSource AncestorType={x:Type ContentPage}}, Path=BackgroundColor, x:DataType=ContentPage, Converter={StaticResource ColorToColorForTextConverter}}"
           Padding="20"
           VerticalOptions="Center" />

</ContentPage>
```

![White text on the dark blue background of the page.](../images/converters/color-to-color-for-text-converter-navy.png)

### C#

The `ColorToColorForTextConverter` can be used as follows in C#:

```csharp
using CommunityToolkit.Maui.Converters;

class ColorToColorForTextConverterPage : ContentPage
{
    public ColorToColorForTextConverterPage()
    {
        BackgroundColor = Colors.Navy;

        var label = new Label
        {
            Text = "The Text is showing in an optimum color against the background",
            Padding = 20,
            VerticalOptions = LayoutOptions.Center
        };

        label.SetBinding(
            Label.TextColorProperty,
            static (ContentPage page) => page.BackgroundColor,
            converter: new ColorToColorForTextConverter(),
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

class ColorToColorForTextConverterPage : ContentPage
{
    public ColorToColorForTextConverterPage()
    {
        BackgroundColor = Colors.Navy;

        Content = new Label { Text = "The Text is showing in an optimum color against the background" }
            .Bind<Label, ContentPage, Color, Color>(
                Label.TextColorProperty,
                static (ContentPage page) => page.BackgroundColor,
                converter: new ColorToColorForTextConverter(),
                source: this)
            .Padding(20)
            .CenterVertical();
    }
}
```

## Examples

You can find an example of this converter in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Converters/ColorsConverterPage.xaml).

## API

You can find the source code for `ColorToColorForTextConverter` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Converters/ColorToColorConverters.shared.cs).
