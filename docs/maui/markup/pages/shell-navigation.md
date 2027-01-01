---
title: Shell navigation in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Open pages in a .NET MAUI Shell app with C# Markup, pass parameters to them with routes and query parameters, and change the back button of a page.
ms.date: 01/01/2027
---

# Shell navigation in C# Markup

The following app shows a list of animals. A tap on an animal opens its page, which has no tab bar and gets the name as a parameter:

```csharp
using CommunityToolkit.Maui.Markup;

class ZooShell : Shell
{
    public ZooShell()
    {
        this.Items(new TabBar().Items(new ShellContent()
                .Title("Animals")
                .Route("animals")
                .ContentTemplate<AnimalListPage>()))
            .RegisterRoute<AnimalDetailPage>("animal");
    }
}

class AnimalListPage : ContentPage
{
    public AnimalListPage()
    {
        this.Title("Animals")
            .Content(new VerticalStackLayout()
                .Spacing(12)
                .Padding(24)
                .Children(CreateAnimalButton("Cat"), CreateAnimalButton("Dog")));
    }

    static Button CreateAnimalButton(string name) => new Button()
        .Text(name)
        .OnClicked(() => Shell.Current.GoToAsync($"animal?name={Uri.EscapeDataString(name)}"));
}

class AnimalDetailPage : ContentPage, IQueryAttributable
{
    readonly Label nameLabel = new Label().FontSize(32).Center();

    public AnimalDetailPage()
    {
        this.ShellTabBarIsVisible(false)
            .Content(nameLabel);
    }

    public void ApplyQueryAttributes(IDictionary<string, object> query)
    {
        if (query.TryGetValue("name", out object? value) && value is string name)
        {
            this.Title(name);
            nameLabel.Text(name);
        }
    }
}
```

These methods are part of [Shell in C# Markup](shell.md), which covers tabs, the flyout and colors.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Routes

A route is the name that `GoToAsync` uses to open a page:

- `Route` names a Shell item, such as a `ShellContent`, `Tab`, `FlyoutItem` or `TabBar`. `GoToAsync("//animals")` opens it. Upper and lower case differ, and items with the same parent need different names. `null` throws an `ArgumentNullException`.
- `RegisterRoute<TPage>` names a page that isn't in the `Shell`. `GoToAsync("animal")` opens it on top of the page that shows, and `GoToAsync("..")` goes back.

`Route` on a page, a view, a `MenuItem` or the `Shell` doesn't compile. To name a page that you push yourself, call `Routing.SetRoute(page, "name")`.

The app's services create a page of `RegisterRoute<TPage>`, so its constructor can take registered services. `RegisterRoute` registers the route for the whole app, not for one `Shell`. Registering the same page for the same route again changes nothing. Another page for the same route throws an `ArgumentException`. The method returns a `Shell`, so call the methods of your own class before it.

## Parameters

A page or its view model gets parameters when it implements `IQueryAttributable`, as `AnimalDetailPage` above. It gets them each time the content is selected.

In an address, values are text. Encode them with `Uri.EscapeDataString`, and parse numbers and dates with `CultureInfo.InvariantCulture`.

When `GoToAsync` passes a number in an address to a `[QueryProperty]` of type `double`, .NET MAUI reads it in the culture of the device: `3.5` becomes 35 on a German or Turkish phone. Use `IQueryAttributable` for numbers, or `QueryParameter`, which needs no text.

`QueryParameter` adds a fixed value of any type to a `ShellContent`. It needs no encoding. Here, one page serves two tabs:

```csharp
new TabBar().Items(
    new ShellContent()
        .Title("Cats")
        .Route("cats")
        .QueryParameter("name", "Cat")
        .ContentTemplate<AnimalTabPage>(),
    new ShellContent()
        .Title("Dogs")
        .Route("dogs")
        .QueryParameter("name", "Dog")
        .ContentTemplate<AnimalTabPage>());
```

`AnimalTabPage` stands for a page that implements `IQueryAttributable`, as above.

`QueryString` takes the values as one text, such as `"name=Cat&sort=name"`, and they arrive as text:

```csharp
new ShellContent()
    .QueryString("name=Cat&sort=name")
    .ContentTemplate<AnimalTabPage>();
```

When a query parameter and the query string use the same name, the parameter wins. The last parameter wins when two have the same name. Upper and lower case differ in the names.

To pass a value from your view model, bind a `ShellContentQueryParameter` and add it with `QueryParameters`:

```csharp
new ShellContent()
    .Title("Inbox")
    .ContentTemplate<InboxPage>()
    .BindingContext(new MailViewModel())
    .QueryParameters(new ShellContentQueryParameter()
        .Name("unreadCount")
        .Bind(
            ShellContentQueryParameter.ValueProperty,
            static (MailViewModel vm) => vm.UnreadCount));
```

`InboxPage` and `MailViewModel` stand for your own types. The page gets the parameter again when the value changes. `QueryParameters` ignores a `null` parameter.

## Modal pages

`ShellPresentationMode` opens a page as a modal page, and sets whether that is animated. Set it on the page before `Shell` opens it. The default is `PresentationMode.Animated`:

```csharp
new ContentPage()
    .Title("New message")
    .ShellPresentationMode(PresentationMode.ModalAnimated);
```

.NET MAUI ignores it on a `Shell` and on Shell items.

## Back button

`ShellBackButtonBehavior` changes the back button of the page that shows it, not of the page that it goes back to:

```csharp
using CommunityToolkit.Mvvm.Input;

class EditPage : ContentPage
{
    public EditPage()
    {
        this.Title("Edit")
            .ShellBackButtonBehavior(new BackButtonBehavior()
                .IconOverride("delete.png")
                .AccessibilityLabel("Close")
                .Command(new AsyncRelayCommand(static () => Shell.Current.GoToAsync(".."))));
    }
}
```

`AsyncRelayCommand` is in the `CommunityToolkit.Mvvm` NuGet package. It awaits the `Task` of `GoToAsync`.

| In C# Markup | Sets |
| ------------ | ---- |
| `new BackButtonBehavior().IconOverride("delete.png")` | An icon in place of the arrow. Windows ignores it. |
| `new BackButtonBehavior().TextOverride("Back")` | A text. iOS shows it next to the arrow when the title leaves room. Android shows it in place of the arrow and cuts it off after about four characters. Windows ignores it. |
| `new BackButtonBehavior().AccessibilityLabel("Close")` | What a screen reader says. Set it when you set an icon. |
| `new BackButtonBehavior().IsVisible(false)` | Hides the button |
| `new BackButtonBehavior().IsEnabled(false)` | A tap does nothing. The button looks the same. |

A behavior on the `Shell` applies to every page without its own. A page's behavior replaces the whole one of the `Shell`, also its command.

## Bindings

A `BackButtonBehavior` gets the binding context of its page. `Command`, `CommandParameter`, `IconOverride` and `TextOverride` are one-time by default. Pass `mode: BindingMode.OneWay` to follow changes:

```csharp
new BackButtonBehavior()
    .Bind(
        BackButtonBehavior.TextOverrideProperty,
        static (EditViewModel vm) => vm.BackText,
        mode: BindingMode.OneWay);
```

`EditViewModel` stands for your own view model. For more, see [Bindings](../bindings.md).

## Commands

`BindCommand` runs a command of your view model when the user presses the back button. The command replaces going back, so it has to go back itself:

```csharp
new BackButtonBehavior()
    .BindCommand(static (EditViewModel vm) => vm.CloseCommand);
```

- `Command(command, parameter)` and `CommandParameter` pass a value to it.
- `CanExecute` enables or disables the button. Put the condition there. Currently, a binding on `IsEnabled` has no effect next to a command ([dotnet/maui#42449](https://github.com/dotnet/maui/issues/42449)). `IsEnabled(false)` still disables the button.
- Currently, Android's back button and back gesture don't run the command, and `IsEnabled(false)` doesn't stop them ([dotnet/maui#15813](https://github.com/dotnet/maui/issues/15813)). To ask before leaving a page, also override `OnBackButtonPressed`, or use [`Shell.OnNavigating`](../events.md#events-that-need-an-answer-right-away).

For more, see [Commands](../commands.md).

## Events

`OnNavigating` and `OnNavigated` on the `Shell` run around every change of the page. An async `OnNavigating` handler can stop it, see [Events](../events.md#events-that-need-an-answer-right-away).

## Light and dark theme

The back button and the icons in the navigation bar take `ShellForegroundColor`. For a color per theme, see [Light and dark theme on the Shell page](shell.md#light-and-dark-theme).

## Styles

A `Style<ContentPage>` can give several pages the same presentation mode:

```csharp
static class ModalStyles
{
    public static Style<ContentPage> Modal { get; } = new Style<ContentPage>(
        (Shell.PresentationModeProperty, PresentationMode.ModalAnimated));
}
```

Set `Style = ModalStyles.Modal;` in the constructor of each modal page. For more, see [Styles](../styles.md).

## Disable or hide

`IsEnabled(false)` and `IsVisible(false)` on a `BackButtonBehavior` disable or hide the back button of a page. To hide a tab or a flyout entry, see [Disable or hide](shell.md#disable-or-hide).

## Accessibility and UI tests

`AccessibilityLabel` is what a screen reader says for the back button. Set it whenever you set an icon:

```csharp
new BackButtonBehavior()
    .IconOverride("delete.png")
    .AccessibilityLabel("Close");
```

For more, see [Accessibility](../accessibility.md).

## Properties

| `BackButtonBehavior` property | Type | In C# Markup |
| ----------------------------- | ---- | ------------ |
| `BackButtonBehavior.AccessibilityLabel` | `string` | `new BackButtonBehavior().AccessibilityLabel("Close")` |
| `BackButtonBehavior.Command` | `ICommand` | `Command(...)`, `BindCommand(...)` |
| `BackButtonBehavior.CommandParameter` | `object` | `CommandParameter(...)` |
| `BackButtonBehavior.IconOverride` | `ImageSource` | `new BackButtonBehavior().IconOverride("delete.png")` |
| `BackButtonBehavior.IsEnabled` | `bool` | `new BackButtonBehavior().IsEnabled(false)` |
| `BackButtonBehavior.IsVisible` | `bool` | `new BackButtonBehavior().IsVisible(false)` |
| `BackButtonBehavior.TextOverride` | `string` | `new BackButtonBehavior().TextOverride("Back")` |

| `ShellContentQueryParameter` property | Type | In C# Markup |
| ------------------------------------- | ---- | ------------ |
| `ShellContentQueryParameter.Name` | `string` | `new ShellContentQueryParameter().Name("unreadCount")` |
| `ShellContentQueryParameter.Value` | `object` | `new ShellContentQueryParameter().Value(20)` |

## Examples

You can find routes in action in the [sample app's `Shell`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/AppShell.cs), and a back button on its [article page](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/NewsDetailPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [Shell navigation in .NET MAUI](/dotnet/maui/fundamentals/shell/navigation)
- [Shell in C# Markup](shell.md)
- [NavigationPage in C# Markup](navigationpage.md)
