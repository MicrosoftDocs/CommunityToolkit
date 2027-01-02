---
title: Shell in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Build a .NET MAUI Shell app in C# Markup with tabs, badges, a flyout menu, colors for the navigation bar and tab bar, and a search box, without XAML.
ms.date: 01/02/2027
---

# Shell in C# Markup

The following class is the `Shell` of a mail app with three tabs. The **Inbox** tab has a badge with the number 2:

```csharp
using CommunityToolkit.Maui.Markup;

class AppShell : Shell
{
    public AppShell()
    {
        this.Items(new TabBar().Items(
            new ShellContent()
                .Title("Inbox")
                .Icon("download.png")
                .Route("inbox")
                .BadgeText("2")
                .ContentTemplate<InboxPage>(),
            new ShellContent()
                .Title("Favorites")
                .Icon("heart.png")
                .Route("favorites")
                .ContentTemplate<FavoritesPage>(),
            new ShellContent()
                .Title("Shared")
                .Icon("share.png")
                .Route("shared")
                .ContentTemplate<SharedPage>()));
    }
}

class InboxPage : ContentPage
{
    public InboxPage()
    {
        this.Title("Inbox")
            .Content(new VerticalStackLayout()
                .Spacing(16)
                .Padding(24)
                .Children(
                    new Label().Text("Ana: Lunch on Friday?"),
                    new Label().Text("Ben: The photos")));
    }
}

class FavoritesPage : ContentPage
{
    public FavoritesPage() => this.Title("Favorites");
}

class SharedPage : ContentPage
{
    public SharedPage() => this.Title("Shared");
}
```

![The Inbox page with two messages on a phone, and at the bottom the tabs Inbox with the badge 2, Favorites and Shared](../../images/markup/shell-tabs.png)

The app template creates an `AppShell` in *App.xaml.cs*. Replace its *AppShell.xaml* and *AppShell.xaml.cs* with this class.

Each method returns the object that you call it on, so you can chain them. In your own `Shell` class, write `this.` in front of a call on the `Shell` itself, such as `this.Items(...)`. Without it, C# finds the property with the same name and reports an error. [Properties](#properties) lists the methods.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Tabs

`Items` adds to a [`Shell`](xref:Microsoft.Maui.Controls.Shell), a `TabBar`, a `FlyoutItem` or a `Tab`. It adds to the end, and a second call adds more:

- A `Shell` takes a `FlyoutItem`, `TabBar`, `Tab`, `ShellContent`, `MenuItem` or `ContentPage`.
- A `TabBar` or a `FlyoutItem` takes a `Tab`, `ShellContent` or `ContentPage`.
- A `Tab` takes a `ShellContent` or `ContentPage`. With more than one, the user switches between them inside the tab.

A `ShellContent` that stands directly in a `TabBar` gives its tab its title, icon and badge. A `Tab` needs its own:

```csharp
new TabBar().Items(
    new Tab().Title("Animals").Icon("heart.png").Items(
        new ShellContent().Title("Cats").Route("cats").ContentTemplate<CatsPage>(),
        new ShellContent().Title("Dogs").Route("dogs").ContentTemplate<DogsPage>()),
    new ShellContent().Title("Settings").Route("settings").ContentTemplate<SettingsPage>());
```

`CatsPage`, `DogsPage` and `SettingsPage` stand for your own pages, here and in the samples below.

`Title` sets the text of a tab, and `Icon` its icon. For an icon from an icon font, pass a `FontImageSource`.

`ContentTemplate<TPage>()` creates the page when it is shown first. The app's services create it, so its constructor can take registered services, and the page itself doesn't have to be registered. A page that is registered as transient is created again when the user comes back from another flyout item or tab bar. A page that isn't registered is kept.

`ContentTemplate` also takes a lambda, such as `ContentTemplate(static () => new ContentPage())`, or a `DataTemplate`. `Content` takes a page that exists already, and the app then starts slower. Use one of the two, not both. `ContentTemplate<TPage>()` returns a `ShellContent`, so call the methods of your own `ShellContent` class before it.

A `NavigationPage`, `TabbedPage` or `FlyoutPage` can't be inside `Shell`, which has its own navigation, tabs and flyout. The app throws a `NotSupportedException` when it shows the page, and `Content(...)` or `ContentTemplate<TPage>()` with such a page is the build error [`MCTM019`](../diagnostics.md#mctm019).

### Tabs for some users

For a choice that is made when the app starts, choose between two lists:

```csharp
class RoleShell : Shell
{
    public RoleShell(bool isAdmin)
    {
        var home = new ShellContent().Title("Home").ContentTemplate<HomePage>();
        var admin = new ShellContent().Title("Admin").ContentTemplate<AdminPage>();

        this.Items(new TabBar().Items(isAdmin ? [home, admin] : [home]));
    }
}
```

`Items` takes no `null` item, and neither does `MenuItems`. A `null` that you write in the call is the build error [`MCTM018`](../diagnostics.md#mctm018). For a tab that comes and goes while the app runs, always add it, and show or hide it with [`IsVisible`](#disable-or-hide).

### Tabs from a list

Spread the list. `Items(list)` doesn't compile:

```csharp
class AnimalShell : Shell
{
    public AnimalShell(IReadOnlyList<string> animals)
    {
        this.Items(new TabBar().Items([.. animals.Select(static name => new ShellContent()
            .Title(name)
            .Route(name)
            .QueryParameter("name", name)
            .ContentTemplate<AnimalPage>())]));
    }
}
```

The page gets the name as a [parameter](shell-navigation.md#parameters). Items with the same parent need different routes.

### Start tab

The first tab is open at the start. To open another one, call `CurrentItem` after `Items`:

```csharp
var news = new ShellContent().Title("News").ContentTemplate<NewsPage>();
var settings = new ShellContent().Title("Settings").ContentTemplate<SettingsPage>();

new TabBar()
    .Items(news, settings)
    .CurrentItem(settings);
```

`CurrentItem` works on a `Shell`, a `TabBar`, a `FlyoutItem` and a `Tab`. Give it an item that `Items` added. `null` throws an `ArgumentNullException`. Currently, `CurrentItem` on a `Shell` throws a `NullReferenceException` for a `TabBar`, `FlyoutItem` or `Tab` without a visible item, and for a hidden `Tab` or `ShellContent` that is directly in the `Shell` ([dotnet/maui#42450](https://github.com/dotnet/maui/issues/42450)).

To switch tabs later, call `GoToAsync` with the [route](shell-navigation.md#routes) of the tab, such as `"//settings"`.

### Badges

A badge is a small mark on a tab. Set it on a `Tab`, or on a `ShellContent` that isn't inside a `Tab`. The flyout shows no badges.

```csharp
new ShellContent()
    .Title("Inbox")
    .ContentTemplate<InboxPage>()
    .BadgeText("3")
    .BadgeColor(Colors.Crimson)
    .BadgeTextColor(Colors.White);
```

- `BadgeText("")` shows a dot, and `null` removes the badge. Windows shows a dot for text that isn't a number.
- iOS 26 and Mac Catalyst ignore the two badge colors.
- On Windows, a badge that changes on a `ShellContent` outside a `Tab` currently keeps its old value until the user switches tabs. For a badge that changes, put the `ShellContent` in a `Tab` and set the badge on the `Tab`.

To show a number from your view model, [bind](#bindings) `BaseShellItem.BadgeTextProperty` of the `Tab`.

## Flyout menu

A `FlyoutItem` is an entry of the flyout, the menu that slides in from the side. With `FlyoutDisplayOptions.AsMultipleItems`, each content inside it gets an entry of its own. A `MenuItem` is an entry that runs code:

```csharp
class MenuShell : Shell
{
    public MenuShell()
    {
        this.FlyoutHeader(new Label().Text("Contoso Zoo").Font(size: 24, bold: true).Padding(16))
            .FlyoutWidth(300)
            .Items(
                new FlyoutItem().Title("Home").Icon("download.png").Items(new ShellContent()
                    .Route("home")
                    .ContentTemplate(static () => new ContentPage().Title("Home"))),
                new FlyoutItem()
                    .Title("Animals")
                    .FlyoutDisplayOptions(FlyoutDisplayOptions.AsMultipleItems)
                    .Items(
                        new ShellContent().Title("Cats").Icon("heart.png").Route("cats")
                            .ContentTemplate(static () => new ContentPage().Title("Cats")),
                        new ShellContent().Title("Dogs").Icon("share.png").Route("dogs")
                            .ContentTemplate(static () => new ContentPage().Title("Dogs"))),
                new MenuItem().Text("Help").OnClicked(static () =>
                    Launcher.OpenAsync("https://learn.microsoft.com/dotnet/maui")));
    }
}
```

![The open flyout with the heading Contoso Zoo and the entries Home, Cats, Dogs and Help](../../images/markup/shell-flyout.png)

These methods are on the `Shell`:

| In C# Markup | Sets |
| ------------ | ---- |
| `FlyoutBehavior(FlyoutBehavior.Locked)` | Whether the flyout opens over the page (`Flyout`), always shows beside it (`Locked`) or is off (`Disabled`) |
| `FlyoutIsPresented(true)` | Opens or closes the flyout |
| `FlyoutHeader(new Label())`, `FlyoutFooter(new Label())` | A view above or below the entries. Pass a `View`: text shows nothing. |
| `FlyoutContent(new VerticalStackLayout())` | A view that replaces the list of entries |
| `FlyoutHeaderTemplate(static () => new Label())` | A lambda or `DataTemplate` for the header. It wins over `FlyoutHeader`. `FlyoutFooterTemplate` and `FlyoutContentTemplate` work the same way. |
| `FlyoutHeaderBehavior(FlyoutHeaderBehavior.CollapseOnScroll)` | Whether the header stays, scrolls away or shrinks |
| `FlyoutVerticalScrollMode(ScrollMode.Disabled)` | Whether the entries scroll |
| `FlyoutIcon("heart.png")` | The button that opens the flyout |
| `FlyoutWidth(300)`, `FlyoutHeight(400)` | The size of the flyout. -1 keeps the platform's size. |

These methods are for one item or one page:

| In C# Markup | Works on | Sets |
| ------------ | -------- | ---- |
| `FlyoutIcon("heart.png")` | Every Shell item | An icon in the flyout that differs from `Icon`. The flyout keeps the first icon, so when you change `Icon` later, call this too. |
| `new FlyoutItem().FlyoutDisplayOptions(FlyoutDisplayOptions.AsMultipleItems)` | `TabBar`, `FlyoutItem`, `Tab` | One entry, or one for each item inside. A `TabBar`, and a `Tab` outside a `FlyoutItem`, have no entry of their own. |
| `new ShellContent().MenuItems(new MenuItem().Text("Sort"))` | `ShellContent` | Menu items below the entry of this content |
| `ShellFlyoutBehavior(FlyoutBehavior.Disabled)` | A page or a Shell item | Whether the flyout works while this page shows. A page's value wins. |
| `ShellFlyoutWidth(300)`, `ShellFlyoutHeight(400)`, `ShellFlyoutBackdrop(Brush.Black)` | `FlyoutItem`, `TabBar` | The flyout while this item is current. Android ignores the size. Windows ignores the width and the backdrop. Prefer the methods on the `Shell`. |

Without `ShellFlyoutBehavior`, the flyout works in a `FlyoutItem` and is off in a `TabBar`.

When .NET MAUI ignores a method that starts with `Shell` on the object that you call it on, the build gives the warning [`MCTM020`](../diagnostics.md#mctm020). See [where to set each one](../diagnostics.md#where-to-set-each-one).

Menu items of a content show only when the content has an entry of its own: it stands directly in the `Shell`, or in a `FlyoutItem` with `AsMultipleItems`. Add them before the `Shell` is shown, because the flyout doesn't notice a later one.

For a login page without a flyout, and an entry that only signed-in users see:

```csharp
class LoginShell : Shell
{
    public LoginShell(bool isSignedIn)
    {
        this.Items(
            new ShellContent()
                .Route("login")
                .FlyoutItemIsVisible(false)
                .ContentTemplate(static () => new ContentPage()
                    .ShellFlyoutBehavior(FlyoutBehavior.Disabled)),
            new ShellContent().Title("Home").Route("home").ContentTemplate<HomePage>(),
            new MenuItem().Text("Log out").ShellFlyoutItemIsVisible(isSignedIn));
    }
}
```

### Look of the rows

`ItemTemplate` draws the rows of flyout items, tabs and contents. `MenuItemTemplate` draws the rows of menu items. Both take a lambda or a `DataTemplate`, and the binding context of each row is the Shell item:

```csharp
new Shell()
    .ItemTemplate(static () => new Label()
        .Padding(16, 12)
        .Bind(Label.TextProperty, static (BaseShellItem item) => item.Title))
    .MenuItemTemplate(static () => new Label()
        .Padding(16, 12)
        .Bind(Label.TextProperty, static (BaseShellItem item) => item.Title));
```

For a menu item that you add with `Items`, bind to `BaseShellItem.Title`, not to `MenuItem.Text`: .NET MAUI wraps the menu item in a Shell item. A binding that reads a `MenuItem` throws an `InvalidOperationException` when the row shows.

The rows of `ShellContent.MenuItems` are different: their binding context is the `MenuItem`. `ShellMenuItemTemplate` on the `ShellContent` draws them:

```csharp
new ShellContent()
    .Title("Animals")
    .ContentTemplate<AnimalsPage>()
    .MenuItems(new MenuItem().Text("Sort by name"))
    .ShellMenuItemTemplate(static () => new Label()
        .Padding(16, 12)
        .Bind(Label.TextProperty, static (MenuItem item) => item.Text));
```

For one row, `ShellItemTemplate` on a Shell item, or `ShellMenuItemTemplate` on a `MenuItem`, wins over the template of the `Shell`:

```csharp
new FlyoutItem()
    .Title("Premium")
    .ShellItemTemplate(static () => new Label()
        .Padding(16, 12)
        .TextColor(Colors.DarkOrange)
        .Bind(Label.TextProperty, static (BaseShellItem item) => item.Title));
```

## Navigation bar

These methods change what the bars show. Call them on a page:

```csharp
new ContentPage()
    .Title("Inbox")
    .ShellTitleView(new SearchBar().Placeholder("Search mail"))
    .ShellTabBarIsVisible(false);
```

| In C# Markup | Sets |
| ------------ | ---- |
| `ShellTitleView(new SearchBar())` | A view in place of the title. It gets the binding context of the page. `null` brings the title back. |
| `ShellNavBarIsVisible(false)` | Hides the navigation bar |
| `ShellNavBarHasShadow(false)` | The shadow of the bar. Android has one by default, but none with Material 3. Windows ignores it. |
| `ShellNavBarVisibilityAnimationEnabled(false)` | Whether the bar slides in and out, on iOS and Mac Catalyst |
| `ShellTabBarIsVisible(false)` | Hides the tab bar, such as on a details page. Without a value, it shows when there is more than one tab. |

On a `Shell`, call `ShellTabBarIsVisible` and the three `ShellNavBar...` methods before the `Shell` is shown, such as in its constructor. A later call doesn't reach its pages. A value on a page wins over the `ShellNavBar...` methods.

Currently, a `ShellTabBarIsVisible` value on the `Shell`, `TabBar`, `Tab` or `ShellContent` wins over the page's value ([dotnet/maui#42448](https://github.com/dotnet/maui/issues/42448)). Don't set `true` there, or a details page can't hide the tab bar.

## Search box

`ShellSearchHandler` puts a search box in the navigation bar of a page:

```csharp
new ContentPage()
    .Title("Animals")
    .ShellSearchHandler(new SearchHandler().Placeholder("Search animals"));
```

For results, commands and the look of the box, see [SearchHandler](../controls/searchhandler.md).

## Back button and routes

A route is a name that `GoToAsync` uses to open a page. `RegisterRoute` names a page that isn't a tab or a flyout item, and `ShellBackButtonBehavior` changes the back button of a page:

```csharp
class ShopShell : Shell
{
    public ShopShell()
    {
        this.Items(new TabBar().Items(new ShellContent()
                .Title("Shop")
                .Route("shop")
                .ContentTemplate<ShopPage>()))
            .RegisterRoute<ProductPage>("product");
    }
}
```

For parameters, modal pages and more, see [Shell navigation](shell-navigation.md).

## Bindings

A page with no view model of its own gets the one of its `Shell`. `Bind` works for the properties of the Shell items too. Here, the badge of a `Tab` follows the view model:

```csharp
new Tab()
    .Title("Inbox")
    .Icon("download.png")
    .BindingContext(new MailViewModel())
    .Bind(
        BaseShellItem.BadgeTextProperty,
        static (MailViewModel vm) => vm.UnreadCount,
        convert: static (int count) => count is 0 ? null : count.ToString())
    .Items(new ShellContent().ContentTemplate<InboxPage>());
```

`MailViewModel` stands for your own view model.

The user changes `Shell.FlyoutIsPresented` and `CurrentItem`. `BindTwoWay` saves them in your view model:

```csharp
class MenuViewModelShell : Shell
{
    public MenuViewModelShell(MenuViewModel viewModel)
    {
        BindingContext = viewModel;

        this.BindTwoWay(
            Shell.FlyoutIsPresentedProperty,
            static (MenuViewModel vm) => vm.IsMenuOpen);
    }
}
```

Many other Shell properties are one-time by default, so the control doesn't follow later changes. Pass `mode: BindingMode.OneWay` for these:

- `Shell`: the header, footer and content of the flyout and their templates, `ItemTemplate`, `MenuItemTemplate`, `FlyoutHeaderBehavior`, the background properties of the flyout, and the `SearchHandler` and `BackButtonBehavior` of a page.
- Shell items: `FlyoutIcon`, `FlyoutDisplayOptions`, `Content` and `ContentTemplate`.

For more, see [Bindings](../bindings.md).

## Commands

A `Shell` has no command property. A `MenuItem` takes `BindCommand`:

```csharp
new MenuItem()
    .Text("Log out")
    .BindCommand(static (AccountViewModel vm) => vm.LogOutCommand);
```

`AccountViewModel` stands for the view model of your `Shell`. A menu item in `ShellContent.MenuItems` doesn't get that one: set the `BindingContext` of its `ShellContent`.

For the commands of the back button, see [Shell navigation](shell-navigation.md#commands). For more, see [Commands](../commands.md).

## Events

`OnNavigating` runs before the app goes to another page, and `OnNavigated` runs after. An async `OnNavigating` handler can stop the navigation, see [Events](../events.md#events-that-need-an-answer-right-away):

```csharp
new Shell()
    .OnNavigated(static e => Console.WriteLine($"Opened {e.Current.Location}"));
```

A Shell item also has `OnAppearing` and `OnDisappearing`, as pages do.

## Colors

The methods that start with `Shell` color the navigation bar and the tab bar. Call them on the `Shell` for the whole app, or on a page for one page:

```csharp
class ColoredShell : Shell
{
    public ColoredShell()
    {
        this.ShellBackgroundColor(Colors.DarkSlateBlue)
            .ShellForegroundColor(Colors.White)
            .ShellTitleColor(Colors.White)
            .ShellTabBarBackgroundColor(Colors.White)
            .ShellTabBarForegroundColor(Colors.DarkSlateBlue)
            .ShellTabBarTitleColor(Colors.DarkSlateBlue)
            .ShellTabBarUnselectedColor(Colors.Gray)
            .Items(new TabBar().Items(
                new ShellContent().Title("News").Icon("download.png")
                    .ContentTemplate(static () => new ContentPage().Title("News")),
                new ShellContent().Title("Settings").Icon("heart.png")
                    .ContentTemplate(static () => new ContentPage().Title("Settings"))));
    }
}
```

![A page with the white title News in a dark blue navigation bar, and a white tab bar with the selected tab News in dark blue and the tab Settings in gray](../../images/markup/shell-colors.png)

On a `Shell`, `BackgroundColor(...)` and `Background(...)` set the page background, not the bar. Use `ShellBackgroundColor` or `ShellBackground`.

| In C# Markup | Sets | Works on a page |
| ------------ | ---- | --------------- |
| `ShellBackgroundColor(Colors.Navy)`, `ShellBackground(Brush.Black)` | The background of the navigation bar. The brush wins over the color. | Yes |
| `ShellForegroundColor(Colors.White)` | The back button and the icons in the navigation bar | Yes |
| `ShellTitleColor(Colors.White)` | The title in the navigation bar | Yes |
| `ShellUnselectedColor(Colors.Gray)` | The unselected tabs at the top of the page | Yes, except on Windows |
| `ShellTabBarBackgroundColor(Colors.White)` | The background of the tab bar | No |
| `ShellTabBarForegroundColor(Colors.Navy)` | The icon of the selected tab | No |
| `ShellTabBarTitleColor(Colors.Navy)` | The title of the selected tab | No |
| `ShellTabBarUnselectedColor(Colors.Gray)` | The unselected tabs in the tab bar | No |
| `ShellTabBarDisabledColor(Colors.Gray)`, `ShellDisabledColor(Colors.Gray)` | The disabled tabs. The second counts only without the first. | No |

- The tab bar colors do nothing on a page, and such a call is the build warning [`MCTM020`](../diagnostics.md#mctm020). Set them on the `Shell`, the `TabBar` or a `Tab`.
- Without its own colors, the tab bar takes the navigation bar's colors from the `Shell`, `TabBar` or `Tab`.
- The icon of the selected tab takes the first of these colors that is set: `ShellTabBarForegroundColor`, `ShellForegroundColor`, `ShellTabBarTitleColor`, `ShellTitleColor`. Its title takes the first of `ShellTabBarTitleColor`, `ShellTitleColor`, `ShellTabBarForegroundColor`, `ShellForegroundColor`.
- iOS 26 and Mac Catalyst draw the tab bar in their own style. They ignore the background of the tab bar. The unselected color shows only on the icon of a disabled tab on iOS 26, and not at all on Mac Catalyst. The disabled color shows only on the title on iOS 26, and on the icon and the title on Mac Catalyst.
- On Mac Catalyst and on iOS before 26, the icon of a disabled tab takes only `ShellTabBarDisabledColor`, and only from the `Shell`.
- On iOS 26 and Mac Catalyst 26, the toolbar items and the button that opens the flyout take `ShellForegroundColor` only from the page or the `Shell`. On every version of iOS and Mac Catalyst, so does a back button with an `IconOverride`.
- On Windows, the back button is in the window's title bar, which doesn't get the color of the navigation bar. A light `ShellForegroundColor` can't be read there in the light theme. Leave it unset on Windows: `ShellForegroundColor(OperatingSystem.IsWindows() ? null : Colors.White)`.
- On a page, `null` shows the value of the tab, the flyout item or the `Shell` again. On the `Shell`, `null` brings back the platform's color.

The flyout has its own properties on the `Shell`:

```csharp
new Shell()
    .FlyoutBackground(Gradients.Vertical(Colors.Purple, Colors.Navy))
    .FlyoutBackdrop(Colors.Black.WithAlpha(0.4f))
    .ItemTemplate(static () => new Label()
        .Padding(16, 12)
        .TextColor(Colors.White)
        .Bind(Label.TextProperty, static (BaseShellItem item) => item.Title));
```

- `FlyoutBackground` takes a brush, such as a gradient, and wins over `FlyoutBackgroundColor`. Set the text color of the rows too, as here.
- `FlyoutBackdrop` is the brush that covers the page while the flyout is open.
- `FlyoutBackgroundImage("photo.png")` puts an image behind the entries, and `FlyoutBackgroundImageAspect(Aspect.AspectFill)` sets how it fills the flyout.

## Light and dark theme

The flyout colors and the two badge colors take a `light` and a `dark` value:

```csharp
new Shell()
    .FlyoutBackgroundColor(light: Colors.White, dark: Colors.Black)
    .FlyoutBackdrop(
        light: Colors.Black.WithAlpha(0.4f),
        dark: Colors.White.WithAlpha(0.2f));
```

The methods that start with `Shell` take one value. For a value per theme, use `AppThemeBinding`:

```csharp
new Shell()
    .AppThemeBinding(Shell.BackgroundColorProperty, Colors.White, Colors.Black)
    .AppThemeBinding(Shell.ForegroundColorProperty, Colors.Black, Colors.White)
    .AppThemeBinding(Shell.TitleColorProperty, Colors.Black, Colors.White);
```

The app template's *Styles.xaml* sets such values for a `Shell`. A value that you set on the `Shell` replaces the value of that style. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<Shell>` holds the colors that you want to share. For your own classes that derive from `Shell`, such as `AppShell`, add `ApplyToDerivedTypes(true)`:

```csharp
static class ShellStyles
{
    public static Style<Shell> Default { get; } = new Style<Shell>(
            (Shell.BackgroundColorProperty, Colors.DarkSlateBlue),
            (Shell.ForegroundColorProperty, Colors.White),
            (Shell.TitleColorProperty, Colors.White))
        .ApplyToDerivedTypes(true);
}
```

Add it to the `Resources` of your app. It replaces the `Shell` style of the app template's *Styles.xaml*. For more, see [Styles](../styles.md#applytoderivedtypes).

## Disable or hide

These methods work on every Shell item:

| In C# Markup | `false` does |
| ------------ | ------------ |
| `IsVisible(false)` | Hides the item from the tab bar and the flyout. `GoToAsync` can't open it. |
| `new ShellContent().FlyoutItemIsVisible(false)` | Hides the item from the flyout only. `GoToAsync` still opens it. |
| `IsEnabled(false)` | The user can't select the item. `GoToAsync` still opens it. |

To disable a tab, call `IsEnabled(false)` on a `Tab`, because a `ShellContent` doesn't disable its tab, except on Windows when it's outside a `Tab`. A `MenuItem` isn't a Shell item: hide it from the flyout with `ShellFlyoutItemIsVisible(false)`.

## Accessibility and UI tests

`AutomationId` is the name that UI tests use to find a page:

```csharp
new ContentPage()
    .Title("Inbox")
    .AutomationId("InboxPage");
```

For what a screen reader says about the back button, see [Back button](shell-navigation.md#back-button). For more, see [Accessibility](../accessibility.md).

## Properties

`Shell` declares these properties or gets them from its base type `Page`. Properties of every visual element, such as `IsEnabled`, work too.

| `Shell` property | Type | In C# Markup |
| ---------------- | ---- | ------------ |
| `BackgroundImageSource` | `ImageSource` | `BackgroundImageSource("photo.png")` |
| `CurrentItem` | `ShellItem` | `CurrentItem(...)`, see [Start tab](#start-tab) |
| `CurrentPage` | `Page` | Read-only: the page that shows |
| `CurrentState` | `ShellNavigationState` | Read-only |
| `FlyoutBackdrop` | `Brush` | `FlyoutBackdrop(Brush.Black)` |
| `FlyoutBackground` | `Brush` | `FlyoutBackground(Brush.White)` |
| `FlyoutBackgroundColor` | `Color` | `FlyoutBackgroundColor(Colors.White)` |
| `FlyoutBackgroundImage` | `ImageSource` | `FlyoutBackgroundImage("photo.png")` |
| `FlyoutBackgroundImageAspect` | `Aspect` | `FlyoutBackgroundImageAspect(Aspect.AspectFill)` |
| `FlyoutBehavior` | `FlyoutBehavior` | `FlyoutBehavior(FlyoutBehavior.Locked)` |
| `FlyoutContent` | `object` | `FlyoutContent(...)`, a view |
| `FlyoutContentTemplate` | `DataTemplate` | `FlyoutContentTemplate(...)` |
| `FlyoutFooter` | `object` | `FlyoutFooter(...)`, a view |
| `FlyoutFooterTemplate` | `DataTemplate` | `FlyoutFooterTemplate(...)` |
| `FlyoutHeader` | `object` | `FlyoutHeader(...)`, a view |
| `FlyoutHeaderBehavior` | `FlyoutHeaderBehavior` | `FlyoutHeaderBehavior(FlyoutHeaderBehavior.Fixed)` |
| `FlyoutHeaderTemplate` | `DataTemplate` | `FlyoutHeaderTemplate(...)` |
| `FlyoutHeight` | `double` | `FlyoutHeight(400)` |
| `FlyoutIcon` | `ImageSource` | `FlyoutIcon("heart.png")` |
| `FlyoutIsPresented` | `bool` | `FlyoutIsPresented(true)` |
| `FlyoutItems` (not bindable) | `IEnumerable` | Read-only |
| `FlyoutVerticalScrollMode` | `ScrollMode` | `FlyoutVerticalScrollMode(ScrollMode.Disabled)` |
| `FlyoutWidth` | `double` | `FlyoutWidth(300)` |
| `IconImageSource` | `ImageSource` | `IconImageSource("heart.png")` |
| `Items` | `IList<ShellItem>` | `Items(...)`, see [Tabs](#tabs) |
| `ItemTemplate` | `DataTemplate` | `ItemTemplate(...)`, see [Look of the rows](#look-of-the-rows) |
| `MenuBarItems` | `IList<MenuBarItem>` | `MenuBarItems(...)`, see [Menus](menus.md) |
| `MenuItemTemplate` | `DataTemplate` | `MenuItemTemplate(...)` |
| `Padding` | `Thickness` | `Padding(16)` |
| `Title` | `string` | `Title("Contoso")` |
| `ToolbarItems` | `IList<ToolbarItem>` | `ToolbarItems(...)`, see [Toolbar](toolbar.md) |

The Shell items are `FlyoutItem`, `TabBar`, `Tab` and `ShellContent`. They take these properties:

| Shell item property | Type | In C# Markup |
| ------------------- | ---- | ------------ |
| `BaseShellItem.BadgeColor` | `Color` | `new ShellContent().BadgeColor(Colors.Crimson)` |
| `BaseShellItem.BadgeText` | `string` | `new ShellContent().BadgeText("3")` |
| `BaseShellItem.BadgeTextColor` | `Color` | `new ShellContent().BadgeTextColor(Colors.White)` |
| `BaseShellItem.FlyoutIcon` | `ImageSource` | `FlyoutIcon(...)` |
| `BaseShellItem.FlyoutItemIsVisible` | `bool` | `new ShellContent().FlyoutItemIsVisible(false)` |
| `BaseShellItem.Icon` | `ImageSource` | `Icon(...)` |
| `BaseShellItem.IsChecked` | `bool` | Read-only: whether this item is open |
| `BaseShellItem.IsEnabled` | `bool` | `IsEnabled(false)` |
| `BaseShellItem.IsVisible` | `bool` | `IsVisible(false)` |
| `BaseShellItem.Route` (not bindable) | `string` | `new ShellContent().Route("inbox")`, see [Routes](shell-navigation.md#routes) |
| `BaseShellItem.Title` | `string` | `Title("Inbox")` |
| `BaseShellItem.Window` | `Window` | Read-only: the window that shows the item |
| `CurrentItem` (`TabBar`, `FlyoutItem`, `Tab`) | `ShellSection`, `ShellContent` | `CurrentItem(...)`, see [Start tab](#start-tab) |
| `Items` (`TabBar`, `FlyoutItem`, `Tab`) | `IList<ShellSection>`, `IList<ShellContent>` | `Items(...)`, see [Tabs](#tabs) |
| `ShellSection.Stack` (`Tab`, not bindable) | `IReadOnlyList<Page>` | Read-only: the pages that are open on this tab |
| `ShellGroupItem.FlyoutDisplayOptions` (`TabBar`, `FlyoutItem`, `Tab`) | `FlyoutDisplayOptions` | `FlyoutDisplayOptions(...)` |
| `ShellContent.Content` | `object` | `new ShellContent().Content(new HomePage())` |
| `ShellContent.ContentTemplate` | `DataTemplate` | `new ShellContent().ContentTemplate<HomePage>()` or `ContentTemplate(...)` |
| `ShellContent.MenuItems` | `MenuItemCollection` | `MenuItems(...)` |
| `ShellContent.QueryParameters` (not bindable) | `IList<ShellContentQueryParameter>` | `QueryParameter(...)`, `QueryParameters(...)` |
| `ShellContent.QueryString` | `string` | `QueryString(...)` |

These attached properties have methods that start with `Shell`. For the objects that each one works on, see [where to set each one](../diagnostics.md#where-to-set-each-one).

| Attached property | Type | In C# Markup |
| ----------------- | ---- | ------------ |
| `Shell.BackButtonBehavior` | `BackButtonBehavior` | `ShellBackButtonBehavior(...)`, see [Shell navigation](shell-navigation.md#back-button) |
| `Shell.ItemTemplate`, `Shell.MenuItemTemplate` | `DataTemplate` | `ShellItemTemplate(...)`, `ShellMenuItemTemplate(...)` |
| `Shell.FlyoutBehavior` | `FlyoutBehavior` | `ShellFlyoutBehavior(...)` |
| `Shell.FlyoutBackdrop`, `Shell.FlyoutWidth`, `Shell.FlyoutHeight` | `Brush`, `double` | `ShellFlyoutBackdrop(...)`, `ShellFlyoutWidth(300)`, `ShellFlyoutHeight(400)` |
| `Shell.FlyoutItemIsVisible` | `bool` | `new MenuItem().ShellFlyoutItemIsVisible(false)` |
| `Shell.NavBarIsVisible`, `Shell.NavBarHasShadow`, `Shell.NavBarVisibilityAnimationEnabled`, `Shell.TabBarIsVisible` | `bool` | `ShellNavBarIsVisible(false)` and the other `Shell...` methods of the same names |
| `Shell.PresentationMode` | `PresentationMode` | `new ContentPage().ShellPresentationMode(PresentationMode.ModalAnimated)`, see [Shell navigation](shell-navigation.md#modal-pages) |
| `Shell.SearchHandler` | `SearchHandler` | `ShellSearchHandler(...)`, see [SearchHandler](../controls/searchhandler.md) |
| `Shell.TitleView` | `View` | `ShellTitleView(...)` |
| `Shell.BackgroundColor`, `Shell.Background`, `Shell.ForegroundColor`, `Shell.TitleColor`, `Shell.UnselectedColor` | `Color`, `Brush` | `ShellBackgroundColor(...)` and the other `Shell...` methods of the same names |
| `Shell.TabBarBackgroundColor`, `Shell.TabBarForegroundColor`, `Shell.TabBarTitleColor`, `Shell.TabBarUnselectedColor`, `Shell.TabBarDisabledColor`, `Shell.DisabledColor` | `Color` | `ShellTabBarBackgroundColor(...)` and the other `Shell...` methods of the same names |

## Examples

You can find a `Shell` in action in the sample app of the [.NET MAUI Community Toolkit Markup](https://github.com/CommunityToolkit/Maui.Markup): [tabs](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/AppShell.cs), a [search box](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/NewsPage.cs) and a [page with its own bar and back button](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/NewsDetailPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [Shell in .NET MAUI](/dotnet/maui/fundamentals/shell/)
- [Shell navigation in C# Markup](shell-navigation.md)
- [SearchHandler in C# Markup](../controls/searchhandler.md)
- [TabbedPage in C# Markup](tabbedpage.md)
- [FlyoutPage in C# Markup](flyoutpage.md)
