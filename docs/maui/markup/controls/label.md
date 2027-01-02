---
title: Label in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Show text with a .NET MAUI Label in C# Markup, format parts of it with spans, wrap or shorten long text, add links, bind it to a view model, and make it tappable.
ms.date: 12/25/2026
---

# Label in C# Markup

The following page shows a news story with labels for the title, the author, the text and a link:

```csharp
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

class StoryPage : ContentPage
{
    public StoryPage(ArticleViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout()
            .Spacing(12)
            .Padding(24)
            .Children(
                new Label()
                    .Bind(Label.TextProperty, static (ArticleViewModel vm) => vm.Title)
                    .Font(size: 22, bold: true),

                new Label().FormattedText(
                    new Span().Text("By "),
                    new Span().Text("Ana Silva").Bold()),

                new Label()
                    .LineBreakMode(LineBreakMode.TailTruncation)
                    .MaxLines(2)
                    .Bind(Label.TextProperty, static (ArticleViewModel vm) => vm.Summary),

                new Label()
                    .Text("Read the full story")
                    .Underline()
                    .TextColor(light: Colors.Blue, dark: Colors.LightSkyBlue)
                    .BindTapGesture(static (ArticleViewModel vm) => vm.OpenCommand));
    }
}

class ArticleViewModel
{
    public string Title { get; } = "A new library opens downtown";
    public string Summary { get; } = "The city opened its new library on Saturday. It has " +
        "three floors, a quiet reading room, a garden on the roof and space for 200 visitors.";
    public ICommand OpenCommand { get; } = new Command(static () => Console.WriteLine("Open"));
}
```

![A news story with a large bold title, the line By Ana Silva with the name in bold, two lines of text that end in an ellipsis, and an underlined blue link](../../images/markup/label-story.png)

Each method returns the [`Label`](xref:Microsoft.Maui.Controls.Label), so you can chain them. [Properties](#properties) lists the method for each property of a label.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Long text

A label wraps long text onto more lines. To show only some of them, call `MaxLines`, and call `LineBreakMode` to say how the text ends:

```csharp
new Label()
    .Text("The city opened its new library on Saturday. It has three floors and a garden.")
    .LineBreakMode(LineBreakMode.TailTruncation)
    .MaxLines(1);
```

| `LineBreakMode` value | Long text |
| --------------------- | --------- |
| `WordWrap` | Wraps between words. This is the default. |
| `CharacterWrap` | Wraps between any two characters |
| `NoWrap` | Stays on one line and is cut off |
| `TailTruncation` | Ends with an ellipsis |
| `HeadTruncation` | Starts with an ellipsis |
| `MiddleTruncation` | Has an ellipsis in the middle |

Without `MaxLines`, `TailTruncation` shows one line. `HeadTruncation` and `MiddleTruncation` always show one line on Android and iOS, and on Windows their ellipsis is at the end.

Use `LineHeight` to change the space between lines, such as `LineHeight(1.5)`, and `\n` in a string to start a new line.

## FormattedText

Use `FormattedText` to give parts of the text their own font and color. Each part is a `Span`:

```csharp
new Label().FormattedText(
    new Span().Text("Total: "),
    new Span().Text("$42.00").Bold().FontSize(20));
```

A `Span` has methods for its text, colors, font and text settings:

```csharp
new Label().FormattedText(
    new Span().Text("$59.00").Strikethrough(),
    new Span().Text(" $42.00", Colors.OrangeRed).Bold(),
    new Span().Text(" New").TextColor(Colors.Black).BackgroundColor(Colors.Yellow));
```

A span uses the font and text settings of its label only for the ones that you don't set on the span. `FontFamily(null)`, `FontAttributes(FontAttributes.None)` and `TextDecorations(TextDecorations.None)` count as set, and replace what the label says. `TextColor(null)` doesn't: the span then has the text color of the label. `Underline` and `Strikethrough` add to the span's own value, not to the label's: on a label with a strikethrough, a span with `Underline()` shows only the underline.

`FormattedText` replaces all spans that the label had, and clears `Text`. `AddSpans` adds spans after the ones that are there. To add a part only sometimes, pass a list, with brackets on both sides:

```csharp
bool isMember = true;

new Label()
    .FormattedText(new Span().Text("Total: $42.00"))
    .AddSpans(isMember ? [new Span().Text(" Member price").Italic()] : []);
```

On a label without spans, the first span that `AddSpans` adds clears `Text`. A call without a span to add changes nothing. When the label already has a `FormattedString`, `AddSpans` changes that object, also when other labels or your view model use it.

`Spans` adds spans to a `FormattedString` that you create yourself. Give it to a label with [`Set`](../assign-and-invoke.md#set-a-property-that-has-no-method):

```csharp
FormattedString greeting = new FormattedString().Spans(
    new Span().Text("Hello, "),
    new Span().Text("World").Bold());

new Label().Set(Label.FormattedTextProperty, greeting);
```

A span can bind to the view model too:

```csharp
new Label().FormattedText(
    new Span().Text("By "),
    new Span().Bold().Bind(Span.TextProperty, static (StoryViewModel vm) => vm.Author));
```

A `Span` has a `Style` method for a `Style<Span>`:

```csharp
Style<Span> warningStyle = new((Span.TextColorProperty, Colors.OrangeRed));

new Label().FormattedText(
    new Span().Text("Low stock").Style(warningStyle));
```

A style for a `Label` on a `Span` is a build error, see [`MCTM017`](../diagnostics.md#mctm017).

To make one part of the text tappable, add `BindTapGesture` to its span:

```csharp
new Label().FormattedText(
    new Span().Text("Read the "),
    new Span()
        .Text("full story")
        .Underline()
        .BindTapGesture(static (StoryViewModel vm) => vm.OpenCommand));
```

A span supports only tap gestures.

Don't set `Padding` on a label with a tappable span. With `Padding`, taps on the text currently miss the span on iOS ([dotnet/maui#42422](https://github.com/dotnet/maui/issues/42422)). Use `Margin` instead.

## Links

`Hyperlink` turns a label or a span into a link. It underlines the text, and a tap opens the URL in the device's default app for it, such as the browser. The text color stays as it is, so set a color that shows that the text is a link:

```csharp
new Label()
    .Text("Privacy policy")
    .TextColor(Colors.DodgerBlue)
    .Hyperlink(new Uri("https://example.com/privacy"));
```

On a `Label`, the whole label is the link. To link part of a sentence, call `Hyperlink` on a `Span`:

```csharp
new Label().FormattedText(
    new Span().Text("By continuing you accept the "),
    new Span()
        .Text("terms of service", Colors.DodgerBlue)
        .Hyperlink(new Uri("https://example.com/terms")),
    new Span().Text("."));
```

- Calling `Hyperlink` again changes the URL. Passing `null` throws an `ArgumentNullException`.
- You don't need to change *AndroidManifest.xml* or *Info.plist*.
- When the URL can't be opened, the tap does nothing, the app doesn't crash, and `System.Diagnostics.Trace` gets a message with the URL without its query and fragment.
- The URL can't be bound. For a URL from your view model, such as in a `DataTemplate`, or to react when a link can't open, use `Underline()` with [`BindTapGesture`](#commands).
- A screen reader doesn't get a linked span as a link of its own. Put an important link in its own `Label`.
- Give a label with a linked span a `Margin`, not a `Padding`. On iOS and Mac Catalyst, `Padding` currently moves the tap area of the span away from its text ([dotnet/maui#42422](https://github.com/dotnet/maui/issues/42422)).
- On iOS and Mac Catalyst, a label with spans currently doesn't show its own underline ([dotnet/maui#42423](https://github.com/dotnet/maui/issues/42423)), so link its spans, not the label.

## HTML

A label can also show simple HTML. Which tags work depends on the platform. Set the text color too. On iOS and Mac Catalyst, HTML text without a text color is black, also in the dark theme:

```csharp
new Label()
    .Text("The <b>new</b> library is <i>open</i>.")
    .TextType(TextType.Html)
    .TextColor(light: Colors.Black, dark: Colors.White);
```

## Bindings

`Bind` connects `Text` to a property of the view model. The label changes when the view model raises `PropertyChanged`:

```csharp
new Label()
    .Bind(Label.TextProperty, static (StoryViewModel vm) => vm.Title);
```

In this sample and the next ones, `StoryViewModel` stands for your own view model. It must be the label's binding context: set it as the `BindingContext` of the page, as in the first sample.

To put a value into a sentence, or to format a number or a date, add `stringFormat`:

```csharp
new Label()
    .Bind(
        Label.TextProperty,
        static (StoryViewModel vm) => vm.Comments,
        stringFormat: "{0} comments");
```

The lambda must name a property, such as `vm.Title` or `vm.Article.Title`. Logic, such as `vm.Title.ToUpper()`, compiles but throws an `InvalidOperationException`. To change the value, add `convert`:

```csharp
new Label()
    .Bind(
        Label.TextProperty,
        static (StoryViewModel vm) => vm.IsRead,
        convert: static (bool isRead) => isRead ? "Read" : "New");
```

`static` is optional. It stops the lambda from using variables around it by mistake.

For more, such as binding to several properties at once, see [Bindings](../bindings.md).

## Commands

A label doesn't react to taps by itself. `BindTapGesture` runs a command of the view model when the user taps it:

```csharp
new Label()
    .Text("Read more")
    .BindTapGesture(static (StoryViewModel vm) => vm.OpenCommand);
```

To run your own code without a command, use `TapGesture`:

```csharp
new Label()
    .Text("Show details")
    .TapGesture(static () => Console.WriteLine("Tapped"));
```

To open a web address, use [`Hyperlink`](#links).

In a list, the binding context of a label is the item of its row. To run a command of the page's view model, pass the view model as `source`: `BindTapGesture(static (StoryViewModel vm) => vm.OpenCommand, source: viewModel)`.

Don't use `BindCommand` on a `Label`: it compiles, but throws an `ArgumentException`.

For more, see [Gestures](../gestures.md) and [Commands](../commands.md).

## Text and fonts

```csharp
new Label()
    .Text("Welcome", Colors.White)
    .Font(family: "OpenSansSemibold", size: 24)
    .BackgroundColor(Colors.DarkGreen);
```

| In C# Markup | Sets |
| ------------ | ---- |
| `Text("Welcome")` | The text |
| `Text("Welcome", Colors.White)` | The text and its color |
| `TextColor(Colors.White)` | The color of the text |
| `FontSize(24)` | The font size |
| `FontFamily("OpenSansSemibold")` | The font family |
| `Bold()`, `Italic()` | Bold or italic text. The last one wins. For both, use `Font(bold: true, italic: true)`. |
| `FontAttributes(FontAttributes.None)` | Replaces bold and italic at once |
| `Font(family, size, bold, italic)` | Several font properties at once. Each parameter is optional. |
| `FontAutoScalingEnabled(false)` | Stops the font size from following the text size of the device settings |
| `Underline()`, `Strikethrough()` | Adds a line under or through the text. Each keeps the other. |
| `TextDecorations(TextDecorations.None)` | Replaces both lines at once |
| `Uppercase()`, `Lowercase()` | Shows the text in capital or small letters |
| `TextTransform(TextTransform.None)` | Shows the text as written |
| `CharacterSpacing(1)` | Adds space between the characters |
| `LineHeight(1.2)` | Changes the space between lines |

`family` is a font name that your app registers with `ConfigureFonts` in *MauiProgram.cs*. On iOS and Mac Catalyst, bold and italic have no effect on such a font, and the app template's *Styles.xaml* sets one. For more, see [Bold](../text-and-fonts.md#bold).

`Uppercase` and `Lowercase` don't change `Label.Text`. They ignore the app's language, so a Turkish i becomes I, not İ. For Turkish casing, change the string in your code.

When a label has spans:

- On iOS and Mac Catalyst, it currently doesn't show its own `TextDecorations` ([dotnet/maui#42423](https://github.com/dotnet/maui/issues/42423)), so call `Underline` or `Strikethrough` on each span.
- On Android, it ignores its own `LineHeight`, so set `LineHeight` on each span. A span's `LineHeight` has no effect on Windows.

### Text alignment

These methods place the text inside the label. You see the effect when the label is larger than its text:

```csharp
new Label()
    .Text("No messages")
    .Height(200)
    .TextCenter();
```

| In C# Markup | Places the text |
| ------------ | --------------- |
| `TextStart()`, `TextCenterHorizontal()`, `TextEnd()`, `TextJustify()` | Horizontally |
| `TextTop()`, `TextCenterVertical()`, `TextBottom()` | Vertically |
| `TextCenter()` | In the middle, in both directions |

To choose the alignment in your code, pass a value: `HorizontalTextAlignment(TextAlignment.End)` or `VerticalTextAlignment(TextAlignment.Center)`.

`TextCenter` moves the text, and `Center` moves the whole label. For left and right, see [Text and fonts](../text-and-fonts.md#text-alignment).

## Colors

Set the text color and the background color together, so that the text is readable in the light and the dark theme:

```csharp
new Label()
    .Text("Sale", Colors.White)
    .BackgroundColor(Colors.DarkRed)
    .Padding(8, 4);
```

For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new Label()
    .Text("Order summary")
    .Width(200)
    .Margin(16, 8)
    .Padding(8, 4);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin-padding.md)]

## Position

A label fills the space that its layout gives it, unless you position it:

```csharp
new Label()
    .Text("Version 1.0")
    .End()
    .Bottom();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new Label()
    .Text("Total")
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

A label without colors of its own follows the theme. In an app without the styles of the app template's *Styles.xaml*, Android currently keeps the old text color when the theme changes while the page is open ([dotnet/maui#37718](https://github.com/dotnet/maui/issues/37718)). To choose the colors, pass a `light` and a `dark` value to `TextColor`:

```csharp
new Label()
    .Text("Welcome")
    .TextColor(light: Colors.DarkGreen, dark: Colors.LightGreen);
```

Set the text color of your labels and the background color of the page together, so that the text shows in both themes. See [Light and dark theme on a page](../pages/contentpage.md#light-and-dark-theme).

For a property without such a method, use `AppThemeBinding`. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<Label>` holds property values that several labels share:

```csharp
static class LabelStyles
{
    public static Style<Label> Heading { get; } = new Style<Label>(
            (Label.FontSizeProperty, 22.0),
            (Label.FontAttributesProperty, FontAttributes.Bold))
        .AddAppThemeBinding(Label.TextColorProperty, Colors.Black, Colors.White);

    public static Style<Label> Body { get; } = new Style<Label>(
            (Label.FontSizeProperty, 16.0),
            (Label.LineHeightProperty, 1.2))
        .AddAppThemeBinding(Label.TextColorProperty, Colors.Black, Colors.White);
}
```

```csharp
new Label()
    .Text("Latest news")
    .Style(LabelStyles.Heading);
```

Give each value the type of its property.

To use a style such as `Body` for every label of the app, add it in the constructor of your `App` class, after `InitializeComponent()`. It replaces the whole `Label` style in the app template's *Styles.xaml*, including the disabled look:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(LabelStyles.Body);
    }

    // Keep the rest of your App class.
}
```

To keep its values, see [Style every control of a type](../styles.md#style-every-control-of-a-type).

A second `Style` call replaces the first one. For more, see [Styles](../styles.md).

## Disable or hide

`IsVisible(false)` hides the label. To show and hide it while the app runs, bind `IsVisible`:

```csharp
new Label()
    .Text("Already read")
    .Bind(Label.IsVisibleProperty, static (StoryViewModel vm) => vm.IsRead);
```

## Accessibility and UI tests

Screen readers read the text of the label. Don't set `SemanticDescription` on a label: the screen reader then reads it instead of the text. Mark headings with `SemanticHeadingLevel`, so that screen reader users can jump between them:

```csharp
new Label()
    .Text("Latest news")
    .SemanticHeadingLevel(SemanticHeadingLevel.Level1)
    .AutomationId("LatestNewsHeading");
```

For a tappable label, `SemanticHint` can say what a tap does. For links, see [Links](#links). `AutomationId` is the name that UI tests use to find the label. For more, see [Accessibility](../accessibility.md).

## Properties

`Label` itself declares these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `Label` property | Type | In C# Markup |
| ---------------- | ---- | ------------ |
| `CharacterSpacing` | `double` | `CharacterSpacing(1)` |
| `FontAttributes` | `FontAttributes` | `Bold()`, `Italic()`, `FontAttributes(FontAttributes.Bold)`, or `Font(bold: true, italic: true)` |
| `FontAutoScalingEnabled` | `bool` | `FontAutoScalingEnabled(false)` |
| `FontFamily` | `string` | `FontFamily("OpenSansSemibold")` |
| `FontSize` | `double` | `FontSize(24)` |
| `FormattedText` | `FormattedString` | `FormattedText(...)`, `AddSpans(...)` |
| `HorizontalTextAlignment` | `TextAlignment` | `TextStart()`, `TextCenterHorizontal()`, `TextEnd()`, `TextJustify()`, `HorizontalTextAlignment(TextAlignment.End)` |
| `LineBreakMode` | `LineBreakMode` | `LineBreakMode(LineBreakMode.TailTruncation)` |
| `LineHeight` | `double` | `LineHeight(1.2)` |
| `MaxLines` | `int` | `MaxLines(2)` |
| `Padding` | `Thickness` | `Padding(8, 4)`, `Paddings(left: 8)` |
| `Text` | `string` | `Text("Welcome")` |
| `TextColor` | `Color` | `TextColor(Colors.White)`, `TextColor(light: Colors.Black, dark: Colors.White)` |
| `TextDecorations` | `TextDecorations` | `Underline()`, `Strikethrough()`, `TextDecorations(TextDecorations.None)` |
| `TextTransform` | `TextTransform` | `Uppercase()`, `Lowercase()`, `TextTransform(TextTransform.None)` |
| `TextType` | `TextType` | `TextType(TextType.Html)` |
| `VerticalTextAlignment` | `TextAlignment` | `TextTop()`, `TextCenterVertical()`, `TextBottom()`, `VerticalTextAlignment(TextAlignment.Center)` |

## Examples

You can find a `Label` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/TextPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [Label in .NET MAUI](/dotnet/maui/user-interface/controls/label)
- [Gestures in C# Markup](../gestures.md)
- [Entry in C# Markup](entry.md)
