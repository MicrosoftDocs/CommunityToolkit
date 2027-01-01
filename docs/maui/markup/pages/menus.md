---
title: Menus in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Add a menu bar, submenus, keyboard shortcuts and right-click context menus to a .NET MAUI app in C# Markup, on Windows and Mac Catalyst.
ms.date: 01/01/2027
---

# Menus in C# Markup

The following page shows a list of notes with two menus in the menu bar, **File** and **Sort**, and a context menu on each note:

```csharp
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

class NotesPage : ContentPage
{
    public NotesPage(NotesViewModel viewModel)
    {
        BindingContext = viewModel;
        Title = "Notes";

        this.MenuBarItems(
            new MenuBarItem().Text("File").Items(
                new MenuFlyoutItem()
                    .Text("New note")
                    .KeyboardAccelerator(
                        OperatingSystem.IsWindows()
                            ? KeyboardAcceleratorModifiers.Ctrl
                            : KeyboardAcceleratorModifiers.Cmd,
                        "N")
                    .BindCommand(static (NotesViewModel vm) => vm.NewCommand)),
            new MenuBarItem().Text("Sort").Items(
                new MenuFlyoutItem().Text("By title").Command(viewModel.SortCommand, "title"),
                new MenuFlyoutItem().Text("By date").Command(viewModel.SortCommand, "date")));

        Content = new CollectionView()
            .ItemsSource(viewModel.Notes)
            .ItemTemplate(new DataTemplate(() => new Label()
                .Padding(16, 12)
                .ContextFlyout(new MenuFlyout().Items(
                    new MenuFlyoutItem()
                        .Text("Delete")
                        .BindCommand(
                            static (NotesViewModel vm) => vm.DeleteCommand,
                            source: viewModel,
                            parameterGetter: static (Note note) => note)))
                .Bind(Label.TextProperty, static (Note note) => note.Title)));
    }
}

record Note(string Title);

class NotesViewModel
{
    public IReadOnlyList<Note> Notes { get; } =
        [new("Groceries"), new("Weekend trip"), new("Book list"), new("Gift ideas")];

    public ICommand NewCommand { get; } = new Command(static () => Console.WriteLine("New"));
    public ICommand SortCommand { get; } = new Command<string>(static by => Console.WriteLine(by));
    public ICommand DeleteCommand { get; } = new Command<Note>(static note => Console.WriteLine(note));
}
```

![A page on Windows with the menus File and Sort, where the open File menu shows New note with the shortcut Ctrl+N](../../images/markup/menus-file.png)

Each method returns the object that you call it on, so you can chain them. [Properties](#properties) lists the methods.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

The menu bar shows when the page is in a [`NavigationPage`](navigationpage.md), such as `new NavigationPage(new NotesPage(viewModel))`, or in [`Shell`](shell.md). On a Mac, it's the menu bar at the top of the screen. Menus are for desktop only:

| What | Android | iPhone | Mac Catalyst | Windows |
| ---- | ------- | ------ | ------------ | ------- |
| Menu bar and keyboard shortcuts | No | No | Yes | Yes |
| Context menus | No | No | Yes | Yes |

On Android and iPhone, .NET MAUI shows no menu and reports no error.

## Menu bar

`MenuBarItems` adds menus to the menu bar of a page. In your own page class, write `this.MenuBarItems(...)`. A `MenuBarItem` is one menu. `Text` sets its name, and `Items` adds what it holds:

| Item | Shows |
| ---- | ----- |
| `MenuFlyoutItem` | A command |
| `MenuFlyoutSubItem` | A submenu, with its own `Items` |
| `MenuFlyoutSeparator` | A line between items |

```csharp
new ContentPage()
    .MenuBarItems(
        new MenuBarItem().Text("View").Priority(1).Items(
            new MenuFlyoutItem().Text("Refresh"),
            new MenuFlyoutSeparator(),
            new MenuFlyoutSubItem().Text("Zoom").Items(
                new MenuFlyoutItem().Text("Zoom in"),
                new MenuFlyoutItem().Text("Zoom out"))));
```

A menu with a lower `Priority` comes first. The default is 0. Set it before the menu bar is shown.

`MenuBarItems` and `Items` add to the end. A second call adds more and replaces nothing.

A `MenuItem`, `ToolbarItem` or `SwipeItem` can't be in a menu, because the app throws an exception when it builds the menu. In `Items`, it's the build error [MCTM023](../diagnostics.md#mctm023).

## Keyboard shortcuts

`KeyboardAccelerator` adds a shortcut to a `MenuFlyoutItem`: the keys to hold down, and the key to press. Combine several keys with `|`:

```csharp
new MenuFlyoutItem()
    .Text("Find in all notes")
    .KeyboardAccelerator(
        KeyboardAcceleratorModifiers.Ctrl | KeyboardAcceleratorModifiers.Shift,
        "F");
```

`Ctrl` is the Control key, also on a Mac. `Cmd` is the Command key of a Mac. For Ctrl on Windows and Command on a Mac, choose by platform, as in the first sample.

> [!IMPORTANT]
> Don't add both shortcuts. Windows ignores `Cmd`, so a Cmd+S shortcut runs when the user presses S alone, outside a text box.

Letters and digits have the same name on both platforms. Special keys don't:

| Key | Windows | Mac Catalyst |
| --- | ------- | ------------ |
| F5 | `"F5"` | `"UIKeyInputF5"` |
| Escape | `"Escape"` | `"UIKeyInputEscape"` |

Windows gives no shortcut for a name that it doesn't know, without an error. A shortcut without other keys takes only the name:

```csharp
new MenuFlyoutItem()
    .Text("Refresh")
    .KeyboardAccelerator(OperatingSystem.IsWindows() ? "F5" : "UIKeyInputF5");
```

To add shortcuts that you already have as objects, use `KeyboardAccelerators`:

```csharp
new MenuFlyoutItem()
    .Text("New")
    .KeyboardAccelerators(
        new KeyboardAccelerator().Modifiers(KeyboardAcceleratorModifiers.Ctrl).Key("N"));
```

- Windows uses all shortcuts of an item. Mac Catalyst uses only the first one.
- Mac Catalyst ignores a shortcut on a `MenuFlyoutSubItem` itself and on the items of a context menu.
- Set shortcuts before the page is shown, because a later change isn't noticed. A `KeyboardAccelerator` has no binding context, so you can't bind it to a view model.

## Context menus

`ContextFlyout` adds a menu that opens when the user right-clicks a view. It takes a `MenuFlyout`:

```csharp
new Label()
    .Text("Groceries")
    .ContextFlyout(new MenuFlyout().Items(
        new MenuFlyoutItem().Text("Open"),
        new MenuFlyoutItem().Text("Rename")));
```

This is the context menu of a note in the first sample:

![The list of notes on Windows with an open context menu that shows Delete](../../images/markup/menus-context.png)

A second call replaces the menu, and `ContextFlyout(null)` removes it. On Mac Catalyst, an `Entry` currently can't have a context menu, see [Context menu in .NET MAUI](/dotnet/maui/user-interface/context-menu).

## Items from a list

`Items` takes a list too. Spread the list to create an item for each entry:

```csharp
using System.Windows.Input;

class RecentPage : ContentPage
{
    public RecentPage(string[] recentNotes, ICommand openCommand)
    {
        this.MenuBarItems(new MenuBarItem().Text("Recent").Items(
            [.. recentNotes.Select(title => new MenuFlyoutItem()
                .Text(title)
                .Command(openCommand, title))]));
    }
}
```

For an item that is only there sometimes, choose between two lists, as for [toolbar items](toolbar.md#add-items). Create new items for each menu.

## On a Mac

- **Give every menu and item a `Text`.** Without one, Mac Catalyst throws an `ArgumentNullException` when it builds the menu, and the menu doesn't show. For a `MenuBarItem` or `MenuFlyoutSubItem`, an empty text or only spaces fails too. A separator needs none.
- **Icons must be files or font icons.** An image from a `Uri` or a stream throws an `InvalidOperationException`.
- **Some names join the Mac's own menus.** The items of a menu named "File", "Edit", "Format", "View", "Window" or "Help", in this spelling, are added to the Mac's menu of that name. The same happens with the names of the Mac's submenus, such as "Find" or "Font".

## Bindings

Menu items have the binding context of their page, menu or view, also in submenus. In a context menu in a list, that's the item of the row.

```csharp
new MenuFlyoutItem()
    .Bind(MenuItem.TextProperty, static (AccountViewModel vm) => vm.SignOutText);
```

`AccountViewModel` stands for your own view model. For more, see [Bindings](../bindings.md).

## Commands

`BindCommand` binds a command of the view model, as **New note** in the first sample. `Command` sets a command that you already have, with a parameter if the command takes one, as the **Sort** items do. In a context menu in a list, pass the page's view model as `source`, as the **Delete** item does.

For more, see [Commands](../commands.md).

## Events

To run code of the page instead of a command, use `OnClicked`:

```csharp
class AboutPage : ContentPage
{
    public AboutPage()
    {
        this.MenuBarItems(new MenuBarItem().Text("Help").Items(
            new MenuFlyoutItem()
                .Text("About")
                .OnClicked(() => DisplayAlertAsync("About", "Notes 2.1", "OK"))));
    }
}
```

For more, see [Events](../events.md).

## Text and fonts

Of the text methods, only `Text("Open")` works on a menu item. `Text` with a color, `TextColor`, `FontSize` and the other font methods compile, but throw a `NotSupportedException`.

## Light and dark theme

The system draws menus in its own colors. For a different icon in each theme, use `AppThemeBinding`, as for [toolbar items](toolbar.md#light-and-dark-theme).

## Styles

To use the same menu on several pages, create it in a method, so that each page gets its own items:

```csharp
using System.Windows.Input;

static class AppMenus
{
    public static MenuBarItem CreateHelpMenu(ICommand openHelp) => new MenuBarItem()
        .Text("Help")
        .Items(new MenuFlyoutItem().Text("Online help").Command(openHelp));
}
```

## Disable or hide

`IsEnabled(false)` disables an item or a menu. A command whose `CanExecute` returns `false` disables its item too. On Mac Catalyst, a disabled `MenuBarItem` grays out its own items, but not those in its submenus.

Menus and their items have no `IsVisible`. To hide one, don't add it, as in [Items from a list](#items-from-a-list).

## Properties

[`MenuBarItem`](xref:Microsoft.Maui.Controls.MenuBarItem), `MenuFlyoutItem` and `KeyboardAccelerator` declare these properties or get them from a base type. `ContextFlyout` is an attached property that you set on a view.

| Property | Type | In C# Markup |
| -------- | ---- | ------------ |
| `MenuBarItem.IsEnabled` | `bool` | `new MenuBarItem().IsEnabled(false)` |
| `MenuBarItem.Priority` | `int` | `new MenuBarItem().Priority(1)` |
| `MenuBarItem.Text` | `string` | `new MenuBarItem().Text("File")` |
| `MenuFlyoutItem.Command` | `ICommand` | `BindCommand(...)`, `Command(...)` |
| `MenuFlyoutItem.CommandParameter` | `object` | `new MenuFlyoutItem().CommandParameter("pdf")` |
| `MenuFlyoutItem.IconImageSource` | `ImageSource` | `new MenuFlyoutItem().IconImageSource("share.png")` |
| `MenuFlyoutItem.IsDestructive` | `bool` | No effect on a menu item |
| `MenuFlyoutItem.IsEnabled` | `bool` | `new MenuFlyoutItem().IsEnabled(false)` |
| `MenuFlyoutItem.KeyboardAccelerators` | `IList<KeyboardAccelerator>` | `KeyboardAccelerator(...)`, `KeyboardAccelerators(...)` |
| `MenuFlyoutItem.Text` | `string` | `new MenuFlyoutItem().Text("Open")` |
| `KeyboardAccelerator.Key` | `string` | `new KeyboardAccelerator().Key("N")` |
| `KeyboardAccelerator.Modifiers` | `KeyboardAcceleratorModifiers` | `new KeyboardAccelerator().Modifiers(KeyboardAcceleratorModifiers.Ctrl)` |
| `FlyoutBase.ContextFlyout` | `FlyoutBase` | `new Label().ContextFlyout(new MenuFlyout())` |

A `MenuFlyoutSubItem` is a `MenuFlyoutItem`, so it has these methods too.

## Examples

You can find menus in action on the [Desktop page of the .NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/DesktopPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [Menu bar in .NET MAUI](/dotnet/maui/user-interface/menu-bar)
- [Context menu in .NET MAUI](/dotnet/maui/user-interface/context-menu)
- [Keyboard accelerators in .NET MAUI](/dotnet/maui/user-interface/keyboard-accelerators)
- [Toolbar in C# Markup](toolbar.md)
