---
title: Toolbar in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Add toolbar buttons to a .NET MAUI page in C# Markup with ToolbarItem, give them icons, badges and commands, and move items to the overflow menu.
ms.date: 12/25/2026
---

# Toolbar in C# Markup

The following page shows a grocery list with two buttons in the toolbar, **Share** and **Favorites** with a badge, and two more items in the overflow menu:

```csharp
using System.Globalization;
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

class GroceriesPage : ContentPage
{
    public GroceriesPage(GroceriesViewModel viewModel)
    {
        BindingContext = viewModel;
        Title = "Groceries";

        this.ToolbarItems(
            new ToolbarItem()
                .Text("Share")
                .IconImageSource("share.png")
                .BindCommand(static (GroceriesViewModel vm) => vm.ShareCommand),
            new ToolbarItem()
                .Text("Favorites")
                .IconImageSource("heart.png")
                .Bind(
                    ToolbarItem.BadgeTextProperty,
                    static (GroceriesViewModel vm) => vm.FavoriteCount,
                    convert: static (int count) => count.ToString(CultureInfo.InvariantCulture))
                .BindCommand(static (GroceriesViewModel vm) => vm.ShowFavoritesCommand),
            new ToolbarItem()
                .Text("Sort by name")
                .Order(ToolbarItemOrder.Secondary)
                .BindCommand(static (GroceriesViewModel vm) => vm.SortCommand),
            new ToolbarItem()
                .Text("Clear list")
                .Order(ToolbarItemOrder.Secondary)
                .BindCommand(static (GroceriesViewModel vm) => vm.ClearCommand));

        Content = new CollectionView()
            .ItemsSource(viewModel.Groceries)
            .ItemTemplate(new DataTemplate(() => new Label()
                .FontSize(18)
                .Padding(16, 12)
                .Bind(Label.TextProperty, static (Grocery grocery) => grocery.Name)));
    }
}

record Grocery(string Name);

class GroceriesViewModel
{
    public IReadOnlyList<Grocery> Groceries { get; } =
        [new("Apples"), new("Bread"), new("Coffee"), new("Eggs"), new("Olive oil")];

    public int FavoriteCount { get; } = 3;
    public ICommand ShareCommand { get; } = new Command(static () => Console.WriteLine("Share"));
    public ICommand ShowFavoritesCommand { get; } = new Command(static () => Console.WriteLine("Show"));
    public ICommand SortCommand { get; } = new Command(static () => Console.WriteLine("Sort"));
    public ICommand ClearCommand { get; } = new Command(static () => Console.WriteLine("Clear"));
}
```

![A page on Windows with the title Groceries, a Share button, a Favorites button with the badge 3, and an open overflow menu with Sort by name and Clear list](../../images/markup/toolbar-groceries.png)

`ToolbarItems` and the methods of an item return the object that you call them on, so you can chain them. In your own page class, write `this.ToolbarItems(...)`. [Properties](#properties) lists the methods of a `ToolbarItem`.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

The toolbar shows when the page is in a `NavigationPage`, such as `new NavigationPage(new GroceriesPage(viewModel))`, or in `Shell`.

| What | Android | iOS | Mac Catalyst | Windows |
| ---- | ------- | --- | ------------ | ------- |
| Items, commands, icons, `IsEnabled`, `Order`, `Priority` | Yes | Yes | Yes | Yes |
| Badges | Yes | iOS 26 and later | macOS 26 and later | Numbers and a dot only |

## Add items

`ToolbarItems` adds the items to the end of the page's toolbar, in the order that you give them. A second call adds more items and replaces none. A page that you create with `new` takes it in the chain:

```csharp
new ContentPage { Title = "Recipe" }
    .ToolbarItems(
        new ToolbarItem().Text("Edit"),
        new ToolbarItem().Text("Print"));
```

For an item that is only there sometimes, choose between two lists:

```csharp
class NotePage : ContentPage
{
    public NotePage(bool canDelete)
    {
        ToolbarItem save = new ToolbarItem().Text("Save");
        ToolbarItem delete = new ToolbarItem().Text("Delete");

        this.ToolbarItems(canDelete ? [save, delete] : [save]);
    }
}
```

To create an item for each entry of a list, spread the list, as for [menu items](menus.md#items-from-a-list).

Create new items for each page. An item that is on two pages has the binding context of the last one.

## Order and overflow menu

`Order(ToolbarItemOrder.Secondary)` moves an item to the overflow menu. `Priority` sets the position: an item with a lower number comes first. The default is 0.

```csharp
new ContentPage()
    .ToolbarItems(
        new ToolbarItem().Text("Help").Priority(2),
        new ToolbarItem().Text("Save").Priority(1),
        new ToolbarItem().Text("Settings").Order(ToolbarItemOrder.Secondary));
```

Set both before the page is shown, because a later change isn't noticed. Neither can be bound. `Order` takes a `ToolbarItemOrder`: `Order(1)` also compiles, but it sets the order in a [`FlexLayout`](../layouts/flexlayout.md).

> [!IMPORTANT]
> On iOS and Mac Catalyst, give every item in the overflow menu a `Text`. Without one, or while a bound text is still `null`, .NET MAUI currently throws an `ArgumentNullException`, which can end the app ([dotnet/maui#42503](https://github.com/dotnet/maui/issues/42503)).

## Icons

`IconImageSource` sets the icon. Put an image file in the *Resources/Images* folder of your project and use its name, as in the first sample. For an SVG file, use the `.png` extension in your code. A `Uri` or an icon from a font works too:

```csharp
new ToolbarItem()
    .Text("Search")
    .IconImageSource(new FontImageSource
    {
        FontFamily = "MaterialIcons",
        Glyph = "\ue8b6",
        Size = 20
    });
```

`MaterialIcons` stands for an icon font that your app registers with `ConfigureFonts` in *MauiProgram.cs*.

Give an item with an icon a `Text` too: screen readers read it, and Windows shows it next to the icon. In the toolbar, Android, iOS and Mac Catalyst show only the icon, but an iPhone Duo with iOS 27.1 or later can show both. In the overflow menu on iOS and Mac Catalyst, an icon must be a file or a font icon, or the app throws an `InvalidOperationException`.

## Badges

A badge is a small mark on an item, such as the number of unread messages. `BadgeText` sets its text, `BadgeColor` its background and `BadgeTextColor` the color of its text:

```csharp
new ToolbarItem()
    .Text("Messages")
    .IconImageSource("heart.png")
    .BadgeText("3")
    .BadgeColor(Colors.DarkGreen)
    .BadgeTextColor(Colors.White);
```

- `BadgeText(null)` removes the badge, and `BadgeText("")` shows a dot.
- Windows shows only whole numbers of 0 or more. Any other text, such as "99+" or "new", is a dot. Format a number with `CultureInfo.InvariantCulture`, as in the first sample.
- An item in the overflow menu shows no badge.
- On Windows, use a picture file as the icon of an item with a badge. .NET MAUI currently cuts off the badge of a font icon ([dotnet/maui#42504](https://github.com/dotnet/maui/issues/42504)), and shows the name twice for an item with a badge and no icon ([dotnet/maui#42505](https://github.com/dotnet/maui/issues/42505)).

## Bindings

An item has the binding context of its page, so `Bind` reads from the page's view model. You can change the text, the icon, `IsEnabled` and the badge at any time:

```csharp
new ToolbarItem()
    .Bind(ToolbarItem.TextProperty, static (EditorViewModel vm) => vm.SaveText);
```

`EditorViewModel` stands for your own view model. For more, see [Bindings](../bindings.md).

## Commands

`BindCommand` binds a command of the view model. `Command` sets a command that you already have, with a parameter if the command takes one:

```csharp
using System.Windows.Input;

class DocumentPage : ContentPage
{
    public DocumentPage(ICommand exportCommand)
    {
        this.ToolbarItems(
            new ToolbarItem().Text("Export as PDF").Command(exportCommand, "pdf"),
            new ToolbarItem().Text("Export as text").Command(exportCommand, "txt"));
    }
}
```

With `BindCommand`, set a fixed parameter with `CommandParameter("pdf")`. For more, see [Commands](../commands.md).

## Events

To run code of the page instead of a command, use `OnClicked`:

```csharp
class HelpPage : ContentPage
{
    public HelpPage()
    {
        this.ToolbarItems(new ToolbarItem()
            .Text("Close")
            .OnClicked(() => Navigation.PopAsync()));
    }
}
```

For more, see [Events](../events.md).

## Text and fonts

Of the text methods, only `Text("Save")` works on a toolbar item. `Text` with a color, `TextColor`, `FontSize` and the other font methods compile, but throw a `NotSupportedException`.

## Light and dark theme

`AppThemeBinding` can use one icon in the light theme and another one in the dark theme:

```csharp
new ToolbarItem()
    .Text("Share")
    .AppThemeBinding(
        MenuItem.IconImageSourceProperty,
        ImageSource.FromFile("share_black.png"),
        ImageSource.FromFile("share_white.png"));
```

The two files stand for your own images. For more, see [Light and dark theme](../theming.md).

## Styles

To give items on several pages the same text, icon and position, create them in one method:

```csharp
using System.Windows.Input;

static class AppToolbarItems
{
    public static ToolbarItem CreateShareItem(ICommand command) => new ToolbarItem()
        .Text("Share")
        .IconImageSource("share.png")
        .Priority(1)
        .Command(command);
}
```

## Disable or hide

`IsEnabled(false)` disables an item. A command whose `CanExecute` returns `false` disables it too.

A toolbar item has no `IsVisible`. To hide one, don't add it, or remove it from the page's `ToolbarItems` with `ToolbarItems.Remove(item)`. To hide the whole toolbar, see [Toolbar on a ContentPage](contentpage.md#toolbar).

## Accessibility and UI tests

Screen readers read the `Text` of an item. `AutomationId` is the name that UI tests use to find the item. On Android, a screen reader reads the `AutomationId` instead of the text, so choose one that reads well:

```csharp
new ToolbarItem { AutomationId = "Save" }
    .Text("Save");
```

## Properties

[`ToolbarItem`](xref:Microsoft.Maui.Controls.ToolbarItem) declares these properties or gets them from its base type `MenuItem`.

| `ToolbarItem` property | Type | In C# Markup |
| ---------------------- | ---- | ------------ |
| `BadgeColor` | `Color` | `BadgeColor(Colors.DarkGreen)` |
| `BadgeText` | `string` | `BadgeText("3")` |
| `BadgeTextColor` | `Color` | `BadgeTextColor(Colors.White)` |
| `Command` | `ICommand` | `BindCommand(...)`, `Command(saveCommand)` |
| `CommandParameter` | `object` | `CommandParameter("pdf")`, `Command(exportCommand, "pdf")` |
| `IconImageSource` | `ImageSource` | `IconImageSource("share.png")` |
| `IsDestructive` | `bool` | No effect on a toolbar item |
| `IsEnabled` | `bool` | `IsEnabled(false)` |
| `Order` | `ToolbarItemOrder` | `Order(ToolbarItemOrder.Secondary)` |
| `Priority` | `int` | `Priority(1)` |
| `Text` | `string` | `Text("Save")` |

## Examples

You can find toolbar items in action on the [Desktop page of the .NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/DesktopPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [ToolbarItem in .NET MAUI](/dotnet/maui/user-interface/toolbaritem)
- [Menus in C# Markup](menus.md)
- [ContentPage in C# Markup](contentpage.md)
