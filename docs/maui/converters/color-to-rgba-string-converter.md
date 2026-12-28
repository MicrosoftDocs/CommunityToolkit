---
title: ColorToRgbaStringConverter - .NET MAUI Community Toolkit
author: bijington
description: "The ColorToRgbaStringConverter is a converter that allows users to convert a Color value binding to its RGBA string equivalent."
ms.date: 12/25/2026
---

# ColorToRgbaStringConverter

The `ColorToRgbaStringConverter` is a converter that allows users to convert a `Color` value binding to its RGBA `string` equivalent in the format: **RGBA(red,green,blue,alpha)** where **red**, **green** and **blue** will be a value between 0 and 255, and **alpha** is a value between 0 and 1 (e.g. **RGBA(255,0,0,1)** for `Colors.Red`).

The `Convert` method returns the supplied `Color` `value` converted to its RGBA `string` equivalent.

The `ConvertBack` method returns the RGBA `string` `value` converted to a `Color`.

[!INCLUDE [common converter properties](../includes/communitytoolkit-converter.md)]

## Culture

In a binding, the converter formats the alpha value with the binding's `ConverterCulture`, or with `CurrentUICulture` when `ConverterCulture` isn't set. In a culture that uses a comma as the decimal separator, such as `de-DE`, an alpha value of 0.5 is written as `0,5`: `RGBA(255,0,0,0,5)`.

Set `ConverterCulture` to `InvariantCulture` for the documented format, for example `RGBA(255,0,0,0.5)` for `Colors.Red` with an alpha of 0.5:

```xaml
<!-- xmlns:globalization="clr-namespace:System.Globalization;assembly=System.Runtime" -->
<Label Text="{Binding MyFavoriteColor, Converter={StaticResource ColorToRgbaStringConverter}, ConverterCulture={x:Static globalization:CultureInfo.InvariantCulture}}" />
```

Set `x:DataType` on the page, so that the bindings are compiled and also work in a trimmed app.

Calling `ConvertFrom` directly without a culture, or with `null`, returns the same invariant format.

When it converts back, the converter reads strings in the documented format (`RGBA(255,0,0,0.5)`) in every culture. That includes an alpha written with an exponent, such as `RGBA(255,0,0,1.25E-05)`, which `Color.Parse` can't read. The converter writes an alpha below 0.0001 this way, so it converts back on every machine.

The converter also reads a comma-decimal alpha, such as `RGBA(255,0,0,0,5)`, using the culture that it is given. With no culture, or `null`, it uses `CurrentCulture`, so strings that v17.0.0 wrote on a comma-decimal machine still convert back.

> [!IMPORTANT]
> **Behavior change in CommunityToolkit.Maui v18.0.0:** through v17.0.0, calling the converter directly with no culture, or with `null`, used `CultureInfo.CurrentCulture`. On a comma-decimal machine it returned `RGBA(255,0,0,0,5)`, which `Color.Parse` can't read back. From v18.0.0 it returns the invariant format, `RGBA(255,0,0,0.5)`. Bindings are unchanged: they use `ConverterCulture`, or `CurrentUICulture` when it isn't set. To keep the v17.0.0 output when you call the converter from code, pass `CultureInfo.CurrentCulture`.

## Syntax

The following examples will show how to use the `ColorToRgbaStringConverter` to display the RGBA equivalent string of a specific `Color`.

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the ColorToRgbaStringConverter

In these samples, the page's `BindingContext` is a `ViewModel` with a `Color` property named `MyFavoriteColor`.

The `ColorToRgbaStringConverter` can be used as follows in XAML:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
             xmlns:vm="clr-namespace:MyLittleApp.ViewModels"
             x:DataType="vm:ViewModel"
             x:Class="CommunityToolkit.Maui.Sample.Pages.Converters.ColorToRgbaStringConverterPage">

    <ContentPage.Resources>
        <ResourceDictionary>
            <toolkit:ColorToRgbaStringConverter x:Key="ColorToRgbaStringConverter" />
        </ResourceDictionary>
    </ContentPage.Resources>

    <VerticalStackLayout>
        <Label Text="My favourite Color is:" />

        <Label Text="{Binding MyFavoriteColor, Converter={StaticResource ColorToRgbaStringConverter}}" />
    </VerticalStackLayout>

</ContentPage>
```

### C#

The `ColorToRgbaStringConverter` can be used as follows in C#:

```csharp
using CommunityToolkit.Maui.Converters;

class ColorToRgbaStringConverterPage : ContentPage
{
    public ColorToRgbaStringConverterPage()
    {
        var label = new Label();

        label.SetBinding(
            Label.TextProperty,
            static (ViewModel vm) => vm.MyFavoriteColor,
            converter: new ColorToRgbaStringConverter());

        Content = new VerticalStackLayout
        {
            Children =
            {
                new Label { Text = "My favourite Color is:" },
                label
            }
        };
    }
}
```

### C# Markup

Our [`CommunityToolkit.Maui.Markup`](../markup/markup.md) package provides a much more concise way to use this converter in C#.

```csharp
using CommunityToolkit.Maui.Converters;
using CommunityToolkit.Maui.Markup;

class ColorToRgbaStringConverterPage : ContentPage
{
    public ColorToRgbaStringConverterPage()
    {
        Content = new VerticalStackLayout
        {
            Children =
            {
                new Label()
                    .Text("My favourite Color is:"),
                new Label()
                    .Bind<Label, ViewModel, Color, string>(
                        Label.TextProperty,
                        static (ViewModel vm) => vm.MyFavoriteColor,
                        converter: new ColorToRgbaStringConverter())
            }
        };
    }
}
```

## Examples

You can find an example of this converter in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Converters/ColorsConverterPage.xaml).

## API

You can find the source code for `ColorToRgbaStringConverter` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Converters/ColorToStringConverter.shared.cs).
