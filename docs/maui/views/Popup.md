---
title: Popup - .NET MAUI Community Toolkit
author: bijington
description: The Popup view allows developers to build their own custom UI and present it to their users.
ms.date: 01/01/2027
---

# Popup

Popups are a common way of presenting information to a user that relates to their current task. Operating systems provide a way to show a message and require a response from the user, these alerts are typically restrictive in terms of the content a developer can provide and also the layout and appearance.

> [!NOTE]
> If you wish to present something to the user that is more subtle, then check out our [Toast](../alerts/toast.md) and [Snackbar](../alerts/snackbar.md) options.

The `Popup` view allows developers to build their own custom UI and present it to their users.

The .NET MAUI Community Toolkit provides 2 approaches to create a `Popup` that can be shown in a .NET MAUI application. These approaches will depend on the use case. This page focuses on the simplest form of `Popup` - simply rendering an overlay in an application. For a more advanced approach, enabling the ability to return a result from the `Popup`, please refer to [Popup - Returning a result](./popup/popup-result.md).

## Displaying a Popup

The .NET MAUI Community Toolkit provides multiple approaches to display a `Popup` in a .NET MAUI application:

1. In a `ContentPage`, call to the `this.ShowPopupAsync()` extension method, passing in a `View` to display in the Popup
    - **Note:** To further customize a Popup, please refer to the [**PopupOptions** documentation](./popup/popup-options.md).
2. Returning a result from the `Popup`
    - Please refer to the [**Popup - Returning a result** documentation](./popup/popup-result.md).
3. Using the `PopupService`
    - Please refer to the [**PopupService** documentation](./popup-service.md).

The documentation below demonstrates the simplest way to display a Popup using the `.ShowPopupAsync()` extension method. This method returns a `Task<IPopupResult>` that will complete when the Popup closes. The `PopupOptions` provided are optional.

```cs
using CommunityToolkit.Maui;
using CommunityToolkit.Maui.Extensions;
using Microsoft.Maui.Controls.Shapes;

public class MainPage : ContentPage
{
    // ...

    async void DisplayPopupButtonClicked(object? sender, EventArgs e)
    {
        await this.ShowPopupAsync(new ContentView
        {
            Content = new Label { Text = "This is a very important message!" }
        }, new PopupOptions
        {
            CanBeDismissedByTappingOutsideOfPopup = false,
            Shape = new RoundRectangle
            {
                CornerRadius = new CornerRadius(20, 20, 20, 20),
                StrokeThickness = 2,
                Stroke = Colors.LightGray
            }
        });

        /**** Alternatively, Shell.Current can be used to display a Popup

        await Shell.Current.ShowPopupAsync(new ContentView
        {
            Content = new Label { Text = "This is a very important message!" }
        }, new PopupOptions
        {
            CanBeDismissedByTappingOutsideOfPopup = false,
            Shape = new RoundRectangle
            {
                CornerRadius = new CornerRadius(20, 20, 20, 20),
                StrokeThickness = 2,
                Stroke = Colors.LightGray
            }
        });
        ****/
    }
}
```

![A white popup with rounded corners, a light gray border and a shadow shows "This is a very important message!" over the dimmed page, on iOS.](../images/views/popup/popup-with-padding.png)

Alternatively, a `Popup` can be created in XAML or C# and passed into `ShowPopupAsync()`.

### Building a Popup in XAML

The easiest way to create a `Popup` is to add a new `.NET MAUI ContentView (XAML)` to your project. This will create 2 files: a _*.xaml_ file and a _*.xaml.cs_ file. 

Replace the contents of _*.xaml_ with the following:

```xaml
<ContentView
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    x:Class="MyProject.SimplePopup">

    <Label Text="This is a very important message!" />
    
</ContentView>
```

The default values for `HorizontalOptions` and `VerticalOptions` will result in the `Popup` being displayed in the center of page that it overlays.

A popup will present with a default `Padding` of 15. To change it for every popup, use [`SetPopupDefaults`](#setting-popup-defaults). To change it for one popup, make it a `Popup`, as in [Popup - Returning a result](./popup/popup-result.md), and set its `Padding`. When you show a view that isn't a `Popup`, its own `Padding` and `Margin` are currently [applied twice](https://github.com/CommunityToolkit/Maui/issues/3615).

A `WidthRequest` or `HeightRequest` that is larger than the space inside the window, minus the `Margin` and the stroke of the `Shape`, is limited to that space while the `Popup` is displayed. The `Popup` then keeps its `Margin` to the edges of the window, so the user can still tap outside of it. The values of `WidthRequest` and `HeightRequest` don't change. On Android, that space [can get smaller while the on-screen keyboard is open](#platform-notes).

> [!TIP]
> To let a popup close itself with a result (`CloseAsync(result)`), the code-behind file (_*.xaml.cs_) must inherit from `Popup<T>` (found in `CommunityToolkit.Maui.Views`). A popup made from another view returns a result when you close it with `ClosePopupAsync(result)`. For a complete example demonstrating `Popup<T>`, please refer to [Popup - Returning a result](./popup/popup-result.md).

### Presenting a Popup Created in XAML

Once the `Popup` has been created in XAML, it can then be presented through the use of the `Popup` extension methods used on a `Page`, `Shell` or an `INavigation`, or through the [`IPopupService`](popup-service.md) implementation from this toolkit.

The following example shows how to instantiate and show the `SimplePopup` created in the previous example through an extension method on a `ContentPage`.

```csharp
using CommunityToolkit.Maui;
using CommunityToolkit.Maui.Extensions;

namespace MyProject;

public class MyPage : ContentPage
{
    public async Task DisplayPopup(CancellationToken token)
    {
        var popup = new SimplePopup();

        await this.ShowPopupAsync(popup, PopupOptions.Empty, token);
    }
}
```

![The SimplePopup shows "This is a very important message!" with the default padding over the dimmed page, on iOS.](../images/views/popup/popup-with-padding.png "Popup rendering with padding around a simple label")

## Closing a Popup

There are 2 different ways that a `Popup` can be closed: 

1. A Popup can be closed programmatically 
2. A Popup can be closed when a user taps outside of the popup
    - **Note** To prevent a Popup from closing when a user taps outside of it, set `PopupOptions.CanBeDismissedByTappingOutsideOfPopup` to `false`

### 1. Programmatically closing a Popup

There are 3 options to close a `Popup` programmatically:

1. In a `ContentPage`, use the `this.ClosePopupAsync()` extension method
2. In an app using `Shell`, use `Shell.Current.ClosePopupAsync()` extension method
3. Use the `PopupService`
    - Please refer to the [**PopupService** documentation](./popup-service.md).

In the example below, we demonstrate how to use `this.ClosePopupAsync()` in a `ContentPage`. To learn how to use `PopupService` to close a Popup, please refer to the [**PopupService** documentation](./popup-service.md). 

```csharp
using CommunityToolkit.Maui;
using CommunityToolkit.Maui.Extensions;

namespace MyProject;

public class MyPage : ContentPage
{
    public async Task DisplayAutomaticallyClosingPopup(TimeSpan displayTimeSpan, CancellationToken token)
    {
        var popup = new SimplePopup();

        // This Popup is closed programmatically after displayTimeSpan
        this.ShowPopup(popup, new PopupOptions
        {
            CanBeDismissedByTappingOutsideOfPopup = false
        });

        await Task.Delay(displayTimeSpan, token);

        await this.ClosePopupAsync(token);

        /**** Alternatively, Shell.Current can be used to close a Popup
        Shell.Current.ShowPopup(popup, new PopupOptions
        {
            CanBeDismissedByTappingOutsideOfPopup = false
        });

        await Task.Delay(displayTimeSpan, token);

        await Shell.Current.ClosePopupAsync(token);
        ***/

    }
}
```

### 2. Tapping outside of the Popup

By default a user can tap outside of the `Popup` to dismiss it. This can be controlled through the use of the `PopupOptions.CanBeDismissedByTappingOutsideOfPopup` property, or the `CanBeDismissedByTappingOutsideOfPopup` property of the `Popup`. Setting either property to `false` will prevent a user from being able to dismiss the `Popup` by tapping outside of it: the `Popup` is dismissed only while both are `true`. See [PopupOptions](./popup/popup-options.md) for more details.

### Navigation removes the Popup

A `Popup` is displayed on a modal page, so navigation can remove it without a call to `CloseAsync`. For example, Shell navigates to another route, other code calls `PopModalAsync`, or the `Page` of the `Window` is replaced. After .NET MAUI has removed the `Popup`, the task that `ShowPopupAsync` returned completes with an `IPopupResult` whose `WasDismissedByTappingOutsideOfPopup` is `true`, like when the user dismisses the `Popup` by tapping outside of it, and `Closed` is raised once. Earlier versions left that task pending and never raised `Closed`.

### Navigation that the app cancels

> [!NOTE]
> `ShowPopupAsync`, `CloseAsync` and `ClosePopupAsync` throw an `OperationCanceledException` when the app cancels the navigation that displays or removes the `Popup`, for example by calling `e.Cancel()` in a `Shell.Navigating` handler, or by setting `e.Cancel` to `true` in a `Window.ModalPopping` or `Application.ModalPopping` handler. The `Popup` is then not displayed, or stays open. Earlier versions left the call pending forever.
>
> A tap outside of the `Popup`, or the hardware back button on Android, that triggers a navigation the app cancels does not throw: the `Popup` stays open and a later tap or back press can close it.

### Closing on the INavigation you pass

`ClosePopupAsync` and `TryClosePopupAsync` close the most recent popup on the `INavigation` that you pass in. They don't fall back to `Shell.Current`. An `INavigation` that shows no modal page (for example a stale one) gives `PopupNotFoundException`. One whose top modal page isn't a popup gives `PopupBlockedException`. `ClosePopupAsync` throws the exception and `TryClosePopupAsync` returns it.

> [!IMPORTANT]
> This is a behavior change in CommunityToolkit.Maui v18.0.0 for `ClosePopupAsync` and `IPopupService.ClosePopupAsync`. Through v17.0.0, they could close a popup found through `Shell.Current`.

## Showing and closing a Popup without exceptions

`ShowPopupAsync` and `ClosePopupAsync` throw when they fail. The `Try` methods return the failure instead, so a failed popup never needs a `try`/`catch`.

> [!NOTE]
> The `Try` methods return a C# 15 union. Pattern matching on it needs C# 15, the default for `net11.0`. See [Older C# versions](#older-c-versions).

Each `Try` method returns a `PopupResultOrException` (or `PopupResultOrException<T>`). It holds either the `IPopupResult` of the closed popup or the `Exception` the operation failed with.

| Show | Close |
| --- | --- |
| `TryShowPopupAsync(this Page, View, IPopupOptions?, CancellationToken)` | `TryClosePopupAsync(this Page, CancellationToken)` |
| `TryShowPopupAsync(this INavigation, View, IPopupOptions?, CancellationToken)` | `TryClosePopupAsync(this INavigation, CancellationToken)` |
| `TryShowPopupAsync(this Shell, View, IPopupOptions?, IDictionary<string, object>?, CancellationToken)` | `TryClosePopupAsync<TResult>(this Page, TResult, CancellationToken)` |
| `TryShowPopupAsync<TResult>(this Page, ...)` | `TryClosePopupAsync<TResult>(this INavigation, TResult, CancellationToken)` |
| `TryShowPopupAsync<TResult>(this INavigation, ...)` | |
| `TryShowPopupAsync<TResult>(this Shell, ...)` | |

To use the `Try` methods with the `IPopupService`, see [PopupService](popup-service.md#showing-and-closing-a-popup-without-exceptions).

### Choosing between Try and Show/Close

- Use `TryShowPopupAsync` or `TryClosePopupAsync` when a failure is expected and the app reacts to it, for example when a popup can be blocked by another page or canceled by the user.
- Use `ShowPopupAsync` or `ClosePopupAsync` when a failure is a bug that should surface as an exception.

### Handling every case

Put the dismissed arm before the `IPopupResult<T>` arm. For a non-nullable `T`, reading `Result` of a dismissed popup throws an `InvalidCastException`. Reversing the arms is also compiler error CS8510, because the first arm already matches every `IPopupResult<T>`.

The example shows the `ReturnResultPopup` from [Popup - Returning a result](./popup/popup-result.md).

```csharp
using CommunityToolkit.Maui;
using CommunityToolkit.Maui.Core;
using CommunityToolkit.Maui.Extensions;
using CommunityToolkit.Maui.Views;

namespace MyProject;

public class MyPage : ContentPage
{
    public async Task<string> DisplayPopup(CancellationToken token)
    {
        var popup = new ReturnResultPopup();

        return await this.TryShowPopupAsync<bool>(popup, PopupOptions.Empty, token) switch
        {
            IPopupResult<bool> { WasDismissedByTappingOutsideOfPopup: true } => "Dismissed",
            IPopupResult<bool> popupResult => $"Closed with {popupResult.Result}",
            OperationCanceledException => "Canceled",
            Exception exception => $"Failed: {exception.Message}"
        };
    }
}
```

The `switch` is exhaustive without a discard arm.

### What comes back for each failure

| Situation | Returned |
| --- | --- |
| The popup closes | The `IPopupResult` or `IPopupResult<T>` |
| Navigation removes the popup without `CloseAsync` | A dismissed result (`WasDismissedByTappingOutsideOfPopup` is `true`), not an exception |
| The `INavigation` shows no modal page when closing | `PopupNotFoundException` |
| The top modal page isn't a popup when closing, for example another page is above the popup | `PopupBlockedException` |
| The `CancellationToken` is canceled | `OperationCanceledException`. A popup that is already shown stays open. |
| The app cancels the navigation, for example in `Shell.Navigating`, `Window.ModalPopping` or `Application.ModalPopping` | `OperationCanceledException` |
| An exception is thrown while the popup starts, for example in `OnInitializing` | That exception |

Invalid arguments, such as a `null` page or view, still throw `ArgumentNullException` at the call. They are never returned.

### Results of another type

When the popup closes with a result type that isn't exactly the `TResult` of `ShowPopupAsync<TResult>` or `TryShowPopupAsync<TResult>`, even a type that derives from it, `Result` is `default(TResult)`.

- When the popup calls `CloseAsync` with a value, the result type is the `T` of `Popup<T>`.
- When you close the popup with `ClosePopupAsync` or `TryClosePopupAsync` and a value, also through `IPopupService`, the result type is that call's type argument. C# infers it from the value you pass.

For example:

- A `Popup<string>` shown with `ShowPopupAsync<object>` gives a `null` `Result`.
- A `Popup<object>` shown with `ShowPopupAsync<object>` that calls `CloseAsync("hello")` gives `"hello"`.
- The same popup closed with `this.ClosePopupAsync("hello")` gives `null`, because the result type is `string`.

### Converting to the non-generic union

A `PopupResultOrException<T>` converts implicitly to `PopupResultOrException`, so a method that returns the non-generic union can return the generic one.

### Older C# versions

With a `LangVersion` older than C# 15, switch on `Value` and add a discard arm:

```csharp
var message = (await this.TryShowPopupAsync(popup)).Value switch
{
    IPopupResult { WasDismissedByTappingOutsideOfPopup: true } => "Dismissed",
    IPopupResult => "Closed",
    OperationCanceledException => "Canceled",
    Exception exception => $"Failed: {exception.Message}",
    _ => "No value"
};
```

A `default` union, such as an unassigned field, holds a `null` `Value`. The `Try` methods never return one.

### Using Try from OnDisappearing of a modal page

.NET MAUI removes a modal page that is pushed while another modal page is being popped. When you call `TryShowPopupAsync` on the `Page` in `OnDisappearing` after `PopModalAsync`, it waits until the modal page is removed. The popup then shows on the page below. The `INavigation` and `Shell` overloads don't wait, so use the `Page` overloads of `TryShowPopupAsync` there.

## Lifecycle behavior

It is important to note that a `Popup` will be displayed inside `ContentPage` which is then shown modally in a .NET MAUI application. The impact of this will result in any calling `Page` to have the following lifecycle events to be called:

| Action | Lifecycle event |
| ------ | --------------- |
| Show popup  | Current `Page` will receive `OnNavigatingFrom`, `OnDisappearing` and `OnNavigatedFrom` |
| Close popup  | Previous `Page` will receive `OnAppearing` and `OnNavigatedTo` |

To determine if `OnNavigatedTo(NavigatedToEventArgs)` was called by dismissing `Popup`, you can use the `WasPreviousPageACommunityToolkitPopupPage()` extension method:

```cs
using CommunityToolkit.Maui.Extensions;

protected override void OnNavigatedTo(NavigatedToEventArgs args)
{
    base.OnNavigatedTo(args);
    
    if (args.WasPreviousPageACommunityToolkitPopupPage())
    {
        // If true, `OnNavigatedTo` was called by dismissing a Popup
    }
}
```

To determine whether `OnNavigatingFrom(NavigatingFromEventArgs)` or `OnNavigatedFrom(NavigatedFromEventArgs)` was called by opening a `Popup`, you can use the `IsDestinationPageACommunityToolkitPopupPage()` extension method:

```csharp
using CommunityToolkit.Maui.Extensions;

protected override void OnNavigatingFrom(NavigatingFromEventArgs args)
{
    base.OnNavigatingFrom(args);
    if (args.IsDestinationPageACommunityToolkitPopupPage())
    {
        // If true, `OnNavigatingFrom` was called by starting a Popup
    }
}

protected override void OnNavigatedFrom(NavigatedFromEventArgs args)
{
    base.OnNavigatedFrom(args);
    if (args.IsDestinationPageACommunityToolkitPopupPage())
    {
        // If true, `OnNavigatedFrom` was called by starting a Popup
    }
}
```

When you call the `ShowPopup` or `ShowPopupAsync` extension method on a page, for example `this.ShowPopupAsync(popup)`, from `OnDisappearing` of a modal page that is being removed, for example after `PopModalAsync`, the `Popup` is displayed once the modal page has been removed, on the page below it. The overloads that take an `INavigation` or a `Shell`, and the methods of `IPopupService`, show the `Popup` at once, and .NET MAUI removes it again while it finishes removing the modal page.

## PopupOptions

The `PageOverlayColor`, `Shape`, `Shadow` can all be customized for Popup. See [PopupOptions](./popup/popup-options.md) for more details.

## Setting Popup Defaults

To override the default values for every `Popup` in your app, you can call `.SetPopupDefaults()` and `.SetPopupOptionsDefaults()` when initializing .NET MAUI Community Toolkit.

The `DefaultPopupSettings` provided apply to every `Popup` in your app. The `DefaultPopupOptionsSettings` provided are the options of every `Popup` that is shown without `PopupOptions`, and the initial values of every `PopupOptions` that you create. A value that you set on a `Popup` or a `PopupOptions` takes precedence over them: see [Which value is used](#which-value-is-used).

The example needs `using CommunityToolkit.Maui;`, `using CommunityToolkit.Maui.Alerts;` and `using Microsoft.Maui.Controls.Shapes;`.

```cs
.UseMauiCommunityToolkit(static options =>
{
    options.SetPopupDefaults(new DefaultPopupSettings
    {
        CanBeDismissedByTappingOutsideOfPopup = true,
        BackgroundColor = Colors.Orange,
        BackgroundColorDark = Colors.Black,
        HorizontalOptions = LayoutOptions.End,
        VerticalOptions = LayoutOptions.Start,
        Margin = 72,
        Padding = 4
    });

    options.SetPopupOptionsDefaults(new DefaultPopupOptionsSettings
    {
        CanBeDismissedByTappingOutsideOfPopup = true,
        OnTappingOutsideOfPopup = async () => await Toast.Make("Popup Dismissed").Show(CancellationToken.None),
        PageOverlayColor = Colors.Orange,
        Shadow = null,
        Shape = new Rectangle { StrokeThickness = 0 }
    });
})
```

### Which value is used

The settings above are defaults, and a value that you set on a `Popup` or a `PopupOptions` takes precedence over them. From the lowest to the highest precedence:

1. **The defaults.** `DefaultPopupSettings` provides the default value of `Margin`, `Padding`, `HorizontalOptions`, `VerticalOptions` and `CanBeDismissedByTappingOutsideOfPopup` of every `Popup`. `DefaultPopupOptionsSettings` provides the options of a `Popup` that is shown with `null` options, and the initial values of every `PopupOptions` that you create.
2. **A `Style`** of the `Popup`: explicit, implicit, `StyleClass` or `DynamicResource`. The defaults are default values, not local values, so a `Style` can set these properties.

    For example, in the resources of _App.xaml_, with `xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"` on the root element:

    ```xaml
    <Style TargetType="toolkit:Popup" ApplyToDerivedTypes="True">
        <Setter Property="BackgroundColor" Value="{AppThemeBinding Light=LightYellow, Dark=DarkSlateGray}" />
        <Setter Property="Margin" Value="5" />
    </Style>
    ```

    Without `ApplyToDerivedTypes`, an implicit `Style` doesn't reach popups that derive from `Popup`, such as `Popup<T>`.

3. **A value that you set on the `Popup` or the `PopupOptions`**, in XAML or in code, or a binding.
4. **[`OnInitializing`](#customizing-a-popup-on-each-presentation-oninitializing).** It isn't a default value. It runs each time a `Popup` is shown, after the `Popup` and its content are built. A value that it sets on the `Popup` replaces the value that was set before, for example in XAML, and takes precedence over a `Style`.

A few cases don't follow that order:

- **Margin, HorizontalOptions and VerticalOptions.** A `Popup` whose `Margin` is 0 on every side, or whose `HorizontalOptions` or `VerticalOptions` is `LayoutOptions.Fill`, is displayed with the value of `DefaultPopupSettings` instead. The properties of the `Popup` keep their value.
- **Background.** `DefaultPopupSettings.BackgroundColor` and `DefaultPopupSettings.BackgroundColorDark` aren't default values of `BackgroundColor`: the `BackgroundColor` of a `Popup` is `null` until a value, a binding or a `Style` sets it. While a `Popup` has neither a `BackgroundColor` nor a `Background`, `DefaultPopupSettings.BackgroundColor` fills its background, or `DefaultPopupSettings.BackgroundColorDark` while the app uses the dark theme. When the `Popup` has a `Background`, that brush is drawn instead.
- **A view that isn't a Popup.** When you show a view that isn't a `Popup`, the `Popup` that the toolkit creates for it binds its `Margin`, `HorizontalOptions`, `VerticalOptions`, `Background`, `BackgroundColor` and, when the view has a `Padding`, its `Padding` to those of the view, so a `Style` can't set them. A margin or padding of the view that is 0 on every side gives the `Popup` the `Margin` or `Padding` of `DefaultPopupSettings`.
- **Dismissing the popup.** A tap outside of the `Popup`, or the hardware back button on Android, dismisses the `Popup` only while both `Popup.CanBeDismissedByTappingOutsideOfPopup` and `PopupOptions.CanBeDismissedByTappingOutsideOfPopup` are `true`. While either is `false`, both do nothing.

## Theming

A `Popup`'s background color follows the app's `AppTheme` — it responds to `Application.UserAppTheme`. The default background is:

| Theme | Default background | Set via |
| ----- | ------------------ | ------- |
| Light | `Colors.White` | `DefaultPopupSettings.BackgroundColor` |
| Dark  | `Colors.Black`  | `DefaultPopupSettings.BackgroundColorDark` |

Because the background is theme-aware, a `Popup` whose content uses `AppThemeBinding` (for example a `Label` bound to `Light=Black, Dark=White`) stays readable in **both** themes, instead of rendering white-on-white — and therefore invisible — in dark mode.

### Overriding the theme-aware background

Override either color through `SetPopupDefaults`:

```cs
options.SetPopupDefaults(new DefaultPopupSettings
{
    BackgroundColor = Colors.White,      // light theme
    BackgroundColorDark = Colors.Black,  // dark theme
});
```

> [!TIP]
> When a popup is built from a plain `View` (for example `this.ShowPopupAsync(new ContentView())`), the popup keeps the theme-aware background as long as that view has neither a `BackgroundColor` nor a `Background`, including one that a `Style` sets. A background-less view is therefore visible in dark mode. Either one replaces the theme-aware background, even a `BackgroundColor` of `Colors.Transparent`. For example, the implicit `Label` style of the .NET MAUI app template sets `BackgroundColor` to `Transparent`, so a `Label` shown this way has no theme-aware background.

### Customizing a popup on each presentation (OnInitializing)

`DefaultPopupSettings.OnInitializing` is an optional `Action<Popup>` callback that runs **each time a `Popup` is presented** — that is, when the `PopupPage` hosting it is created. It runs after the popup and its content are fully built, but before the popup is parented on the page.

Unlike a constructor-time hook (which runs before XAML or a derived constructor's content exists), `OnInitializing` runs at presentation time, so the popup's `Content` is already available. Use it to customize a popup per presentation, for example adjusting its `BackgroundColor`:

```cs
options.SetPopupDefaults(new DefaultPopupSettings
{
    OnInitializing = popup =>
    {
        // Runs once per presentation, with popup.Content already available.
        popup.BackgroundColor = Colors.Orange;
    },
});
```

> [!CAUTION]
> If the `OnInitializing` callback throws, the popup is **not** presented — the exception propagates before the popup is parented.

## Properties

|Property  |Type  |Description  |Default value  |
|---------|---------|---------|---------|
| `Margin` | `Thickness` | The space between the `Popup` and the edges of the window. | `30` |
| `Padding` | `Thickness` | The space between the edges of the `Popup` and its content. | `15` |
| `HorizontalOptions` | `LayoutOptions` | The horizontal position of the `Popup`. | `LayoutOptions.Center` |
| `VerticalOptions` | `LayoutOptions` | The vertical position of the `Popup`. | `LayoutOptions.Center` |
| `CanBeDismissedByTappingOutsideOfPopup` | `bool` | Whether a tap outside of the `Popup`, or the hardware back button on Android, can dismiss it. The `PopupOptions` property of the same name must also be `true`. | `true` |

You can change the default values with [`SetPopupDefaults`](#setting-popup-defaults).

## Events

The `Popup` class provides the following events that can be subscribed to.

|Event | Description  |
|---------|---------|
| `Closed` | Occurs when the `Popup` is closed, also when navigation removes it without a call to `CloseAsync`. It is raised once. |
| `Opened` | Occurs when the `Popup` is opened. It is raised once each time the `Popup` is shown, and not again when a page or another `Popup` that was displayed above it is closed. |

## Platform notes

On Android, a `Popup` stays in the space above the on-screen keyboard while the keyboard is open. It moves up, and gets smaller if it doesn't fit there, even when it has a `HeightRequest`. When the keyboard closes, the `Popup` goes back to its place and size. The `WindowSoftInputModeAdjust` that your app sets doesn't change this.

If the focused text field would still be cut off, the `Popup` keeps its size and moves up until the field is visible. This happens, for example, in a tall form without a `ScrollView`, or with an `Entry` below a list with a fixed height. The part of the `Popup` below the field can then be behind the keyboard. Such a `Popup` keeps its size each time the keyboard opens, until the `Popup` closes. To keep a tall form above the keyboard, put it in a `ScrollView`: the `Popup` then gets smaller, and the form scrolls to the field. A `WebView`, or another input without a cursor line, that is taller than the space above the keyboard stays where it is, so its lower part can be behind the keyboard.

On Android 11 (API 30) and later, the `Popup` moves together with the keyboard while Android animates the keyboard. Android 10 and earlier don't report the position of the keyboard during its animation, so the `Popup` makes one short, smooth movement of its own instead.

> [!IMPORTANT]
> This is a behavior change on Android. Through CommunityToolkit.Maui v18.0.0, the keyboard could cover the lower part of a `Popup`. If your app has its own code that makes room for the keyboard in a `Popup`, remove that code on Android:
>
> - Code that moves the `Popup`, makes it smaller or gives it a larger `Margin` still runs, so the `Popup` can move or shrink more than it needs to.
> - Android tells views through window insets which part of the window the keyboard covers. The toolkit removes the keyboard from the insets that Android passes to the views inside a `Popup`, so an insets listener on such a view might not react to the keyboard.

## Examples

You can find an example of this feature in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Views/Popup/).

## API

You can find the source code for `Popup` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/tree/main/src/CommunityToolkit.Maui/Views/Popup).

## Additional Resources

- [`IPopupService`](popup-service.md)
- [`Popup` - Returning a result](./popup/popup-result.md)
- [`PopupOptions` - Customizing a `Popup` behavior and appearance](./popup/popup-options.md)
- [`Popup` - Combining Popup features to provide a comprehensive example](./popup/popup-complex.md)
