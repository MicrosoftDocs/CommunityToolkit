---
title: Commands in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Run a command of your view model from a .NET MAUI button, menu item, list, entry or any other view with BindCommand and Bind in C# Markup, and pass it a parameter.
ms.date: 01/01/2027
---

# Commands in C# Markup

`BindCommand` runs a command of your view model when the user clicks a button. The following page changes the number of tickets in a cart:

```csharp
using System.ComponentModel;
using CommunityToolkit.Maui.Markup;

class CartPage : ContentPage
{
    public CartPage(CartViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout()
            .Spacing(16)
            .Padding(24)
            .Children(
                new Label()
                    .FontSize(24)
                    .Bind(
                        Label.TextProperty,
                        static (CartViewModel vm) => vm.Tickets,
                        stringFormat: "Tickets: {0}"),

                new Button()
                    .Text("Add a ticket")
                    .BindCommand(static (CartViewModel vm) => vm.AddCommand),

                new Button()
                    .Text("Remove a ticket")
                    .BindCommand(static (CartViewModel vm) => vm.RemoveCommand));
    }
}

class CartViewModel : INotifyPropertyChanged
{
    public CartViewModel()
    {
        AddCommand = new Command(() => Tickets++);
        RemoveCommand = new Command(() => Tickets--, () => Tickets > 0);
    }

    public event PropertyChangedEventHandler? PropertyChanged;

    public Command AddCommand { get; }

    public Command RemoveCommand { get; }

    public int Tickets
    {
        get;
        private set
        {
            field = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Tickets)));
            RemoveCommand.ChangeCanExecute();
        }
    }
}
```

The button **Remove a ticket** is disabled while the cart is empty, because the second lambda of `RemoveCommand` returns `false`. For more, see [Enable and disable](#enable-and-disable).

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

In the samples below, `OrderViewModel` stands for your own view model. It must be the binding context of the control: set it as the `BindingContext` of the page, as in the first sample.

## BindCommand

```csharp
new Button()
    .Text("Send")
    .BindCommand(static (OrderViewModel vm) => vm.SendCommand);
```

The lambda names the command, such as `vm.SendCommand` or `vm.Cart.SendCommand`. Logic in the lambda compiles but throws an `InvalidOperationException`. The property can have the type `ICommand`, or a type that implements it, such as `Command`.

### Pass a parameter

To pass a value of the view model to the command, add `parameterGetter`:

```csharp
new Button()
    .Text("Print")
    .BindCommand(
        static (OrderViewModel vm) => vm.PrintCommand,
        parameterGetter: static (OrderViewModel vm) => vm.SelectedFormat);
```

When `SelectedFormat` changes and the view model raises `PropertyChanged`, the parameter changes too.

To pass a value of the control itself, read it with [`parameterSource: Relative.Self`](relative-bindings.md#the-control-itself). This search bar passes its own text:

```csharp
new SearchBar()
    .BindCommand(
        static (OrderViewModel vm) => vm.SearchCommand,
        parameterGetter: static (SearchBar searchBar) => searchBar.Text,
        parameterSource: Relative.Self);
```

For a parameter that never changes, set `CommandParameter`:

```csharp
new Button()
    .Text("Print as PDF")
    .CommandParameter("pdf")
    .BindCommand(static (OrderViewModel vm) => vm.PrintCommand);
```

On an `Entry` or `Editor`, the method for the parameter is `ReturnCommandParameter`, and on a `SearchBar`, it's `SearchCommandParameter`.

In the view model, use `Command<T>` for a command with a parameter. `T` must be the type of the parameter. With a parameter of another type, the command doesn't run:

```csharp
class PrintViewModel
{
    public Command<string> PrintCommand { get; } = new Command<string>(
        static format => Console.WriteLine($"Printing as {format}"));
}
```

### Run a command from a list

In a list, the binding context of a control is the item of its row. To run a command of the page's view model, pass the view model as `source`:

```csharp
class OrdersPage : ContentPage
{
    public OrdersPage(OrdersViewModel viewModel)
    {
        Content = new CollectionView()
            .ItemsSource(viewModel.Orders)
            .ItemTemplate(() => new Button()
                .Bind(
                    Button.TextProperty,
                    static (Order order) => order.Number,
                    stringFormat: "Cancel order {0}")
                .BindCommand(
                    static (OrdersViewModel vm) => vm.CancelCommand,
                    source: viewModel,
                    parameterGetter: static (Order order) => order.Number));
    }
}
```

Without `source`, the row throws an `InvalidOperationException`, because its item isn't an `OrdersViewModel`. For more, see [A binding context of the wrong type](bindings.md#a-binding-context-of-the-wrong-type).

When the code of the row doesn't hold the view model, such as in a row class of its own, pass `source: Relative.AncestorBindingContext<OrdersViewModel>()`. For more, see [Relative bindings](relative-bindings.md).

`parameterGetter` reads from the item of the row. To read the parameter from another object, add `parameterSource`.

### Pass the whole item

To pass the item of the row as the parameter, return it from `parameterGetter`:

```csharp
class OrderHistoryPage : ContentPage
{
    public OrderHistoryPage(OrdersViewModel viewModel)
    {
        Content = new CollectionView()
            .ItemsSource(viewModel.Orders)
            .ItemTemplate(() => new Button()
                .Bind(
                    Button.TextProperty,
                    static (Order order) => order.Number,
                    stringFormat: "Repeat order {0}")
                .BindCommand(
                    static (OrdersViewModel vm) => vm.RepeatCommand,
                    source: viewModel,
                    parameterGetter: static (Order order) => order));
    }
}
```

### Which controls

`BindCommand` works on these controls, and on your own classes that derive from them:

| Control | The command runs when the user |
| ------- | ------------------------------ |
| [`Button`](controls/button.md), [`ImageButton`](controls/imagebutton.md) | clicks the button |
| [`CheckBox`](controls/checkbox.md) | checks or clears the box, also when your code or a binding does. To set a command that you already have, use [`Command`](controls/checkbox.md#commands). |
| [`RefreshView`](controls/refreshview.md) | pulls down to refresh |
| `SwipeItem`, `SwipeItemView` in a [`SwipeView`](controls/swipeview.md) | chooses the item |
| [`CollectionView`](controls/collectionview.md) | changes the selection |
| [`ToolbarItem`](pages/toolbar.md), `MenuItem`, [`MenuFlyoutItem`](pages/menus.md) | chooses the menu item |
| [`Entry`](controls/entry.md) | presses the return key |
| [`Editor`](controls/editor.md) | leaves the editor, so that it loses focus. The return key only starts a new line. |
| [`SearchBar`](controls/searchbar.md) | starts the search |
| `TapGestureRecognizer`, `SwipeGestureRecognizer`, `LongPressGestureRecognizer` | taps, swipes or presses long, see [Gestures](gestures.md) |
| [`SearchHandler`](controls/searchhandler.md#commands) of a Shell page | starts the search, or picks a result |
| `BackButtonBehavior` of a [Shell page](pages/shell-navigation.md#back-button) | presses the back button |

On iOS, a tap on the **Done** button above the keyboard currently runs the command of an `Editor` twice ([dotnet/maui#42430](https://github.com/dotnet/maui/issues/42430)).

A `SearchHandler` gets its command only once, and a `BackButtonBehavior` its command and the parameter. To follow later changes, pass `BindingMode.OneWay` as the [binding mode](#parameters).

On other controls, `BindCommand` compiles but throws an `ArgumentException`. For them, see [Commands of other controls](#commands-of-other-controls) and [Views without a command](#views-without-a-command). For your own controls and those of other libraries, you can register the command property, see [Custom controls](custom-controls.md).

A toolbar item gets the view model from its page:

```csharp
class OrderPage : ContentPage
{
    public OrderPage(OrderViewModel viewModel)
    {
        BindingContext = viewModel;

        this.ToolbarItems(new ToolbarItem()
            .Text("Send")
            .BindCommand(static (OrderViewModel vm) => vm.SendCommand));
    }
}
```

### Set the command of a menu item

Toolbar items, menu items and swipe items also have methods that set a command without a binding. In the sample below, `viewModel` is your `OrderViewModel`.

| Method | What it sets |
| ------ | ------------ |
| `Command(command)` | The command |
| `Command(command, parameter)` | The parameter and then the command, so `CanExecute` gets the parameter from the start |
| `CommandParameter(parameter)` | The parameter, for example next to `BindCommand` |

```csharp
new MenuFlyoutItem()
    .Text("Print as PDF")
    .Command(viewModel.PrintCommand, "pdf");

new MenuFlyoutItem()
    .Text("Print as image")
    .CommandParameter("png")
    .BindCommand(static (OrderViewModel vm) => vm.PrintCommand);
```

### Pass the selected item of a list

On a `CollectionView`, `BindCommand` runs the command when the selection changes. The command's parameter is `null` unless you set it. To pass the selected item, bind `SelectionChangedCommandParameter` to the list's own `SelectedItem`:

```csharp
class OrderListPage : ContentPage
{
    public OrderListPage(OrdersViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new CollectionView()
            .SelectionMode(SelectionMode.Single)
            .ItemsSource(viewModel.Orders)
            .ItemTemplate(() => new Label()
                .Bind(Label.TextProperty, static (Order order) => order.Number)
                .Padding(16, 12))
            .BindCommand(static (OrdersViewModel vm) => vm.OpenCommand)
            .Bind(
                CollectionView.SelectionChangedCommandParameterProperty,
                static (CollectionView list) => list.SelectedItem,
                source: Relative.Self);
    }
}
```

## Command on a Button or ImageButton

When you already hold the command, for example from the view model that the page gets in its constructor, set it with `Command`. A [`Button`](controls/button.md) and an [`ImageButton`](controls/imagebutton.md) have this method, and so do the [`SearchHandler`](controls/searchhandler.md#commands) and the [`BackButtonBehavior`](pages/shell-navigation.md#commands) of a Shell page. Add a second value to pass a parameter:

```csharp
class PrintPage : ContentPage
{
    public PrintPage(OrderViewModel viewModel)
    {
        Content = new Button()
            .Text("Print as PDF")
            .Command(viewModel.PrintCommand, "pdf");
    }
}
```

`Command(command, parameter)` sets the parameter first, so `CanExecute` never gets `null` in its place. `Command` takes an `ICommand`, not a lambda. To run a lambda, use [`OnClicked`](events.md). Use `BindCommand` when the command comes from the binding context, or can change.

An `Entry` and an `Editor` have `ReturnCommand` for a command that you hold, and a `SearchBar` has `SearchCommand`. Each takes the parameter as a second value too. To run a lambda, use [`OnCompleted` or `OnSearchButtonPressed`](events.md).

## Commands of other controls

These controls have a command, but `BindCommand` doesn't know it. Bind the command property with [`Bind`](bindings.md). To set a command that you already have on a `Slider`, `CollectionView` or `CarouselView`, use the method with the name of the property, such as `DragStartedCommand`.

| Control | Command property | The command runs when |
| ------- | ---------------- | --------------------- |
| [`Slider`](controls/slider.md) | `DragStartedCommand`, `DragCompletedCommand` | the user starts or stops dragging |
| [`CollectionView`](controls/collectionview.md), [`CarouselView`](controls/carouselview.md) | `RemainingItemsThresholdReachedCommand` | the user scrolls near the end of the list. Also set `RemainingItemsThreshold`, see [Load more in a CollectionView](controls/collectionview.md#load-more) or [in a CarouselView](controls/carouselview.md#load-more). |
| [`CarouselView`](controls/carouselview.md) | `CurrentItemChangedCommand`, `PositionChangedCommand` | another item is shown |

This slider saves the tip when the user stops dragging:

```csharp
new Slider()
    .Maximum(20)
    .BindTwoWay(Slider.ValueProperty, static (OrderViewModel vm) => vm.Tip)
    .Bind(Slider.DragCompletedCommandProperty, static (OrderViewModel vm) => vm.SaveTipCommand);
```

Each of these commands, except those of `Slider`, has a parameter, and a method that sets it, such as `RemainingItemsThresholdReachedCommandParameter`.

## Views without a command

Any other view, such as a [`Label`](controls/label.md), an [`Image`](controls/image.md) or a [`Border`](controls/border.md), can run a command when the user taps it. Use `BindTapGesture`:

```csharp
new Label()
    .Text("Show the terms")
    .BindTapGesture(static (OrderViewModel vm) => vm.ShowTermsCommand);
```

For more, such as double taps and swipes, see [Gestures](gestures.md).

## Enable and disable

The second lambda of a `Command` says whether the command can run now. A button is disabled while it returns `false`:

```csharp
class SignUpViewModel
{
    public SignUpViewModel() =>
        SignUpCommand = new Command(
            static () => Console.WriteLine("Signed up"),
            () => HasAcceptedTerms);

    public Command SignUpCommand { get; }

    public bool HasAcceptedTerms
    {
        get;
        set
        {
            field = value;
            SignUpCommand.ChangeCanExecute();
        }
    }
}
```

.NET MAUI doesn't notice by itself that the result changed. Call `ChangeCanExecute` each time. `ICommand` has no `ChangeCanExecute`, so give the property the type `Command`.

A `SearchBar` is disabled too, so don't return `false` for an empty search text, or the user can't type anything. An `Entry` and an `Editor` stay enabled, but don't run the command. A tap gesture doesn't run a command that can't run now, but the view doesn't look disabled.

## Asynchronous commands

`Command` takes an `Action`, so it can't wait for a `Task`. For work such as a web request, use the `AsyncRelayCommand` of the [MVVM Toolkit](/dotnet/communitytoolkit/mvvm/asyncrelaycommand). It's in the `CommunityToolkit.Mvvm` NuGet package. `BindCommand` works with it in the same way:

```csharp
using CommunityToolkit.Mvvm.Input;

class NewsViewModel
{
    public NewsViewModel() => RefreshCommand = new AsyncRelayCommand(RefreshNews);

    public AsyncRelayCommand RefreshCommand { get; }

    async Task RefreshNews()
    {
        // Stands for a web request
        await Task.Delay(TimeSpan.FromSeconds(1));
    }
}
```

The button is disabled while the command runs, so the user can't start it twice.

Instead of creating the command yourself, you can write `[RelayCommand]` above the method `RefreshNews`, in a `partial` class. The MVVM Toolkit then creates the property `RefreshNewsCommand`. For more, see [RelayCommand attribute](/dotnet/communitytoolkit/mvvm/generators/relaycommand).

The commands of the MVVM Toolkit have `NotifyCanExecuteChanged` instead of `ChangeCanExecute`.

## Parameters

| Parameter | Use it to |
| --------- | --------- |
| `getter` | Name the command. This is the first lambda. |
| `source` | Read the command from this object or [relative source](relative-bindings.md) instead of the binding context |
| `parameterGetter` | Name the parameter of the command |
| `parameterSource` | Read the parameter from this object or [relative source](relative-bindings.md) instead of the binding context |
| `handlers`, `parameterHandlers` | Name the properties yourself, see [Bindings](bindings.md#name-the-properties-yourself) |
| `mode`, `commandBindingMode`, `parameterBindingMode` | Set the [binding mode](bindings.md#binding-mode). `BindingMode.OneTime` is enough for a command that never changes. |

With a `parameterGetter`, the parameter for the mode of the command is `commandBindingMode`. Without one, it's `mode`.

In `BindTapGesture` and `BindSwipeGesture`, `Relative.Self` is the gesture recognizer, not the view. For more, see [Gestures](gestures.md#read-from-another-object).

With `handlers` and without `parameterHandlers`, the parameter of the command is read only when the binding context changes. To follow its changes, also name its property in `parameterHandlers`.

## Examples

You can find `BindCommand` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/NewsPage.cs).

## API

You can find the source code for `BindCommand` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/TypedBindingExtensions.cs).

## See also

- [Commanding in .NET MAUI](/dotnet/maui/fundamentals/data-binding/commanding)
- [Bindings](bindings.md)
- [Events](events.md)
- [Gestures](gestures.md)
