---
title: FlyoutPage in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Build a .NET MAUI FlyoutPage in C# Markup with a menu that changes the detail page and closes itself, choose its layout, and keep its open state in your view model.
ms.date: 01/01/2027
---

# FlyoutPage in C# Markup

The following page has a menu that slides in over the page. Each button shows another page and closes the menu:

```csharp
using CommunityToolkit.Maui.Markup;

class MailFlyout : FlyoutPage
{
    public MailFlyout()
    {
        this.FlyoutLayoutBehavior(FlyoutLayoutBehavior.Popover)
            .Flyout(new ContentPage()
                .Title("Menu")
                .Content(new VerticalStackLayout()
                    .Spacing(12)
                    .Padding(24)
                    .Children(
                        new Button()
                            .Text("Inbox")
                            .OnClicked(() => Show("Inbox", "Ana: Lunch on Friday?")),
                        new Button()
                            .Text("Archive")
                            .OnClicked(() => Show("Archive", "Nothing archived yet")),
                        new Button()
                            .Text("Settings")
                            .OnClicked(() => Show("Settings", "Notifications are on")))))
            .Detail(CreateDetail("Inbox", "Ana: Lunch on Friday?"));
    }

    void Show(string title, string text) =>
        this.Detail(CreateDetail(title, text)).IsPresented(false);

    static NavigationPage CreateDetail(string title, string text) => new(new ContentPage()
        .Title(title)
        .Content(new Label().Text(text).Center()));
}
```

![An open menu on Android with the buttons Inbox, Archive and Settings, which covers most of the dimmed page behind it](../../images/markup/flyoutpage-menu.png)

A `FlyoutPage` can't be inside `Shell`, which has a [flyout of its own](shell.md#flyout-menu). Give the page to the window, in *App.xaml.cs*:

```csharp
public partial class App : Application
{
    // Keep the constructor of your App class.

    protected override Window CreateWindow(IActivationState? activationState) =>
        new Window(new MailFlyout());
}
```

Each method returns the [`FlyoutPage`](xref:Microsoft.Maui.Controls.FlyoutPage) that you call it on, so you can chain them. In your own page class, write `this.` in front of a call on the page itself, such as `this.Detail(...)`. [Properties](#properties) lists the methods.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Flyout and detail

`Flyout` sets the page with the menu, and `Detail` the page that shows what the menu selects.

.NET MAUI throws an `InvalidOperationException` in these cases:

- The `FlyoutPage` is shown before both pages are set.
- The flyout page has no `Title`.
- One of the two pages is part of another page already.

`Flyout(null)` and `Detail(null)` are the build error [`MCTM018`](../diagnostics.md#mctm018). A variable that is `null` throws an `ArgumentNullException`.

Put the detail page in a [`NavigationPage`](navigationpage.md), whose bar has the button that opens the flyout. On iOS and Mac Catalyst, the button shows the `IconImageSource` of the flyout page, or its title when it has no icon. The detail page can also be a [`TabbedPage`](tabbedpage.md).

## Open and close

`IsPresented(true)` opens the flyout, and `IsPresented(false)` closes it. The user can also open it with a swipe. `IsGestureEnabled(false)` turns the swipe off. It has no effect on Windows:

```csharp
new FlyoutPage()
    .Flyout(new ContentPage().Title("Menu"))
    .Detail(new NavigationPage(new ContentPage().Title("Inbox")))
    .IsGestureEnabled(false);
```

## Side by side or over the page

`FlyoutLayoutBehavior` decides where the flyout is. A phone always opens it over the detail page. Other devices can also show both pages side by side:

| Value | Side by side |
| ----- | ------------ |
| `Popover` | Never |
| `Split` | Always |
| `SplitOnLandscape` | In landscape |
| `SplitOnPortrait` | In portrait |
| `Default` | In landscape, so usually on a computer |

While the two pages are side by side, `IsPresented(false)` throws an `InvalidOperationException`. So a menu that closes itself, as in the first sample, needs `Popover`, and so does a view model that closes the flyout.

## Bindings

The flyout and the detail page have the binding context of the `FlyoutPage`, unless you set another one. `BindTwoWay` keeps `IsPresented` and a property of the view model the same:

```csharp
class NotesFlyout : FlyoutPage
{
    public NotesFlyout(MenuViewModel viewModel)
    {
        BindingContext = viewModel;

        this.FlyoutLayoutBehavior(FlyoutLayoutBehavior.Popover)
            .Flyout(new ContentPage().Title("Menu"))
            .Detail(new NavigationPage(new ContentPage().Title("Notes")))
            .BindTwoWay(
                FlyoutPage.IsPresentedProperty,
                static (MenuViewModel vm) => vm.IsMenuOpen);
    }
}
```

`MenuViewModel` stands for your own view model. With `Bind`, the view model isn't told when the user closes the flyout. Its property stays `true`, so setting `true` again usually changes nothing. For more, see [Bindings](../bindings.md).

## Events

`OnIsPresentedChanged` runs when the flyout opens or closes:

```csharp
new FlyoutPage()
    .Flyout(new ContentPage().Title("Menu"))
    .Detail(new NavigationPage(new ContentPage().Title("Inbox")))
    .OnIsPresentedChanged(static (page, _) => Console.WriteLine(page.IsPresented));
```

A `FlyoutPage` also has the events of every page, such as `OnAppearing`. For more, see [Events](../events.md).

## Light and dark theme

The flyout and the detail page have colors of their own. Set the colors of a page and of its text together:

```csharp
new ContentPage()
    .Title("Menu")
    .BackgroundColor(light: Colors.White, dark: Colors.Black)
    .Content(new Label()
        .Text("Mail")
        .TextColor(light: Colors.Black, dark: Colors.White));
```

For the bar of the detail page, see [NavigationPage](navigationpage.md). For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<FlyoutPage>` holds property values that several flyout pages share. For your own classes that derive from `FlyoutPage`, add `ApplyToDerivedTypes(true)`:

```csharp
static class FlyoutStyles
{
    public static Style<FlyoutPage> Popover { get; } = new Style<FlyoutPage>(
            (FlyoutPage.FlyoutLayoutBehaviorProperty, FlyoutLayoutBehavior.Popover))
        .ApplyToDerivedTypes(true);
}
```

Add it to the `Resources` of your app, or set `Style = FlyoutStyles.Popover;` in the constructor of one page. For more, see [Styles](../styles.md#applytoderivedtypes).

## Properties

`FlyoutPage` declares these properties or gets them from its base type `Page`. Properties of every visual element, such as `BackgroundColor` and `IsEnabled`, work too.

| `FlyoutPage` property | Type | In C# Markup |
| --------------------- | ---- | ------------ |
| `BackgroundImageSource` | `ImageSource` | `BackgroundImageSource("photo.png")` |
| `Detail` | `Page` | `Detail(...)` |
| `Flyout` | `Page` | `Flyout(...)` |
| `FlyoutLayoutBehavior` | `FlyoutLayoutBehavior` | `FlyoutLayoutBehavior(FlyoutLayoutBehavior.Popover)` |
| `IconImageSource` | `ImageSource` | `IconImageSource("heart.png")` |
| `IsGestureEnabled` | `bool` | `IsGestureEnabled(false)` |
| `IsPresented` | `bool` | `IsPresented(true)`, or `BindTwoWay` |
| `MenuBarItems` | `IList<MenuBarItem>` | `MenuBarItems(...)`, see [Menus](menus.md) |
| `Padding` | `Thickness` | `Padding(16)`. To add space around content, set it on the flyout or detail page. |
| `Title` | `string` | `Title("Mail")` |
| `ToolbarItems` | `IList<ToolbarItem>` | `ToolbarItems(...)`, usually on the detail page, see [Toolbar](toolbar.md) |

## Examples

You can find a `FlyoutPage` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/PagesSampleFlyoutPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [FlyoutPage in .NET MAUI](/dotnet/maui/user-interface/pages/flyoutpage)
- [NavigationPage in C# Markup](navigationpage.md)
- [TabbedPage in C# Markup](tabbedpage.md)
- [Shell in C# Markup](shell.md)
