---
title: Button in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Create a .NET MAUI Button in C# Markup, bind it to a view model, run a command or an event handler when it's clicked, and set its look, size and position.
ms.date: 12/25/2026
---

# Button in C# Markup

The following page shows a **Save** button that runs a command of its view model:

```csharp
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

class SavePage : ContentPage
{
    public SavePage(SaveViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new Button()
            .Text("Save", Colors.White)
            .FontSize(18)
            .Bold()
            .CornerRadius(8)
            .BackgroundColor(Colors.DarkGreen)
            .Padding(24, 12)
            .Center()
            .BindCommand(static (SaveViewModel vm) => vm.SaveCommand);
    }
}

class SaveViewModel
{
    public ICommand SaveCommand { get; } = new Command(static () => Console.WriteLine("Saved"));
}
```

![A dark green button with rounded corners and the bold white text Save](../../images/markup/button-save.png)

Each method returns the [`Button`](xref:Microsoft.Maui.Controls.Button), so you can chain them. Properties without a method go in the braces after `new Button`. [Properties](#properties) lists the button's own properties.

[!INCLUDE [How to add C# Markup to your app](../../includes/markup-setup.md)]

## Bindings

`Bind` connects a property of the button to a property of the view model. The button changes when the view model raises `PropertyChanged`:

```csharp
new Button()
    .Bind(Button.TextProperty, static (DocumentViewModel vm) => vm.SaveButtonText);
```

In this sample and the next ones, `DocumentViewModel` stands for your own view model. It must be the button's binding context: set it as the `BindingContext` of the page, as in the first sample.

The lambda must name a property, such as `vm.IsBusy` or `vm.Document.Name`. Logic, such as `!vm.IsBusy`, compiles but throws an `InvalidOperationException`. To change the value, add `convert`:

```csharp
new Button()
    .Text("Submit")
    .Bind(
        Button.IsEnabledProperty,
        static (DocumentViewModel vm) => vm.IsBusy,
        convert: static (bool isBusy) => !isBusy);
```

`static` is optional. It stops the lambda from using variables around it by mistake.

For more, such as binding to several properties at once, see [Bindings](../bindings.md).

## Commands

`BindCommand` runs a command of the view model when the button is clicked:

```csharp
new Button()
    .Text("Save")
    .BindCommand(static (DocumentViewModel vm) => vm.SaveCommand);
```

To pass a parameter to the command, add `parameterGetter`:

```csharp
new Button()
    .Text("Delete")
    .BindCommand(
        static (DocumentViewModel vm) => vm.DeleteCommand,
        parameterGetter: static (DocumentViewModel vm) => vm.SelectedDocument);
```

For a parameter that never changes, set `CommandParameter`:

```csharp
new Button()
    .Text("Export as PDF")
    .CommandParameter("pdf")
    .BindCommand(static (DocumentViewModel vm) => vm.ExportCommand);
```

### A command that you already have

`Command` sets a command that you already hold, for example from the view model that the page gets in its constructor. Add a second value to pass a parameter:

```csharp
class DraftPage : ContentPage
{
    public DraftPage(DocumentViewModel viewModel)
    {
        Content = new Button()
            .Text("Export the draft")
            .Command(viewModel.ExportCommand, "draft");
    }
}
```

`Command(command, parameter)` sets the parameter first, so `CanExecute` never gets `null` in its place. `Command` takes an `ICommand`, not a lambda. To run a lambda, use [`OnClicked`](#events).

Use `BindCommand` when the command comes from the binding context, or can change.

### Run a command from a list

In a list, the binding context of a button is the item of its row. To run a command of the page's view model, pass the view model as `source`:

```csharp
class DocumentsPage : ContentPage
{
    public DocumentsPage(DocumentsViewModel viewModel)
    {
        Title = "Documents";

        Content = new CollectionView()
            .ItemsSource(viewModel.Documents)
            .ItemTemplate(new DataTemplate(() => new Button()
                .Bind(
                    Button.TextProperty,
                    static (Document document) => document.Name,
                    stringFormat: "Delete {0}")
                .BindCommand(
                    static (DocumentsViewModel vm) => vm.DeleteCommand,
                    source: viewModel,
                    parameterGetter: static (Document document) => document.Name)));
    }
}
```

To pass the item itself as the parameter, see [Pass the whole item](../commands.md#pass-the-whole-item).

For more, see [Commands](../commands.md).

## Events

`Button` has the events `Clicked`, `Pressed` and `Released`. `OnClicked`, `OnPressed` and `OnReleased` add a handler and return the button. The handler can be async, or return a `Task` as here:

```csharp
class ClosePage : ContentPage
{
    public ClosePage()
    {
        Content = new Button()
            .Text("Close")
            .OnClicked(() => Navigation.PopAsync());
    }
}
```

`Pressed` is raised when the finger or the mouse button goes down, and `Released` when it goes up.

For more, see [Events](../events.md).

## Text and fonts

```csharp
new Button()
    .Text("Sign in", Colors.White)
    .Font(family: "OpenSansSemibold", size: 18)
    .BackgroundColor(Colors.DarkGreen);
```

| In C# Markup | Sets |
| ------------ | ---- |
| `Text("Save")` | The text |
| `Text("Save", Colors.White)` | The text and its color |
| `TextColor(Colors.White)` | The color of the text |
| `FontSize(18)` | The font size |
| `Bold()`, `Italic()` | Bold or italic text. The last one wins. For both, use `Font(bold: true, italic: true)`. |
| `Font(family, size, bold, italic)` | Several font properties at once. Each parameter is optional. |
| `FontFamily("OpenSansSemibold")` | The font |
| `FontAttributes(FontAttributes.Bold)` | Bold, italic, both or neither (`FontAttributes.None`). It replaces what `Bold`, `Italic` or `Font` set before. |
| `FontAutoScalingEnabled(false)` | Keeps the font size when the user changes the text size of the device. The default is `true`. |
| `CharacterSpacing(1.5)` | The space between the characters |
| `Uppercase()`, `Lowercase()` | Shows the text in capital or small letters |
| `LineBreakMode(LineBreakMode.WordWrap)` | Wraps long text. By default, the text doesn't wrap. |

`Uppercase` and `Lowercase` ignore the app's language, so a Turkish i becomes I, not İ. For Turkish casing, change the string in your code.

`family` is a font name that your app registers with `ConfigureFonts` in *MauiProgram.cs*. On iOS and Mac Catalyst, bold and italic have no effect on such a font, and the app template's *Styles.xaml* sets one. For more, see [Bold](../text-and-fonts.md#bold).

A `Button` has no text alignment, so `TextCenter` doesn't apply to it. `Center` moves the whole button, not its text.

## Icon

Put the image in the *Resources/Images* folder of your project. For an SVG file, use the `.png` extension in your code. Set the image with `ImageSource`, and its place next to the text with `ContentLayout`:

```csharp
using static Microsoft.Maui.Controls.Button.ButtonContentLayout;

new Button()
    .Text("Download")
    .ImageSource("download.png")
    .ContentLayout(ImagePosition.Left, 8);
```

`ImagePosition` is `Left`, `Top`, `Right` or `Bottom`. The number is the space between the icon and the text, 10 if you leave it out. The `using static` line lets you write `ImagePosition.Left` without `Button.ButtonContentLayout` in front. `ContentLayout` also takes a `Button.ButtonContentLayout` that you already have, and throws an `ArgumentNullException` for `null`. Choose an icon color that shows in both the light and the dark theme.

`Source` also sets the image of a `Button`, but `ImageSource` names the property that it sets. For a button that shows only an image, use an [`ImageButton`](imagebutton.md).

An icon can also come from an icon font. `FontFamily` is a font that your app registers with `ConfigureFonts` in *MauiProgram.cs*:

```csharp
new Button()
    .Text("Download", Colors.White)
    .BackgroundColor(Colors.DarkGreen)
    .ImageSource(new FontImageSource
    {
        FontFamily = "MaterialIcons",
        Glyph = "\uf090",
        Color = Colors.White,
        Size = 20
    });
```

## Border and corners

`BorderColor` and `BorderWidth` draw a border, and `CornerRadius` rounds all four corners. Set both the color and the width of a border, because the defaults differ per platform. In an app from the template, a color alone draws no border, because its *Styles.xaml* sets `BorderWidth` to 0:

```csharp
new Button()
    .Text("Cancel", Colors.Gray)
    .BackgroundColor(Colors.Transparent)
    .BorderColor(Colors.Gray)
    .BorderWidth(2)
    .CornerRadius(8);
```

`Shadow(Colors.Gray, offsetY: 4)` adds a shadow. For more, see [Shadow](../appearance.md#shadow).

## Colors

`BackgroundColor` sets one color. `Background` takes a brush, for example a gradient:

```csharp
new Button()
    .Text("Upgrade", Colors.White)
    .CornerRadius(8)
    .Background(new LinearGradientBrush(
        [new GradientStop(Colors.Purple, 0), new GradientStop(Colors.DeepPink, 1)],
        new Point(0, 0),
        new Point(1, 0)));
```

`Opacity(0.5)` makes the whole button half transparent. For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new Button()
    .Text("OK", Colors.White)
    .BackgroundColor(Colors.DarkGreen)
    .Size(120, 44)
    .Margin(16, 8);
```

[!INCLUDE [Methods for the size, margin and padding](../../includes/markup-size-margin-padding.md)]

## Position

A button fills the space that its layout gives it, unless you position it:

```csharp
new Button()
    .Text("Next")
    .End()
    .Bottom();
```

[!INCLUDE [Methods for the position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new Button()
    .Text("Next")
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`TextColor` and `BackgroundColor` take a `light` and a `dark` value. The button changes when the theme changes:

```csharp
new Button()
    .Text("Save")
    .TextColor(light: Colors.White, dark: Colors.Black)
    .BackgroundColor(light: Colors.DarkGreen, dark: Colors.LightGreen);
```

For a property without such a method, use `AppThemeBinding`. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<Button>` holds property values that several buttons share:

```csharp
static class ButtonStyles
{
    public static Style<Button> Primary { get; } = new Style<Button>(
            (Button.FontSizeProperty, 18.0),
            (Button.CornerRadiusProperty, 8))
        .AddAppThemeBinding(Button.TextColorProperty, Colors.White, Colors.Black)
        .AddAppThemeBinding(Button.BackgroundColorProperty, Colors.DarkGreen, Colors.LightGreen);
}
```

```csharp
new Button()
    .Text("Save")
    .Style(ButtonStyles.Primary);
```

Give each value the type of its property. `CornerRadius` is an `int`, so `8.0` is ignored without an error.

To use the style for every button of the app, add it in the constructor of your `App` class, after `InitializeComponent()`. It replaces the whole `Button` style in the app template's *Styles.xaml*, including the disabled look:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(ButtonStyles.Primary);
    }

    // Keep the rest of your App class.
}
```

To keep its values, see [Style every control of a type](../styles.md#style-every-control-of-a-type).

### Change the look while pressed

A trigger sets a property while `IsPressed` is `true`:

```csharp
new Button()
    .Text("Save")
    .Style(new Style<Button>()
        .Add(new Trigger(typeof(Button))
        {
            Property = Button.IsPressedProperty,
            Value = true,
            Setters = { new Setter { Property = Button.ScaleProperty, Value = 0.9 } }
        }));
```

A second `Style` call replaces the first one. To use both on one button, add the trigger to the shared style.

For more, see [Styles](../styles.md).

## Disable or hide

A button is disabled when the `CanExecute` of its command returns `false`. When that result changes, call `ChangeCanExecute` on the `Command`: `((Command)SaveCommand).ChangeCanExecute()`.

Without a command, bind `IsEnabled`:

```csharp
new Button()
    .Text("Submit")
    .Bind(Button.IsEnabledProperty, static (DocumentViewModel vm) => vm.IsValid);
```

For a value that doesn't change, use `IsEnabled(false)`. `IsVisible(false)` hides the button.

In the app template's *Styles.xaml*, a disabled button is gray, also when you set your own colors. If you replace that style, use [visual states](../styles.md#visual-states) to give a disabled button its own look.

## Accessibility and UI tests

Screen readers read the text of the button. When the text isn't enough, add a description and a hint:

```csharp
new Button()
    .Text("X")
    .SemanticDescription("Close")
    .SemanticHint("Closes the message without sending it")
    .AutomationId("CloseButton");
```

`ToolTipText` adds a tooltip. It shows when the pointer rests on the button, and on Android when the user touches and holds it. iPhones and iPads don't show it:

```csharp
new Button()
    .Text("Sync")
    .ToolTipText("Copies your files to the cloud");
```

`AutomationId` is the name that UI tests use to find the button. For more, see [Accessibility](../accessibility.md).

## Properties

`Button` itself declares these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `Button` property | Type | In C# Markup |
| ----------------- | ---- | ------------ |
| `BorderColor` | `Color` | `BorderColor(Colors.Gray)` |
| `BorderWidth` | `double` | `BorderWidth(2)` |
| `CharacterSpacing` | `double` | `CharacterSpacing(1)` |
| `Command` | `ICommand` | `BindCommand(...)`, or `Command(saveCommand)` |
| `CommandParameter` | `object` | `BindCommand(..., parameterGetter: ...)`, or `CommandParameter("pdf")` |
| `ContentLayout` | `ButtonContentLayout` | `ContentLayout(ImagePosition.Left, 8)`, see [Icon](#icon) |
| `CornerRadius` | `int` | `CornerRadius(8)` |
| `FontAttributes` | `FontAttributes` | `Bold()`, `Italic()`, `Font(bold: true, italic: true)` or `FontAttributes(FontAttributes.Bold)` |
| `FontAutoScalingEnabled` | `bool` | `FontAutoScalingEnabled(false)` |
| `FontFamily` | `string` | `FontFamily("OpenSansSemibold")`, or `Font(family: "OpenSansSemibold")` |
| `FontSize` | `double` | `FontSize(18)` |
| `ImageSource` | `ImageSource` | `ImageSource("save.png")` |
| `IsPressed` | `bool` | Read-only: `true` while the button is pressed |
| `LineBreakMode` | `LineBreakMode` | `LineBreakMode(LineBreakMode.WordWrap)` |
| `Padding` | `Thickness` | `Padding(24, 12)`, `Paddings(left: 24)` |
| `Text` | `string` | `Text("Save")` |
| `TextColor` | `Color` | `TextColor(Colors.White)`, `TextColor(light: Colors.White, dark: Colors.Black)` |
| `TextTransform` | `TextTransform` | `Uppercase()`, `Lowercase()`, `TextTransform(TextTransform.None)` |

## Examples

You can find a `Button` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/ButtonsPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [Button in .NET MAUI](/dotnet/maui/user-interface/controls/button)
- [ImageButton in C# Markup](imagebutton.md)
