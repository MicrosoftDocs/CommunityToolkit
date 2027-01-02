---
title: Editor in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Create a .NET MAUI Editor in C# Markup for text with several lines, bind it to a view model, limit and size it, and set its look and position.
ms.date: 01/01/2027
---

# Editor in C# Markup

The following page shows an `Editor` where the user writes feedback, and a button that sends it:

```csharp
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

class FeedbackPage : ContentPage
{
    public FeedbackPage(FeedbackViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout()
            .Spacing(12)
            .Padding(24)
            .Children(
                new Label().Text("Your feedback").FontSize(18).Bold(),

                new Editor()
                    .Placeholder("What can we do better?", Colors.DimGray)
                    .MaxLength(500)
                    .TextColor(Colors.Black)
                    .BackgroundColor(Colors.LightYellow)
                    .Height(160)
                    .BindTwoWay(
                        Editor.TextProperty,
                        static (FeedbackViewModel vm) => vm.Feedback),

                new Button()
                    .Text("Send", Colors.White)
                    .BackgroundColor(Colors.DarkGreen)
                    .BindCommand(static (FeedbackViewModel vm) => vm.SendCommand));
    }
}

class FeedbackViewModel
{
    public string Feedback { get; set; } = "I love the new dark theme.";
    public ICommand SendCommand { get; } = new Command(static () => Console.WriteLine("Sent"));
}
```

![The bold heading Your feedback above a light yellow multi-line editor with the text I love the new dark theme, and a dark green Send button](../../images/markup/editor-feedback.png)

Each method returns the [`Editor`](xref:Microsoft.Maui.Controls.Editor), so you can chain them. Properties without a method go in the braces after `new Editor`. [Properties](#properties) lists the editor's properties.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Placeholder

The placeholder is the hint that shows while the editor is empty. `Placeholder` sets the text, and optionally its color:

```csharp
new Editor()
    .Placeholder("Add a note", Colors.Gray);
```

`PlaceholderColor` sets only the color.

## Lines and height

The return key starts a new line. Give the editor a height with `Height`, or let it grow with the text with `AutoSize`:

```csharp
new Editor()
    .Placeholder("Add a note")
    .AutoSize(EditorAutoSizeOption.TextChanges);
```

`AutoSize` has no effect when you set the height.

## Keyboard and input

These methods set how the editor takes input:

| In C# Markup | What it does |
| ------------ | ------------ |
| `Keyboard(Keyboard.Chat)` | Chooses the on-screen keyboard |
| `MaxLength(500)` | Limits the number of characters. A longer text from the view model is cut too, and `BindTwoWay` writes the cut text to the view model. |
| `IsReadOnly(true)` | Shows the text but doesn't let the user change it |
| `IsSpellCheckEnabled(false)` | Turns off spell check |
| `IsTextPredictionEnabled(false)` | Turns off suggestions and auto-correction |

`Keyboard.Plain`, and a keyboard from `Keyboard.Create`, also decide spell check and suggestions. Choose them with the keyboard's flags, not with `IsSpellCheckEnabled` and `IsTextPredictionEnabled`.

## Bindings

`BindTwoWay` connects `Text` to a property of the view model. The editor shows the value, and the user's change goes back to the view model:

```csharp
new Editor()
    .BindTwoWay(Editor.TextProperty, static (NoteViewModel vm) => vm.Note);
```

The editor changes when the view model raises `PropertyChanged`. To run code on each change, such as counting the characters, put it in the setter of your view model property.

In this sample and the next ones, `NoteViewModel` stands for your own view model. It must be the editor's binding context: set it as the `BindingContext` of the page, as in the first sample.

The lambda must name a property, such as `vm.Note` or `vm.Order.Note`. Logic, such as `vm.Note.Trim()`, is a [build error](../diagnostics.md#mctm008). To change the value, add `convert` and `convertBack`.

To only show the value, use `Bind` with `mode: BindingMode.OneWay`. To do more with the user's change than save it, give `Bind` [a second lambda](../bindings.md#bind-with-a-second-lambda).

For more, see [Bindings](../bindings.md).

## Commands

`BindCommand` runs a command of your view model when the user finishes editing, which is when the editor loses focus. It binds `ReturnCommand`. The return key only starts a new line. Use the command to save what the user wrote:

```csharp
new Editor()
    .BindCommand(static (NoteViewModel vm) => vm.SaveCommand);
```

On iOS, a tap on the **Done** button above the keyboard currently runs the command twice ([dotnet/maui#42430](https://github.com/dotnet/maui/issues/42430)). Write the command so that a second run does no harm.

To pass a value of the view model to the command, add `parameterGetter`, which binds `ReturnCommandParameter`. For a parameter that never changes, use `ReturnCommandParameter`. While the command can't run, the editor stays enabled, and leaving it doesn't run the command.

When you already have the command, set it with `ReturnCommand`. A second value is the parameter. In this sample, `viewModel` is your `NoteViewModel`:

```csharp
new Editor()
    .ReturnCommand(viewModel.SaveCommand, "note");
```

To run a lambda or a method instead, use [`OnCompleted`](#events).

For more, see [Commands](../commands.md).

## Events

`Editor` has the events `TextChanged` and `Completed`. `TextChanged` is raised on every change of the text, also when your code changes it. `Completed` is raised when the editor loses focus. On iOS, the **Done** button above the keyboard currently raises it twice ([dotnet/maui#42430](https://github.com/dotnet/maui/issues/42430)). `OnTextChanged` and `OnCompleted` add a handler and return the editor:

```csharp
class NotePage : ContentPage
{
    public NotePage()
    {
        Title = "New note";

        Content = new Editor()
            .Placeholder("Add a note")
            .OnTextChanged(e => Title = $"{e.NewTextValue?.Length ?? 0} characters");
    }
}
```

For more, see [Events](../events.md).

## Text and fonts

```csharp
new Editor()
    .Font(family: "OpenSansRegular", size: 16)
    .Text("Call Ana on Monday.");
```

| In C# Markup | Sets |
| ------------ | ---- |
| `Text("Call Ana")` | The text |
| `Text("Call Ana", Colors.Black)` | The text and its color |
| `TextColor(Colors.Black)` | The color of the text |
| `FontSize(16)` | The font size |
| `Bold()`, `Italic()` | Bold or italic text. The last one wins. For both, use `Font(bold: true, italic: true)`. |
| `Font(family, size, bold, italic)` | Several font properties at once. Each parameter is optional. |
| `FontFamily("OpenSansSemibold")` | The font |
| `FontAttributes(FontAttributes.Bold)` | Bold, italic, both or neither (`FontAttributes.None`). It replaces what `Bold`, `Italic` or `Font` set before. |
| `FontAutoScalingEnabled(false)` | Keeps the font size when the user changes the text size of the device. The default is `true`. |
| `Uppercase()`, `Lowercase()` | Changes the text to capital or small letters |
| `TextTransform(TextTransform.None)` | Shows the text as written |
| `CharacterSpacing(1)` | Adds space between the characters |

`Uppercase`, `Lowercase` and `TextTransform` can change the text itself: a view model with a two-way binding can get the changed text, also for a value that it only loaded. Platforms differ here. On Windows, a value that the view model already has when the `Editor` appears stays as it is in the view model.

To save text in capital or small letters, change the string in the view model. Do the same for Turkish casing: the three methods ignore the app's language, so a Turkish i becomes I, not İ.

`family` is a font name that your app registers with `ConfigureFonts` in *MauiProgram.cs*. On iOS and Mac Catalyst, bold and italic have no effect on such a font, and the app template's *Styles.xaml* sets one. For more, see [Bold](../text-and-fonts.md#bold).

### Text alignment

The text of an editor starts at the top. These methods place it elsewhere inside the editor:

```csharp
new Editor()
    .Placeholder("Add a note")
    .Height(120)
    .TextCenter();
```

| In C# Markup | Places the text |
| ------------ | --------------- |
| `TextStart()`, `TextCenterHorizontal()`, `TextEnd()`, `TextJustify()` | Horizontally |
| `TextTop()`, `TextCenterVertical()`, `TextBottom()` | Vertically |
| `TextCenter()` | In the middle, in both directions |

To choose the alignment in your code, pass a value: `HorizontalTextAlignment(TextAlignment.End)` or `VerticalTextAlignment(TextAlignment.Center)`.

`TextCenter` moves the text, and `Center` moves the whole editor. For left and right, see [Text and fonts](../text-and-fonts.md#text-alignment).

## Colors

Set the text color and the background color together, so that the text is readable in the light and the dark theme:

```csharp
new Editor()
    .Placeholder("Add a note", Colors.DimGray)
    .TextColor(Colors.Black)
    .BackgroundColor(Colors.LightYellow);
```

`Editor` has no properties for a border or rounded corners. For your own border, put the editor in a [`Border`](border.md). For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new Editor()
    .Placeholder("Add a note")
    .Size(300, 120)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

## Position

An editor fills the space that its layout gives it, unless you position it:

```csharp
new Editor()
    .Placeholder("Add a note")
    .Size(300, 120)
    .CenterHorizontal();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new Editor()
    .Placeholder("Add a note")
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

An editor without colors of its own follows the theme. To choose the colors, pass a `light` and a `dark` value to `TextColor`, `PlaceholderColor` and `BackgroundColor`:

```csharp
new Editor()
    .Placeholder("Add a note")
    .PlaceholderColor(light: Colors.DimGray, dark: Colors.LightGray)
    .TextColor(light: Colors.Black, dark: Colors.White)
    .BackgroundColor(light: Colors.LightYellow, dark: Colors.Black);
```

For a property without such a method, use `AppThemeBinding`. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<Editor>` holds property values that several editors share:

```csharp
static class EditorStyles
{
    public static Style<Editor> Note { get; } = new Style<Editor>(
            (Editor.FontSizeProperty, 16.0),
            (Editor.AutoSizeProperty, EditorAutoSizeOption.TextChanges))
        .AddAppThemeBinding(Editor.TextColorProperty, Colors.Black, Colors.White)
        .AddAppThemeBinding(Editor.BackgroundColorProperty, Colors.LightYellow, Colors.Black);
}
```

```csharp
new Editor()
    .Placeholder("Add a note")
    .Style(EditorStyles.Note);
```

Give each value the type of its property.

To use the style for every editor of the app, add it in the constructor of your `App` class, after `InitializeComponent()`. It replaces the whole `Editor` style in the app template's *Styles.xaml*, including the disabled look:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(EditorStyles.Note);
    }

    // Keep the rest of your App class.
}
```

To keep its values, see [Style every control of a type](../styles.md#style-every-control-of-a-type).

A second `Style` call replaces the first one. For more, see [Styles](../styles.md).

## Disable or hide

Bind `IsEnabled` to turn the editor on and off:

```csharp
new Editor()
    .Bind(Editor.IsEnabledProperty, static (NoteViewModel vm) => vm.CanEdit);
```

For a value that doesn't change, use `IsEnabled(false)`. `IsVisible(false)` hides the editor. To stop changes without graying out the text, use `IsReadOnly(true)` instead of disabling the editor.

## Accessibility and UI tests

Give each editor a placeholder that says what to write. Don't set `SemanticDescription` on an `Editor`: on Android it stops TalkBack actions from working. `SemanticHint` and `Placeholder` share one value on Android, so don't give them different texts.

`AutomationId` is the name that UI tests use to find the editor:

```csharp
new Editor()
    .Placeholder("Add a note")
    .AutomationId("NoteEditor");
```

For more, see [Accessibility](../accessibility.md).

## Properties

`Editor` has these properties, its own and those of `InputView`. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `Editor` property | Type | In C# Markup |
| ----------------- | ---- | ------------ |
| `AutoSize` | `EditorAutoSizeOption` | `AutoSize(EditorAutoSizeOption.TextChanges)` |
| `CharacterSpacing` | `double` | `CharacterSpacing(1)` |
| `CursorPosition` | `int` | `CursorPosition(3)` |
| `FontAttributes` | `FontAttributes` | `Bold()`, `Italic()`, `Font(bold: true, italic: true)` or `FontAttributes(FontAttributes.Bold)` |
| `FontAutoScalingEnabled` | `bool` | `FontAutoScalingEnabled(false)` |
| `FontFamily` | `string` | `FontFamily("OpenSansSemibold")`, or `Font(family: "OpenSansSemibold")` |
| `FontSize` | `double` | `FontSize(16)` |
| `HorizontalTextAlignment` | `TextAlignment` | `TextStart()`, `TextCenterHorizontal()`, `TextEnd()`, `TextJustify()`, `HorizontalTextAlignment(TextAlignment.End)` |
| `IsReadOnly` | `bool` | `IsReadOnly(true)` |
| `IsSpellCheckEnabled` | `bool` | `IsSpellCheckEnabled(false)` |
| `IsTextPredictionEnabled` | `bool` | `IsTextPredictionEnabled(false)` |
| `Keyboard` | `Keyboard` | `Keyboard(Keyboard.Chat)` |
| `MaxLength` | `int` | `MaxLength(500)` |
| `Placeholder` | `string` | `Placeholder("Add a note")` |
| `PlaceholderColor` | `Color` | `PlaceholderColor(Colors.Gray)`, `PlaceholderColor(light: Colors.Gray, dark: Colors.LightGray)` |
| `ReturnCommand` | `ICommand` | `BindCommand(...)`, or `ReturnCommand(saveCommand)` |
| `ReturnCommandParameter` | `object` | `BindCommand(..., parameterGetter: ...)`, or `ReturnCommandParameter("note")` |
| `SelectionLength` | `int` | `CursorPosition(0).SelectionLength(4)` |
| `Text` | `string` | `Text("Call Ana")` |
| `TextColor` | `Color` | `TextColor(Colors.Black)`, `TextColor(light: Colors.Black, dark: Colors.White)` |
| `TextTransform` | `TextTransform` | `Uppercase()`, `Lowercase()`, `TextTransform(TextTransform.None)` |
| `VerticalTextAlignment` | `TextAlignment` | `TextTop()`, `TextCenterVertical()`, `TextBottom()`, `VerticalTextAlignment(TextAlignment.Center)` |

## Examples

You can find an `Editor` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/InputsPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [Editor in .NET MAUI](/dotnet/maui/user-interface/controls/editor)
- [Entry in C# Markup](entry.md)
- [SearchBar in C# Markup](searchbar.md)
