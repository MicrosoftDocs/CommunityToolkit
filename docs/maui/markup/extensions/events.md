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
> `-=` can't remove a handler that an `On<Event>` method added. When you must remove a handler later, add it with `+=`:
>
> ```csharp
> new CollectionView()
>     .Invoke(collectionView => collectionView.SelectionChanged += HandleSelectionChanged);
> ```

## Async handlers

A handler can be async, except for some [events that need an answer right away](#events-that-need-an-answer-right-away). Return the `Task`, and C# Markup awaits it:

```csharp
new CollectionView()
    .OnSelectionChanged(async e => await viewModel.ShowDetailsAsync(e.CurrentSelection));
```

An exception in an async handler surfaces as it does in an `async void` event handler: if nothing catches it, the app can crash. Catch the exceptions you expect in the handler.

A method that returns a `ValueTask` needs `async` and `await` in the lambda. Without them, nothing awaits it.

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
shell.OnNavigating(async e =>
{
    if (!await viewModel.CanLeaveAsync())
    {
        e.Cancel();
    }
});
```

The navigation doesn't wait, and `Cancel()` does nothing, when `CanCancel` is `false`, for example when your code sets `Shell.CurrentItem`. Use `GoToAsync` for a navigation that a handler must be able to stop.

## Handle a new binding context

`OnBindingContextChanged` has a version that gives you the new binding context with its type. Write the types of both parameters:

```csharp
new Border()
    .OnBindingContextChanged((Border border, Item item) => border.Stroke = item.Color);
```

The handler runs only when the binding context changes after this call, and only when the new one has that type.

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
| CS0029, CS0311, CS1643 or CS1662 | The lambda declares the control as `object? sender`, or the control doesn't have the event. | Leave out the parameter types, as in `(button, e) => ...`, and check that the control has the event. |
| CS1501, CS1660 or CS0103 | You called the method in your own page without `this`. | `this.OnAppearing(...)`. |
| CS1501, and `this` is there | The handler doesn't fit, for the same reason as CS1593 or CS1503. | Use the fix for CS1593 or CS1503. |
| CS0121 | Another library has a method with the same name. | Call it as `ButtonExtensions.OnClicked(button, ...)`, or import only one of the namespaces. |

## Good to know

- `Loaded` is raised each time the control is added to a window. `OnLoaded` also runs the handler right away when the control is already in one.
- `HandlerChanged` is also raised when the handler is removed.
- `Slider.ValueChanged` and `Stepper.ValueChanged` are also raised when a new `Minimum` or `Maximum` moves the value.
- On Android, `HybridWebView` raises `RawMessageReceived` and `WebResourceRequested` on a background thread. Use `Dispatcher` to change the UI.
- Async work in a `Window`'s `Deactivated`, `Stopped` or `Destroying` handler may not finish before the operating system suspends or ends the app.
- A page that adds a handler to an event of `Application` or `Window` stays in memory as long as the `Application` or `Window` does.
- `Application.RequestedThemeChanged` is the exception: .NET MAUI keeps its handlers only while the object that they belong to is in memory. Pass a method of your `App` class, page or service. A lambda that uses a local variable or a parameter of the method around it stops running after a garbage collection.

## API

You can find the source code for the event extension methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).
