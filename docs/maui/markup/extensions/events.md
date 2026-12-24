---
title: Event extensions - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: The On<Event> extension methods add an event handler to a control without leaving the method chain.
ms.date: 12/23/2026
---

# Event extensions

C# Markup has an `On<Event>` method for the events of .NET MAUI's controls, pages, windows and `Application`. It adds a handler and returns the control, so you can keep chaining:

```csharp
new Button()
    .Text("Refresh")
    .OnClicked(() => viewModel.RefreshAsync());
```

When the view model has a command, use [`BindCommand`](bindable-object-extensions.md#bindcommand) instead.

There are no methods for the events that .NET MAUI's obsolete controls declare, such as `ListView.ItemTapped`, or for the events of gesture recognizers. For gestures, use `TapGesture`, `PanGesture`, `PinchGesture` or `SwipeGesture`. For another recognizer, such as `PointerGestureRecognizer`, use `Invoke` and `+=`.

## Handlers

Every event takes these handlers:

| Handler | Example |
| ------- | ------- |
| No parameters | `.OnClicked(() => viewModel.Refresh())` |
| The event args, when they have data | `.OnTextChanged(e => viewModel.Search(e.NewTextValue))` |
| The control and the event args | `.OnCompleted((entry, e) => entry.Unfocus())` |

The control has its own type, so you don't cast `sender`. A handler with one parameter always gets the event args, never the control. Events without data, such as `Clicked` and `Loaded`, take no handler with one parameter. To get the control, use `(button, _) => ...`.

You can also pass a method with the same parameters, as in `.OnClicked(Refresh)`. An event handler that you already have, such as `void HandleClicked(object? sender, EventArgs e)`, works too: `.OnClicked(HandleClicked)`.

> [!IMPORTANT]
> `-=` can't remove a handler that an `On<Event>` method added. A page that adds a handler to something that lives longer, such as `Application`, `Window` or `Shell`, stays in memory as long as that does, and the handler keeps running after the page is closed. Add such a handler with `+=`, and remove it with `-=`:
>
> ```csharp
> Window? window;
>
> protected override void OnAppearing()
> {
>     base.OnAppearing();
>     // A page that was just pushed in a Shell has no Window yet
>     window = Window ?? Shell.Current.Window;
>     window?.Resumed += HandleResumed;
> }
>
> protected override void OnDisappearing()
> {
>     window?.Resumed -= HandleResumed;
>     base.OnDisappearing();
> }
>
> async void HandleResumed(object? sender, EventArgs e) => await viewModel.RefreshAsync();
> ```
>
> Inside a method chain, use [`Invoke`](object-extensions.md#invoke) and `+=`.

## Async handlers

A handler can be async, except for some [events that need an answer right away](#events-that-need-an-answer-right-away). Return the `Task`, and C# Markup awaits it:

```csharp
new CollectionView()
    .OnSelectionChanged(async e => await viewModel.ShowDetailsAsync(e.CurrentSelection));
```

An exception in an async handler surfaces as it does in an `async void` event handler: if nothing catches it, the app can crash. Catch the exceptions you expect in the handler.

A method that returns a `ValueTask` needs `async` and `await` in the lambda. Without them, nothing awaits it.

Always return a task. When the view model can be `null`, write `() => viewModel?.SaveAsync() ?? Task.CompletedTask`. A handler that returns `null` throws a `NullReferenceException`.

## Events that need an answer right away

.NET MAUI uses what the handler of these events sets as soon as the handler returns, so they have no async methods. An async handler is a build error, [`MCTM011`](../diagnostics.md#mctm011).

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

`Shell.OnNavigating` does take async handlers. The navigation waits for them, so `Cancel()` works after an `await`:

```csharp
public AppShell()
{
    this.OnNavigating(async e =>
    {
        if (e.Source is not ShellNavigationSource.Push && CurrentPage is EditPage editPage && !await editPage.CanLeaveAsync())
        {
            e.Cancel();
        }
    });
}
```

`ShellNavigationSource.Push` means that a page opens on top, so the edit page stays open. Popups and modal pages count too: without the check, a question on one runs this handler again and again.

Add the handler once, in your `Shell`, as here. When each page adds its own, the pages that are already closed ask too.

Return the `Task`: the navigation doesn't wait for an `async void` method.

To open another page instead, call `Cancel()` first, then `GoToAsync`:

```csharp
this.OnNavigating(async e =>
{
    if (e.Target.Location.OriginalString.Contains("account", StringComparison.Ordinal) && !await viewModel.IsSignedInAsync())
    {
        e.Cancel();
        await GoToAsync("//login");
    }
});
```

The navigation doesn't wait, and `Cancel()` does nothing, when `CanCancel` is `false`, for example when your code sets `Shell.CurrentItem`. Use `GoToAsync` for a navigation that a handler must be able to stop.

An async handler can't stop the Android back button on the first page of a tab. Override `OnBackButtonPressed` on that page instead.

## Handle a new binding context

`OnBindingContextChanged` has a version that gives you the new binding context with its type. Write the types of both parameters. Without them, the second parameter is the event args, as in every other `On<Event>` method:

```csharp
new Border()
    .OnBindingContextChanged((Border border, Item item) => border.Stroke = item.Color);
```

To pass a method, write the type arguments: `.OnBindingContextChanged<Border, Item>(ShowItem)`.

The handler runs only when the binding context changes after this call, and only when the new one has that type.

In a list, .NET MAUI can give a cell another item while an async handler waits. After an `await`, check that `border.BindingContext` is still your item before you change the control.

## In your own page or control

Inside a class that derives from the control, call the method on `this`:

```csharp
public SearchPage(SearchViewModel viewModel)
{
    this.OnAppearing(() => viewModel.LoadAsync());
}
```

`SearchBar.OnSearchButtonPressed()` and `SwipeItemView.OnInvoked()` without an argument are .NET MAUI's own methods, which raise the event.

The methods also work on your own controls, and on other libraries' controls, for the events that they inherit from .NET MAUI's controls. For an event that such a control declares itself, use `Invoke` and `+=`. Do the same when a control from another library declares its own version of a .NET MAUI event, such as `Focused`: `OnFocused` adds the handler to .NET MAUI's event, which that control may never raise.

## When a handler doesn't compile

The compiler's message often names the wrong cause:

| Error | Cause | Fix |
| ----- | ----- | --- |
| CS1593 | The lambda has one parameter, but the event has no data, as in `.OnClicked(button => ...)`. | Use `() => ...`, or `(button, _) => ...` when you need the control. |
| CS1503 | You passed a method that has an optional parameter, such as `Task RefreshAsync(CancellationToken token = default)`, or an `EventHandler` variable. | Use a lambda, `() => RefreshAsync()`. For a variable, pass `handler.Invoke`. |
| CS1503 from `OnBindingContextChanged` | You passed a method that takes the new binding context. | Write the type arguments, `.OnBindingContextChanged<Border, Item>(ShowItem)`. |
| CS0407, or CS1503 for a method with parameters | You passed a method that returns a `ValueTask`. | Use a lambda, `async () => await SaveAsync()`. |
| CS0029, CS0311, CS1643 or CS1662 | The lambda declares the control as `object? sender`, or the control doesn't have the event. | Leave out the parameter types, as in `(button, e) => ...`, and check that the control has the event. |
| CS1501, CS1660 or CS0103 | You called the method in your own page without `this`. | `this.OnAppearing(...)`. |
| CS1501, and `this` is there | The handler doesn't fit, for the same reason as CS1593 or CS1503. | Use the fix for CS1593 or CS1503. |
| CS0121 | Another library has a method with the same name. | Use the full name, `CommunityToolkit.Maui.Markup.ButtonExtensions.OnClicked(button, ...)`, or import only one of the namespaces. |

## Good to know

- `Loaded` is raised each time the control is added to a window. `OnLoaded` also runs the handler right away when the control is already in one.
- `HandlerChanged` is also raised when the handler is removed.
- `Slider.ValueChanged` and `Stepper.ValueChanged` are also raised when a new `Minimum` or `Maximum` moves the value.
- On Android, `HybridWebView` raises `RawMessageReceived` and `WebResourceRequested` on a background thread. Use `Dispatcher` to change the UI.
- Async work in a `Window`'s `Deactivated`, `Stopped` or `Destroying` handler may not finish before the operating system suspends or ends the app.
- A page can use `OnRequestedThemeChanged` and never remove its handler: .NET MAUI keeps the handlers of `Application.RequestedThemeChanged` only while the object that they belong to is in memory. Pass a method of your `App` class, page or service. A lambda that uses a local variable or a parameter of the method around it stops running after a garbage collection.

## API

You can find the source code for the event extension methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).
