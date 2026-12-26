---
title: Events in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Subscribe to the events of .NET MAUI controls and pages with Invoke in C# Markup, call asynchronous code in a handler, and unsubscribe when it's needed.
ms.date: 12/25/2026
---

# Events in C# Markup

`Invoke` gives you a control in the middle of a chain, so you can subscribe to its events there. In the following page, the user signs up with the button or with the return key:

```csharp
using CommunityToolkit.Maui.Markup;

class NewsletterPage : ContentPage
{
    readonly Entry emailEntry;

    public NewsletterPage()
    {
        Content = new VerticalStackLayout
        {
            Spacing = 16,
            Children =
            {
                new Entry { Keyboard = Keyboard.Email }
                    .Placeholder("Email")
                    .Assign(out emailEntry)
                    .Invoke(entry => entry.Completed += HandleSignUp),

                new Button()
                    .Text("Sign up")
                    .Invoke(button => button.Clicked += HandleSignUp)
            }
        }.Padding(24);
    }

    async void HandleSignUp(object? sender, EventArgs e)
    {
        await DisplayAlertAsync("Thank you", $"We send our news to {emailEntry.Text}.", "OK");
    }
}
```

`Invoke` returns the control, so the chain goes on. [`Assign`](assign-and-invoke.md) puts the entry in a field, so the handler can read its text.

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

## Events or commands

Use an event for work that needs the page, such as an alert, a navigation or an animation. Use a [command](commands.md) for work that belongs in your view model. When a button has both, the command runs first, then `Clicked` is raised.

To run a command for an event that has none, such as `Focused`, use the [EventToCommandBehavior](../behaviors/event-to-command-behavior.md#c-markup) of the .NET MAUI Community Toolkit.

## Subscribe to an event

Write the handler as a method of your page. `sender` is the control, and the second parameter has the data of the event:

```csharp
class SettingsPage : ContentPage
{
    public SettingsPage()
    {
        Content = new Slider(12, 32, 16)
            .Margin(24, 0)
            .Invoke(slider => slider.ValueChanged += HandleFontSizeChanged);
    }

    void HandleFontSizeChanged(object? sender, ValueChangedEventArgs e)
    {
        Title = $"Font size: {e.NewValue:F0}";
    }
}
```

The type of the second parameter depends on the event. The [table below](#events-of-the-controls) lists the types.

For a short handler, use a lambda:

```csharp
new Editor()
    .Placeholder("Write a review")
    .Invoke(static editor => editor.Focused += static (sender, e) => Console.WriteLine("Writing"));
```

To subscribe to several events of a control, use braces:

```csharp
class SearchPage : ContentPage
{
    public SearchPage()
    {
        Content = new SearchBar()
            .Placeholder("Search")
            .Invoke(searchBar =>
            {
                searchBar.TextChanged += HandleTextChanged;
                searchBar.SearchButtonPressed += HandleSearchButtonPressed;
            });
    }

    void HandleTextChanged(object? sender, TextChangedEventArgs e)
    {
        Title = e.NewTextValue;
    }

    void HandleSearchButtonPressed(object? sender, EventArgs e)
    {
        if (sender is SearchBar searchBar)
        {
            Title = $"Results for {searchBar.Text}";
        }
    }
}
```

`Invoke` runs your code once, while the page is created. It can hold any other code for the control too. For more, see [Assign, Invoke and Behaviors](assign-and-invoke.md).

### Get the item of a row

In a list, the binding context of a control is the item of its row. Read it from `sender`:

```csharp
class OrdersPage : ContentPage
{
    public OrdersPage(OrdersViewModel viewModel)
    {
        Content = new CollectionView()
            .ItemsSource(viewModel.Orders)
            .ItemTemplate(new DataTemplate(() => new Button()
                .Bind(Button.TextProperty, static (Order order) => order.Number)
                .Invoke(button => button.Clicked += HandleOrderClicked)));
    }

    void HandleOrderClicked(object? sender, EventArgs e)
    {
        if (sender is Button { BindingContext: Order order })
        {
            Title = $"Order {order.Number}";
        }
    }
}
```

## Call asynchronous code

To use `await` in a handler, make it `async void`. This is the only place for `async void`: use `async Task` for all other methods.

Nothing waits for an `async void` method, so an exception in it closes the app. Catch the exceptions that you expect:

```csharp
class NewsPage : ContentPage
{
    readonly NewsService newsService;

    public NewsPage(NewsService newsService)
    {
        this.newsService = newsService;

        Content = new Button()
            .Text("Refresh")
            .Invoke(button => button.Clicked += HandleRefreshClicked);
    }

    async void HandleRefreshClicked(object? sender, EventArgs e)
    {
        try
        {
            await newsService.RefreshNews();
        }
        catch (HttpRequestException)
        {
            await DisplayAlertAsync("No connection", "Try again later.", "OK");
        }
    }
}
```

The user can click again while the handler waits. To prevent that, disable the button at the start of the handler and enable it at the end, or use an [asynchronous command](commands.md#asynchronous-commands).

## Changes made by your code

Events such as `TextChanged`, `Toggled` and `ValueChanged` are also raised when a binding or your code changes the value, not only when the user does. A value that you set before `Invoke` raises no event, because nobody listens yet:

```csharp
class NotificationsPage : ContentPage
{
    public NotificationsPage()
    {
        Content = new Switch { IsToggled = true }
            .Center()
            .Invoke(toggle => toggle.Toggled += HandleToggled);
    }

    void HandleToggled(object? sender, ToggledEventArgs e)
    {
        Title = e.Value ? "Notifications are on" : "Notifications are off";
    }
}
```

## Unsubscribe

You don't need to unsubscribe from the controls of a page. When the page is closed, .NET releases the page and its controls together.

Unsubscribe from an object that lives longer than the page, such as a service that the whole app shares. Otherwise it keeps the page in memory. Subscribe when the page appears, and unsubscribe when it disappears:

```csharp
class CartPage : ContentPage
{
    readonly CartService cartService;

    public CartPage(CartService cartService)
    {
        this.cartService = cartService;
    }

    protected override void OnAppearing()
    {
        base.OnAppearing();
        cartService.CartChanged += HandleCartChanged;
        ShowCount();
    }

    protected override void OnDisappearing()
    {
        cartService.CartChanged -= HandleCartChanged;
        base.OnDisappearing();
    }

    void HandleCartChanged(object? sender, EventArgs e) => ShowCount();

    void ShowCount() => Title = $"Cart ({cartService.Count})";
}
```

`OnAppearing` also calls `ShowCount`, because the cart can change while the page isn't on the screen.

To unsubscribe from a control earlier, keep it in a field with `Assign` and use `-=` with the same method: `saveButton.Clicked -= HandleSaveClicked`. You can't unsubscribe a lambda that you wrote in the chain.

## Events of pages

In the class of a page, subscribe without `Invoke`:

```csharp
class InboxPage : ContentPage
{
    readonly InboxViewModel viewModel;

    public InboxPage(InboxViewModel viewModel)
    {
        this.viewModel = viewModel;
        BindingContext = viewModel;

        Appearing += HandleAppearing;
    }

    async void HandleAppearing(object? sender, EventArgs e)
    {
        await viewModel.LoadMessages();
    }
}
```

For a page that you create in a chain, use `Invoke` as for a control:

```csharp
new NavigationPage(new ContentPage { Title = "Home" })
    .Invoke(static page => page.Popped += static (_, e) =>
        Console.WriteLine($"Closed {e.Page.Title}"));
```

| Event | Raised | Second parameter |
| ----- | ------ | ---------------- |
| `Appearing`, `Disappearing` | When the page appears on the screen or disappears from it. This can happen many times. | `EventArgs` |
| `Loaded`, `Unloaded` | When the page is added to the window or removed from it. Every control has these events too. | `EventArgs` |
| `NavigatedTo` | After the user navigated to the page | `NavigatedToEventArgs` |
| `NavigatingFrom` | Before the user leaves the page | `NavigatingFromEventArgs` |
| `NavigatedFrom` | After the user left the page | `NavigatedFromEventArgs` |

## Events of the controls

This table lists the events that you need most often. Each control also has `SizeChanged`, `Loaded` and `Unloaded` with `EventArgs`, and `Focused` and `Unfocused` with `FocusEventArgs`.

| Control | Event | Second parameter |
| ------- | ----- | ---------------- |
| [`Button`](controls/button.md), [`ImageButton`](controls/imagebutton.md) | `Clicked`, `Pressed`, `Released` | `EventArgs` |
| [`CarouselView`](controls/carouselview.md) | `CurrentItemChanged` | `CurrentItemChangedEventArgs` |
| | `PositionChanged` | `PositionChangedEventArgs` |
| [`CheckBox`](controls/checkbox.md), [`RadioButton`](controls/radiobutton.md) | `CheckedChanged` | `CheckedChangedEventArgs` |
| [`CollectionView`](controls/collectionview.md) | `SelectionChanged` | `SelectionChangedEventArgs` |
| | `Scrolled` | `ItemsViewScrolledEventArgs` |
| | `RemainingItemsThresholdReached` | `EventArgs` |
| [`DatePicker`](controls/datepicker.md) | `DateSelected` | `DateChangedEventArgs` |
| [`Entry`](controls/entry.md), [`Editor`](controls/editor.md) | `TextChanged` | `TextChangedEventArgs` |
| | `Completed` | `EventArgs` |
| [`Picker`](controls/picker.md) | `SelectedIndexChanged` | `EventArgs` |
| [`RefreshView`](controls/refreshview.md) | `Refreshing` | `EventArgs` |
| [`ScrollView`](controls/scrollview.md) | `Scrolled` | `ScrolledEventArgs` |
| [`SearchBar`](controls/searchbar.md) | `TextChanged` | `TextChangedEventArgs` |
| | `SearchButtonPressed` | `EventArgs` |
| [`Slider`](controls/slider.md) | `ValueChanged` | `ValueChangedEventArgs` |
| | `DragStarted`, `DragCompleted` | `EventArgs` |
| [`Stepper`](controls/stepper.md) | `ValueChanged` | `ValueChangedEventArgs` |
| `SwipeItem`, `SwipeItemView` in a [`SwipeView`](controls/swipeview.md) | `Invoked` | `EventArgs` |
| [`Switch`](controls/switch.md) | `Toggled` | `ToggledEventArgs` |
| [`TimePicker`](controls/timepicker.md) | `TimeSelected` | `TimeChangedEventArgs` |
| `ToolbarItem`, `MenuItem` | `Clicked` | `EventArgs` |
| [`WebView`](controls/webview.md) | `Navigating` | `WebNavigatingEventArgs` |
| | `Navigated` | `WebNavigatedEventArgs` |

A [`Label`](controls/label.md), an [`Image`](controls/image.md) and a layout have no event for taps. Use a [gesture](gestures.md).

## Examples

You can find event handlers in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/NewsPage.cs).

## API

You can find the source code for `Invoke` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/ObjectExtensions.cs).

## See also

- [Assign, Invoke and Behaviors](assign-and-invoke.md)
- [Commands](commands.md)
- [Gestures](gestures.md)
- [How to subscribe to and unsubscribe from events](/dotnet/csharp/programming-guide/events/how-to-subscribe-to-and-unsubscribe-from-events)
