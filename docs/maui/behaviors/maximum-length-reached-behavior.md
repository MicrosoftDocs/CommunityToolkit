---
title: MaxLengthReachedBehavior - .NET MAUI Community Toolkit
author: bijington
description: "The MaxLengthReachedBehavior is a behavior that allows the user to trigger an action when a user has reached the maximum length allowed on an InputView."
ms.date: 12/25/2026
---

# MaxLengthReachedBehavior

The `MaxLengthReachedBehavior` is a `Behavior` that allows the user to trigger an action when a user has reached the maximum length allowed on an `InputView`. It can either trigger a `Command` or an event depending on the user's preferred scenario. Both the `Command` and event will include the resulting text of the `InputView`.

Additionally it is possible to dismiss the keyboard when the maximum length is reached via the `ShouldDismissKeyboardAutomatically` property which defaults to `false`. Dismissing the keyboard also removes the focus from the `InputView`. The keyboard is only dismissed while the `InputView` has the focus, so the keyboard of another view that the user types in stays open.

> [!NOTE]
> On Android 8.1 and earlier, and on later versions outside touch mode, Android moves the focus to the first focusable view of the window when the keyboard is dismissed. When no focusable view comes before the input, the input keeps the focus.

[!INCLUDE [important note on bindings within behaviors](../includes/behavior-bindings.md)]

## Syntax

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the MaxLengthReachedBehavior

The `MaxLengthReachedBehavior` can be used as follows in XAML. In the samples, `MaxLengthReachedCommand` is an `ICommand` property of your view model:

```xaml
<ContentPage 
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
    xmlns:vm="clr-namespace:MyLittleApp.ViewModels"
    x:Class="CommunityToolkit.Maui.Sample.Pages.Behaviors.MaxLengthReachedBehaviorPage"
    x:DataType="vm:ViewModel">

    <Entry Placeholder="Start typing until MaxLength is reached..."
           MaxLength="100"
           x:Name="MaxLengthEntry">
        <Entry.Behaviors>
            <toolkit:MaxLengthReachedBehavior
                BindingContext="{Binding Path=BindingContext, Source={x:Reference MaxLengthEntry}, x:DataType=Entry}"
                Command="{Binding MaxLengthReachedCommand}" />
        </Entry.Behaviors>
    </Entry>

</ContentPage>
```

### C#

The `MaxLengthReachedBehavior` can be used as follows in C#:

```csharp
using CommunityToolkit.Maui.Behaviors;

class MaxLengthReachedBehaviorPage : ContentPage
{
    public MaxLengthReachedBehaviorPage(ViewModel viewModel)
    {
        BindingContext = viewModel;

        var entry = new Entry
        {
            Placeholder = "Start typing until MaxLength is reached...",
            MaxLength = 100
        };

        var behavior = new MaxLengthReachedBehavior();
        behavior.SetBinding(
            MaxLengthReachedBehavior.CommandProperty,
            static (ViewModel vm) => vm.MaxLengthReachedCommand,
            source: viewModel);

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

class MaxLengthReachedBehaviorPage : ContentPage
{
    public MaxLengthReachedBehaviorPage(ViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new Entry
        {
            Placeholder = "Start typing until MaxLength is reached...",
            MaxLength = 100
        }.Behaviors(
            new MaxLengthReachedBehavior()
            .Bind(MaxLengthReachedBehavior.CommandProperty,
                getter: static (ViewModel vm) => vm.MaxLengthReachedCommand,
                source: viewModel));
    }
}
```

## Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| `Command` | [ICommand](xref:System.Windows.Input.ICommand) | The command that is executed when the user has reached the maximum length. The parameter of the command will contain the `Text` of the `InputView`. |
| `ShouldDismissKeyboardAutomatically` | `bool` | Indicates whether or not the keyboard should be dismissed automatically when the maximum length is reached. Dismissing the keyboard also removes the focus from the `InputView`, and only happens while the `InputView` has the focus. |

## Events

|Event | Description  |
|---------|---------|
| `MaxLengthReached` | The event that is raised when the user has reached the maximum length. The event args will contain the `Text` of the `InputView`. |

## Examples

You can find an example of this behavior in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Behaviors/MaxLengthReachedBehaviorPage.xaml).

## API

You can find the source code for `MaxLengthReachedBehavior` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Behaviors/MaxLengthReachedBehavior.shared.cs).