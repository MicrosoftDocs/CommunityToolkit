---
title: Events in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Handle the events of .NET MAUI controls, pages and windows with the On methods of C# Markup, such as OnClicked and OnTextChanged, with sync or async handlers.
ms.date: 01/01/2027
---

# Events in C# Markup

C# Markup has an `On` method for the events of .NET MAUI's controls, pages, windows and `Application`, such as `OnClicked` for `Clicked`. It adds a handler and returns the control, so you can keep chaining. In the following page, the user signs up with the button or with the return key:

```csharp
using CommunityToolkit.Maui.Markup;

class NewsletterPage : ContentPage
{
    readonly Entry emailEntry;

    public NewsletterPage()
    {
        Content = new VerticalStackLayout()
            .Spacing(16)
            .Padding(24)
            .Children(
                new Entry()
                    .Placeholder("Email")
                    .Keyboard(Keyboard.Email)
                    .Assign(out emailEntry)
                    .OnCompleted(HandleSignUp),

                new Button()
                    .Text("Sign up")
                    .OnClicked(HandleSignUp));
    }

    Task HandleSignUp() =>
        DisplayAlertAsync("Thank you", $"We send our news to {emailEntry.Text}.", "OK");
}
```

[`Assign`](assign-and-invoke.md) puts the entry in a field, so the handler can read its text.

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

## Events or commands

Use an event for work that needs the page, such as an alert, a navigation or an animation. Use a [command](commands.md) for work that belongs in your view model. When a button has both, the command runs first, then `Clicked` is raised.

To run a command for an event that has none, such as `Focused`, call it in a handler or use the [EventToCommandBehavior](../behaviors/event-to-command-behavior.md#c-markup) of the .NET MAUI Community Toolkit.

## Handlers

The handler of an `On` method takes the parameters that you need:

| Handler | Example |
| ------- | ------- |
| No parameters | `.OnClicked(() => viewModel.Refresh())` |
| The event args, when they have data | `.OnTextChanged(e => viewModel.Search(e.NewTextValue))` |
| The control and the event args | `.OnCompleted((entry, e) => entry.Unfocus())` |

- The control has its own type, so you don't cast `sender`.
- A handler with one parameter always gets the event args, never the control.
- Events without data, such as `Clicked` and `Loaded`, take no handler with one parameter. To get the control, use `(button, _) => ...`.

You can also pass a method with the same parameters, as in `.OnClicked(HandleSignUp)`. An event handler that you already have, such as `void HandleClicked(object? sender, EventArgs e)`, works too.

To add several handlers, chain the methods:

```csharp
class SearchPage : ContentPage
{
    public SearchPage()
    {
        Content = new SearchBar()
            .Placeholder("Search")
            .OnTextChanged(e => Title = e.NewTextValue)
            .OnSearchButtonPressed((searchBar, _) => Title = $"Results for {searchBar.Text}");
    }
}
```

### Get the item of a row

In a list, the binding context of a control is the item of its row. Read it from the control:

```csharp
class OrdersPage : ContentPage
{
    public OrdersPage(OrdersViewModel viewModel)
    {
        Content = new CollectionView()
            .ItemsSource(viewModel.Orders)
            .ItemTemplate(() => new Button()
                .Bind(Button.TextProperty, static (Order order) => order.Number)
                .OnClicked(HandleOrderClicked));
    }

    void HandleOrderClicked(Button button, EventArgs e)
    {
        if (button.BindingContext is Order order)
        {
            Title = $"Order {order.Number}";
        }
    }
}
```

## Async handlers

A handler can be async, except for some [events that need an answer right away](#events-that-need-an-answer-right-away). Return the `Task`, and C# Markup awaits it:

```csharp
class NewsPage : ContentPage
{
    readonly NewsService newsService;

    public NewsPage(NewsService newsService)
    {
        this.newsService = newsService;

        Content = new Button()
            .Text("Refresh")
            .OnClicked(HandleRefreshClicked);
    }

    async Task HandleRefreshClicked()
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

- An exception in an async handler behaves as in an `async void` event handler: if nothing catches it, the app can crash. Catch the exceptions that you expect in the handler.
- A method that returns a `ValueTask` needs `async` and `await` in the lambda, as in `.OnClicked(async () => await SaveAsync())`. Without them, nothing awaits it.
- Always return a task. When the view model can be `null`, write `() => viewModel?.SaveAsync() ?? Task.CompletedTask`. A handler that returns `null` throws a `NullReferenceException`.
- The user can click again while the handler waits. To prevent that, disable the button at the start of the handler and enable it at the end, or use an [asynchronous command](commands.md#asynchronous-commands).

## Events that need an answer right away

.NET MAUI uses what the handler of these events sets as soon as the handler returns, so they have no async methods. An async handler is a build error, [`MCTM011`](diagnostics.md#mctm011).

| Event | Set this before the handler returns |
| ----- | ----------------------------------- |
| `WebView.Navigating` | `Cancel` |
| `Window.ModalPopping`, `Application.ModalPopping` | `Cancel` |
| `Window.Backgrounding` | Entries in `State` |
| `HybridWebView.WebViewInitializing` | The settings in `PlatformArgs` |
| `HybridWebView.WebResourceRequested` | `Handled`, and call `SetResponse` |

```csharp
new WebView()
    .OnNavigating(e => e.Cancel = !e.Url.StartsWith("https://", StringComparison.Ordinal));
```

To `await` something after you set the value, add the handler with `Invoke` and `+=`, as on the [WebView page](controls/webview.md#events).

`Shell.OnNavigating` does take async handlers. The navigation waits for them, so `Cancel()` works after an `await`:

```csharp
class MainShell : Shell
{
    public MainShell()
    {
        this.OnNavigating(async e =>
        {
            if (e.Source is not ShellNavigationSource.Push
                && CurrentPage is EditPage editPage
                && !await editPage.CanLeaveAsync())
            {
                e.Cancel();
            }
        });
    }
}
```

- `ShellNavigationSource.Push` means that a page opens on top, so the edit page stays open. Popups and modal pages count too: without this check, a question that you show on one of them runs the handler again and again.
- Add the handler once, in your `Shell`, as here. When each page adds its own, the pages that are already closed ask too.
- Return the `Task`: the navigation doesn't wait for an `async void` method.
- To open another page instead, call `Cancel()` first, then `GoToAsync`.
- The navigation doesn't wait, and `Cancel()` does nothing, when `CanCancel` is `false`, for example when your code sets `Shell.CurrentItem`. Use `GoToAsync` for a navigation that a handler must be able to stop.
- An async handler can't stop the Android back button on the first page of a tab. Override `OnBackButtonPressed` on that page instead.

## Handle a new binding context

`OnBindingContextChanged` can also give you the new binding context with its type. Write the types of both parameters:

```csharp
new Border()
    .OnBindingContextChanged((Border border, Item item) => border.Stroke = item.Color);
```

Without the types, the second parameter is the event args, as in every other `On` method. To pass a method, write the type arguments: `.OnBindingContextChanged<Border, Item>(ShowItem)`.

The handler runs only when the binding context changes after this call, and only when the new one has that type.

In a list, .NET MAUI can give a cell another item while an async handler waits. After an `await`, check that `border.BindingContext` is still your item before you change the control.

## Changes made by your code

Events such as `TextChanged`, `Toggled` and `ValueChanged` are also raised when a binding or your code changes the value, not only when the user does. A value that you set before the `On` method raises no event, because nobody listens yet:

```csharp
class NotificationsPage : ContentPage
{
    public NotificationsPage()
    {
        Content = new Switch()
            .IsToggled(true)
            .Center()
            .OnToggled(e => Title = e.Value ? "Notifications are on" : "Notifications are off");
    }
}
```

## Events of pages

In the class of a page, call the method on `this`:

```csharp
class InboxPage : ContentPage
{
    public InboxPage(InboxViewModel viewModel)
    {
        BindingContext = viewModel;

        this.OnAppearing(() => viewModel.LoadMessages());
    }
}
```

A page that you create in a chain takes it as a control does:

```csharp
new NavigationPage(new ContentPage().Title("Home"))
    .OnPopped(static e => Console.WriteLine($"Closed {e.Page.Title}"));
```

| Method | The handler runs | Event args |
| ------ | ---------------- | ---------- |
| `OnAppearing`, `OnDisappearing` | When the page appears on the screen or disappears from it. This can happen many times. | `EventArgs` |
| `OnLoaded`, `OnUnloaded` | When the page is added to the window or removed from it. Every control has these methods too. | `EventArgs` |
| `OnNavigatedTo` | After the user navigated to the page | `NavigatedToEventArgs` |
| `OnNavigatingFrom` | Before the user leaves the page | `NavigatingFromEventArgs` |
| `OnNavigatedFrom` | After the user left the page | `NavigatedFromEventArgs` |

## Remove a handler

You don't need to remove handlers from the controls of a page: when the page is closed, .NET releases the page and its controls together.

`-=` can't remove a handler that an `On` method added. To remove one earlier, keep the control in a field with `Assign`, add a method with `+=`, and remove the same method with `-=`: `saveButton.Clicked -= HandleSaveClicked`.

An object that lives longer than the page is different, such as `Window`, `Shell` or a service that the whole app shares. A handler keeps the page in memory as long as that object, and keeps running after the page is closed. Add such a handler with `+=` when the page appears, and remove it with `-=` when it disappears:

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

`Application.RequestedThemeChanged` is an exception: a page can use `OnRequestedThemeChanged` and never remove its handler, because .NET MAUI keeps these handlers only while the object that they belong to is in memory. Pass a method of your `App` class, page or service, not a lambda. A lambda that uses a local variable or a parameter of the method around it stops running after a garbage collection.

## Events without a method

For an event without an `On` method, use `Invoke` and `+=`: an event that your own control or a control of another library declares, and the events of gesture recognizers such as `PointerGestureRecognizer`. For taps, swipes, pans and pinches, use the [gesture methods](gestures.md). Obsolete controls, such as `ListView`, have no methods for their own events.

The `On` methods work on your own controls for the events that they inherit from .NET MAUI's controls. When a control of another library declares its own version of such an event, such as `Focused`, use `Invoke` and `+=`: `OnFocused` adds the handler to .NET MAUI's event, which that control may never raise.

`SearchBar.OnSearchButtonPressed()` and `SwipeItemView.OnInvoked()` without an argument are .NET MAUI's own methods, which raise the event.

## When a handler doesn't compile

The compiler's message often names the wrong cause:

| Error | Cause | Fix |
| ----- | ----- | --- |
| CS1593 | The lambda has one parameter, but the event has no data, as in `.OnClicked(button => ...)`. | Use `() => ...`, or `(button, _) => ...` when you need the control. |
| CS1503 | You passed a method that has an optional parameter, such as `Task RefreshAsync(CancellationToken token = default)`, or an `EventHandler` variable. | Use a lambda, `() => RefreshAsync()`. For a variable, pass `handler.Invoke`. |
| CS1503 from `OnBindingContextChanged` | You passed a method that takes the new binding context. | Write the type arguments, `.OnBindingContextChanged<Border, Item>(ShowItem)`. |
| CS0407, or CS1503 for a method with parameters | You passed a method that returns a `ValueTask`. | Use a lambda, `async () => await SaveAsync()`. |
| CS0029, CS0311, CS1643 or CS1662 | The lambda declares the control as `object? sender`, or the control doesn't have the event. | Leave out the parameter types, as in `(button, e) => ...`, and check that the control has the event. |
| CS1501, CS1660 or CS0103 | You called the method in your own page without `this`. | `this.OnAppearing(...)` |
| CS1501, and `this` is there | The handler doesn't fit, for the same reason as CS1593 or CS1503. | Use the fix for CS1593 or CS1503. |
| CS0121 | Another library has a method with the same name. | Call it by its full name, such as `CommunityToolkit.Maui.Markup.ButtonExtensions.OnClicked(button, ...)`, or import only one of the namespaces. |

## Events of the controls

This table lists the methods that you need most often. For any other event, the method is `On` and the name of the event. Each control also has `OnSizeChanged`, `OnLoaded` and `OnUnloaded` with `EventArgs`, and `OnFocused` and `OnUnfocused` with `FocusEventArgs`.

| Control | Method | Event args |
| ------- | ------ | ---------- |
| [`Button`](controls/button.md), [`ImageButton`](controls/imagebutton.md) | `OnClicked`, `OnPressed`, `OnReleased` | `EventArgs` |
| [`CarouselView`](controls/carouselview.md) | `OnCurrentItemChanged` | `CurrentItemChangedEventArgs` |
| | `OnPositionChanged` | `PositionChangedEventArgs` |
| [`CheckBox`](controls/checkbox.md), [`RadioButton`](controls/radiobutton.md) | `OnCheckedChanged` | `CheckedChangedEventArgs` |
| [`CollectionView`](controls/collectionview.md) | `OnSelectionChanged` | `SelectionChangedEventArgs` |
| | `OnScrolled` | `ItemsViewScrolledEventArgs` |
| | `OnRemainingItemsThresholdReached` | `EventArgs` |
| [`DatePicker`](controls/datepicker.md) | `OnDateSelected` | `DateChangedEventArgs` |
| [`Entry`](controls/entry.md), [`Editor`](controls/editor.md) | `OnTextChanged` | `TextChangedEventArgs` |
| | `OnCompleted` | `EventArgs` |
| [`Picker`](controls/picker.md) | `OnSelectedIndexChanged` | `EventArgs` |
| [`RefreshView`](controls/refreshview.md) | `OnRefreshing` | `EventArgs` |
| [`ScrollView`](controls/scrollview.md) | `OnScrolled` | `ScrolledEventArgs` |
| [`SearchBar`](controls/searchbar.md) | `OnTextChanged` | `TextChangedEventArgs` |
| | `OnSearchButtonPressed` | `EventArgs` |
| [`SearchHandler`](controls/searchhandler.md) | `OnQueryChanged` | `string`, the new text |
| [`Slider`](controls/slider.md) | `OnValueChanged` | `ValueChangedEventArgs` |
| | `OnDragStarted`, `OnDragCompleted` | `EventArgs` |
| [`Stepper`](controls/stepper.md) | `OnValueChanged` | `ValueChangedEventArgs` |
| `SwipeItem`, `SwipeItemView` in a [`SwipeView`](controls/swipeview.md) | `OnInvoked` | `EventArgs` |
| [`Switch`](controls/switch.md) | `OnToggled` | `ToggledEventArgs` |
| [`TimePicker`](controls/timepicker.md) | `OnTimeSelected` | `TimeChangedEventArgs` |
| [`ToolbarItem`](pages/toolbar.md), `MenuItem`, [`MenuFlyoutItem`](pages/menus.md) | `OnClicked` | `EventArgs` |
| [`WebView`](controls/webview.md) | `OnNavigating` | `WebNavigatingEventArgs` |
| | `OnNavigated` | `WebNavigatedEventArgs` |
| [`NavigationPage`](pages/navigationpage.md) | `OnPushed`, `OnPopped`, `OnPoppedToRoot` | `NavigationEventArgs` |
| [`TabbedPage`](pages/tabbedpage.md) | `OnCurrentPageChanged` | `EventArgs` |
| [`FlyoutPage`](pages/flyoutpage.md) | `OnIsPresentedChanged` | `EventArgs` |
| [`Window`](pages/window.md) | `OnCreated`, `OnActivated`, `OnDeactivated`, `OnStopped`, `OnResumed`, `OnDestroying` | `EventArgs` |
| `Shell` | `OnNavigating` | `ShellNavigatingEventArgs` |
| | `OnNavigated` | `ShellNavigatedEventArgs` |
| `Application` | `OnRequestedThemeChanged` | `AppThemeChangedEventArgs` |

A [`Label`](controls/label.md), an [`Image`](controls/image.md) and a layout have no event for taps. Use a [gesture](gestures.md).

Some events behave differently than their names suggest:

- `OnLoaded` runs each time the control is added to a window, and right away when the control is already in one.
- `OnHandlerChanged` also runs when the handler of the control is removed.
- `OnValueChanged` of a `Slider` or `Stepper` also runs when a new `Minimum` or `Maximum` moves the value.
- On Android, `HybridWebView` raises `RawMessageReceived` and `WebResourceRequested` on a background thread. Use `Dispatcher` to change the UI.
- Async work in an `OnDeactivated`, `OnStopped` or `OnDestroying` handler of a `Window` may not finish before the operating system suspends or ends the app.

## Examples

You can find event methods in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/NewsPage.cs).

## API

C# Markup generates the `On` methods from the events of .NET MAUI. You can find the source code on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/MarkupEvents.cs).

## See also

- [Assign, Invoke and Behaviors](assign-and-invoke.md)
- [Commands](commands.md)
- [Gestures](gestures.md)
- [How to subscribe to and unsubscribe from events](/dotnet/csharp/programming-guide/events/how-to-subscribe-to-and-unsubscribe-from-events)
