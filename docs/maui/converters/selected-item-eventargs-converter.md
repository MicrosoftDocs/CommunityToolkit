---
title: SelectedItemEventArgsConverter - .NET MAUI Community Toolkit
author: cliffagius
description: "The SelectedItemEventArgsConverter is a converter that allows users to extract the SelectedItem value from an SelectedItemChangedEventArgs object. It can subsequently be used in combination with EventToCommandBehavior"
ms.date: 12/25/2026
---

# SelectedItemEventArgsConverter

> [!NOTE]
> This converter is for `ListView.ItemSelected`, and `ListView` is obsolete in .NET MAUI. With a `CollectionView`, bind `SelectedItem` or `SelectionChangedCommand` instead; no converter is needed.

The `SelectedItemEventArgsConverter` is a converter that allows users to extract the SelectedItem value from an `SelectedItemChangedEventArgs` object. It can subsequently be used in combination with [EventToCommandBehavior](../behaviors/event-to-command-behavior.md).

The `ConvertBack` method is not supported.

[!INCLUDE [common converter properties](../includes/communitytoolkit-converter.md)]

## Syntax

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the SelectedItemEventArgsConverter

In these samples, the page's `BindingContext` is a `ViewModel` with a list of `Item` objects named `Items`, an `Item` property named `ItemSelected` and a command named `ItemSelectedCommand`. An `Item` has a `Name` property.

The `SelectedItemEventArgsConverter` can be used as follows in XAML:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
             xmlns:vm="clr-namespace:MyLittleApp.ViewModels"
             x:DataType="vm:ViewModel"
             x:Class="MyLittleApp.MainPage">
    <ContentPage.Resources>
         <ResourceDictionary>
             <toolkit:SelectedItemEventArgsConverter x:Key="SelectedItemEventArgsConverter" />
         </ResourceDictionary>
    </ContentPage.Resources>

     <VerticalStackLayout Padding="10">

        <Label
            Text="The SelectedItemEventArgsConverter is a converter that allows users to extract the SelectedItem value from an SelectedItemChangedEventArgs object. It can subsequently be used in combination with EventToCommandBehavior."
            Margin="0, 0, 0, 20" />

        <ListView
            x:Name="MyListView"
            BackgroundColor="Transparent"
            ItemsSource="{Binding Items}"
            SelectedItem="{Binding ItemSelected, Mode=TwoWay}">
            <ListView.ItemTemplate>
                <DataTemplate x:DataType="vm:Item">
                    <ViewCell>
                        <VerticalStackLayout Margin="6">
                            <Label Text="{Binding Name, StringFormat='Name: {0}'}"/>
                        </VerticalStackLayout>
                    </ViewCell>
                </DataTemplate>
            </ListView.ItemTemplate>
            <ListView.Behaviors>
                <toolkit:EventToCommandBehavior EventName="ItemSelected"
                                                BindingContext="{Binding Path=BindingContext, Source={x:Reference MyListView}, x:DataType=ListView}"
                                                Command="{Binding ItemSelectedCommand}"
                                                EventArgsConverter="{StaticResource SelectedItemEventArgsConverter}" />
            </ListView.Behaviors>
        </ListView>
    </VerticalStackLayout>
</ContentPage>
```

### C#

The `SelectedItemEventArgsConverter` can be used as follows in C#:

```csharp
using CommunityToolkit.Maui.Behaviors;
using CommunityToolkit.Maui.Converters;

class SelectedItemEventArgsConverterPage : ContentPage
{
    public SelectedItemEventArgsConverterPage()
    {
        var behavior = new EventToCommandBehavior
        {
            EventName = nameof(ListView.ItemSelected),
            EventArgsConverter = new SelectedItemEventArgsConverter()
        };
        var listView = new ListView 
        { 
            HasUnevenRows = true 
        };
        listView.SetBinding(ListView.ItemsSourceProperty, static (ViewModel vm) => vm.Items);
        behavior.SetBinding(BindableObject.BindingContextProperty, static (ListView l) => l.BindingContext, source: listView);
        behavior.SetBinding(EventToCommandBehavior.CommandProperty, static (ViewModel vm) => vm.ItemSelectedCommand);
        listView.Behaviors.Add(behavior);

        Content = listView;
    }
}
```

> [!NOTE]
> When the MVVM Toolkit generates the command from a method with a parameter, such as `[RelayCommand] void OnItemSelected(Item item)`, this sample doesn't build (error `CS9144`). Then write `static (ViewModel vm) => (ICommand)vm.ItemSelectedCommand` and add `using System.Windows.Input;`.

### C# Markup

Our [`CommunityToolkit.Maui.Markup`](../markup/markup.md) package provides a much more concise way to use this converter in C#.

```csharp
using CommunityToolkit.Maui.Behaviors;
using CommunityToolkit.Maui.Converters;
using CommunityToolkit.Maui.Markup;

class SelectedItemEventArgsConverterPage : ContentPage
{
    public SelectedItemEventArgsConverterPage()
    {
        var listView = new ListView
        {
            HasUnevenRows = true
        }
        .Bind(
            ListView.ItemsSourceProperty,
            static (ViewModel vm) => vm.Items);

        Content = listView.Behaviors(
            new EventToCommandBehavior
            {
                EventName = nameof(ListView.ItemSelected),
                EventArgsConverter = new SelectedItemEventArgsConverter()
            }
            .Bind(
                BindableObject.BindingContextProperty,
                static (ListView l) => l.BindingContext,
                source: listView)
            .Bind(
                EventToCommandBehavior.CommandProperty, 
                static (ViewModel vm) => vm.ItemSelectedCommand));
    }
}
```

## Examples

You can find an example of this converter in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Converters/SelectedItemEventArgsConverterPage.xaml).

## API

You can find the source code for `SelectedItemEventArgsConverter` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Converters/SelectedItemEventArgsConverter.shared.cs).
