---
title: EnumToBoolConverter - .NET MAUI Community Toolkit
author: VladislavAntonyuk
description: "The EnumToBoolConverter is a one way converter that allows you to convert an Enum to a corresponding bool based on whether it is equal to a set of supplied enum values."
ms.date: 12/25/2026
---

# EnumToBoolConverter

The `EnumToBoolConverter` is a one way converter that allows you to convert an `Enum` to a corresponding `bool` based on whether it is equal to a set of supplied enum values. It is useful when binding a collection of values representing an enumeration type to a boolean control property like the `IsVisible` property.

The `Convert` method returns the supplied `value` converted to an `bool` based on whether the `value` is equal to any of the defined `TrueValues` or the supplied `ConverterParameter`.

The `ConvertBack` method is not supported.

For a `[Flags]` enum the result is `true` when the `ConverterParameter`, or one of the `TrueValues`, contains all flags of the bound value.

> [!NOTE]
> Note that the 'true' value to compare to can be supplied in the following ways:
> 1. as the `TrueValues` property on the converter.
> 1. as the `ConverterParameter` in the converter binding,
> 
> Note that the `TrueValues` property will take precedence over the `ConverterParameter` option.

[!INCLUDE [common converter properties](../includes/communitytoolkit-converter.md)]

## Syntax

Each of the following examples make use of the following enum definition:

```csharp
namespace MyLittleApp;

public enum MyDevicePlatform
{
    Android,
    iOS,
    macOS,
    Windows
}
```

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the EnumToBoolConverter

In these samples, the page's `BindingContext` is a `ViewModel` with a list of `MyDevicePlatform` values named `Platforms` and a `MyDevicePlatform` property named `SelectedPlatform`.

The `EnumToBoolConverter` can be used as follows in XAML:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
             xmlns:mylittleapp="clr-namespace:MyLittleApp"
             x:DataType="mylittleapp:ViewModel"
             x:Class="MyLittleApp.MainPage">
    <ContentPage.Resources>
         <ResourceDictionary>
             <toolkit:EnumToBoolConverter x:Key="MobileConverter">
                <toolkit:EnumToBoolConverter.TrueValues>
                    <mylittleapp:MyDevicePlatform>Android</mylittleapp:MyDevicePlatform>
                    <mylittleapp:MyDevicePlatform>iOS</mylittleapp:MyDevicePlatform>
                </toolkit:EnumToBoolConverter.TrueValues>
            </toolkit:EnumToBoolConverter>
         </ResourceDictionary>
    </ContentPage.Resources>

    <VerticalStackLayout Padding="20">
        <Picker ItemsSource="{Binding Platforms}"
                SelectedItem="{Binding SelectedPlatform}" />
        <Label IsVisible="{Binding SelectedPlatform, Converter={StaticResource MobileConverter}}"
               Text="I am visible when the Picker value is Android or iOS."/>
    </VerticalStackLayout>
</ContentPage>
```

![The label below the picker appears when the picker value changes from Windows to Android.](../images/converters/enum-to-bool-converter-picker.gif)

It is also possible to pass the converter parameter:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
             xmlns:mylittleapp="clr-namespace:MyLittleApp"
             x:DataType="mylittleapp:ViewModel"
             x:Class="MyLittleApp.MainPage">
    <ContentPage.Resources>
         <ResourceDictionary>
             <toolkit:EnumToBoolConverter x:Key="PlatformConverter" />
         </ResourceDictionary>
    </ContentPage.Resources>

    <VerticalStackLayout Padding="20">
        <Picker ItemsSource="{Binding Platforms}"
                SelectedItem="{Binding SelectedPlatform}" />
        <Label IsVisible="{Binding SelectedPlatform, Converter={StaticResource PlatformConverter}, ConverterParameter={x:Static mylittleapp:MyDevicePlatform.Windows}}"
               Text="I am visible when the Picker value is Windows."/>
    </VerticalStackLayout>
</ContentPage>
```

### C#

The `EnumToBoolConverter` can be used as follows in C#:

```csharp
using CommunityToolkit.Maui.Converters;

class EnumToBoolConverterPage : ContentPage
{
    public EnumToBoolConverterPage()
    {
        var picker = new Picker();
        picker.SetBinding(Picker.ItemsSourceProperty, static (ViewModel vm) => vm.Platforms);
        picker.SetBinding(Picker.SelectedItemProperty, static (ViewModel vm) => vm.SelectedPlatform);

        var label = new Label
        {
            Text = "I am visible when the Picker value is Windows."
        };

        label.SetBinding(
            Label.IsVisibleProperty,
            static (ViewModel vm) => vm.SelectedPlatform,
            converter: new EnumToBoolConverter(),
            converterParameter: MyDevicePlatform.Windows);

        Content = new VerticalStackLayout
        {
            Padding = 20,
            Children = { picker, label }
        };
    }
}
```

### C# Markup

Our [`CommunityToolkit.Maui.Markup`](../markup/markup.md) package provides a much more concise way to use this converter in C#.

```csharp
using CommunityToolkit.Maui.Converters;
using CommunityToolkit.Maui.Markup;

class EnumToBoolConverterPage : ContentPage
{
    public EnumToBoolConverterPage()
    {
        Content = new VerticalStackLayout
        {
            Padding = 20,
            Children = 
            {
                new Picker()
                    .Bind(
                        Picker.ItemsSourceProperty, 
                        static (ViewModel vm) => vm.Platforms)
                    .Bind(
                        Picker.SelectedItemProperty,
                        static (ViewModel vm) => vm.SelectedPlatform,
                        static (ViewModel vm, MyDevicePlatform platform) => vm.SelectedPlatform = platform),

                new Label()
                    .Text("I am visible when the Picker value is Windows.")
                    .Bind(
                        Label.IsVisibleProperty,
                        BindingBase.Create(
                            static (ViewModel vm) => vm.SelectedPlatform,
                            converter: new EnumToBoolConverter(),
                            converterParameter: MyDevicePlatform.Windows))
            }
        };
    }
}
```

## Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| TrueValues | `IList<Enum>` | Enum values, that converts to `true` (optional).  |


## Examples

You can find an example of this converter in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Converters/EnumToBoolConverterPage.xaml).

## API

You can find the source code for `EnumToBoolConverter` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Converters/EnumToBoolConverter.shared.cs).
