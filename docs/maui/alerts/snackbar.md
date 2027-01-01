---
title: Snackbar - .NET MAUI Community Toolkit
author: VladislavAntonyuk
description: "The Snackbar is a timed alert that appears at the bottom of the screen by default."
ms.date: 01/01/2027
---

# Snackbar

The `Snackbar` is a timed alert that appears at the bottom of the screen by default. It is dismissed after a configurable duration of time. `Snackbar` is fully customizable and can be anchored to any `IView`.

The `Snackbar` informs users of a process that an app has performed or will perform. It appears temporarily, towards the bottom of the screen.

## Platform specific initialization

To access the `Snackbar` functionality, the following platform specific setup is required.

[!INCLUDE [important note on platform initialization for snackbar](../includes/toast-snackbar-setup.md)]

## Syntax

The `Snackbar` is invoked using C#.

### C#

To display `Snackbar` you need to create it, using the static method `Make`:

```csharp
using CommunityToolkit.Maui.Alerts;
using CommunityToolkit.Maui.Core;
using Font = Microsoft.Maui.Font;

CancellationTokenSource cancellationTokenSource = new CancellationTokenSource();

var snackbarOptions = new SnackbarOptions
{
    BackgroundColor = Colors.Red,
    TextColor = Colors.White,
    ActionButtonTextColor = Colors.Yellow,
    CornerRadius = new CornerRadius(10),
    Font = Font.SystemFontOfSize(14),
    ActionButtonFont = Font.SystemFontOfSize(14),
    CharacterSpacing = 0.5
};

string text = "This is a Snackbar";
string actionButtonText = "Click Here to Dismiss";
Action action = async () => await DisplayAlertAsync("Snackbar ActionButton Tapped", "The user has tapped the Snackbar ActionButton", "OK");
TimeSpan duration = TimeSpan.FromSeconds(3);

var snackbar = Snackbar.Make(text, action, actionButtonText, duration, snackbarOptions);

await snackbar.Show(cancellationTokenSource.Token);
```

When calling `Snackbar.Make()`, its parameter `string message` is required. All other parameters are optional. `duration` defaults to 3 seconds and `actionButtonText` to "OK".

On Android, iOS and Mac Catalyst, the `Snackbar` grows with its message. A message that is too long for the free height of the screen ends with an ellipsis. Through CommunityToolkit.Maui v18.0.0, Android cut the message off after 10 lines.

The following screenshot shows the resulting Snackbar:
# [Android](#tab/snackbar-preview-android)

![A red Snackbar on Android with white text and a yellow action button below it. It appears at the bottom of the screen and disappears after three seconds.](../images/alerts/snackbar-android.gif "Snackbar on Android")

# [iOS](#tab/snackbar-preview-ios)

![A red Snackbar on iOS with white text and a yellow action button. It appears at the bottom of the screen and disappears after three seconds.](../images/alerts/snackbar-ios.gif "Snackbar on iOS")

---

There is also an extension method, which will anchor the `Snackbar` to any `VisualElement`:

```csharp
await MyVisualElement.DisplaySnackbar("Snackbar is awesome. It is anchored to MyVisualElement");
```

In an Android, iOS or Mac Catalyst app with several windows, the `Snackbar` appears in the window of its anchor. With a `Page` as its anchor, it appears at the bottom of that window. Through CommunityToolkit.Maui v18.0.0, it appeared in the current window.

When there is too little room above the anchor on Android, or above and below it on iOS and Mac Catalyst, the `Snackbar` appears at the bottom of the screen, as without an anchor. This happens, for example, when the anchor fills the page. On iOS and Mac Catalyst, it also happens when the anchor is scrolled off the screen. On Android, a `Snackbar` at the bottom of the screen appears above an open keyboard.

> [!WARNING]
> `Snackbar` on Windows can't be anchored to `VisualElement` and is always displayed as a default Windows Notification.

`Snackbar` contains two events:

- `public static event EventHandler Shown`
- `public static event EventHandler Dismissed`

It also contains the property `public static bool IsShown { get; }`.

```csharp
Snackbar.Shown += (s, e) => { Console.WriteLine(Snackbar.IsShown); };
Snackbar.Dismissed += (s, e) => { Console.WriteLine(Snackbar.IsShown); };
```

## Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| Text | `string` | Text message. **Required** |
| Action | `Action` | Action to invoke on action button click. |
| ActionButtonText | `string` | Action button text. |
| Anchor | `IView` | `Snackbar` anchor. `Snackbar` appears near this view. When `null`, the `Snackbar` will appear at the bottom of the screen. |
| Duration | `TimeSpan` | `Snackbar` duration. |
| VisualOptions | `SnackbarOptions` | `Snackbar` visual options. |

### SnackbarOptions

The `SnackbarOptions` allows you to customize the default `Snackbar` style.

#### Properties

|Property  |Type  |Description  |Default value
|---------|---------|---------|---------|
| CharacterSpacing | `double` | Message character spacing. | `0.0d` |
| Font | `Font` | Message font. | `Font.SystemFontOfSize(14)` |
| TextColor | `Color` | Message text color. | `Colors.Black` |
| ActionButtonFont | `Font` | Action button font. | `Font.SystemFontOfSize(14)` |
| ActionButtonTextColor | `Color` | Action button text color. | `Colors.Black` |
| BackgroundColor | `Color` | Background color. | `Colors.LightGray` |
| CornerRadius | `CornerRadius` | Corner radius. | `new CornerRadius(4, 4, 4, 4)` |

## Methods

|Method  |Description  |
|---------|---------|
| Show | Display the requested `Snackbar`. This will dismiss any currently displayed `Snackbar`|
| Dismiss | Dismiss the requested `Snackbar`. |

> [!NOTE]
> You can display only 1 `Snackbar` at the same time. If you call the `Show` method a second time, the first `Snackbar` will automatically be dismissed before the second `Snackbar` is shown.

On Windows, overlapping `Show` and `Dismiss` calls take effect in the order in which they are called, and the `Shown` and `Dismissed` events are raised in that order. A `Snackbar` that a later call replaced or dismissed doesn't stay on screen. The `Task` that `Show` or `Dismiss` returns completes after the earlier calls that overlap it have finished. A call whose token is cancelled before it starts to remove the displayed `Snackbar` throws an `OperationCanceledException` and removes nothing. `Show` and `Dismiss` remove only the notification of their own `Snackbar`: the other notifications that your app shows, for example those of a `Toast`, stay. The `Task` that `Show` returns completes once Windows lists the notification, or after at most 1 second, for example when notifications are turned off for your app. A `Snackbar` whose `Duration` is zero or less doesn't wait.

> [!WARNING]
> On Windows, a `Show` or `Dismiss` that you call from a `Shown` or `Dismissed` handler runs after the `Show` or `Dismiss` call that raised the event has finished. Await it. Blocking on its `Task` inside the handler, for example with `.Wait()` or `.Result`, deadlocks.

## Examples

You can find an example of this feature in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Alerts/SnackbarPage.xaml.cs).

## API

You can find the source code for `Snackbar` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Alerts/Snackbar).
