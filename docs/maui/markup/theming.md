---
title: Light and dark theme in C# Markup - .NET MAUI Community Toolkit
author: bijington
description: Set one value for the light theme and one for the dark theme of your .NET MAUI app with AppThemeBinding in C# Markup, on a control or in a style.
ms.date: 12/25/2026
---

# Light and dark theme in C# Markup

Your app can have one look for the light theme of the device and one for the dark theme. `AppThemeBinding` takes a property, its value for the light theme and its value for the dark theme. The page changes when the theme changes:

```csharp
using CommunityToolkit.Maui.Markup;

class WelcomePage : ContentPage
{
    public WelcomePage()
    {
        Content = new VerticalStackLayout()
            .Spacing(12)
            .Padding(24)
            .Children(
                new Label()
                    .Text("Welcome back")
                    .FontSize(24)
                    .AppThemeBinding(Label.TextColorProperty, Colors.Black, Colors.White),

                new Button()
                    .Text("Continue")
                    .AppThemeBinding(Button.TextColorProperty, Colors.White, Colors.Black)
                    .AppThemeBinding(
                        Button.BackgroundColorProperty, Colors.DarkGreen, Colors.LightGreen))
            .AppThemeBinding(VisualElement.BackgroundColorProperty, Colors.White, Colors.Black);
    }
}
```

![The text Welcome back above a wide dark green button with the white text Continue](../images/markup/theming-welcome.png)

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

When you set a text color, set the background color too. Then the text shows in both themes.

There are two ways to set values for each theme: on a control, or in a style.

## 1. On a specific `BindableObject`

`AppThemeBinding` works on every control, layout and page. It works with every bindable property, not only colors:

```csharp
new Label()
    .AppThemeBinding(Label.TextProperty, "Light Mode", "Dark Mode")
    .AppThemeBinding(Label.TextColorProperty, Colors.Black, Colors.White);
```

For an image, pass the name of a file for each theme:

```csharp
new Image()
    .AppThemeBinding(Image.SourceProperty, "photo.png", "dotnet_bot.png");
```

Give both values the type of the property. For a property of type `Brush`, such as a gradient background, pass two brushes.

When you set the same property twice, the last call wins. For example, `TextColor(Colors.Red)` after `AppThemeBinding` for the text color keeps the text red in both themes.

Some colors currently don't change with the theme, even with `AppThemeBinding`:

- The `Color` of a `FontImageSource` that is the icon of a page or a `ShellContent` ([dotnet/maui#42429](https://github.com/dotnet/maui/issues/42429)). Pass two icons instead, such as `.AppThemeBinding(BaseShellItem.IconProperty, lightIcon, darkIcon)`.
- The colors of a `SearchHandler` ([dotnet/maui#42428](https://github.com/dotnet/maui/issues/42428)). Set them again in a method of your page, and pass the method to [`OnRequestedThemeChanged`](#choose-or-read-the-theme).

## 2. On a `Style`

When several controls share values, put them in a [`Style<T>`](styles.md). `AddAppThemeBinding` adds one value for each theme:

```csharp
static class AppStyle
{
    public static Style<Label> Title { get; } = new Style<Label>(Label.FontSizeProperty, 24.0)
        .AddAppThemeBinding(Label.TextColorProperty, Colors.Black, Colors.White)
        .AddAppThemeBinding(Label.BackgroundColorProperty, Colors.White, Colors.Black);
}
```

```csharp
new Label()
    .Text("Settings")
    .Style(AppStyle.Title);
```

`AddAppThemeBindings` adds several properties in one call. Each entry has the property, the light value and the dark value:

```csharp
new Style<Button>()
    .AddAppThemeBindings(
        (Button.TextColorProperty, Colors.White, Colors.Black),
        (Button.BackgroundColorProperty, Colors.DarkGreen, Colors.LightGreen));
```

A value that you set on the control itself wins over the value of its style.

## AppThemeColorBinding

`AppThemeColorBinding` is like `AppThemeBinding`, but takes only colors:

```csharp
new Label()
    .Text("Settings")
    .AppThemeColorBinding(Label.TextColorProperty, Colors.Black, Colors.White);
```

Use `AppThemeBinding`: it does the same for colors and also works for every other value.

## Choose or read the theme

The `UserAppTheme` method of your `Application` sets one theme, no matter what the device uses. `AppTheme.Unspecified` follows the device again:

```csharp
static class ThemeSettings
{
    public static void UseDarkTheme()
    {
        if (Application.Current is Application app)
        {
            app.UserAppTheme(AppTheme.Dark);
        }
    }
}
```

In your `App` class, write `this.UserAppTheme(AppTheme.Dark)`.

`Application.Current.RequestedTheme` tells you which theme is in use. To run code when it changes, use `Application.Current?.OnRequestedThemeChanged(HandleThemeChanged)`. Pass a method of your page or `App` class, [not a lambda](events.md#remove-a-handler). .NET MAUI doesn't save `UserAppTheme`, so set it each time the app starts. For more, see [System theme changes](/dotnet/maui/user-interface/system-theme-changes).

## Examples

You can find `AppThemeBinding` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/SettingsPage.cs).

## API

You can find the source code for [`AppThemeBinding` and `AppThemeColorBinding`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/BindableObjectExtensions.cs) and for [`AddAppThemeBinding`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/Style.cs) over on the .NET MAUI Community Toolkit GitHub repository.

## See also

- [Styles](styles.md)
- [Resources](resources.md)
- [System theme changes in .NET MAUI](/dotnet/maui/user-interface/system-theme-changes)
