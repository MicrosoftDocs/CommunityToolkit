---
title: UserStoppedTypingBehavior - .NET MAUI Community Toolkit
author: cliffagius
description: "The UserStoppedTypingBehavior is a Behavior that will trigger an action when a user has stopped data input on controls for example Entry, SearchBar and Editor. Examples of its usage include triggering a search when a user has stopped entering their search query."
ms.date: 12/25/2026
---

# UserStoppedTypingBehavior

The `UserStoppedTypingBehavior` is a `Behavior` that will trigger an action when a user has stopped data input on controls for example `Entry`, `SearchBar` and `Editor`. Examples of its usage include triggering a search when a user has stopped entering their search query.

When `ShouldDismissKeyboardAutomatically` is `true`, the keyboard is dismissed once the user stopped typing, which also removes the focus from the input. The keyboard is only dismissed while the input has the focus: when the user moved to another view before the `StoppedTypingTimeThreshold` elapsed, the keyboard of that view stays open.

> [!NOTE]
> On Android 8.1 and earlier, and on later versions outside touch mode, Android moves the focus to the first focusable view of the window when the keyboard is dismissed. When no focusable view comes before the input, the input keeps the focus.

[!INCLUDE [important note on bindings within behaviors](../includes/behavior-bindings.md)]

## Syntax

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the UserStoppedTypingBehavior

The `UserStoppedTypingBehavior` can be used as follows in XAML. In the samples, `SearchCommand` is an `ICommand` property of your view model:

```xaml
<ContentPage 
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
    x:Class="MyLittleApp.MainPage"
    xmlns:vm="clr-namespace:MyLittleApp.ViewModels"
    x:DataType="vm:ViewModel"
    x:Name="Page">
     
            <Entry 
                Placeholder="Start typing when you stop the behavior will trigger..."
                x:Name="UserStoppedTypingEntry">
                <Entry.Behaviors>
                    <toolkit:UserStoppedTypingBehavior 
                        BindingContext="{Binding Path=BindingContext, Source={x:Reference UserStoppedTypingEntry}, x:DataType=Entry}"
                        Command="{Binding SearchCommand}"
                        StoppedTypingTimeThreshold="1000"
                        MinimumLengthThreshold="3"
                        ShouldDismissKeyboardAutomatically="True" />
                </Entry.Behaviors>
            </Entry>
</ContentPage>
```

### C#

The `UserStoppedTypingBehavior` can be used as follows in C#:

```csharp
using CommunityToolkit.Maui.Behaviors;

class UserStoppedTypingBehaviorPage : ContentPage
{
    public UserStoppedTypingBehaviorPage(ViewModel viewModel)
    {
        BindingContext = viewModel;

        var behavior = new UserStoppedTypingBehavior()
        {
            StoppedTypingTimeThreshold = 1000,
            MinimumLengthThreshold = 3,
            ShouldDismissKeyboardAutomatically = true
        };

        behavior.SetBinding(UserStoppedTypingBehavior.CommandProperty, 
                                static (ViewModel vm) => vm.SearchCommand,
                                source: viewModel);

        var entry = new Entry
        {
            Placeholder = "Start typing when you stop the behavior will trigger..."
        };

        entry.Behaviors.Add(behavior);

        Content = entry;
    }
}
```

### C# Markup

Our [`CommunityToolkit.Maui.Markup`](../markup/markup.md) package provides a much more concise way to use this `Behavior` in C#.

```csharp
using CommunityToolkit.Maui.Behaviors;
using CommunityToolkit.Maui.Markup;

class UserStoppedTypingBehaviorPage : ContentPage
{
    public UserStoppedTypingBehaviorPage(ViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new Entry
        {
            Placeholder = "Start typing when you stop the behavior will trigger..."
        }
        .Behaviors(new UserStoppedTypingBehavior
        {
            StoppedTypingTimeThreshold = 1000,
            MinimumLengthThreshold = 3,
            ShouldDismissKeyboardAutomatically = true
        }.Bind(UserStoppedTypingBehavior.CommandProperty, 
                getter: static (ViewModel vm) => vm.SearchCommand,
                source: viewModel,
                mode: BindingMode.OneTime));
    }
}
```

## Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| Command | [ICommand](xref:System.Windows.Input.ICommand) | The command to execute when the user has stopped providing input. |
| CommandParameter | object? | The parameter passed to `Command`. When it is `null` (the default), the command receives the entered text. |
| MinimumLengthThreshold | int | The minimum length of the input value required before the command will be executed. The default is `0`. |
| ShouldDismissKeyboardAutomatically | bool | Indicates whether or not the keyboard should be dismissed automatically. The default is `false`. Dismissing the keyboard also removes the focus from the input, and only happens while the input has the focus. |
| StoppedTypingTimeThreshold | int | The time of inactivity in milliseconds after which the command will be executed. The default is `1000`. It must be 0 or more: a negative value, also from a binding, is ignored, and the property keeps its previous value. |

## Examples

You can find an example of this behavior in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Behaviors/UserStoppedTypingBehaviorPage.xaml).

## API

You can find the source code for `UserStoppedTypingBehavior` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Behaviors/UserStoppedTypingBehavior.shared.cs).
