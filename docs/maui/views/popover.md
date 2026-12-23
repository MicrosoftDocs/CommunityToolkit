---
title: Popover - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: The Popover view shows your own content next to another view, its anchor, in each platform's native popover.
ms.date: 12/23/2026
---

# Popover

The `Popover` shows your own content next to another view, the anchor. It points at the anchor with an arrow and, by default, closes when the user taps outside of it. Use it for small, related content such as a menu, a quick editor or a short explanation.

It uses the native control of each platform:

| Platform | Native control |
| --- | --- |
| Android | `PopupWindow` with an arrow that the toolkit draws |
| iOS and Mac Catalyst | `UIPopoverPresentationController` |
| Windows | WinUI `Flyout` with an arrow that the toolkit draws |

## Popover or Popup?

| | `Popover` | [`Popup`](Popup.md) |
| --- | --- | --- |
| Position | Next to an anchor view | Centered on the page, or aligned to an edge |
| Arrow | Points at the anchor | None |
| How it shows | Over the page, in the platform's native popover. It isn't a page. | As a modal page |
| Best for | Menus, quick edits, short explanations | Messages and forms that need the user's full attention |

`Popup` no longer anchors to a view ([CommunityToolkit/Maui#2434](https://github.com/CommunityToolkit/Maui/issues/2434)). If you used a `Popup` anchored to a view, use a `Popover` instead.

## Showing a Popover

Create a `Popover` in XAML or C#, then call `ShowAsync` with the view it points at. The returned `Task` completes when the `Popover` closes.

```xaml
<ContentPage
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    x:Class="MyProject.MyPage">

    <Button
        x:Name="ShowPopoverButton"
        Text="Show popover"
        Clicked="OnShowPopoverButtonClicked" />

</ContentPage>
```

```csharp
using CommunityToolkit.Maui.Core;
using CommunityToolkit.Maui.Views;

namespace MyProject;

public partial class MyPage : ContentPage
{
    public MyPage() => InitializeComponent();

    async void OnShowPopoverButtonClicked(object? sender, EventArgs e)
    {
        var popover = new Popover
        {
            Padding = 12,
            Content = new Label { Text = "This is a very important message!" }
        };

        IPopoverResult result = await popover.ShowAsync(ShowPopoverButton);
    }
}
```

Keep these rules in mind:

- Show a `Popover` once its anchor is in a window. An anchor that has not been arranged yet, for example in its `Loaded` event, is waited for.
- Never add a `Popover` to a layout. `ShowAsync` fails for a `Popover` that has a parent.
- A window shows one `Popover` at a time. Showing a second one fails with `InvalidPopoverOperationException`.
- While it is open, a `Popover` takes the `BindingContext`, resources and styles of its anchor, but not its `IsEnabled` or `InputTransparent`: a disabled anchor, such as a `Button` whose command is running, doesn't disable the `Popover`.
- You can call `ShowAsync`, `CloseAsync` and the `Try` methods from any thread. They run on the anchor's dispatcher.
- `IsOpen` is `true` from the call to `ShowAsync` until `Closed` is raised, or until the show fails. Changes to `IsOpen` raise `PropertyChanged`, so it can be the source of a binding.

## Customizing a Popover

Pass a `PopoverOptions` to `ShowAsync`.

```csharp
await popover.ShowAsync(ShowPopoverButton, new PopoverOptions
{
    Placement = PopoverPlacement.Top,
    CanBeDismissedByTappingOutsideOfPopover = false
});
```

| Property | Description |
| --- | --- |
| `Placement` | The side of the anchor where the `Popover` prefers to appear. It is a preference. See [Placement and size](#placement-and-size). Default: `PopoverPlacement.Default`. |
| `CanBeDismissedByTappingOutsideOfPopover` | Whether the user can dismiss the `Popover` by tapping or clicking outside of it, by pressing the back button on Android, or by pressing Escape on Windows or on Android 13 and later. Default: `true`. |

> [!WARNING]
> When `CanBeDismissedByTappingOutsideOfPopover` is `false`, none of those inputs close the `Popover`. Give its content a way to close it.

## Appearance

- `BackgroundColor`, or a `Background` that is a `SolidColorBrush`, colors the body and the arrow, also on iOS 26 and later (Liquid Glass).
- A gradient `Background` colors only the body. The arrow keeps the default color (on Android and Windows, the theme color).
- `Opacity` fades the whole `Popover`, body and arrow included, and follows changes while it is open, for example a `FadeTo` before `CloseAsync`. Set it back before you show the same `Popover` again.
- Use `Padding` to space the content from the edge of the `Popover`.

## Returning a value

Use `Popover<T>` to return a value. Call `CloseAsync(T)` or `TryCloseAsync(T)` from inside the `Popover`, for example from a button.

```xaml
<toolkit:Popover
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
    x:Class="MyProject.NamePopover"
    x:TypeArguments="x:String"
    Padding="12">

    <VerticalStackLayout Spacing="8">
        <Entry x:Name="NameEntry" Placeholder="Your name" WidthRequest="200" />
        <Button Text="OK" Clicked="OnOkButtonClicked" />
    </VerticalStackLayout>

</toolkit:Popover>
```

```csharp
using CommunityToolkit.Maui.Views;

namespace MyProject;

public partial class NamePopover : Popover<string>
{
    public NamePopover() => InitializeComponent();

    async void OnOkButtonClicked(object? sender, EventArgs e)
    {
        await TryCloseAsync(NameEntry.Text ?? string.Empty);
    }
}
```

```csharp
IPopoverResult<string> result = await new NamePopover().ShowAsync(ShowPopoverButton);

if (!result.WasDismissedByTappingOutsideOfPopover)
{
    string? name = result.Result;
}
```

`IPopoverResult` has two properties:

- `CloseReason` says why the `Popover` closed. See [Close reasons](#close-reasons).
- `WasDismissedByTappingOutsideOfPopover` is `true` for every reason except `ClosedByApp`. It means the `Popover` closed without a result.

`IPopoverResult<T>` adds `Result`:

- After `CloseAsync(T)` or `TryCloseAsync(T)`, it is the value you passed.
- After `CloseAsync()` or `TryCloseAsync()` without a value, it is `default`.
- After a dismissal, it is `null` for a reference type or a `Nullable<T>`.
- After a dismissal with a non-nullable value type such as `bool`, reading it throws an `InvalidCastException`, as `IPopupResult<T>.Result` does. Check `WasDismissedByTappingOutsideOfPopover` first.

> [!NOTE]
> `Popover<T>` declares its own `CloseAsync(CancellationToken)` and `TryCloseAsync(CancellationToken)`. So on a `Popover<object>`, a call with only a token uses it as the token, not as the result.

## Closing a Popover more than once

Users tap a button twice, or tap outside of the `Popover` right before the app closes it. A second `CloseAsync` or `TryCloseAsync` is safe, as it is for a [`Popup`](Popup.md#closing-a-popup-more-than-once):

- While the `Popover` is closing, a second call waits until it has closed. After it has closed, a second call does nothing. In both cases, `TryCloseAsync` returns the result that the `Popover` closed with.
- The `Popover` returns the result of whatever closed it first, and ignores the results of the other calls. If a tap outside came first, `WasDismissedByTappingOutsideOfPopover` is `true` and the value you passed is not returned.
- The code after a repeated `CloseAsync` or `TryCloseAsync` runs too. Do work that must happen once, such as navigating to another page, after `await ShowAsync(...)`.

## Showing and closing a Popover without exceptions

`ShowAsync` and `CloseAsync` throw when they fail. `TryShowAsync` and `TryCloseAsync` return the failure instead, so a failed `Popover` never needs a `try`/`catch`. They return a `PopoverResultOrException` (or `PopoverResultOrException<T>`): either the `IPopoverResult` of the closed `Popover`, or the `Exception` the operation failed with.

> [!NOTE]
> The `Try` methods return a C# 15 union. Pattern matching on it needs C# 15, the default for `net11.0`. See [Older C# versions](#older-c-versions).

```csharp
using CommunityToolkit.Maui.Core;
using CommunityToolkit.Maui.Views;

public async Task<string> ShowNamePopoverAsync(View anchor, CancellationToken token)
{
    return await new NamePopover().TryShowAsync(anchor, token: token) switch
    {
        IPopoverResult<string> { WasDismissedByTappingOutsideOfPopover: true } result => $"Dismissed: {result.CloseReason}",
        IPopoverResult<string> result => $"Hello, {result.Result}!",
        PopoverAnchorUnavailableException exception => $"The anchor can't show a popover: {exception.Message}",
        OperationCanceledException => "Canceled",
        Exception exception => $"Failed: {exception.Message}"
    };
}
```

Keep the dismissed arm first. For a non-nullable value type `T`, reading `Result` of a dismissed `Popover` throws an `InvalidCastException`. The `IPopoverResult<T>` arm matches every result, so an arm after it is error CS8510.

The `switch` is exhaustive without a discard arm.

### What comes back for each failure

| Situation | `ShowAsync` / `CloseAsync` | `TryShowAsync` / `TryCloseAsync` |
| --- | --- | --- |
| The `Popover` closes | `ShowAsync` returns the `IPopoverResult`. `CloseAsync` completes. | The `IPopoverResult` |
| The anchor can't be used | `PopoverAnchorUnavailableException` | That exception |
| The `Popover` is already open, has a parent, or another `Popover` is open in the window | `InvalidPopoverOperationException` | That exception |
| `CloseAsync` when the `Popover` is already closing | Waits until the `Popover` has closed | The `IPopoverResult` that the `Popover` closed with |
| `CloseAsync` when the `Popover` has already closed | Does nothing | The `IPopoverResult` that the `Popover` closed with |
| `CloseAsync` when the `Popover` has not been shown, or could not be shown | `InvalidPopoverOperationException` | That exception |
| The `CancellationToken` is canceled | `OperationCanceledException`. This call does not close a `Popover` that is already shown. | That exception |
| The platform has no native popover | `PlatformNotSupportedException` | That exception |
| The native popover can't be shown | The platform's exception | That exception |
| The native popover fails to close | The platform's exception. The `Popover` is closed anyway. | That exception |

An invalid argument, such as a `null` anchor, throws `ArgumentNullException` at the call. The `Try` methods never return it.

### Converting to the non-generic union

A `PopoverResultOrException<T>` converts implicitly to `PopoverResultOrException`, so a method that returns the non-generic union can return the generic one.

### Older C# versions

With a `LangVersion` older than C# 15, switch on `Value` and add a discard arm:

```csharp
var message = (await popover.TryShowAsync(anchor)).Value switch
{
    IPopoverResult { WasDismissedByTappingOutsideOfPopover: true } => "Dismissed",
    IPopoverResult => "Closed",
    OperationCanceledException => "Canceled",
    Exception exception => $"Failed: {exception.Message}",
    _ => "No value"
};
```

The `Try` methods never return a `default` union.

## Cancellation

- The token of `ShowAsync` stops the wait, but doesn't close the `Popover`: call `CloseAsync` for that. Canceled before the `Popover` starts to appear, it also keeps the `Popover` from showing.
- The token of `CloseAsync` works only until that call starts to close the `Popover`. A close that has already started is not stopped. When the call waits for an earlier close, the token stops the wait.

## Placement and size

`PopoverOptions.Placement` is a preference. These values are available:

| Value | Side of the anchor |
| --- | --- |
| `Default` | Below on Android, where it fits. Any side that fits on iOS and Mac Catalyst, where UIKit chooses. WinUI's automatic placement on Windows. |
| `Top` | Above |
| `Bottom` | Below |
| `Leading` | Before the anchor in the reading direction: left in a left-to-right layout, right in a right-to-left layout |
| `Trailing` | After the anchor in the reading direction: right in a left-to-right layout, left in a right-to-left layout |

When the preferred side has no room, the `Popover` tries the other sides in this order:

| Placement | Order |
| --- | --- |
| `Top` | Top, Bottom, Leading, Trailing |
| `Bottom`, and `Default` on Android | Bottom, Top, Leading, Trailing |
| `Leading` | Leading, Trailing, Top, Bottom |
| `Trailing` | Trailing, Leading, Top, Bottom |

On Windows, WinUI places the `Popover` and tries the sides in the same order in left-to-right layouts.

- The room for the arrow counts.
- On Windows, the `Popover` keeps room for its arrow on every side, so it stays about 10 units away from the edges of the window.
- When no side fits, the `Popover` shrinks to fit. Android, iOS and Mac Catalyst then use the first side beside the anchor where wrapped text still shows completely, or else the side that shows the most of its content. Windows uses the preferred side, or the opposite one when that has more room.
- If shrinking would leave less than 44 units of the `Popover` on every side, for example when the anchor fills the window, it opens over the anchor instead, without an arrow and centered on it. Content that fits beside the anchor stays there, however small.
- The `Popover` always stays inside the window.
- While it is open, each platform handles a change of room differently. See [Platform differences](#platform-differences).
- `Leading` and `Trailing` follow right-to-left layouts, including a direction that the anchor inherits.

> [!IMPORTANT]
> Content that can be larger than the window needs a `ScrollView`. A `Popover` that shrinks clips what doesn't fit.

## Dismissal

`CanBeDismissedByTappingOutsideOfPopover` gates every way the user can dismiss the `Popover`, as `CanBeDismissedByTappingOutsideOfPopup` does for a [`Popup`](Popup.md). The `CloseReason` is `DismissedByUser`.

| Platform | Input | Flag is `true` | Flag is `false` |
| --- | --- | --- | --- |
| Android | Tap outside | Dismissed | Stays open |
| Android | Back button | Dismissed | Consumed, stays open |
| Android 13 and later | Escape | Dismissed | Stays open |
| Windows | Click outside | Dismissed | Stays open |
| Windows | Escape | Dismissed | Stays open |
| iOS and Mac Catalyst | Tap outside | Dismissed | Stays open |

On iPadOS with a hardware keyboard and on Mac Catalyst, the toolkit adds no key handling. Escape does whatever the platform's own popover does.

## When the anchor can't be used

`ShowAsync` throws `PopoverAnchorUnavailableException`, and `TryShowAsync` returns it, when the anchor:

- is not in a window,
- has no size (its width or height is 0 after it was arranged),
- is hidden, or one of its parents is (`IsVisible` is `false`),
- or is entirely outside its window, for example scrolled out of view.

An anchor whose `Opacity` is 0 still counts as visible.

Lack of space is never a failure. The `Popover` shrinks instead. See [Placement and size](#placement-and-size).

Nothing throws when the anchor becomes unusable while the `Popover` is open. The `Popover` closes instead:

- With `AnchorUnloaded` when the anchor leaves its window, for example when the app navigates away from its page.
- With `AnchorUnavailable` when the anchor or one of its parents is hidden, or the anchor's width or height becomes 0.
- With `AnchorUnavailable` when the anchor is scrolled entirely out of view.
- With `AnchorUnavailable` on Windows when the window changes size, because WinUI closes an open flyout then, even when `CanBeDismissedByTappingOutsideOfPopover` is `false`.

## Close reasons

| `PopoverCloseReason` | Meaning | `WasDismissedByTappingOutsideOfPopover` |
| --- | --- | --- |
| `ClosedByApp` | Your code called `CloseAsync` or `TryCloseAsync`. | `false` |
| `DismissedByUser` | The user tapped or clicked outside, pressed the back button on Android, or pressed Escape on Windows or on Android 13 and later. | `true` |
| `AnchorUnloaded` | The anchor was removed from its window, for example because the app navigated away from its page. | `true` |
| `WindowDestroyed` | The window of the anchor was destroyed. | `true` |
| `AnchorUnavailable` | The anchor is still in its window, but the `Popover` can no longer point at it. See [When the anchor can't be used](#when-the-anchor-cant-be-used). | `true` |
| `Unknown` | The reason is not known. | `true` |

## Platform differences

| Behavior | Android | iOS and Mac Catalyst | Windows |
| --- | --- | --- | --- |
| Arrow | Yes | Yes | Yes |
| Follows an anchor that moves while open | Yes | Yes | No |
| Side while open, when its room changes (rotation, resized window, keyboard, grown content) | Moves to another side by the placement rules | iOS stays on its side and shrinks to the room left there, as UIKit's own popovers do | Stays where it opened. Closes with `AnchorUnavailable` when the window changes size |
| Compact iPhone | n/a | Stays a `Popover` (it does not become a sheet) | n/a |

- **Android:** the default color is read when the `Popover` opens and doesn't follow an app theme change while it is open. To follow one, set `BackgroundColor` with an `AppThemeBinding`.
- **Windows:** once WinUI has shrunk a `Popover` to fit, it stays shrunk when its content grows.
- **Other targets:** the plain `net11.0` build has no native popover. `ShowAsync` throws `PlatformNotSupportedException`.

## Events

| Event | Description |
| --- | --- |
| `Opened` | Occurs when the `Popover` is visible next to its anchor. It is not raised when the `Popover` closes before it finishes appearing. |
| `Closed` | Occurs when the `Popover` has closed, with the `IPopoverResult` that says why. It is raised before the `Task` returned by `ShowAsync` or `TryShowAsync` completes. |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `IsOpen` | `bool` | `true` from the call to `ShowAsync` or `TryShowAsync` until `Closed` is raised or the show fails, including while the `Popover` appears and closes. Raises `PropertyChanged` when it changes. |
| `Content`, `Padding`, `BackgroundColor`, `Background`, `Opacity` | | Inherited from `ContentView`. See [Appearance](#appearance). |

## Methods

| Method | Description |
| --- | --- |
| `ShowAsync(View anchor, PopoverOptions? options = null, CancellationToken token = default)` | Shows the `Popover` next to `anchor`. Returns an `IPopoverResult` (`IPopoverResult<T>` for `Popover<T>`) once it has closed. |
| `TryShowAsync(View anchor, PopoverOptions? options = null, CancellationToken token = default)` | Like `ShowAsync`, but returns a `PopoverResultOrException` (`PopoverResultOrException<T>` for `Popover<T>`) instead of throwing. |
| `CloseAsync(CancellationToken token = default)` | Closes the `Popover`. The `Task` completes when the native popover has closed. |
| `CloseAsync(T result, CancellationToken token = default)` | `Popover<T>` only. Closes the `Popover` with `result`. |
| `TryCloseAsync(CancellationToken token = default)` | Like `CloseAsync`, but returns a `PopoverResultOrException` (`PopoverResultOrException<T>` for `Popover<T>`) instead of throwing. |
| `TryCloseAsync(T result, CancellationToken token = default)` | `Popover<T>` only. Like `CloseAsync(T)`, but returns a `PopoverResultOrException<T>` instead of throwing. |

## Types

| Type | Namespace | Description |
| --- | --- | --- |
| `Popover`, `Popover<T>` | `CommunityToolkit.Maui.Views` | The view that you show next to an anchor. |
| `PopoverOptions` | `CommunityToolkit.Maui.Views` | How the `Popover` is shown. |
| `InvalidPopoverOperationException` | `CommunityToolkit.Maui.Views` | The `Popover` is in a state that doesn't allow the operation. |
| `PopoverAnchorUnavailableException` | `CommunityToolkit.Maui.Views` | The anchor can't be used. Derives from `InvalidPopoverOperationException`. |
| `IPopoverResult`, `IPopoverResult<T>` | `CommunityToolkit.Maui.Core` | The result of a closed `Popover`: `CloseReason`, `WasDismissedByTappingOutsideOfPopover`, and for `IPopoverResult<T>` also `Result`. |
| `PopoverResultOrException`, `PopoverResultOrException<T>` | `CommunityToolkit.Maui.Core` | What the `Try` methods return. |
| `PopoverCloseReason` | `CommunityToolkit.Maui.Core` | Why a `Popover` closed. |
| `PopoverPlacement` | `CommunityToolkit.Maui.Core` | The preferred side of the anchor. |

## Examples

You can find an example of this feature in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Views/Popover/).

## API

You can find the source code for `Popover` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/tree/main/src/CommunityToolkit.Maui/Views/Popover).
