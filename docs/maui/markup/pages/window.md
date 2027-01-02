---
title: Window in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Set the title, size and position of a .NET MAUI Window in C# Markup, limit how small or large it gets, center it on the screen and set the status bar theme.
ms.date: 01/01/2027
---

# Window in C# Markup

The following app opens a window with the title **Notes**, 1100 units wide and 720 high, in the middle of the screen. The user can't make it smaller than 600 by 400:

```csharp
using CommunityToolkit.Maui.Markup;

public partial class App : Application
{
    // Keep the constructor of your App class.

    protected override Window CreateWindow(IActivationState? activationState) =>
        new Window(new NotesPage())
            .Title("Notes")
            .MinSize(600, 400)
            .OnCreated(static (window, _) => window.Size(1100, 720).CenterOnScreen());
}

class NotesPage : ContentPage
{
    public NotesPage()
    {
        Content = new VerticalStackLayout()
            .Spacing(12)
            .Padding(24)
            .Children(
                new Label().Text("Today").Font(size: 24, bold: true),
                new Label().Text("Groceries: milk, eggs and coffee"),
                new Label().Text("Weekend: book the train tickets"),
                new Label().Text("Garden: water the tomatoes"));
    }
}
```

![A window on Windows with the title Notes, which shows the heading Today and three short notes](../../images/markup/window-notes.png)

`CreateWindow` is in *App.xaml.cs* of the app template. If your app uses [Shell](shell.md), pass `new AppShell()` instead of the page.

Each method returns the [`Window`](xref:Microsoft.Maui.Controls.Window), so you can chain them. Properties without a method, such as `Style`, go in the braces after `new Window(page)`. [Properties](#properties) lists the methods.

[!INCLUDE [How to add C# Markup to your app](../../includes/markup-setup.md)]

Where a method isn't supported, .NET MAUI ignores it: you get no error and see no change.

| Methods | Android | iOS | Mac Catalyst | Windows |
| ------- | ------- | --- | ------------ | ------- |
| `Title` | App switcher | App switcher | Yes | Yes |
| `Page`, `FlowDirection` | Yes | Yes | Yes | Yes |
| `Size`, `Width`, `Height`, `X`, `Y`, `CenterOnScreen` | No | No | Yes | Yes |
| `MinSize`, `MaxSize`, `MinWidth`, `MinHeight`, `MaxWidth`, `MaxHeight` | No | No | Yes | Yes |
| `TitleBar` | No | No | Yes | Yes |
| `IsMinimizable`, `IsMaximizable` | No | No | No | Yes |
| `StatusBarTheme` | Android 6 or later | Yes | No | No |

## Title and page

`Title` sets the title of the window. Without one, a window with a `Shell` has the title of the `Shell`:

```csharp
new Window(new ContentPage()).Title("Notes");
```

`Page` sets the page that the window shows. For a new window, `new Window(page)` does the same:

```csharp
new Window().Page(new ContentPage());
```

A window needs a page. `Page(null)` is the build error [`MCTM018`](../diagnostics.md#mctm018), and a variable that is `null` throws an `ArgumentNullException`.

`FlowDirection` sets the direction of the window and all its pages, for a language that reads from right to left:

```csharp
new Window(new ContentPage()).FlowDirection(FlowDirection.RightToLeft);
```

Inside a class that derives from `Window`, write `this.`, as in `this.Title("Notes")`. Without it, the compiler finds the property and reports an error.

## Size and position

Set the size and the position in `OnCreated`:

```csharp
new Window(new ContentPage())
    .OnCreated(static (window, _) => window.Size(1100, 720).X(40).Y(40));
```

On Mac Catalyst, .NET MAUI currently replaces a size or position that you set earlier, such as in `CreateWindow` ([dotnet/maui#27304](https://github.com/dotnet/maui/issues/27304)). `OnCreated` runs after that and before the user sees the window. On Windows, both places work.

| In C# Markup | Sets |
| ------------ | ---- |
| `Size(1100, 720)` | The width and the height |
| `Width(1100)`, `Height(720)` | One of them |
| `X(40)`, `Y(40)` | The distance from the left and top edge of the main screen |

The numbers are device-independent units, and the size includes the title bar.

When macOS opens the windows of an app again, for example after a restart of the Mac, they keep their last size and position.

### Minimum and maximum size

`MinSize` and `MaxSize` limit the size that the user can give the window. They also work in `CreateWindow`:

```csharp
new Window(new ContentPage())
    .MinSize(600, 400)
    .MaxSize(1600, 1000);
```

`MinWidth`, `MinHeight`, `MaxWidth` and `MaxHeight` set one limit each.

A Mac Catalyst app with the iPad interface, which is the default, is drawn at 77%. Its limits are scaled too, so a minimum of 1000 is 770 on the screen. `Size`, `X` and `Y` aren't scaled.

## Center on the screen

`CenterOnScreen` centers the window when it's created, or right away when the window is already open:

```csharp
new Window(new ContentPage())
    .OnCreated(static (window, _) => window.Size(1100, 720).CenterOnScreen());
```

- Set the size first. The window is centered once, with the size that it has then.
- It centers on the whole screen, including the taskbar, menu bar and Dock. A window that is larger than the screen starts at the top left corner.
- On Mac Catalyst, choose a size between `MinSize` and `MaxSize`. A limit that changes the size while the window opens leaves it off-center.

## Title bar

`TitleBar` replaces the title bar of the system with your own, which can hold a subtitle, a search box and buttons:

```csharp
new Window(new ContentPage())
    .TitleBar(new TitleBar().Title("Notes").Subtitle("3 notes"));
```

For more, see [TitleBar](../controls/titlebar.md).

## Minimize and maximize

On Windows, you can stop the user from minimizing or maximizing the window:

```csharp
new Window(new ContentPage())
    .IsMinimizable(false)
    .IsMaximizable(false);
```

## Status bar

On Android and iOS, `StatusBarTheme` chooses the color of the clock and battery icons for the whole window:

```csharp
new Window(new ContentPage()).StatusBarTheme(StatusBarTheme.Dark);
```

`StatusBarTheme.Dark` shows light icons for a dark background, and `StatusBarTheme.Light` shows dark icons for a light one. By default, the icons follow the theme of the app. On iOS, remove the key `UIViewControllerBasedStatusBarAppearance` from *Info.plist* if it's `false`, because then `StatusBarTheme` has no effect.

When a page also needs its own status bar color, use [`StatusBarBehavior`](../../behaviors/statusbar-behavior.md) instead. Don't use both, because they change the same icons.

## Bindings

`Bind` connects a property of the window to a property of a view model. A window doesn't get the `BindingContext` of its page, so set one on the window:

```csharp
new Window(new ContentPage())
    .BindingContext(new NotesViewModel())
    .Bind(Window.TitleProperty, static (NotesViewModel vm) => vm.Title);
```

In this sample, `NotesViewModel` stands for your own view model. For more, see [Bindings](../bindings.md).

## Events

`OnCreated`, `OnActivated`, `OnDeactivated`, `OnStopped`, `OnResumed` and `OnDestroying` add a handler and return the window:

```csharp
new Window(new ContentPage())
    .OnStopped(static (_, _) => Console.WriteLine("The window is stopped"));
```

On Mac Catalyst, the `OnDeactivated` handler currently doesn't run when the user switches to another app ([dotnet/maui#30093](https://github.com/dotnet/maui/issues/30093)).

For more, see [Events](../events.md).

## Light and dark theme

The theme belongs to the app, not to a window. To always use one theme, call `this.UserAppTheme(AppTheme.Dark)` in the constructor of your `App` class. For more, see [Choose or read the theme](../theming.md#choose-or-read-the-theme).

## Styles

A `Style<Window>` holds property values that several windows share. Set it as the `Style` of each window:

```csharp
static class WindowStyles
{
    public static Style<Window> Document { get; } = new Style<Window>(
        (Window.MinimumWidthProperty, 600.0),
        (Window.MinimumHeightProperty, 400.0));
}
```

```csharp
new Window(new ContentPage()) { Style = WindowStyles.Document };
```

The `Style` method is only for views and pages, so set the property. For more, see [Styles](../styles.md).

## Properties

`Window` declares these properties. It also has `DisplayDensity`, `Overlays` and `VisualDiagnosticsOverlay`, which are read-only.

| `Window` property | Type | In C# Markup |
| ----------------- | ---- | ------------ |
| `FlowDirection` | `FlowDirection` | `FlowDirection(FlowDirection.RightToLeft)` |
| `Height` | `double` | `Height(720)`, `Size(1100, 720)` |
| `IsActivated` | `bool` | Read-only |
| `IsMaximizable` | `bool` | `IsMaximizable(false)` |
| `IsMinimizable` | `bool` | `IsMinimizable(false)` |
| `MaximumHeight` | `double` | `MaxHeight(1000)`, `MaxSize(1600, 1000)` |
| `MaximumWidth` | `double` | `MaxWidth(1600)`, `MaxSize(1600, 1000)` |
| `MinimumHeight` | `double` | `MinHeight(400)`, `MinSize(600, 400)` |
| `MinimumWidth` | `double` | `MinWidth(600)`, `MinSize(600, 400)` |
| `Page` | `Page` | `new Window(new ContentPage())`, `Page(new ContentPage())` |
| `StatusBarTheme` | `StatusBarTheme` | `StatusBarTheme(StatusBarTheme.Dark)` |
| `Title` | `string` | `Title("Notes")` |
| `TitleBar` | `ITitleBar` | `TitleBar(new TitleBar())` |
| `Width` | `double` | `Width(1100)`, `Size(1100, 720)` |
| `X` | `double` | `X(40)` |
| `Y` | `double` | `Y(40)` |

## Examples

You can find these methods in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/App.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [.NET MAUI windows](/dotnet/maui/user-interface/controls/window)
- [TitleBar in C# Markup](../controls/titlebar.md)
- [Menus in C# Markup](menus.md)
- [Toolbar in C# Markup](toolbar.md)
