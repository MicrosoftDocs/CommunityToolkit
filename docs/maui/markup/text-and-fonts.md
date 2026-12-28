---
title: Text and fonts in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Set the text, text color, font family, font size, bold, italic and text alignment of .NET MAUI controls with C# Markup methods.
ms.date: 12/25/2026
---

# Text and fonts in C# Markup

C# Markup sets the text of a control and its look in one chain. The following page shows a centered heading, a line of text and a small note:

```csharp
using CommunityToolkit.Maui.Markup;

class AboutPage : ContentPage
{
    public AboutPage()
    {
        Content = new VerticalStackLayout()
            .Spacing(12)
            .Padding(24)
            .CenterVertical()
            .Children(
                new Label()
                    .Text("Weather Today")
                    .Font(family: "OpenSansSemibold", size: 28)
                    .TextCenterHorizontal(),
                new Label()
                    .Text("Forecasts for every city you save.")
                    .FontSize(16)
                    .TextCenterHorizontal(),
                new Label()
                    .Text("Data is updated every hour.")
                    .Italic()
                    .FontSize(12)
                    .TextCenterHorizontal());
    }
}
```

![Three centered lines of text: the large heading Weather Today, a sentence about forecasts and a small line in italics](../images/markup/text-and-fonts-about.png)

Each method returns the control, so you can chain them.

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

## Which controls

| Methods | Work on |
| ------- | ------- |
| `Text` | `Button`, `Editor`, `Entry`, `Label`, `SearchBar`, `MenuItem`, `ToolbarItem`, `SwipeItem` |
| `TextColor` | `Button`, `DatePicker`, `Editor`, `Entry`, `Label`, `Picker`, `RadioButton`, `SearchBar`, `SearchHandler`, `SwipeItem`, `TimePicker` |
| `FontSize`, `Bold`, `Italic`, `Font` | The controls of `TextColor` without `SwipeItem`, and `Span` |
| `FontFamily`, `FontAttributes`, `FontAutoScalingEnabled`, `CharacterSpacing`, `TextTransform`, `LineBreakMode` | `Button`. See [Text and fonts of a button](controls/button.md#text-and-fonts). |
| Text alignment, such as `TextCenter` | `Editor`, `Entry`, `Label`, `Picker`, `SearchBar` |
| `Placeholder`, `PlaceholderColor` | `Editor`, `Entry`, `SearchBar`, `SearchHandler`. See [Placeholder](controls/entry.md#placeholder). |

On a `MenuItem` or `ToolbarItem`, only `Text("Save")` works. `Text` with a color, `TextColor` and the font methods compile, but throw a `NotSupportedException`. On a `SwipeItem`, only the font methods throw it.

On Mac Catalyst, `DatePicker` and `TimePicker` ignore the font, and currently also the text color ([dotnet/maui#20904](https://github.com/dotnet/maui/issues/20904)).

## Text

`Text` sets the text. A second value sets the color too:

```csharp
new Button().Text("Save");

new Button().Text("Save", Colors.White).BackgroundColor(Colors.DarkGreen);
```

To take the text from a view model, bind it:

```csharp
new Label().Bind(Label.TextProperty, static (ProfileViewModel vm) => vm.Name);
```

`ProfileViewModel` stands for your own view model. For more, see [Bindings](bindings.md).

## TextColor

`TextColor` sets the color of the text:

```csharp
new Label().Text("Overdue").TextColor(Colors.Red);
```

A text color must show on the background in the light and the dark theme. To set one color for each theme, pass a `light` and a `dark` value:

```csharp
new Label()
    .Text("Total")
    .TextColor(light: Colors.Black, dark: Colors.White);
```

`PlaceholderColor` takes a `light` and a `dark` value too. On a `SearchHandler`, both methods take only one color. For more, see [Light and dark theme](theming.md).

To give parts of one text their own color or font, use the spans of a `Label`, see [FormattedText](controls/label.md#formattedtext). A `Span` has no `TextColor` method. Set the property in the braces:

```csharp
new Span { Text = "Sale", TextColor = Colors.Red };
```

## Font Size

`FontSize` sets the size of the text:

```csharp
new Label().Text("Summary").FontSize(20);
```

For a different size on each platform or type of device, see [Platform differences](platform-differences.md):

```csharp
using static CommunityToolkit.Maui.Markup.MarkupValues;

new Label().Text("Summary").FontSize(OnPlatform(18.0, iOS: 20));
```

## Bold

`Bold` makes the text bold:

```csharp
new Label().Text("Unread").Bold();
```

On iOS and Mac Catalyst, `Bold` and `Italic` have no effect on a font that your app registers. The app template's *Styles.xaml* sets such a font, `OpenSansRegular`, for the controls with text. For bold text in such an app, use the bold font instead: `Font(family: "OpenSansSemibold")`.

## Italic

`Italic` makes the text italic:

```csharp
new Label().Text("Draft").Italic();
```

`Bold` and `Italic` each replace the other: `Bold().Italic()` gives italic text. For both, use `Font`.

## Font

`Font` sets the font family, the size, bold and italic. Each parameter is optional, and you only pass the ones you need:

```csharp
new Label()
    .Text("Important")
    .Font(size: 18, bold: true, italic: true);
```

When you pass `bold` or `italic`, the one you leave out is off. When you leave out both, the text stays bold or italic as it was.

`family` is a font name, such as `OpenSansSemibold`, that your app registers with `ConfigureFonts` in *MauiProgram.cs*:

```csharp
builder.ConfigureFonts(fonts =>
{
    fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular");
    fonts.AddFont("OpenSans-Semibold.ttf", "OpenSansSemibold");
});
```

C# Markup has no method for underline, and only `Button` has one for letter spacing, `CharacterSpacing`. For other controls, set these properties in the braces, for example `new Label { TextDecorations = TextDecorations.Underline }` or `new Label { CharacterSpacing = 2 }`. For more about fonts, see [Fonts in .NET MAUI](/dotnet/maui/user-interface/fonts).

## Text alignment

The text alignment places the text inside the control. You see the effect when the control is larger than its text. It doesn't move the control. To move the control, see [Size, margin and position](size-and-position.md).

```csharp
new Label()
    .Text("No results")
    .Height(120)
    .TextCenter();
```

These methods work on `Editor`, `Entry`, `Label`, `Picker` and `SearchBar`, and on classes of your app that implement `ITextAlignment`. A `Button` has no text alignment.

### TextStart

`TextStart` places the text at the start of the line. In a left-to-right app, that's the left:

```csharp
new Label().Text("Name").TextStart();
```

### TextCenterHorizontal

`TextCenterHorizontal` centers the text from left to right:

```csharp
new Label().Text("Welcome").TextCenterHorizontal();
```

### TextEnd

`TextEnd` places the text at the end of the line:

```csharp
new Label().Text("12.50").TextEnd();
```

### TextJustify

`TextJustify` spreads each full line over the width of the control:

```csharp
new Label()
    .Text("Thank you for your order. We'll send you a message when it leaves our warehouse.")
    .Width(200)
    .TextJustify();
```

### TextTop

`TextTop` places the text at the top of the control:

```csharp
new Editor().Text("Notes").Height(120).TextTop();
```

### TextCenterVertical

`TextCenterVertical` centers the text from top to bottom:

```csharp
new Label().Text("Online").Height(44).TextCenterVertical();
```

### TextBottom

`TextBottom` places the text at the bottom of the control:

```csharp
new Label().Text("Total").Height(44).TextBottom();
```

### TextCenter

`TextCenter` centers the text in both directions:

```csharp
new Entry().Placeholder("Code").TextCenter();
```

### LeftToRight

`TextLeft` and `TextRight` are in two separate namespaces, because what they do depends on the direction of your app. In an app that reads from left to right, add this `using`:

```csharp
using CommunityToolkit.Maui.Markup.LeftToRight;
```

#### TextLeft

In this namespace, `TextLeft` does the same as `TextStart`:

```csharp
using CommunityToolkit.Maui.Markup.LeftToRight;

new Label().Text("Name").TextLeft();
```

#### TextRight

In this namespace, `TextRight` does the same as `TextEnd`:

```csharp
using CommunityToolkit.Maui.Markup.LeftToRight;

new Label().Text("12.50").TextRight();
```

### RightToLeft

In a layout whose `FlowDirection` is `RightToLeft`, the start is on the right. Add this `using` instead, so that `TextLeft` still means left:

```csharp
using CommunityToolkit.Maui.Markup.RightToLeft;
```

Use only one of the two namespaces in a file. With both, a call to `TextLeft` or `TextRight` doesn't compile.

#### TextLeft

In this namespace, `TextLeft` does the same as `TextEnd`:

```csharp
using CommunityToolkit.Maui.Markup.RightToLeft;

new Label().Text("12.50").TextLeft();
```

#### TextRight

In this namespace, `TextRight` does the same as `TextStart`:

```csharp
using CommunityToolkit.Maui.Markup.RightToLeft;

new Label().Text("Name").TextRight();
```

## Styles

To give several controls the same text look, use a `Style<T>`:

```csharp
new Label()
    .Text("Heading")
    .Style(new Style<Label>(
        (Label.FontSizeProperty, 24.0),
        (Label.FontAttributesProperty, FontAttributes.Bold)));
```

For more, see [Styles](styles.md).

## Examples

You can find these methods in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Views/News/StoryDataTemplate.cs).

## API

You can find the source code for these methods on GitHub: [`ElementExtensions`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/ElementExtensions.cs) for text and fonts, and the [source generator](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup.SourceGenerators/Emitter/TextAlignmentEmitter.cs) for text alignment.

## See also

- [Fonts in .NET MAUI](/dotnet/maui/user-interface/fonts)
- [Label in C# Markup](controls/label.md)
- [Size, margin and position in C# Markup](size-and-position.md)

## Moved from this page

<a id="padding"></a>
<a id="removedynamicresources"></a>
<a id="effects"></a>

- `Padding` and `Paddings` are in [Size, margin and position](size-and-position.md#padding).
- `RemoveDynamicResources` is in [Resources](resources.md).
- `Effects` is in [Assign, Invoke and Behaviors](assign-and-invoke.md).
