---
title: Entry in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Create a .NET MAUI Entry in C# Markup, set its placeholder and keyboard, bind its text to a view model, run a command from the return key, and style it.
ms.date: 12/25/2026
---

# Entry in C# Markup

The following page shows a sign-in form with an `Entry` for the email address and one for the password:

```csharp
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

class LoginPage : ContentPage
{
    public LoginPage(LoginViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout()
            .Spacing(12)
            .Padding(24)
            .Children(
                new Entry { Keyboard = Keyboard.Email, ReturnType = ReturnType.Next }
                    .Placeholder("Email")
                    .Bind(
                        Entry.TextProperty,
                        static (LoginViewModel vm) => vm.Email,
                        static (LoginViewModel vm, string? email) => vm.Email = email ?? ""),

                new Entry { IsPassword = true, ReturnType = ReturnType.Go }
                    .Placeholder("Password")
                    .Bind(
                        Entry.TextProperty,
                        static (LoginViewModel vm) => vm.Password,
                        static (LoginViewModel vm, string? password) =>
                            vm.Password = password ?? "")
                    .Bind(
                        Entry.ReturnCommandProperty,
                        static (LoginViewModel vm) => vm.SignInCommand));
    }
}

class LoginViewModel
{
    public string Email { get; set; } = "ana@contoso.com";
    public string Password { get; set; } = "";
    public ICommand SignInCommand { get; } = new Command(static () => Console.WriteLine("Sign in"));
}
```

![A sign-in form with an email entry that reads ana@contoso.com above an empty password entry with the placeholder Password](../../images/markup/entry-login.png)

Each method returns the [`Entry`](xref:Microsoft.Maui.Controls.Entry), so you can chain them. Properties without a method, such as `Keyboard`, go in the braces after `new Entry`. [Properties](#properties) lists both kinds.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Placeholder

The placeholder is the hint that shows while the entry is empty. `Placeholder` sets the text, and optionally its color:

```csharp
new Entry()
    .Placeholder("Search by name", Colors.Gray);
```

### PlaceholderColor

`PlaceholderColor` sets only the color:

```csharp
new Entry()
    .Placeholder("Search by name")
    .PlaceholderColor(Colors.Gray);
```

`Placeholder` and `PlaceholderColor` also work on `Editor`, `SearchBar` and `SearchHandler`.

## Keyboard and input

Set `Keyboard` to show the on-screen keyboard that fits the input:

```csharp
new Entry { Keyboard = Keyboard.Telephone }
    .Placeholder("Phone number");
```

| `Keyboard` value | Use it for |
| ---------------- | ---------- |
| `Keyboard.Default` | Any text |
| `Keyboard.Email` | Email addresses |
| `Keyboard.Numeric` | Numbers |
| `Keyboard.Telephone` | Phone numbers |
| `Keyboard.Url` | Web addresses |
| `Keyboard.Text` | General text |
| `Keyboard.Plain` | Text without capitals, suggestions or spell check |
| `Keyboard.Chat` | Messages with emoji |
| `Keyboard.Date`, `Keyboard.Time` | Dates and times that the user types |
| `Keyboard.Password` | Passwords. To hide the characters, set `IsPassword` too. |

A keyboard doesn't stop the user from typing or pasting other characters. Check the value in your view model.

Set these properties in the braces:

| In C# Markup | What it does |
| ------------ | ------------ |
| `new Entry { IsPassword = true }` | Hides the characters |
| `new Entry { MaxLength = 20 }` | Limits the number of characters. A longer text from the view model is cut too, and the second lambda of `Bind` writes the cut text to the view model. |
| `new Entry { IsReadOnly = true }` | Shows the text but doesn't let the user change it |
| `new Entry { ReturnType = ReturnType.Next }` | Changes the return key to **Next**, which moves to the next field |
| `new Entry { ReturnType = ReturnType.Done }` | Changes the return key to **Done**. Other values are `Go`, `Search` and `Send`. |
| `new Entry { ClearButtonVisibility = ClearButtonVisibility.WhileEditing }` | Shows a button that clears the text |
| `new Entry { IsSpellCheckEnabled = false }` | Turns off spell check |
| `new Entry { IsTextPredictionEnabled = false }` | Turns off suggestions and auto-correction |

For a user name, turn off spell check and suggestions:

```csharp
new Entry { IsSpellCheckEnabled = false, IsTextPredictionEnabled = false, MaxLength = 20 }
    .Placeholder("User name");
```

## Bindings

`Bind` connects `Text` to a property of the view model. An entry is for input, so pass a second lambda that writes the user's change back:

```csharp
new Entry()
    .Bind(
        Entry.TextProperty,
        static (ProfileViewModel vm) => vm.Name,
        static (ProfileViewModel vm, string? name) => vm.Name = name ?? "");
```

Without the second lambda, the user's change doesn't reach the view model. The entry changes when the view model raises `PropertyChanged`. To run code on each change, put it in the setter of your view model property.

In this sample and the next ones, `ProfileViewModel` stands for your own view model. It must be the entry's binding context: set it as the `BindingContext` of the page, as in the first sample.

The first lambda must name a property, such as `vm.Name` or `vm.User.Name`. Logic, such as `vm.Name.Trim()`, compiles but throws an `InvalidOperationException`. To change the value, add `convert`, and `convertBack` for the way back. Without `convertBack`, the user's change doesn't reach the view model. This entry edits a number that can be empty:

```csharp
new Entry { Keyboard = Keyboard.Numeric }
    .Placeholder("Age")
    .Bind(
        Entry.TextProperty,
        static (ProfileViewModel vm) => vm.Age,
        static (ProfileViewModel vm, int? age) => vm.Age = age,
        convert: static (int? age) => age?.ToString() ?? "",
        convertBack: static (string? text) => int.TryParse(text, out var age) ? age : null);
```

`static` is optional. It stops the lambda from using variables around it by mistake.

For more, such as binding to several properties at once, see [Bindings](../bindings.md).

## Commands

`ReturnCommand` runs when the user presses the return key. Bind it to a command of the view model:

```csharp
new Entry()
    .Placeholder("Name")
    .Bind(Entry.ReturnCommandProperty, static (ProfileViewModel vm) => vm.SaveCommand);
```

Don't use `BindCommand` on an `Entry`: it compiles, but throws an `ArgumentException`.

To pass a parameter to the command, bind or set `ReturnCommandParameter`:

```csharp
new Entry()
    .Bind(Entry.ReturnCommandProperty, static (ProfileViewModel vm) => vm.CheckNameCommand)
    .Bind(Entry.ReturnCommandParameterProperty, static (ProfileViewModel vm) => vm.UserId);
```

For more, see [Commands](../commands.md).

## Events

`Entry` has the events `TextChanged` and `Completed`. `Completed` is raised when the user presses the return key. `TextChanged` is raised on every change of the text, also when your code changes it. `OnTextChanged` and `OnCompleted` add a handler and return the entry:

```csharp
class NamePage : ContentPage
{
    public NamePage()
    {
        Content = new Entry()
            .Placeholder("Name")
            .OnTextChanged(e => Title = e.NewTextValue);
    }
}
```

`OnFocused` and `OnUnfocused` tell you when the cursor enters and leaves the entry. To put the cursor in an entry from code, keep the entry in a field with [`Assign`](../assign-and-invoke.md#assign) and call its `Focus` method.

For more, see [Events](../events.md).

## Text and fonts

```csharp
new Entry()
    .Font(family: "OpenSansSemibold", size: 18)
    .Text("Ana Silva");
```

| In C# Markup | Sets |
| ------------ | ---- |
| `Text("Ana Silva")` | The text |
| `Text("Ana Silva", Colors.Black)` | The text and its color |
| `TextColor(Colors.Black)` | The color of the text |
| `FontSize(18)` | The font size |
| `Bold()`, `Italic()` | Bold or italic text. The last one wins. For both, use `Font(bold: true, italic: true)`. |
| `Font(family, size, bold, italic)` | Several font properties at once. Each parameter is optional. |
| `new Entry { TextTransform = TextTransform.Uppercase }` | Changes the text to capital letters |
| `new Entry { CharacterSpacing = 2 }` | Adds space between the characters |

`family` is a font name that your app registers with `ConfigureFonts` in *MauiProgram.cs*. On iOS and Mac Catalyst, bold and italic have no effect on such a font, and the app template's *Styles.xaml* sets one. For more, see [Bold](../text-and-fonts.md#bold).

### Text alignment

These methods place the text inside the entry:

```csharp
new Entry()
    .Placeholder("Code")
    .TextCenter();
```

| In C# Markup | Places the text |
| ------------ | --------------- |
| `TextStart()`, `TextCenterHorizontal()`, `TextEnd()` | Horizontally |
| `TextTop()`, `TextCenterVertical()`, `TextBottom()` | Vertically |
| `TextCenter()` | In the middle, in both directions |

`TextCenter` moves the text, and `Center` moves the whole entry. For left and right, see [Text and fonts](../text-and-fonts.md#text-alignment).

## Colors

Set the text color and the background color together, so that the text is readable in the light and the dark theme:

```csharp
new Entry()
    .Placeholder("Email", Colors.DimGray)
    .TextColor(Colors.Black)
    .BackgroundColor(Colors.WhiteSmoke);
```

`Entry` has no properties for a border or rounded corners. For your own border, put the entry in a [`Border`](border.md). For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new Entry()
    .Placeholder("ZIP code")
    .Width(120)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

## Position

An entry fills the space that its layout gives it, unless you position it:

```csharp
new Entry()
    .Placeholder("Code")
    .Width(120)
    .CenterHorizontal();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new Entry()
    .Placeholder("City")
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

An entry without colors of its own follows the theme. To choose the colors, pass a `light` and a `dark` value to `TextColor`, `PlaceholderColor` and `BackgroundColor`:

```csharp
new Entry()
    .Placeholder("Email")
    .PlaceholderColor(light: Colors.DimGray, dark: Colors.LightGray)
    .TextColor(light: Colors.Black, dark: Colors.White)
    .BackgroundColor(light: Colors.WhiteSmoke, dark: Colors.Black);
```

For a property without such a method, use `AppThemeBinding`. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<Entry>` holds property values that several entries share:

```csharp
static class EntryStyles
{
    public static Style<Entry> Form { get; } = new Style<Entry>(
            (Entry.FontSizeProperty, 18.0),
            (Entry.ClearButtonVisibilityProperty, ClearButtonVisibility.WhileEditing))
        .AddAppThemeBinding(Entry.TextColorProperty, Colors.Black, Colors.White)
        .AddAppThemeBinding(Entry.BackgroundColorProperty, Colors.WhiteSmoke, Colors.Black);
}
```

```csharp
new Entry()
    .Placeholder("Name")
    .Style(EntryStyles.Form);
```

Give each value the type of its property.

To use the style for every entry of the app, add it in the constructor of your `App` class, after `InitializeComponent()`. It replaces the whole `Entry` style in the app template's *Styles.xaml*, including the disabled look:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(EntryStyles.Form);
    }

    // Keep the rest of your App class.
}
```

To keep its values, see [Style every control of a type](../styles.md#style-every-control-of-a-type).

A second `Style` call replaces the first one. For more, see [Styles](../styles.md).

## Disable or hide

Bind `IsEnabled` to turn the entry on and off:

```csharp
new Entry()
    .Bind(Entry.IsEnabledProperty, static (ProfileViewModel vm) => vm.CanEdit);
```

For a value that doesn't change, use `IsEnabled(false)`. `IsVisible(false)` hides the entry. To stop changes without graying out the text, set `IsReadOnly` to `true` instead of disabling the entry.

## Accessibility and UI tests

Give each entry a placeholder that says what to type. Don't set `SemanticDescription` on an `Entry`: on Android it stops TalkBack actions from working. `SemanticHint` and `Placeholder` share one value on Android, so don't give them different texts.

`AutomationId` is the name that UI tests use to find the entry:

```csharp
new Entry()
    .Placeholder("Email")
    .AutomationId("EmailEntry");
```

For more, see [Accessibility](../accessibility.md).

## Properties

`Entry` has these properties, its own and those of `InputView`. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `Entry` property | Type | In C# Markup |
| ---------------- | ---- | ------------ |
| `CharacterSpacing` | `double` | `new Entry { CharacterSpacing = 2 }` |
| `ClearButtonVisibility` | `ClearButtonVisibility` | `new Entry { ClearButtonVisibility = ClearButtonVisibility.WhileEditing }` |
| `CursorPosition` | `int` | `new Entry { CursorPosition = 3 }` |
| `FontAttributes` | `FontAttributes` | `Bold()`, `Italic()`, or `Font(bold: true, italic: true)` |
| `FontAutoScalingEnabled` | `bool` | `new Entry { FontAutoScalingEnabled = false }` |
| `FontFamily` | `string` | `Font(family: "OpenSansSemibold")` |
| `FontSize` | `double` | `FontSize(18)` |
| `HorizontalTextAlignment` | `TextAlignment` | `TextStart()`, `TextCenterHorizontal()`, `TextEnd()` |
| `IsPassword` | `bool` | `new Entry { IsPassword = true }` |
| `IsReadOnly` | `bool` | `new Entry { IsReadOnly = true }` |
| `IsSpellCheckEnabled` | `bool` | `new Entry { IsSpellCheckEnabled = false }` |
| `IsTextPredictionEnabled` | `bool` | `new Entry { IsTextPredictionEnabled = false }` |
| `Keyboard` | `Keyboard` | `new Entry { Keyboard = Keyboard.Email }` |
| `MaxLength` | `int` | `new Entry { MaxLength = 20 }` |
| `Placeholder` | `string` | `Placeholder("Email")` |
| `PlaceholderColor` | `Color` | `PlaceholderColor(Colors.Gray)`, `PlaceholderColor(light: Colors.Gray, dark: Colors.LightGray)` |
| `ReturnCommand` | `ICommand` | `Bind(...)`, or `new Entry { ReturnCommand = saveCommand }` |
| `ReturnCommandParameter` | `object` | `Bind(...)`, or `new Entry { ReturnCommandParameter = "name" }` |
| `ReturnType` | `ReturnType` | `new Entry { ReturnType = ReturnType.Done }` |
| `SelectionLength` | `int` | `new Entry { SelectionLength = 4 }` |
| `Text` | `string` | `Text("Ana Silva")` |
| `TextColor` | `Color` | `TextColor(Colors.Black)`, `TextColor(light: Colors.Black, dark: Colors.White)` |
| `TextTransform` | `TextTransform` | `new Entry { TextTransform = TextTransform.Uppercase }` |
| `VerticalTextAlignment` | `TextAlignment` | `TextTop()`, `TextCenterVertical()`, `TextBottom()` |

## Examples

You can find an `Entry` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/SettingsPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [Entry in .NET MAUI](/dotnet/maui/user-interface/controls/entry)
- [Editor in C# Markup](editor.md)
- [SearchBar in C# Markup](searchbar.md)
