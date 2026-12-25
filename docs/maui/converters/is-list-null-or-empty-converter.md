---
title: IsListNullOrEmptyConverter - .NET MAUI Community Toolkit
author: bijington
description: "The IsListNullOrEmptyConverter is a one way converter that converts IEnumerable to a bool value."
ms.date: 12/25/2026
---

# IsListNullOrEmptyConverter

The `IsListNullOrEmptyConverter` is a one way converter that converts `IEnumerable` to a `bool` value. 

The `Convert` method returns `true` when `null` or an empty `IEnumerable` is passed in or `false` otherwise.

The `ConvertBack` method is not supported. For the opposite behavior see the [`IsListNotNullOrEmptyConverter`](is-list-not-null-or-empty-converter.md).

[!INCLUDE [common converter properties](../includes/communitytoolkit-converter.md)]

## Syntax

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the IsListNullOrEmptyConverter

In these samples, the page's `BindingContext` is a `ViewModel` with an `IList<string>` property named `MyList`.

The `IsListNullOrEmptyConverter` can be used as follows in XAML:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
             xmlns:vm="clr-namespace:MyLittleApp.ViewModels"
             x:DataType="vm:ViewModel"
             x:Class="CommunityToolkit.Maui.Sample.Pages.Converters.IsListNullOrEmptyConverterPage">

    <ContentPage.Resources>
        <ResourceDictionary>
            <toolkit:IsListNullOrEmptyConverter x:Key="IsListNullOrEmptyConverter" />
        </ResourceDictionary>
    </ContentPage.Resources>

    <Label Text="The list is empty"
           IsVisible="{Binding MyList, Converter={StaticResource IsListNullOrEmptyConverter}}" />

</ContentPage>
```

### C#

The `IsListNullOrEmptyConverter` can be used as follows in C#:

```csharp
using CommunityToolkit.Maui.Converters;

class IsListNullOrEmptyConverterPage : ContentPage
{
    public IsListNullOrEmptyConverterPage()
    {
        var label = new Label { Text = "The list is empty" };

        label.SetBinding(
            Label.IsVisibleProperty,
            static (ViewModel vm) => vm.MyList,
            converter: new IsListNullOrEmptyConverter());

        Content = label;
    }
}
```

### C# Markup

Our [`CommunityToolkit.Maui.Markup`](../markup/markup.md) package provides a much more concise way to use this converter in C#.

```csharp
using CommunityToolkit.Maui.Converters;
using CommunityToolkit.Maui.Markup;

class IsListNullOrEmptyConverterPage : ContentPage
{
    public IsListNullOrEmptyConverterPage()
    {
        Content = new Label { Text = "The list is empty" }
            .Bind<Label, ViewModel, IList<string>, bool>(
                Label.IsVisibleProperty,
                static (ViewModel vm) => vm.MyList,
                converter: new IsListNullOrEmptyConverter());
    }
}
```

## Examples

You can find an example of this converter in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Converters/IsListNullOrEmptyConverterPage.xaml).

## API

You can find the source code for `IsListNullOrEmptyConverter` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Converters/IsListNullOrEmptyConverter.shared.cs).
