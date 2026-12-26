---
title: TextCaseConverter - .NET MAUI Community Toolkit
author: bijington
description: "The TextCaseConverter is a one way converter that allows users to convert the casing of an incoming string type binding."
ms.date: 12/25/2026
---

# TextCaseConverter

The `TextCaseConverter` is a one way converter that allows users to convert the casing of an incoming `string` type binding. The `Type` property is used to define what kind of casing will be applied to the string.

The `Convert` method returns the supplied `value` converted to the defined `TextCaseType`. Note that the `TextCaseType` can be supplied in the following ways:
1. as the `ConverterParameter` in the converter binding,
1. as the `Type` property on the converter.

Note that the `ConverterParameter` option will take precedence over the `Type` property.

The `ConvertBack` method is not supported.

[!INCLUDE [common converter properties](../includes/communitytoolkit-converter.md)]

## Culture

In .NET 11, the converter changes the case with the casing rules of the culture that .NET MAUI passes to it: the binding's `ConverterCulture`, which defaults to `CultureInfo.CurrentUICulture`. Only the letter I differs between cultures, in Turkish and Azerbaijani. For example, `Upper` converts `i` to `İ` in `tr-TR`, so `edit` becomes `EDİT` when the UI culture is Turkish.

To keep ASCII casing, set `ConverterCulture` to `CultureInfo.InvariantCulture`:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:glob="clr-namespace:System.Globalization;assembly=System.Runtime"
             xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
             xmlns:vm="clr-namespace:MyLittleApp.ViewModels"
             x:DataType="vm:ViewModel">

    <ContentPage.Resources>
        <toolkit:TextCaseConverter x:Key="TextCaseConverter" Type="Upper" />
    </ContentPage.Resources>

    <Label Text="{Binding MyValue,
                          Converter={StaticResource TextCaseConverter},
                          ConverterCulture={x:Static glob:CultureInfo.InvariantCulture}}" />

</ContentPage>
```

The same in C#:

```csharp
using CommunityToolkit.Maui.Converters;
using System.Globalization;

label.SetBinding(
    Label.TextProperty,
    new Binding(nameof(ViewModel.MyValue), converter: new TextCaseConverter { Type = TextCaseType.Upper })
    {
        ConverterCulture = CultureInfo.InvariantCulture
    });
```

When code calls the converter directly without a culture (`null`), the invariant culture is used.

## Syntax

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the TextCaseConverter

In these samples, the page's `BindingContext` is a `ViewModel` with a `string` property named `MyValue`.

The `TextCaseConverter` can be used as follows in XAML:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
             xmlns:vm="clr-namespace:MyLittleApp.ViewModels"
             x:DataType="vm:ViewModel"
             x:Class="CommunityToolkit.Maui.Sample.Pages.Converters.TextCaseConverterPage">

    <ContentPage.Resources>
        <ResourceDictionary>
            <toolkit:TextCaseConverter x:Key="TextCaseConverter" Type="Upper" />
        </ResourceDictionary>
    </ContentPage.Resources>

    <Label Text="{Binding MyValue, Converter={StaticResource TextCaseConverter}}"
           Padding="20" />

</ContentPage>
```

![The text WELCOME TO .NET MAUI in capital letters, because MyValue is 'Welcome to .NET MAUI'.](../images/converters/text-case-converter-upper.png)

### C#

The `TextCaseConverter` can be used as follows in C#:

```csharp
using CommunityToolkit.Maui.Converters;

class TextCaseConverterPage : ContentPage
{
    public TextCaseConverterPage()
    {
        var label = new Label { Padding = 20 };

        label.SetBinding(
            Label.TextProperty,
            static (ViewModel vm) => vm.MyValue,
            converter: new TextCaseConverter { Type = TextCaseType.Upper });

        Content = label;
    }
}
```

### C# Markup

Our [`CommunityToolkit.Maui.Markup`](../markup/markup.md) package provides a much more concise way to use this converter in C#.

```csharp
using CommunityToolkit.Maui.Converters;
using CommunityToolkit.Maui.Markup;

class TextCaseConverterPage : ContentPage
{
    public TextCaseConverterPage()
    {
        Content = new Label()
            .Bind<Label, ViewModel, string, string>(
                Label.TextProperty,
                static (ViewModel vm) => vm.MyValue,
                converter: new TextCaseConverter { Type = TextCaseType.Upper })
            .Padding(20);
    }
}
```

## Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| Type | `TextCaseType` | The type of casing to apply to the `string` value. The default is `None`. |

### TextCaseType

The `TextCaseType` enumeration defines the following members:

- `None` - Applies no specific formatting to the string.
- `Upper` - Applies upper case formatting to the string.
- `Lower` - Applies lower case formatting to the string.
- `FirstUpperRestLower` - Applies upper case formatting to the first character and then lower case formatting to the remaining string.

## Examples

You can find an example of this converter in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Converters/TextCaseConverterPage.xaml).

## API

You can find the source code for `TextCaseConverter` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Converters/TextCaseConverter.shared.cs).
