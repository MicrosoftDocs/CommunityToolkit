---
title: Popover - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: The Popover view shows your own content next to another view, with an arrow that points at it.
ms.date: 12/18/2026
---

# Popover

The `Popover` shows your own content next to another view, the anchor. It points at the anchor with an arrow (except on Windows) and closes when the user taps outside of it. Use it for small, related content such as a menu, a quick editor or a short explanation.

It uses the native control of each platform:

| Platform | Native control |
| --- | --- |
| Android | `PopupWindow` with an arrow that the toolkit draws |
| iOS and Mac Catalyst | `UIPopoverPresentationController` |
| Windows | WinUI `Flyout` (no arrow) |

## Popover or Popup?

| | `Popover` | [`Popup`](Popup.md) |
| --- | --- | --- |
| Position | Next to an anchor view | Centered on the page |
| Arrow | Points at the anchor (not on Windows) | None |
| Blocks the page | No. Tapping outside closes it. | Yes. It shows modally. |
| Best for | Menus, quick edits, short explanations | Messages and forms that need the user's full attention |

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

public partial class MyPage : ContentPage
{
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

- Show a `Popover` only after its anchor has loaded and laid out.
- Never add a `Popover` to a layout. It has no parent until it is shown.
- A window shows one `Popover` at a time.
- A `Popover` takes the `BindingContext` and styles of its anchor.
- You can call `ShowAsync` and `CloseAsync` from any thread. They run on the anchor's dispatcher.
- `IsOpen` is `true` from the call to `ShowAsync` until `Closed` is raised.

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
| `CanBeDismissedByTappingOutsideOfPopover` | Whether the user can dismiss the `Popover` by tapping or clicking outside of it, by pressing the back button on Android, or by pressing Escape on Windows. Default: `true`. |

> [!WARNING]
> When `CanBeDismissedByTappingOutsideOfPopover` is `false`, none of those inputs close the `Popover`. Give its content a way to close it.

## Appearance

- `BackgroundColor`, or a `Background` that is a `SolidColorBrush`, colors the body and the arrow.
- On Android, a gradient `Background` leaves the arrow in the theme color.
- Use `Padding` to space the content from the edge of the `Popover`.

## Returning a value

Use `Popover<T>` to return a value. Call `CloseAsync(T)` from inside the `Popover`, for example from a button.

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
public partial class NamePopover : Popover<string>
{
    public NamePopover() => InitializeComponent();

    async void OnOkButtonClicked(object? sender, EventArgs e)
    {
        ((Button)sender!).IsEnabled = false;
        await TryCloseAsync(NameEntry.Text ?? string.Empty);
    }
}
```

```csharp
IPopoverResult<string> result = await new NamePopover().ShowAsync(ShowPopoverButton);

if (!result.WasDismissedByTappingOutsideOfPopover)
{
    string name = result.Result;
}
```

`IPopoverResult` has two properties:

- `CloseReason` says why the `Popover` closed. See [Close reasons](#close-reasons).
- `WasDismissedByTappingOutsideOfPopover` is `true` for every reason except `ClosedByApp`. It means the `Popover` closed without a result.

`IPopoverResult<T>` adds `Result`:

- After `CloseAsync(T)`, it is the value you passed.
- After `CloseAsync()` without a value, it is `default`.
- After a dismissal, it is `null` for a reference type or a `Nullable<T>`.
- After a dismissal with a non-nullable value type such as `bool`, reading it throws an `InvalidCastException`, as `IPopupResult<T>.Result` does. Check `WasDismissedByTappingOutsideOfPopover` first.

> [!NOTE]
> `Popover<object>` has `CloseAsync(CancellationToken)` and `TryCloseAsync(CancellationToken)` overloads, so a call with only a token uses it as the token, not as the result.

## Showing and closing a Popover without exceptions

`ShowAsync` and `CloseAsync` throw when they fail. `TryShowAsync` and `TryCloseAsync` return the failure instead, so a failed `Popover` never needs a `try`/`catch`. They return a `PopoverResultOrException` (or `PopoverResultOrException<T>`): either the `IPopoverResult` of the closed `Popover`, or the `Exception` the operation failed with.

> [!NOTE]
> The `Try` methods return a C# 15 union. Pattern matching on it needs C# 15, the default for `net11.0`. See [Older C# versions](#older-c-versions).

```csharp
using CommunityToolkit.Maui.Core;
using CommunityToolkit.Maui.Views;

public async Task<string> ShowNamePopover(View anchor)
{
    return await new NamePopover().TryShowAsync(anchor) switch
    {
        IPopoverResult<string> { WasDismissedByTappingOutsideOfPopover: true } result => $"Dismissed: {result.CloseReason}",
        IPopoverResult<string> result => $"Hello, {result.Result}!",
        PopoverAnchorUnavailableException exception => $"The anchor can't show a popover: {exception.Message}",
        OperationCanceledException => "Canceled",
        Exception exception => $"Failed: {exception.Message}"
    };
}
```

Put the dismissed arm before the `IPopoverResult<T>` arm. Reversing them is compiler error CS8510, and reading `Result` of a dismissed non-nullable value would throw.

### What comes back for each failure

| Situation | `ShowAsync` / `CloseAsync` | `TryShowAsync` / `TryCloseAsync` |
| --- | --- | --- |
| The `Popover` closes | The `IPopoverResult` | The `IPopoverResult` |
| The anchor can't be used | `PopoverAnchorUnavailableException` | That exception |
| The `Popover` is already open, has a parent, or another `Popover` is open in the window | `InvalidPopoverOperationException` | That exception |
| `CloseAsync` when the `Popover` is not open or is already closing | `InvalidPopoverOperationException` | That exception |
| The `CancellationToken` is canceled | `OperationCanceledException` | That exception |
| The platform has no native popover | `PlatformNotSupportedException` | That exception |
| The native popover fails to close | The platform's exception. The `Popover` is closed anyway. | That exception |

An invalid argument, such as a `null` anchor, throws `ArgumentNullException` at the call. The `Try` methods never return it.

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

- The token of `ShowAsync` stops the wait. It doesn't close the `Popover`. Call `CloseAsync` to close it.
- The token of `CloseAsync` cancels the close only if it is canceled before the close starts. The `Popover` then stays open.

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
| `Bottom` and `Default` | Bottom, Top, Leading, Trailing |
| `Leading` | Leading, Trailing, Top, Bottom |
| `Trailing` | Trailing, Leading, Top, Bottom |

- The room for the arrow counts.
- When no side fits, the `Popover` uses the side that shows the most of its content, and shrinks to fit.
- The `Popover` always stays inside the window.
- `Leading` and `Trailing` follow right-to-left layouts, including a direction that the anchor inherits.

> [!IMPORTANT]
> Content that can be larger than the window needs a `ScrollView`. A `Popover` that shrinks clips what doesn't fit.

## Dismissal

`CanBeDismissedByTappingOutsideOfPopover` gates every way the user can dismiss the `Popover`, as `CanBeDismissedByTappingOutsideOfPopup` does for a [`Popup`](Popup.md). The `CloseReason` is `DismissedByUser`.

| Platform | Input | Flag is `true` | Flag is `false` |
| --- | --- | --- | --- |
| Android | Tap outside | Dismissed | Stays open |
| Android | Back button | Dismissed | Consumed, stays open |
| Windows | Click outside | Dismissed | Stays open |
| Windows | Escape | Dismissed | Stays open |
| iOS and Mac Catalyst | Tap outside | Dismissed | Stays open |

On iOS, iPadOS and Mac Catalyst, the toolkit adds no key handling. A hardware keyboard key such as Escape does what the platform does, and the flag still blocks a dismissal when it is `false`.

## When the anchor can't be used

`ShowAsync` throws `PopoverAnchorUnavailableException` when the anchor:

- is not in a window,
- has not been laid out (its width or height is zero or less),
- or one of its parents is hidden (`IsVisible` is `false`),
- or it is entirely outside its window, for example scrolled out of view.

Lack of space is never a failure. The `Popover` shrinks instead. See [Placement and size](#placement-and-size).

While the `Popover` is open and the anchor becomes unavailable, nothing throws. The `Popover` closes with `PopoverCloseReason.AnchorUnavailable`. This happens when the anchor or a parent is hidden, the anchor's size becomes zero, or the anchor is scrolled or moved out of view.

Opacity is never treated as hidden.

## Close reasons

| `PopoverCloseReason` | Meaning | `WasDismissedByTappingOutsideOfPopover` |
| --- | --- | --- |
| `ClosedByApp` | Your code called `CloseAsync` or `TryCloseAsync`. | `false` |
| `DismissedByUser` | The user tapped or clicked outside, pressed the back button on Android, or pressed Escape on Windows. | `true` |
| `AnchorUnloaded` | The anchor was removed from its window, for example because the app navigated away from its page. | `true` |
| `WindowDestroyed` | The window of the anchor was destroyed. | `true` |
| `AnchorUnavailable` | The anchor is still in its window, but the `Popover` can no longer point at it. See [When the anchor can't be used](#when-the-anchor-cant-be-used). | `true` |
| `Unknown` | The reason is not known. | `true` |

## Platform differences

| Behavior | Android | iOS and Mac Catalyst | Windows |
| --- | --- | --- | --- |
| Arrow | Yes | Yes | No |
| Follows an anchor that moves or scrolls while open | Yes | Yes | No |
| Content grows while open | The `Popover` grows, and may move to another side | The `Popover` grows | WinUI re-places it, but once it has shrunk it stays shrunk |
| Compact iPhone | n/a | Stays a `Popover` (it does not become a sheet) | n/a |

On Windows, a `Popover` doesn't follow an anchor that moves. It closes with `AnchorUnloaded` when the anchor unloads, and with `AnchorUnavailable` when the anchor leaves the visible area.

## Events

| Event | Description |
| --- | --- |
| `Opened` | Occurs when the `Popover` is visible next to its anchor. It is not raised when the `Popover` closes before it finishes appearing. |
| `Closed` | Occurs when the `Popover` has closed, with the `IPopoverResult` that says why. It is raised before the `Task` returned by `ShowAsync` or `TryShowAsync` completes. |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `IsOpen` | `bool` | `true` from the call to `ShowAsync` or `TryShowAsync` until `Closed` is raised, including while the `Popover` appears and closes. |
| `Content`, `Padding`, `BackgroundColor`, `Background` | | Inherited from `ContentView`. |

## Methods

| Method | Description |
| --- | --- |
| `ShowAsync(View anchor, PopoverOptions? options = null, CancellationToken token = default)` | Shows the `Popover` next to `anchor`. Returns an `IPopoverResult` (`IPopoverResult<T>` for `Popover<T>`) once it has closed. |
| `TryShowAsync(View anchor, PopoverOptions? options = null, CancellationToken token = default)` | Like `ShowAsync`, but returns a `PopoverResultOrException` instead of throwing. |
| `CloseAsync(CancellationToken token = default)` | Closes the `Popover`. The `Task` completes when the native popover has closed. |
| `CloseAsync(T result, CancellationToken token = default)` | `Popover<T>` only. Closes the `Popover` with `result`. |
| `TryCloseAsync(CancellationToken token = default)` | Like `CloseAsync`, but returns a `PopoverResultOrException` instead of throwing. |
| `TryCloseAsync(T result, CancellationToken token = default)` | `Popover<T>` only. Like `CloseAsync(T)`, but returns a `PopoverResultOrException<T>` instead of throwing. |

## Types

| Type | Description |
| --- | --- |
| `IPopoverResult`, `IPopoverResult<T>` | The result of a closed `Popover`: `CloseReason`, `WasDismissedByTappingOutsideOfPopover`, and for `IPopoverResult<T>` also `Result`. |
| `PopoverResultOrException`, `PopoverResultOrException<T>` | What the `Try` methods return. |
| `PopoverCloseReason` | Why a `Popover` closed. |
| `PopoverPlacement` | The preferred side of the anchor. |
| `PopoverOptions` | How the `Popover` is shown. |
| `InvalidPopoverOperationException` | The `Popover` is in a state that doesn't allow the operation. |
| `PopoverAnchorUnavailableException` | The anchor can't be used. Derives from `InvalidPopoverOperationException`. |

## Examples

You can find an example of this feature in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Views/Popover/).

## API

You can find the source code for `Popover` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/tree/main/src/CommunityToolkit.Maui/Views/Popover).
