---
title: EventToCommandBehavior - .NET MAUI Community Toolkit
author: cliffagius
description: "The EventToCommandBehavior is a behavior that allows the user to invoke a Command through an event. It is designed to associate Commands to events exposed by controls that were not designed to support Commands. It allows you to map any arbitrary event on a control to a Command."
ms.date: 12/25/2026
---

# EventToCommandBehavior

The `EventToCommandBehavior` is a `behavior` that allows the user to invoke a `Command` through an `Event`. It is designed to associate Commands to events exposed by controls that were not designed to support Commands. It allows you to map any arbitrary event on a control to a Command.

[!INCLUDE [important note on bindings within behaviors](../includes/behavior-bindings.md)]

## Syntax

The following examples show how to add an `EventToCommandBehavior` to a `Button` control and then handle the clicked event.

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the EventToCommandBehavior

The `EventToCommandBehavior` can be used as follows in XAML. `MyCustomCommand` is an `ICommand` property of your view model:

```xaml
<ContentPage 
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
    x:Class="MyLittleApp.MainPage"
    xmlns:vm="clr-namespace:MyLittleApp.ViewModels"
    x:DataType="vm:ViewModel">
    
    <Button x:Name="MyButton" Text="Click me" HorizontalOptions="Center" VerticalOptions="Center">
        <Button.Behaviors>
            <toolkit:EventToCommandBehavior
                EventName="Clicked"
                BindingContext="{Binding Path=BindingContext, Source={x:Reference MyButton}, x:DataType=Button}"
                Command="{Binding MyCustomCommand}" />
        </Button.Behaviors>
    </Button>
</ContentPage>
```

### C#

The `EventToCommandBehavior` can be used as follows in C#. Here `MyCustomCommand` is your own class that implements `ICommand`:

```csharp
using CommunityToolkit.Maui.Behaviors;

class EventToCommandBehaviorPage : ContentPage
{
    public EventToCommandBehaviorPage()
    {
        var button = new Button
        {
            Text = "Click me",
            HorizontalOptions = LayoutOptions.Center,
            VerticalOptions = LayoutOptions.Center
        };

        var behavior = new EventToCommandBehavior
        {
            EventName = nameof(Button.Clicked),
            Command = new MyCustomCommand()
        };

        button.Behaviors.Add(behavior);

        Content = button;
    }
}
```

### C# Markup

Our [`CommunityToolkit.Maui.Markup`](../markup/markup.md) package provides a much more concise way to use this `Behavior` in C#.

```csharp
using CommunityToolkit.Maui.Behaviors;
using CommunityToolkit.Maui.Markup;

class EventToCommandBehaviorPage : ContentPage
{
    public EventToCommandBehaviorPage()
    {
        Content = new Button()
        .Text("Click me")
        .Center()
        .Behaviors(new EventToCommandBehavior
        {
            EventName = nameof(Button.Clicked),
            Command = new MyCustomCommand()
        });                 
    }
}
```

## Accessing the EventArgs from the event

It is possible to have the `EventArgs` of the specific event passed into the `Command`. There are two ways to achieve this:

### 1. Use the generic implementation

By using the `EventToCommandBehavior<T>` implementation the `EventArgs` will be passed into the `Command` property if both the `CommandParameter` and `EventArgsConverter` properties are not set. In order to refer to the [generic type](/dotnet/maui/xaml/generics) in XAML we need to make use of the `x:TypeArguments` directive.

The following example shows how to use the generic implementation to pass the `WebNavigatedEventArgs` into the command. Set `x:DataType` on the page, so that the bindings are compiled and also work in a trimmed app.

```xaml
<WebView 
    Source="https://github.com"
    x:Name="MyWebView">
    <WebView.Behaviors>
        <toolkit:EventToCommandBehavior
            x:TypeArguments="WebNavigatedEventArgs"
            EventName="Navigated"
            BindingContext="{Binding Path=BindingContext, Source={x:Reference MyWebView}, x:DataType=WebView}"
            Command="{Binding WebViewNavigatedCommand}" />
    </WebView.Behaviors>
</WebView>
```


### 2. Use the EventArgsConverter property

Set `EventArgsConverter` to an `IValueConverter` that turns the event args into the value that the command needs. The next section shows an example. For an existing `ListView` (deprecated), the toolkit has [SelectedItemEventArgsConverter](../converters/selected-item-eventargs-converter.md). A `CollectionView` needs neither the behavior nor a converter: use its own `SelectionChangedCommand` property.

## Set the culture of the EventArgsConverter

By default, the `EventToCommandBehavior` passes `CultureInfo.InvariantCulture` to the `EventArgsConverter`. A binding passes `CultureInfo.CurrentUICulture` instead, so this default differs from a binding. Set `EventArgsConverterCulture` to pass a different culture.

The following example passes the `de-DE` culture to `MyTextChangedEventArgsConverter`. This converter is your own `IValueConverter`. The toolkit doesn't include it. Set `x:DataType` on the page, so that the bindings are compiled and also work in a trimmed app.

```xaml
<Entry x:Name="MyEntry">
    <Entry.Behaviors>
        <toolkit:EventToCommandBehavior
            EventName="TextChanged"
            BindingContext="{Binding Path=BindingContext, Source={x:Reference MyEntry}, x:DataType=Entry}"
            Command="{Binding TextChangedCommand}"
            EventArgsConverter="{StaticResource MyTextChangedEventArgsConverter}"
            EventArgsConverterCulture="de-DE" />
    </Entry.Behaviors>
</Entry>
```

## Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| EventName | string | The name of the event that should be associated with a `Command`. |
| Command | [ICommand](xref:System.Windows.Input.ICommand) | The `Command` that should be executed. |
| CommandParameter | object | An optional parameter to forward to the `Command`. |
| EventArgsConverter | IValueConverter | An optional `IValueConverter` that can be used to convert `EventArgs` values to values passed into the `Command`. |
| EventArgsConverterCulture | [CultureInfo](xref:System.Globalization.CultureInfo)? | The culture passed to the `EventArgsConverter`. The default is `null`, which means `CultureInfo.InvariantCulture`. |

## Examples

You can find an example of this behavior in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Behaviors/EventToCommandBehaviorPage.xaml).

## API

You can find the source code for `EventToCommandBehavior` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Behaviors/EventToCommandBehavior.shared.cs).
