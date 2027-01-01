---
title: ContentPage in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Build a .NET MAUI ContentPage in C# Markup with a title, padding, toolbar buttons and scrolling content, bind it to a view model and react when it appears.
ms.date: 01/01/2027
---

# ContentPage in C# Markup

The following page shows a profile with a title, a **Save** button in the toolbar and content that scrolls:

```csharp
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

class ProfilePage : ContentPage
{
    public ProfilePage(ProfileViewModel viewModel)
    {
        BindingContext = viewModel;
        Title = "Profile";

        this.ToolbarItems(new ToolbarItem()
            .Text("Save")
            .BindCommand(static (ProfileViewModel vm) => vm.SaveCommand));

        Content = new ScrollView()
            .Content(new VerticalStackLayout()
                .Spacing(16)
                .Padding(24)
                .Children(
                    new Image().Source("dotnet_bot.png").Size(120),
                    new Label()
                        .FontSize(24)
                        .Bold()
                        .CenterHorizontal()
                        .Bind(Label.TextProperty, static (ProfileViewModel vm) => vm.Name),
                    new Label().Text("Member since 2024").CenterHorizontal()));
    }
}

class ProfileViewModel
{
    public string Name { get; } = "Ana Garcia";
    public ICommand SaveCommand { get; } = new Command(static () => Console.WriteLine("Saved"));
}
```

![A page titled Profile with a Save button in the toolbar, and below it a picture, the bold name Ana Garcia and the line Member since 2024, all centered](../../images/markup/contentpage-profile.png)

Each method returns the page or view that you call it on, so you can chain them. In your own page class, you can assign a property such as `Title`, as here, or call its method on `this`, as in `this.Title("Profile")`. [Properties](#properties) lists the methods.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

The title and the toolbar show when the page is in a [`NavigationPage`](navigationpage.md) or in [`Shell`](shell.md). When the page is a tab of a [`TabbedPage`](tabbedpage.md), `Title` and `IconImageSource` label the tab:

```csharp
new ContentPage()
    .Title("Home")
    .IconImageSource("heart.png");
```

## Content

A [`ContentPage`](xref:Microsoft.Maui.Controls.ContentPage) holds one view, its `Content`. To show several views, use a layout, such as a [`Grid`](../layouts/grid.md) or a [`VerticalStackLayout`](../layouts/verticalstacklayout.md). A page doesn't scroll. For content that can be taller than the screen, put it in a [`ScrollView`](../controls/scrollview.md), as in the first sample.

To create a page without your own class, use the `Content` method:

```csharp
new ContentPage()
    .Title("About")
    .Content(new Label().Text("Version 2.1").Center());
```

In your own page class, assign `Content`, as in the first sample. To set it at the end of a chain on the page itself, write `this.Content(...)`.

## Control template

A [control template](/dotnet/maui/fundamentals/controltemplate) draws a frame around the content of a page. The `ContentPresenter` marks where the content goes. The views of the template get no binding context. To show a property of the page, bind to the templated parent:

```csharp
new ContentPage()
    .Title("Help")
    .ControlTemplate(() => new VerticalStackLayout()
        .Padding(24)
        .Children(
            new Label()
                .Font(size: 24, bold: true)
                .Bind(
                    Label.TextProperty,
                    static (ContentPage page) => page.Title,
                    source: Relative.TemplatedParent),
            new ContentPresenter()))
    .Content(new Label().Text("Call us at any time."));
```

In your own page class, write `this.ControlTemplate(...)`.

## Toolbar

`ToolbarItems` adds a button to the toolbar for each `ToolbarItem`. `Text` sets its label, `IconImageSource` its icon, and `BindCommand` runs a command of the view model:

```csharp
new ContentPage().ToolbarItems(
    new ToolbarItem()
        .Text("Share")
        .IconImageSource("share.png")
        .BindCommand(static (DetailViewModel vm) => vm.ShareCommand),
    new ToolbarItem()
        .Text("Delete")
        .Order(ToolbarItemOrder.Secondary)
        .BindCommand(static (DetailViewModel vm) => vm.DeleteCommand));
```

`DetailViewModel` stands for your own view model. Set it as the `BindingContext` of the page. In your own page class, write `this.ToolbarItems(...)`, as in the first sample. An item with `ToolbarItemOrder.Secondary` goes in the overflow menu. Give it a `Text`, which the menu shows. To run code of the page instead of a command, use `OnClicked`.

For badges, the order of the items and more, see [Toolbar](toolbar.md). `MenuBarItems` adds menus to the menu bar on Windows and Mac Catalyst, see [Menus](menus.md).

For UI tests, give an item an `AutomationId`:

```csharp
new ToolbarItem()
    .Text("Settings")
    .AutomationId("Settings");
```

On Android, a screen reader reads that id instead of the text, so choose one that reads well.

To hide the bar with the title and the toolbar, call the method for your kind of navigation in the constructor of the page:

```csharp
class StartPage : ContentPage
{
    public StartPage()
    {
        // The page is in a NavigationPage
        this.NavigationPageHasNavigationBar(false);

        // The page is in Shell
        this.ShellNavBarIsVisible(false);
    }
}
```

For the colors of the bar, a view in place of the title and the back button, see [NavigationPage](navigationpage.md). In `Shell`, see [Shell](shell.md#navigation-bar).

## Keyboard and safe area

`HideSoftInputOnTapped` hides the on-screen keyboard when the user taps outside an input. It works on Android, iOS and Mac Catalyst:

```csharp
new ContentPage()
    .HideSoftInputOnTapped(true)
    .Content(new Entry().Placeholder("Search"));
```

A `ContentPage` draws to the edges of the screen, also behind the status bar and the notch. Its `SafeAreaEdges` is `None`. A layout inside it stays clear of them by default. To keep all content of the page clear of them and of the keyboard, use `SafeAreaEdges`:

```csharp
new ContentPage()
    .SafeAreaEdges(SafeAreaEdges.All);
```

In your own page class, write `this.SafeAreaEdges(...)`. The method also takes `SafeAreaRegions` values: one for all sides, two for the horizontal and vertical sides, or four for the left, top, right and bottom. For example, `SafeAreaEdges(SafeAreaRegions.Container, SafeAreaRegions.None)` keeps the content clear on the left and right only. For what each value does, see [Safe area layout](/dotnet/maui/user-interface/safe-area).

## Handlers

A handler connects a page or view to the native view of the platform. By default, .NET MAUI disconnects handlers when it can, such as when the user goes back from the page. To disconnect them yourself, set the policy to `Manual` with `HandlerDisconnectPolicy`:

```csharp
new ContentPage()
    .HandlerDisconnectPolicy(HandlerDisconnectPolicy.Manual);
```

`Manual` also applies to the views inside the page. When you're done with the page, call `DisconnectHandler()` on its handler and on the handler of each view. The method works on every control and layout too. For more, see [Control handler disconnection](/dotnet/maui/user-interface/handlers/create#control-handler-disconnection).

## Bindings

`Bind` connects a property of the page to a property of the view model. In your own page class, call it on `this`:

```csharp
class CityPage : ContentPage
{
    public CityPage(CityViewModel viewModel)
    {
        BindingContext = viewModel;

        this.Bind(TitleProperty, static (CityViewModel vm) => vm.CityName);
    }
}
```

`CityViewModel` stands for your own view model. The views on the page have the same binding context as the page, unless you set another one.

`CityPage` gets its view model through the constructor. Create the page with `new CityPage(new CityViewModel())`, or register both in *MauiProgram.cs*, and .NET MAUI creates them when `Shell` opens the page:

```csharp
builder.Services.AddTransient<CityPage>();
builder.Services.AddTransient<CityViewModel>();
```

For more, see [Bindings](../bindings.md) and [Dependency injection in .NET MAUI](/dotnet/maui/fundamentals/dependency-injection).

## Commands

A page has no `Command` property. Use `BindCommand` on a toolbar item, as above, or on a button in the content.

To run a command each time the page appears, for example to load data, call it in `OnAppearing`:

```csharp
class OrdersPage : ContentPage
{
    readonly OrdersViewModel viewModel;

    public OrdersPage(OrdersViewModel viewModel)
    {
        this.viewModel = viewModel;
        BindingContext = viewModel;
    }

    protected override void OnAppearing()
    {
        base.OnAppearing();
        viewModel.LoadCommand.Execute(null);
    }
}
```

For more, see [Commands](../commands.md).

## Events

To react when the page appears or disappears, override the methods of your page class:

```csharp
class NewsPage : ContentPage
{
    protected override void OnAppearing()
    {
        base.OnAppearing();
        Title = $"News, updated {DateTime.Now:t}";
    }
}
```

`ContentPage` has the events `Appearing`, `Disappearing`, `NavigatedTo`, `NavigatingFrom` and `NavigatedFrom`, and the events that every view has, such as `Loaded` and `SizeChanged`. Each has a method with `On` in front of its name, which adds a handler and returns the page. In your own page class, call it on `this`, as in `this.OnAppearing(() => viewModel.LoadAsync())`. A page that you create with `new` takes it in the chain:

```csharp
new ContentPage()
    .OnAppearing(static () => Console.WriteLine("Appeared"));
```

For more, see [Events](../events.md).

## Colors

```csharp
new ContentPage()
    .BackgroundColor(Colors.WhiteSmoke)
    .Content(new Label().Text("Welcome", Colors.Black));
```

`Background` takes a brush, for example a gradient. `BackgroundImageSource` shows an image behind the content:

```csharp
new ContentPage()
    .BackgroundImageSource("photo.png");
```

When you set the background of a page, check the text in both themes. For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

A page fills its window, so it has no margin. `Padding` is the space between the edges of the page and its content:

```csharp
new ContentPage()
    .Padding(24, 16);
```

`Paddings(top: 16)` sets one side and sets the other sides to 0. For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`BackgroundColor` and `Background` take a `light` and a `dark` value. The page changes when the theme changes:

```csharp
new ContentPage()
    .BackgroundColor(light: Colors.White, dark: Colors.Black)
    .Content(
        new Label()
            .Text("Welcome")
            .TextColor(light: Colors.Black, dark: Colors.White));
```

Set the colors of the page and of its text together. When the theme changes while a page is open, Android currently keeps the old default color of a page and of a label ([dotnet/maui#37718](https://github.com/dotnet/maui/issues/37718)), so text can become invisible. Give the page a `BackgroundColor` and all its text a `TextColor`, each with a `light` and a `dark` value, or set both in the [styles of your app](../styles.md#applytoderivedtypes). The app template's *Styles.xaml* sets both already.

For a property without such a method, use `AppThemeBinding`. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<ContentPage>` holds property values that several pages share. Your pages are classes that derive from `ContentPage`, so add `ApplyToDerivedTypes(true)`:

```csharp
static class PageStyles
{
    public static Style<ContentPage> Default { get; } = new Style<ContentPage>(
            (Page.PaddingProperty, new Thickness(16)))
        .ApplyToDerivedTypes(true)
        .AddAppThemeBinding(VisualElement.BackgroundColorProperty, Colors.White, Colors.Black);
}
```

To use the style for every page of the app, add it in the constructor of your `App` class:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(PageStyles.Default);
    }

    // Keep the rest of your App class.
}
```

This style replaces a `Page` style that applies to derived types, such as the one in the app template's *Styles.xaml*. To keep its values, see [Style every control of a type](../styles.md#style-every-control-of-a-type).

To use it on one page only, set the `Style` property:

```csharp
class HelpPage : ContentPage
{
    public HelpPage()
    {
        Style = PageStyles.Default;
    }
}
```

On a class that derives from `ContentPage`, `this.Style(PageStyles.Default)` doesn't compile, because the call is ambiguous.

For more, see [Styles](../styles.md).

## Accessibility and UI tests

Screen readers can jump between headings. Mark the title of your content as a heading:

```csharp
new ContentPage()
    .Title("Settings")
    .Content(new Label()
        .Text("Notifications")
        .SemanticHeadingLevel(SemanticHeadingLevel.Level1))
    .AutomationId("SettingsPage");
```

`AutomationId` is the name that UI tests use to find the page. For more, see [Accessibility](../accessibility.md).

## Properties

`ContentPage` declares these properties or gets them from its base types `TemplatedPage` and `Page`. Properties of every visual element, such as `BackgroundColor` and `IsEnabled`, are in the sections above.

| `ContentPage` property | Type | In C# Markup |
| ---------------------- | ---- | ------------ |
| `BackgroundImageSource` | `ImageSource` | `BackgroundImageSource("photo.png")` |
| `Content` | `View` | `Content(new Label())` |
| `ControlTemplate` | `ControlTemplate` | `ControlTemplate(...)`, see [Control template](#control-template) |
| `HideSoftInputOnTapped` | `bool` | `HideSoftInputOnTapped(true)` |
| `IconImageSource` | `ImageSource` | `IconImageSource("heart.png")`, the icon of the page in a tab |
| `MenuBarItems` | `IList<MenuBarItem>` | `MenuBarItems(new MenuBarItem().Text("File"))`, see [Menus](menus.md) |
| `Padding` | `Thickness` | `Padding(24, 16)`, `Paddings(left: 24)` |
| `SafeAreaEdges` | `SafeAreaEdges` | `SafeAreaEdges(SafeAreaEdges.All)` |
| `Title` | `string` | `Title("Profile")` |
| `ToolbarItems` | `IList<ToolbarItem>` | `ToolbarItems(new ToolbarItem().Text("Save"))`, see [Toolbar](toolbar.md) |

A page in a `NavigationPage` or a `TabbedPage` also has methods for the bar and for its tab, see [NavigationPage](navigationpage.md#properties) and [TabbedPage](tabbedpage.md#badges). In a `Shell` app, a page takes the methods that start with `Shell`, see [Shell](shell.md#properties).

## Examples

You can find a `ContentPage` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/SettingsPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [ContentPage in .NET MAUI](/dotnet/maui/user-interface/pages/contentpage)
- [NavigationPage in C# Markup](navigationpage.md)
- [TabbedPage in C# Markup](tabbedpage.md)
- [FlyoutPage in C# Markup](flyoutpage.md)
- [Shell in C# Markup](shell.md)
- [Size, margin and position in C# Markup](../size-and-position.md)
- [VerticalStackLayout in C# Markup](../layouts/verticalstacklayout.md)
