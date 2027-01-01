---
title: Light and dark theme in C# Markup - .NET MAUI Community Toolkit
author: bijington
description: Set a color for the light theme and one for the dark theme of your .NET MAUI app in C# Markup, set any other value per theme with AppThemeBinding, and use themes in styles.
ms.date: 01/01/2027
---

# Light and dark theme in C# Markup

Your app can have one look for the light theme of the device and one for the dark theme. Color methods such as `TextColor` and `BackgroundColor` take a `light` and a `dark` value. The page changes when the theme changes:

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
                    .TextColor(light: Colors.Black, dark: Colors.White),

                new Button()
                    .Text("Continue")
                    .TextColor(light: Colors.White, dark: Colors.Black)
                    .BackgroundColor(light: Colors.DarkGreen, dark: Colors.LightGreen))
            .BackgroundColor(light: Colors.White, dark: Colors.Black);
    }
}
```

![The text Welcome back above a wide dark green button with the white text Continue](../images/markup/theming-welcome.png)

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

When you set a text color, set the background color too. Then the text shows in both themes.

When the theme changes while a page is open, Android currently keeps the old default color of a page and of a label ([dotnet/maui#37718](https://github.com/dotnet/maui/issues/37718)), so text can become invisible. This also happens with XAML. The app template's *Styles.xaml* sets both colors for each theme. If your app doesn't have these styles, set the background color of the page and the text color of all its text together, on the controls or in the [styles of your app](styles.md#applytoderivedtypes).

There are two ways to set values for each theme: on a control, or in a style.

## 1. On a specific `BindableObject`

### Colors for each theme

These methods take a value for the light theme and one for the dark theme:

| Method | Works on |
| ------ | -------- |
| `BackgroundColor` | Every control, layout and page, `Span` |
| `Background` | Every control, layout and page |
| `TextColor` | `Label`, `Span`, `Button`, `Entry`, `Editor`, `SearchBar`, `DatePicker`, `TimePicker`, `Picker`, `RadioButton`, `SwipeItem` |
| `PlaceholderColor` | `Entry`, `Editor`, `SearchBar` |
| `SearchIconColor`, `CancelButtonColor` | `SearchBar` |
| `Color` | `ActivityIndicator`, `BoxView`, `CheckBox`, `FontImageSource`, `GradientStop`, `SolidColorBrush` |
| `BorderColor` | `Button`, `ImageButton`, `RadioButton` |
| `Stroke` | `Border`, shapes |
| `Fill` | `BoxView`, shapes |
| `Brush` | `Shadow` |
| `MinimumTrackColor`, `MaximumTrackColor`, `ThumbColor` | `Slider` |
| `OnColor`, `OffColor`, `ThumbColor` | `Switch` |
| `ProgressColor` | `ProgressBar` |
| `TitleColor` | `Picker` |
| `IndicatorColor`, `SelectedIndicatorColor` | `IndicatorView` |
| `ForegroundColor` | `TitleBar` |
| `BadgeColor`, `BadgeTextColor` | `ToolbarItem`, the items of [`Shell`](pages/shell.md#badges) |
| `FlyoutBackgroundColor`, `FlyoutBackground`, `FlyoutBackdrop` | [`Shell`](pages/shell.md#light-and-dark-theme) |
| `BarBackgroundColor`, `BarBackground`, `BarTextColor` | `NavigationPage`, `TabbedPage` |
| `SelectedTabColor`, `UnselectedTabColor` | `TabbedPage` |
| `NavigationPageIconColor` | A page in a `NavigationPage` |
| `TabbedPageBadgeColor`, `TabbedPageBadgeTextColor` | A page that is a tab of a `TabbedPage` |

`Background`, `BarBackground`, `FlyoutBackground`, `FlyoutBackdrop`, `Stroke`, `Fill` and `Brush` take two brushes, such as gradients, or two colors. The other methods take two colors:

```csharp
new Entry()
    .Placeholder("Email address")
    .PlaceholderColor(light: Colors.DimGray, dark: Colors.LightGray)
    .TextColor(light: Colors.Black, dark: Colors.White)
    .BackgroundColor(light: Colors.White, dark: Colors.Black);
```

- Write the names `light` and `dark`, because two colors don't say which is which.
- When your app doesn't know the theme of the device, the light value applies.
- Give both themes a color. With `null`, the property is `null` in that theme, and some controls then keep the color of the other theme, such as the text color of a `DatePicker` on Android and iOS.
- When you set the same property twice, the last call wins. For example, `TextColor(Colors.Red)` after `TextColor` with two colors keeps the text red in both themes.

The methods that start with `Shell`, such as `ShellBackgroundColor`, take one color. Use [`AppThemeBinding`](pages/shell.md#light-and-dark-theme) for them.

Your own controls get these methods for their `Color` and `Brush` properties with [`[GenerateMarkupExtensions]`](generate-markup-extensions.md).

A [`SearchHandler`](controls/searchhandler.md#light-and-dark-theme) has no methods with two colors, because .NET MAUI currently doesn't update its colors when the theme changes ([dotnet/maui#42428](https://github.com/dotnet/maui/issues/42428)). Set them again when [the theme changes](#choose-or-read-the-theme).

### Any other value

`AppThemeBinding` takes a property, its value for the light theme and its value for the dark theme. It works on every control, layout and page, and with every bindable property:

```csharp
new Label()
    .AppThemeBinding(Label.TextProperty, "Light Mode", "Dark Mode")
    .AppThemeBinding(Label.TextDecorationsProperty, TextDecorations.None, TextDecorations.Underline);
```

For an image, pass the name of a file for each theme:

```csharp
new Image()
    .AppThemeBinding(Image.SourceProperty, "photo.png", "dotnet_bot.png");
```

Give both values the type of the property.

The `Color` of a `FontImageSource` that is the icon of a page or a `ShellContent` currently doesn't change with the theme, even with `AppThemeBinding` ([dotnet/maui#42429](https://github.com/dotnet/maui/issues/42429)). Pass two icons instead, such as `.AppThemeBinding(BaseShellItem.IconProperty, lightIcon, darkIcon)`.

### Colors from the resources

To take the colors from the resources of your app, such as the colors in the app template's *Colors.xaml*, use [`StaticResource`](resources.md#read-a-resource-once):

```csharp
using static CommunityToolkit.Maui.Markup.MarkupValues;

new Label()
    .Text("Today")
    .TextColor(
        light: StaticResource<Color>("Gray900"),
        dark: StaticResource<Color>("Gray100"))
    .BackgroundColor(light: Colors.White, dark: Colors.Black);
```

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

`AppThemeColorBinding` is obsolete. Use the [color methods with two values](#colors-for-each-theme), or `AppThemeBinding`. See [MCTM101](obsoletions.md#MCTM101).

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

You can find `TextColor` with a `light` and a `dark` value in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/SettingsPage.cs).

## API

You can find the source code for [`AppThemeBinding`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/BindableObjectExtensions.cs), for the [source generator](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup.SourceGenerators) that creates the color methods, and for [`AddAppThemeBinding`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/Style.cs) over on the .NET MAUI Community Toolkit GitHub repository.

## See also

- [Styles](styles.md)
- [Resources](resources.md)
- [System theme changes in .NET MAUI](/dotnet/maui/user-interface/system-theme-changes)
