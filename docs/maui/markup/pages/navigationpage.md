---
title: NavigationPage in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Use a .NET MAUI NavigationPage in C# Markup to open and close pages, color the navigation bar, and set each page's title view, icons and back button.
ms.date: 01/01/2027
---

# NavigationPage in C# Markup

The following app shows a list of trips with a dark blue navigation bar. A tap on a trip opens its page, which has a back button:

```csharp
using CommunityToolkit.Maui.Markup;

public partial class App : Application
{
    // Keep the constructor of your App class.

    protected override Window CreateWindow(IActivationState? activationState) =>
        new Window(new NavigationPage(new TripsPage())
            .BarBackgroundColor(Colors.DarkSlateBlue)
            .BarTextColor(Colors.White));
}

class TripsPage : ContentPage
{
    public TripsPage()
    {
        this.Title("My trips")
            .Content(new VerticalStackLayout()
                .Spacing(12)
                .Padding(24)
                .Children(
                    new Label().Text("Coming up").Font(size: 24, bold: true),
                    CreateTripButton("Lisbon", "May 3 to May 9"),
                    CreateTripButton("Kyoto", "October 12 to October 20")));
    }

    Button CreateTripButton(string city, string dates) => new Button()
        .Text(city, Colors.White)
        .BackgroundColor(Colors.DarkSlateBlue)
        .OnClicked(() => Navigation.PushAsync(new TripPage(city, dates)));
}

class TripPage : ContentPage
{
    public TripPage(string city, string dates)
    {
        this.Title(city)
            .Content(new Label().Text(dates).FontSize(18).Margin(24));
    }
}
```

![A page with the white title My trips in a dark blue navigation bar, and below it the heading Coming up and the buttons Lisbon and Kyoto](../../images/markup/navigationpage-trips.png)

`CreateWindow` is in *App.xaml.cs* of the app template. There it creates `AppShell`, a [`Shell`](shell.md), which has its own navigation. A `NavigationPage` takes its place.

Each method returns the page that you call it on, so you can chain them. In your own page class, write `this.` in front of a call on the page itself, such as `this.Title(...)`. [Properties](#properties) lists the methods.

[!INCLUDE [How to add C# Markup to your app](../../includes/markup-setup.md)]

## Open and close pages

The [`NavigationPage`](xref:Microsoft.Maui.Controls.NavigationPage) constructor takes the first page, the root. Every page inside has a `Navigation` property. `PushAsync` opens a page on top, and `PopAsync` closes it:

```csharp
class SignUpPage : ContentPage
{
    public SignUpPage()
    {
        this.Title("Sign up")
            .Content(new Button()
                .Text("Read the terms")
                .Center()
                .OnClicked(() => Navigation.PushAsync(new TermsPage())));
    }
}

class TermsPage : ContentPage
{
    public TermsPage()
    {
        this.Title("Terms")
            .Content(new Button()
                .Text("I agree")
                .Center()
                .OnClicked(() => Navigation.PopAsync()));
    }
}
```

`PopToRootAsync` goes back to the root page.

## Title view and icon

The bar shows the `Title` of the page that is open. The methods that start with `NavigationPage` change the bar for one page. Call them on a page inside the `NavigationPage`. They don't affect the pages of `Shell`, which has [methods of its own](shell.md#navigation-bar) for its bar.

`NavigationPageTitleView` shows a view in place of the title, and `null` brings the title back. The view gets the binding context of the page:

```csharp
new ContentPage()
    .Title("Inbox")
    .NavigationPageTitleView(new SearchBar()
        .Placeholder("Search")
        .BindTwoWay(SearchBar.TextProperty, static (InboxViewModel vm) => vm.SearchText));
```

In this sample and the next ones, `InboxViewModel` stands for your own view model.

`NavigationPageTitleIconImageSource` adds an icon to the bar. On Android and Windows, it shows beside the title. On iOS and Mac Catalyst, it replaces the title:

```csharp
new ContentPage()
    .Title("Favorites")
    .NavigationPageTitleIconImageSource("heart.png");
```

## Back button

Two methods set the texts of the back button. Which page you call them on depends on the method and the platform:

| Method | iOS and Mac Catalyst | Android | Windows |
| ------ | -------------------- | ------- | ------- |
| `NavigationPageBackButtonTitle` | On the page that the button goes back to. The button shows the text. | On the page that shows the button. A screen reader reads the text, but you don't see it. | Ignored |
| `NavigationPageBackButtonAccessibilityLabel` | On the page that shows the button | On the page that shows the button | On the page that shows the button |

A screen reader reads the accessibility label. On Android, it wins over the title. Currently, on iOS and Mac Catalyst, .NET MAUI reads the label of the page that the button goes back to instead ([dotnet/maui#41703](https://github.com/dotnet/maui/issues/41703)).

```csharp
var messagesPage = new ContentPage()
    .Title("All messages")
    .NavigationPageBackButtonTitle("All");

var messagePage = new ContentPage()
    .Title("Message")
    .NavigationPageBackButtonAccessibilityLabel("Back to all messages");
```

When `messagePage` is open on top of `messagesPage`, its back button shows **All** on iOS and Mac Catalyst.

## Bindings

The pages of a `NavigationPage` get its binding context, unless they have their own. `Bind` works for the title and for the properties of the bar. This page hides its back button while the profile is saved:

```csharp
class EditProfilePage : ContentPage
{
    public EditProfilePage(EditProfileViewModel viewModel)
    {
        BindingContext = viewModel;

        this.Bind(TitleProperty, static (EditProfileViewModel vm) => vm.Name)
            .Bind(
                NavigationPage.HasBackButtonProperty,
                static (EditProfileViewModel vm) => vm.IsSaving,
                convert: static (bool isSaving) => !isSaving);
    }
}
```

`EditProfileViewModel` stands for your own view model. For more, see [Bindings](../bindings.md).

## Commands

A `NavigationPage` has no command property. The buttons in its bar are the `ToolbarItems` of the page that is open, and `BindCommand` runs their commands:

```csharp
new ContentPage()
    .Title("Inbox")
    .ToolbarItems(new ToolbarItem()
        .Text("Compose")
        .BindCommand(static (InboxViewModel vm) => vm.ComposeCommand));
```

For more, see [Toolbar](toolbar.md).

## Events

`OnPushed`, `OnPopped` and `OnPoppedToRoot` run a handler when a page opens or closes, or when the navigation goes back to the root:

```csharp
new NavigationPage(new ContentPage().Title("Home"))
    .OnPushed(static e => Console.WriteLine($"Opened {e.Page.Title}"))
    .OnPopped(static e => Console.WriteLine($"Closed {e.Page.Title}"))
    .OnPoppedToRoot(static () => Console.WriteLine("Back at the start"));
```

For the events of each page, such as `OnAppearing` and `OnNavigatedTo`, see [ContentPage](contentpage.md#events).

## Colors

Set the colors of the bar on the `NavigationPage`, and the icon color on a page inside it:

| In C# Markup | Sets |
| ------------ | ---- |
| `BarBackgroundColor(Colors.DarkSlateBlue)` | The background color of the bar |
| `BarBackground(Brush.Black)` | A brush for the bar, such as a gradient. It wins over `BarBackgroundColor`. |
| `BarTextColor(Colors.White)` | The color of the title. On iOS, Mac Catalyst and Android, the back button and the other icons use it too, unless the page sets an icon color. |
| `NavigationPageIconColor(Colors.White)` | The color of the back button and the other icons while a page is open. Call it on that page: iOS and Mac Catalyst don't read it from the `NavigationPage`. |

```csharp
new NavigationPage(new ContentPage().Title("Inbox"))
    .BarBackground(Gradients.Horizontal(Colors.Purple, Colors.Navy))
    .BarTextColor(Colors.White);
```

## Light and dark theme

`BarBackgroundColor`, `BarBackground`, `BarTextColor` and `NavigationPageIconColor` take a `light` and a `dark` value. The bar changes when the theme changes:

```csharp
new NavigationPage(new ContentPage().Title("Inbox"))
    .BarBackgroundColor(light: Colors.White, dark: Colors.Black)
    .BarTextColor(light: Colors.Black, dark: Colors.White);
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<NavigationPage>` holds the colors that several navigation pages share:

```csharp
static class NavigationStyles
{
    public static Style<NavigationPage> Blue { get; } = new Style<NavigationPage>(
        (NavigationPage.BarBackgroundColorProperty, Colors.DarkSlateBlue),
        (NavigationPage.BarTextColorProperty, Colors.White));
}
```

```csharp
new NavigationPage(new ContentPage().Title("Inbox"))
    .Style(NavigationStyles.Blue);
```

To use a style for every navigation page of your app, see [Style every control of a type](../styles.md#style-every-control-of-a-type).

## Disable or hide

`false` hides the bar or the back button while that page is open:

```csharp
new ContentPage()
    .Title("Welcome")
    .NavigationPageHasNavigationBar(false);

new ContentPage()
    .Title("Payment")
    .NavigationPageHasBackButton(false);
```

Give a page without them its own way back, such as a button that calls `PopAsync`. Android's back button and back gesture still close the page.

## Accessibility and UI tests

For what a screen reader reads on the back button, see [Back button](#back-button). `AutomationId` is the name that UI tests use to find a page:

```csharp
new ContentPage()
    .Title("Message")
    .AutomationId("MessagePage");
```

For more, see [Accessibility](../accessibility.md).

## Properties

`NavigationPage` declares these properties or gets them from its base type `Page`. Properties of every visual element, such as `BackgroundColor` and `IsEnabled`, work on it too.

| `NavigationPage` property | Type | In C# Markup |
| ------------------------- | ---- | ------------ |
| `BackgroundImageSource` | `ImageSource` | `BackgroundImageSource("photo.png")` |
| `BarBackground` | `Brush` | `BarBackground(Brush.Black)` |
| `BarBackgroundColor` | `Color` | `BarBackgroundColor(Colors.DarkSlateBlue)` |
| `BarTextColor` | `Color` | `BarTextColor(Colors.White)` |
| `CurrentPage` | `Page` | Read-only: the page that is open |
| `IconImageSource` | `ImageSource` | `IconImageSource("heart.png")`, the icon of its tab |
| `MenuBarItems` | `IList<MenuBarItem>` | `MenuBarItems(...)`, usually on the pages inside, see [Menus](menus.md) |
| `Padding` | `Thickness` | `Padding(24, 16)`, `Paddings(left: 24)` |
| `RootPage` | `Page` | Read-only: the first page |
| `Title` | `string` | `Title("Inbox")`, the title of its tab |
| `ToolbarItems` | `IList<ToolbarItem>` | `ToolbarItems(...)`, usually on the pages inside, see [Toolbar](toolbar.md) |

A page inside a `NavigationPage` takes these attached properties:

| Attached property | Type | In C# Markup |
| ----------------- | ---- | ------------ |
| `NavigationPage.BackButtonAccessibilityLabel` | `string` | `NavigationPageBackButtonAccessibilityLabel("Back to all messages")` |
| `NavigationPage.BackButtonTitle` | `string` | `NavigationPageBackButtonTitle("All")` |
| `NavigationPage.HasBackButton` | `bool` | `NavigationPageHasBackButton(false)` |
| `NavigationPage.HasNavigationBar` | `bool` | `NavigationPageHasNavigationBar(false)` |
| `NavigationPage.IconColor` | `Color` | `NavigationPageIconColor(Colors.White)` |
| `NavigationPage.TitleIconImageSource` | `ImageSource` | `NavigationPageTitleIconImageSource("heart.png")` |
| `NavigationPage.TitleView` | `View` | `NavigationPageTitleView(new SearchBar())` |

## Examples

You can find a `NavigationPage` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/NavigationSamplePage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [NavigationPage in .NET MAUI](/dotnet/maui/user-interface/pages/navigationpage)
- [ContentPage in C# Markup](contentpage.md)
- [TabbedPage in C# Markup](tabbedpage.md)
- [Shell navigation in C# Markup](shell-navigation.md)
- [FlyoutPage in C# Markup](flyoutpage.md)
