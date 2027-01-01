---
title: TabbedPage in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Build a .NET MAUI TabbedPage in C# Markup with titles and icons on the tabs, badges, tab colors and tabs from a list, and keep the open tab in your view model.
ms.date: 01/01/2027
---

# TabbedPage in C# Markup

The following page shows a mail app with three tabs. The **Inbox** tab has a badge with the number of unread messages:

```csharp
using CommunityToolkit.Maui.Markup;

class MailTabs : TabbedPage
{
    public MailTabs(MailViewModel viewModel)
    {
        BindingContext = viewModel;

        var inbox = CreateTab("Inbox", "download.png", "Ana: Lunch on Friday?", "Ben: The photos")
            .Bind(
                TabbedPage.BadgeTextProperty,
                static (MailViewModel vm) => vm.UnreadCount,
                convert: static (int count) => count is 0 ? null : count.ToString());

        var favorites = CreateTab("Favorites", "heart.png", "Mia: Dinner on Sunday", "Sam: Tickets");
        var shared = CreateTab("Shared", "share.png", "Team: Meeting notes", "Leo: Travel plan");

        this.SelectedTabColor(light: Colors.DarkGreen, dark: Colors.LightGreen)
            .UnselectedTabColor(Colors.Gray)
            .Children(inbox, favorites, shared);
    }

    static NavigationPage CreateTab(string title, string icon, params string[] messages) =>
        new NavigationPage(new ContentPage()
                .Title(title)
                .Content(new VerticalStackLayout()
                    .Spacing(16)
                    .Padding(24)
                    .Children([.. messages.Select(static text => new Label().Text(text))])))
            .Title(title)
            .IconImageSource(icon);
}

class MailViewModel
{
    public int UnreadCount { get; } = 2;
}
```

![The Inbox page with two messages on an iPhone, and at the bottom the tabs Inbox with the badge 2, Favorites and Shared](../../images/markup/tabbedpage-mail.png)

A `TabbedPage` can't be inside `Shell`, which has [tabs of its own](shell.md#tabs). Give the page to the window, in *App.xaml.cs*:

```csharp
public partial class App : Application
{
    // Keep the constructor of your App class.

    protected override Window CreateWindow(IActivationState? activationState) =>
        new Window(new MailTabs(new MailViewModel()));
}
```

Each method returns the [`TabbedPage`](xref:Microsoft.Maui.Controls.TabbedPage) or the page that you call it on, so you can chain them. In your own page class, write `this.` in front of a call on the page itself, such as `this.Children(...)`. [Properties](#properties) lists the methods.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Tabs

`Children` adds a tab for each page, in the order that you list them. A second call adds more tabs. The `Title` and `IconImageSource` of a page are the text and the icon of its tab. When a tab is a [`NavigationPage`](navigationpage.md), which can open more pages, set them on the `NavigationPage`.

Use `ContentPage` and `NavigationPage` objects as tabs. .NET MAUI doesn't recommend a `TabbedPage` inside a `NavigationPage`. On iOS, when there are more than five tabs, a **More** tab holds the others.

`Children` doesn't take a `List`. Spread it: `Children([.. pages])`.

## Open tab

The first tab is open at the start. To open another one, call `CurrentPage` after `Children`. Before it, the call has no effect:

```csharp
var home = new ContentPage().Title("Home");
var search = new ContentPage().Title("Search");

new TabbedPage()
    .Children(home, search)
    .CurrentPage(search);
```

Pass the tab itself. When the tab is a `NavigationPage`, pass the `NavigationPage`, not the page inside it. To switch tabs later in your own page class, call `this.CurrentPage(search)`.

## Optional tabs

To show a tab only sometimes, choose between two lists:

```csharp
class ShopTabs : TabbedPage
{
    public ShopTabs(bool isAdmin)
    {
        var products = new ContentPage().Title("Products");
        var reports = new ContentPage().Title("Reports");

        this.Children(isAdmin ? [products, reports] : [products]);
    }
}
```

`Children` takes no `null` page. A `null` that you write in the call is the build error [`MCTM018`](../diagnostics.md#mctm018). To change the tabs while the app runs, add a page with `Children`, or remove one with `Children.Remove(page)`.

## Tabs from a list

`ItemTemplate` and `ItemsSource` create a tab for each item of a list:

```csharp
class FolderTabs : TabbedPage
{
    public FolderTabs(FoldersViewModel viewModel)
    {
        BindingContext = viewModel;

        this.ItemTemplate(() => new ContentPage()
                .Bind(Page.TitleProperty, static (Folder folder) => folder.Name)
                .Content(new Label()
                    .Center()
                    .Bind(Label.TextProperty, static (Folder folder) => folder.Summary)))
            .ItemsSource(viewModel.Folders)
            .BindTwoWay(
                TabbedPage.SelectedItemProperty,
                static (FoldersViewModel vm) => vm.SelectedFolder);
    }
}
```

`Folder` and `FoldersViewModel` stand for your own types. The item is the binding context of its page.

- The template creates a page, such as a `ContentPage` or a `NavigationPage`. `ItemTemplate` takes a lambda or a [`DataTemplate`](../data-templates.md).
- Always call `ItemTemplate`. Without a template, the tabs are empty pages. Currently, .NET MAUI throws an `InvalidCastException` instead when it shows one of them ([dotnet/maui#42438](https://github.com/dotnet/maui/issues/42438)).
- Call `ItemTemplate` before `ItemsSource`. In the other order, .NET MAUI first creates empty pages and then throws them away.
- `SelectedItem` is the item of the open tab. When `SelectedFolder` starts as `null`, the first tab is open, and the property stays `null` until the user opens another tab. Without `ItemsSource`, use `CurrentPage`.
- With an `ObservableCollection`, the tabs change when you add or remove items.
- The list and `Children` don't mix. After `ItemsSource`, `Children` throws a `NotSupportedException`. `ItemsSource` replaces the tabs that `Children` added.

## Badges

A badge is a small mark on a tab. Set it on the page that is the tab. When that is a `NavigationPage`, set it there, not on the page inside it:

```csharp
new NavigationPage(new ContentPage().Title("Chats"))
    .Title("Chats")
    .TabbedPageBadgeText("3")
    .TabbedPageBadgeColor(Colors.Crimson)
    .TabbedPageBadgeTextColor(Colors.White);
```

- `TabbedPageBadgeText("")` shows a dot, and `null` removes the badge. Windows shows a dot for text that isn't a number.
- iOS 18 and Mac Catalyst 18 or later can ignore the two badge colors.

## Bindings

The pages in the tabs have the binding context of the `TabbedPage`, unless you set another one. The [first sample](#tabbedpage-in-c-markup) uses `Bind` for the badge of a tab, and [Tabs from a list](#tabs-from-a-list) uses `BindTwoWay` to save the open tab in the view model. For more, see [Bindings](../bindings.md).

## Events

`OnCurrentPageChanged` runs when another tab opens:

```csharp
new TabbedPage()
    .OnCurrentPageChanged(static (tabs, _) => Console.WriteLine(tabs.CurrentPage.Title));
```

`OnPagesChanged` runs when tabs are added or removed. A `TabbedPage` also has the events of every page, such as `OnAppearing`. For more, see [Events](../events.md).

## Colors

```csharp
new TabbedPage()
    .BarBackgroundColor(Colors.White)
    .BarTextColor(Colors.Black)
    .SelectedTabColor(Colors.DarkGreen)
    .UnselectedTabColor(Colors.DimGray);
```

| In C# Markup | Sets |
| ------------ | ---- |
| `BarBackgroundColor(Colors.White)` | The color of the tab bar |
| `BarBackground(Brush.White)` | A brush for the tab bar, such as a gradient. It wins over `BarBackgroundColor`. |
| `BarTextColor(Colors.Black)` | The color of the text on the tabs. It wins over the next two colors for that text. They still color the icons. |
| `SelectedTabColor(Colors.DarkGreen)` | The color of the open tab |
| `UnselectedTabColor(Colors.DimGray)` | The color of the other tabs |

iOS 26 and Mac Catalyst 26 or later can ignore `BarBackgroundColor`. Currently, they can also ignore `UnselectedTabColor` ([dotnet/maui#32125](https://github.com/dotnet/maui/issues/32125)).

## Light and dark theme

The five colors above and the two badge colors take a `light` and a `dark` value:

```csharp
new TabbedPage()
    .BarBackgroundColor(light: Colors.White, dark: Colors.Black)
    .BarTextColor(light: Colors.Black, dark: Colors.White)
    .SelectedTabColor(light: Colors.DarkGreen, dark: Colors.LightGreen);
```

The pages in the tabs have [colors of their own](contentpage.md#light-and-dark-theme). For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<TabbedPage>` holds property values that several tabbed pages share. For your own classes that derive from `TabbedPage`, add `ApplyToDerivedTypes(true)`:

```csharp
static class TabStyles
{
    public static Style<TabbedPage> Default { get; } = new Style<TabbedPage>(
            (TabbedPage.UnselectedTabColorProperty, Colors.Gray))
        .ApplyToDerivedTypes(true)
        .AddAppThemeBinding(
            TabbedPage.SelectedTabColorProperty, Colors.DarkGreen, Colors.LightGreen);
}
```

Add it to the `Resources` of your app, or set `Style = TabStyles.Default;` in the constructor of one page. In the app's resources, it replaces the `TabbedPage` style of the app template's *Styles.xaml*. For more, see [Styles](../styles.md#applytoderivedtypes).

## Properties

`TabbedPage` declares these properties or gets them from its base types `MultiPage<Page>` and `Page`. Properties of every visual element, such as `BackgroundColor` and `IsEnabled`, work too.

| `TabbedPage` property | Type | In C# Markup |
| --------------------- | ---- | ------------ |
| `BackgroundImageSource` | `ImageSource` | `BackgroundImageSource("photo.png")` |
| `BarBackground` | `Brush` | `BarBackground(Brush.White)` |
| `BarBackgroundColor` | `Color` | `BarBackgroundColor(Colors.White)` |
| `BarTextColor` | `Color` | `BarTextColor(Colors.Black)` |
| `Children` (not bindable) | `IList<Page>` | `Children(...)`, see [Tabs](#tabs) |
| `CurrentPage` (not bindable) | `Page` | `CurrentPage(...)`, see [Open tab](#open-tab) |
| `IconImageSource` | `ImageSource` | `IconImageSource("heart.png")` |
| `ItemsSource` | `IEnumerable` | `ItemsSource(...)`, see [Tabs from a list](#tabs-from-a-list) |
| `ItemTemplate` | `DataTemplate` | `ItemTemplate(...)` |
| `MenuBarItems` | `IList<MenuBarItem>` | `MenuBarItems(...)`, see [Menus](menus.md) |
| `Padding` | `Thickness` | `Padding(16)`. To add space around the content of a tab, set it on that page. |
| `SelectedItem` | `object` | `SelectedItem(...)`, or `BindTwoWay` |
| `SelectedTabColor` | `Color` | `SelectedTabColor(Colors.DarkGreen)` |
| `Title` | `string` | `Title("Mail")` |
| `ToolbarItems` | `IList<ToolbarItem>` | `ToolbarItems(...)`, usually on the pages in the tabs, see [Toolbar](toolbar.md) |
| `UnselectedTabColor` | `Color` | `UnselectedTabColor(Colors.DimGray)` |

A page that is a tab takes these attached properties:

| Attached property | Type | In C# Markup |
| ----------------- | ---- | ------------ |
| `TabbedPage.BadgeColor` | `Color` | `TabbedPageBadgeColor(Colors.Crimson)` |
| `TabbedPage.BadgeText` | `string` | `TabbedPageBadgeText("3")` |
| `TabbedPage.BadgeTextColor` | `Color` | `TabbedPageBadgeTextColor(Colors.White)` |

## Examples

You can find a `TabbedPage` in action in the sample app of the [.NET MAUI Community Toolkit Markup](https://github.com/CommunityToolkit/Maui.Markup): [tabs](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/PagesSampleTabbedPage.cs) and [tabs from a list](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/TopicsTabbedPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [TabbedPage in .NET MAUI](/dotnet/maui/user-interface/pages/tabbedpage)
- [NavigationPage in C# Markup](navigationpage.md)
- [Shell in C# Markup](shell.md)
- [FlyoutPage in C# Markup](flyoutpage.md)
- [Data templates in C# Markup](../data-templates.md)
