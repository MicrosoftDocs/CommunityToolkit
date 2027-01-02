---
title: Entry in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Create a .NET MAUI Entry in C# Markup, set its placeholder and keyboard, bind its text to a view model, run a command from the return key, and style it.
ms.date: 01/01/2027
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
                new Entry()
                    .Placeholder("Email")
                    .Keyboard(Keyboard.Email)
                    .IsSpellCheckEnabled(false)
                    .IsTextPredictionEnabled(false)
                    .ReturnType(ReturnType.Next)
                    .BindTwoWay(Entry.TextProperty, static (LoginViewModel vm) => vm.Email),

                new Entry()
                    .Placeholder("Password")
                    .IsPassword(true)
                    .ReturnType(ReturnType.Go)
                    .BindTwoWay(Entry.TextProperty, static (LoginViewModel vm) => vm.Password)
                    .BindCommand(static (LoginViewModel vm) => vm.SignInCommand));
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

Each method returns the [`Entry`](xref:Microsoft.Maui.Controls.Entry), so you can chain them. Properties without a method go in the braces after `new Entry`. [Properties](#properties) lists the entry's properties.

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

`Placeholder` and `PlaceholderColor` also work on `Editor`, `SearchBar` and [`SearchHandler`](searchhandler.md).

## Keyboard and input

`Keyboard` chooses the on-screen keyboard that fits the input:

```csharp
new Entry()
    .Placeholder("Phone number")
    .Keyboard(Keyboard.Telephone);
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

`Keyboard.Plain`, and a keyboard from `Keyboard.Create`, also decide spell check and suggestions. Choose them with the keyboard's flags, not with `IsSpellCheckEnabled` and `IsTextPredictionEnabled`:

```csharp
new Entry()
    .Keyboard(Keyboard.Create(KeyboardFlags.CapitalizeSentence | KeyboardFlags.Spellcheck));
```

These methods set how the entry takes input:

| In C# Markup | What it does |
| ------------ | ------------ |
| `IsPassword(true)` | Hides the characters |
| `MaxLength(20)` | Limits the number of characters. A longer text from the view model is cut too, and `BindTwoWay` writes the cut text to the view model. |
| `IsReadOnly(true)` | Shows the text but doesn't let the user change it |
| `ReturnType(ReturnType.Next)` | Changes the return key to **Next**, which moves to the next field |
| `ReturnType(ReturnType.Done)` | Changes the return key to **Done**. Other values are `Go`, `Search` and `Send`. |
| `ClearButtonVisibility(ClearButtonVisibility.WhileEditing)` | Shows a button that clears the text |
| `IsSpellCheckEnabled(false)` | Turns off spell check |
| `IsTextPredictionEnabled(false)` | Turns off suggestions and auto-correction |

For a user name or an email address, turn off spell check and suggestions. Call both methods, also with `Keyboard.Email`: with only spell check off, iOS may still correct an email address.

```csharp
new Entry()
    .Placeholder("User name")
    .IsSpellCheckEnabled(false)
    .IsTextPredictionEnabled(false)
    .MaxLength(20);
```

## Bindings

`BindTwoWay` connects `Text` to a property of the view model. The entry shows the value, and the user's change goes back to the view model:

```csharp
new Entry()
    .BindTwoWay(Entry.TextProperty, static (ProfileViewModel vm) => vm.Name);
```

The entry changes when the view model raises `PropertyChanged`. To run code on each change, put it in the setter of your view model property.

In this sample and the next ones, `ProfileViewModel` stands for your own view model. It must be the entry's binding context: set it as the `BindingContext` of the page, as in the first sample.

The lambda must name a property, such as `vm.Name` or `vm.User.Name`. Logic, such as `vm.Name.Trim()`, is a [build error](../diagnostics.md#mctm008). To change the value, add `convert` and `convertBack`. This entry edits a number that can be empty:

```csharp
new Entry()
    .Placeholder("Age")
    .Keyboard(Keyboard.Numeric)
    .BindTwoWay(
        Entry.TextProperty,
        static (ProfileViewModel vm) => vm.Age,
        convert: static (int? age) => age?.ToString() ?? "",
        convertBack: static (string? text) => int.TryParse(text, out var age) ? age : null);
```

`static` is optional. It stops the lambda from using variables around it by mistake.

To only show the value, use `Bind` with `mode: BindingMode.OneWay`. To do more with the user's change than save it, give `Bind` a second lambda:

```csharp
new Entry()
    .Bind(
        Entry.TextProperty,
        static (ProfileViewModel vm) => vm.Name,
        static (ProfileViewModel vm, string? name) =>
        {
            vm.Name = name ?? "";
            vm.HasUnsavedChanges = true;
        });
```

For more, such as binding to several properties at once, see [Bindings](../bindings.md).

## Commands

`BindCommand` runs a command of your view model when the user presses the return key. It binds `ReturnCommand`:

```csharp
new Entry()
    .Placeholder("Name")
    .BindCommand(static (ProfileViewModel vm) => vm.SaveCommand);
```

To pass a value of the view model to the command, add `parameterGetter`, which binds `ReturnCommandParameter`:

```csharp
new Entry()
    .BindCommand(
        static (ProfileViewModel vm) => vm.CheckNameCommand,
        parameterGetter: static (ProfileViewModel vm) => vm.UserId);
```

To pass the text of the entry itself, read it with [`parameterSource: Relative.Self`](../relative-bindings.md#the-control-itself). For a parameter that never changes, use `ReturnCommandParameter`. While the command can't run, the entry stays enabled, and the return key doesn't run it.

When you already have the command, for example from the view model that the page gets in its constructor, set it with `ReturnCommand`. A second value is the parameter. In this sample, `viewModel` is your `ProfileViewModel`:

```csharp
new Entry()
    .ReturnCommand(viewModel.SaveCommand, "name");
```

To run a lambda or a method instead, use [`OnCompleted`](#events).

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
| `FontFamily("OpenSansSemibold")` | The font |
| `FontAttributes(FontAttributes.Bold)` | Bold, italic, both or neither (`FontAttributes.None`). It replaces what `Bold`, `Italic` or `Font` set before. |
| `FontAutoScalingEnabled(false)` | Keeps the font size when the user changes the text size of the device. The default is `true`. |
| `Uppercase()`, `Lowercase()` | Changes the text to capital or small letters |
| `TextTransform(TextTransform.None)` | Shows the text as written |
| `CharacterSpacing(2)` | Adds space between the characters |

`Uppercase`, `Lowercase` and `TextTransform` can change the text itself: a view model with a two-way binding can get the changed text, also for a value that it only loaded. Platforms differ here. On Windows, a value that the view model already has when the `Entry` appears stays as it is in the view model.

To save text in capital or small letters, change the string in the view model. Do the same for Turkish casing: the three methods ignore the app's language, so a Turkish i becomes I, not İ.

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

To choose the alignment in your code, pass a value: `HorizontalTextAlignment(TextAlignment.End)` or `VerticalTextAlignment(TextAlignment.Center)`.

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

For a value that doesn't change, use `IsEnabled(false)`. `IsVisible(false)` hides the entry. To stop changes without graying out the text, use `IsReadOnly(true)` instead of disabling the entry.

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
| `CharacterSpacing` | `double` | `CharacterSpacing(2)` |
| `ClearButtonVisibility` | `ClearButtonVisibility` | `ClearButtonVisibility(ClearButtonVisibility.WhileEditing)` |
| `CursorPosition` | `int` | `CursorPosition(3)` |
| `FontAttributes` | `FontAttributes` | `Bold()`, `Italic()`, `Font(bold: true, italic: true)` or `FontAttributes(FontAttributes.Bold)` |
| `FontAutoScalingEnabled` | `bool` | `FontAutoScalingEnabled(false)` |
| `FontFamily` | `string` | `FontFamily("OpenSansSemibold")`, or `Font(family: "OpenSansSemibold")` |
| `FontSize` | `double` | `FontSize(18)` |
| `HorizontalTextAlignment` | `TextAlignment` | `TextStart()`, `TextCenterHorizontal()`, `TextEnd()`, `HorizontalTextAlignment(TextAlignment.End)` |
| `IsPassword` | `bool` | `IsPassword(true)` |
| `IsReadOnly` | `bool` | `IsReadOnly(true)` |
| `IsSpellCheckEnabled` | `bool` | `IsSpellCheckEnabled(false)` |
| `IsTextPredictionEnabled` | `bool` | `IsTextPredictionEnabled(false)` |
| `Keyboard` | `Keyboard` | `Keyboard(Keyboard.Email)` |
| `MaxLength` | `int` | `MaxLength(20)` |
| `Placeholder` | `string` | `Placeholder("Email")` |
| `PlaceholderColor` | `Color` | `PlaceholderColor(Colors.Gray)`, `PlaceholderColor(light: Colors.Gray, dark: Colors.LightGray)` |
| `ReturnCommand` | `ICommand` | `BindCommand(...)`, or `ReturnCommand(saveCommand)` |
| `ReturnCommandParameter` | `object` | `BindCommand(..., parameterGetter: ...)`, or `ReturnCommandParameter("name")` |
| `ReturnType` | `ReturnType` | `ReturnType(ReturnType.Done)` |
| `SelectionLength` | `int` | `CursorPosition(0).SelectionLength(4)` |
| `Text` | `string` | `Text("Ana Silva")` |
| `TextColor` | `Color` | `TextColor(Colors.Black)`, `TextColor(light: Colors.Black, dark: Colors.White)` |
| `TextTransform` | `TextTransform` | `Uppercase()`, `Lowercase()`, `TextTransform(TextTransform.None)` |
| `VerticalTextAlignment` | `TextAlignment` | `TextTop()`, `TextCenterVertical()`, `TextBottom()`, `VerticalTextAlignment(TextAlignment.Center)` |

## Examples

You can find an `Entry` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/InputsPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [Entry in .NET MAUI](/dotnet/maui/user-interface/controls/entry)
- [Editor in C# Markup](editor.md)
- [SearchBar in C# Markup](searchbar.md)
