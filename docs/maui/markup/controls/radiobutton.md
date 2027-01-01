---
title: RadioButton in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Create .NET MAUI RadioButtons in C# Markup, group them, bind the selected value to a view model, and set their text, look, size and position.
ms.date: 12/31/2026
---

# RadioButton in C# Markup

The following page shows three radio buttons, where the user chooses how often to get a news summary:

```csharp
using System.ComponentModel;
using CommunityToolkit.Maui.Markup;

class SummaryPage : ContentPage
{
    public SummaryPage(SummaryViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout()
            .Padding(24)
            .RadioButtonGroupName("frequency")
            .Children(
                new Label().Text("News summary").FontSize(20).Bold(),
                new RadioButton().Content("Every day").Value("daily"),
                new RadioButton().Content("Every week").Value("weekly"),
                new RadioButton().Content("Never").Value("never"))
            .BindTwoWay(
                RadioButtonGroup.SelectedValueProperty,
                static (SummaryViewModel vm) => vm.Frequency);
    }
}

class SummaryViewModel : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler? PropertyChanged;

    public string Frequency
    {
        get;
        set { field = value; PropertyChanged?.Invoke(this, new(nameof(Frequency))); }
    } = "weekly";
}
```

![The heading News summary above three radio buttons, Every day, Every week and Never, with Every week selected](../../images/markup/radiobutton-summary.png)

Each C# Markup method returns the object it's called on, so you can chain them. Properties without a method, such as `IsClippedToBounds`, go in the braces after `new RadioButton`. [Properties](#properties) lists both kinds.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Groups and the selected value

The user can select one [`RadioButton`](xref:Microsoft.Maui.Controls.RadioButton) of a group. To make a layout a group and to bind the choice:

1. Give the layout a group name with `RadioButtonGroupName`.
2. Give each button a `Value`.
3. Bind `RadioButtonGroup.SelectedValueProperty` of the layout to a property of the view model with `BindTwoWay`.

The bound property holds the `Value` of the selected button. Without the group name, the user's choice doesn't reach the view model. Call `RadioButtonGroupName` before you set or bind the selected value.

`RadioButtonGroupName` works on every layout, such as `Grid` or `VerticalStackLayout`, but not on a `ContentView`, `Border` or `ScrollView`. Use the layout that's already there. Buttons in layouts inside it belong to the group too, so you can put them in the rows of a grid. For buttons in separate layouts, give each button the same name with `GroupName`.

Give each group on a page its own name, and its own layout. Buttons with the same group name clear each other, also when they're in different layouts. `RadioButtonGroupName(null)` removes the name from the layout and from the buttons that got it from the layout.

Give every button of a named group a `Value`. Without it, you can't tell the buttons apart in `SelectedValue`. Also, such a button currently clears itself at the first tap after another button was selected ([dotnet/maui#42443](https://github.com/dotnet/maui/issues/42443)).

`RadioButtonGroupSelectedValue` selects the button with a value, without a binding. With `null`, no button is selected:

```csharp
new VerticalStackLayout()
    .RadioButtonGroupName("size")
    .RadioButtonGroupSelectedValue("medium")
    .Children(
        new RadioButton().Content("Small").Value("small"),
        new RadioButton().Content("Medium").Value("medium"),
        new RadioButton().Content("Large").Value("large"));
```

To start with a selected button in a named group, use this method or a binding, not `IsChecked(true)`. A button that's already checked when the group gets its name currently doesn't set the selected value ([dotnet/maui#42441](https://github.com/dotnet/maui/issues/42441)).

If you don't need the selected value, buttons in the same layout are one group without a name. Use `IsChecked` to select one from the start:

```csharp
new VerticalStackLayout()
    .Children(
        new RadioButton().Content("Small"),
        new RadioButton().Content("Medium").IsChecked(true),
        new RadioButton().Content("Large"));
```

### Enum values

`Value` can be any object, such as a value of an enum. Give the property of the view model the same type. Here, `DeliverySpeed` stands for your own enum and `OrderViewModel` for your own view model:

```csharp
new VerticalStackLayout()
    .RadioButtonGroupName("speed")
    .Children(
        new RadioButton().Content("Standard").Value(DeliverySpeed.Standard),
        new RadioButton().Content("Express").Value(DeliverySpeed.Express))
    .BindTwoWay(RadioButtonGroup.SelectedValueProperty, static (OrderViewModel vm) => vm.Speed);
```

### Buttons from a list

To create one button for each item of a list, use `ItemsSource` and `ItemTemplate` on the layout:

```csharp
record DeliveryOption(string Name, string Code);

class DeliveryPage : ContentPage
{
    public DeliveryPage(DeliveryViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout()
            .Padding(24)
            .RadioButtonGroupName("delivery")
            .ItemsSource(viewModel.Options)
            .ItemTemplate(() => new RadioButton()
                .Bind(RadioButton.ContentProperty, static (DeliveryOption option) => option.Name)
                .Bind(RadioButton.ValueProperty, static (DeliveryOption option) => option.Code))
            .BindTwoWay(
                RadioButtonGroup.SelectedValueProperty,
                static (DeliveryViewModel vm) => vm.DeliveryCode);
    }
}
```

`DeliveryViewModel` stands for your own view model, with a list `Options` and a property `DeliveryCode`. For more, see [BindableLayout](../layouts/bindablelayout.md).

## Content

`Content` is what the button shows next to its circle. Usually it's a string. It can also be a view on iOS, Mac Catalyst and Windows. Android shows the result of the view's `ToString` method instead, unless the button has a `ControlTemplate`. For a number or an enum value, pass a string: otherwise, iOS and Mac Catalyst currently show only the circle ([dotnet/maui#42445](https://github.com/dotnet/maui/issues/42445)).

```csharp
new RadioButton()
    .Content("Pay by card")
    .Value("card");
```

A `RadioButton` has no `Text` method. To change the whole look, set a [control template](/dotnet/maui/fundamentals/controltemplate) with `ControlTemplate`. A `ContentPresenter` marks where the `Content` goes. The template replaces the circle too, so it must show which button is selected. Here, a check mark shows while `IsChecked` is `true`:

```csharp
new RadioButton()
    .Content("Pay by card")
    .Value("card")
    .ControlTemplate(() => new Border()
        .Stroke(Colors.Gray)
        .Padding(16, 12)
        .Content(new HorizontalStackLayout()
            .Spacing(8)
            .Children(
                new ContentPresenter(),
                new Label()
                    .Text("✓")
                    .Bind(
                        Label.IsVisibleProperty,
                        static (RadioButton button) => button.IsChecked,
                        source: Relative.TemplatedParent))));
```

For more, see [Control templates](../data-templates.md#control-templates).

## Bindings

For a choice between two buttons, bind `IsChecked` of one of them with `BindTwoWay`, which saves the user's choice:

```csharp
new VerticalStackLayout()
    .Children(
        new RadioButton().Content("Deliver to my address").IsChecked(true),
        new RadioButton().Content("Pick up in the store")
            .BindTwoWay(
                RadioButton.IsCheckedProperty,
                static (OrderViewModel vm) => vm.IsPickup));
```

A tap can't clear a radio button. For an option that is on or off, use a [`CheckBox`](checkbox.md).

For more than two buttons, bind the selected value of the layout, as in the first sample. `Bind` changes the text of a button too:

```csharp
new RadioButton()
    .Bind(RadioButton.ContentProperty, static (OrderViewModel vm) => vm.ExpressLabel);
```

In these samples and the next ones, `OrderViewModel` stands for your own view model. It must be the button's binding context: set it as the `BindingContext` of the page, as in the first sample. The button changes when the view model raises `PropertyChanged`.

The lambda must name a property, such as `vm.IsPickup`. In `BindTwoWay`, logic such as `!vm.IsPickup` is a [build error](../diagnostics.md#mctm008). To change the value, add `convert` and `convertBack`.

To only show the value, use `Bind` with `mode: BindingMode.OneWay`. To do more with the user's choice than save it, give `Bind` [a second lambda](../bindings.md#bind-with-a-second-lambda).

For more, see [Bindings](../bindings.md).

## Events

A `RadioButton` raises `CheckedChanged` when `IsChecked` changes. That includes the button that loses its check when the user selects another one. `OnCheckedChanged` adds a handler and returns the button:

```csharp
class PaymentPage : ContentPage
{
    readonly Label hint = new();

    public PaymentPage()
    {
        Content = new VerticalStackLayout()
            .Padding(24)
            .Children(
                new RadioButton()
                    .Content("Pay on delivery")
                    .OnCheckedChanged(
                        e => hint.Text = e.Value ? "Have the exact amount ready" : ""),
                new RadioButton().Content("Pay by card"),
                hint);
    }
}
```

A `RadioButton` has no command, and `BindCommand` throws an `ArgumentException` on it. With a view model, bind the selected value and do the work in the setter of the property.

For more, see [Events](../events.md).

## Text and fonts

```csharp
new RadioButton()
    .Content("Express")
    .Font(family: "OpenSansSemibold", size: 18);
```

| In C# Markup | Sets |
| ------------ | ---- |
| `TextColor(Colors.SeaGreen)` | The color of the text |
| `FontSize(18)` | The font size |
| `Bold()`, `Italic()` | Bold or italic text. The last one wins. For both, use `Font(bold: true, italic: true)`. |
| `Font(family, size, bold, italic)` | Several font properties at once. Each parameter is optional. |
| `FontFamily("OpenSansSemibold")` | The font |
| `FontAttributes(FontAttributes.Bold)` | Bold or italic text, or both. It replaces what `Bold()` or `Italic()` set. |
| `FontAutoScalingEnabled(false)` | Keeps the font size when the user chooses a larger text size on the device. It currently has no effect on iOS and Mac Catalyst ([dotnet/maui#42446](https://github.com/dotnet/maui/issues/42446)). |
| `CharacterSpacing(1.5)` | Space between the characters |
| `Uppercase()`, `Lowercase()` | Shows the text in capital or small letters |

`Uppercase` and `Lowercase` ignore the app's language, so a Turkish i becomes I, not İ. For Turkish casing, change the string in your code.

`family` is a font name that your app registers with `ConfigureFonts` in *MauiProgram.cs*. On iOS and Mac Catalyst, bold and italic have no effect on such a font, and the app template's *Styles.xaml* sets one. For more, see [Bold](../text-and-fonts.md#bold). A `RadioButton` has no text alignment, so `TextCenter` doesn't apply to it.

## Border and corners

`BorderColor` and `BorderWidth` draw a border around the whole radio button, not around its circle. Set both: without one of them, there's no border. `CornerRadius` rounds all four corners:

```csharp
new RadioButton()
    .Content("Express")
    .BorderColor(Colors.Gray)
    .BorderWidth(1)
    .CornerRadius(8);
```

## Colors

`BackgroundColor` sets the color behind the button and its text. On iOS, the circle is black in the light theme and white in the dark theme, and `TextColor` doesn't change it. So use a light background with the light theme and a dark one with the dark theme:

```csharp
new RadioButton()
    .Content("Express")
    .TextColor(light: Colors.Black, dark: Colors.White)
    .BackgroundColor(light: Colors.LightGreen, dark: Colors.DarkGreen);
```

For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new RadioButton()
    .Content("Express")
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

`Padding` has an effect only on iOS and Mac Catalyst.

## Position

A radio button fills the space that its layout gives it, unless you position it:

```csharp
new RadioButton()
    .Content("Express")
    .Start();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new RadioButton()
    .Content("Express")
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`TextColor` and `BackgroundColor` take a `light` and a `dark` value. The button changes when the theme changes:

```csharp
new RadioButton()
    .Content("Express")
    .TextColor(light: Colors.Black, dark: Colors.White);
```

For a property without such a method, use `AppThemeBinding`. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<RadioButton>` holds property values that several radio buttons share:

```csharp
static class RadioButtonStyles
{
    public static Style<RadioButton> Choice { get; } = new Style<RadioButton>(
            (RadioButton.FontSizeProperty, 18.0))
        .AddAppThemeBinding(RadioButton.TextColorProperty, Colors.Black, Colors.White);
}
```

```csharp
new RadioButton()
    .Content("Express")
    .Style(RadioButtonStyles.Choice);
```

Give each value the type of its property. `CornerRadius` is an `int`, so `8.0` is ignored without an error.

To use the style for every radio button of the app, add it in the constructor of your `App` class, after `InitializeComponent()`. It replaces the whole `RadioButton` style in the app template's *Styles.xaml*, including the disabled look:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(RadioButtonStyles.Choice);
    }

    // Keep the rest of your App class.
}
```

To keep its values, see [Style every control of a type](../styles.md#style-every-control-of-a-type).

A second `Style` call replaces the first one.

For more, see [Styles](../styles.md).

## Disable or hide

To disable a button while a choice isn't available, bind `IsEnabled`:

```csharp
new RadioButton()
    .Content("Express")
    .Bind(RadioButton.IsEnabledProperty, static (OrderViewModel vm) => vm.IsExpressAvailable);
```

For a value that doesn't change, use `IsEnabled(false)`. `IsVisible(false)` hides the button.

In the app template's *Styles.xaml*, a disabled radio button is gray, also when you set your own colors. If you replace that style, use [visual states](../styles.md#visual-states) to give a disabled radio button its own look.

## Accessibility and UI tests

Screen readers read a text `Content`. When the text isn't enough, add a description and a hint:

```csharp
new RadioButton()
    .Content("1-2")
    .SemanticDescription("One to two days")
    .SemanticHint("Chooses express delivery")
    .AutomationId("ExpressRadioButton");
```

`AutomationId` is the name that UI tests use to find the button. For more, see [Accessibility](../accessibility.md).

## Properties

`RadioButton` and its base types `TemplatedView` and `Layout` declare these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `RadioButton` property | Type | In C# Markup |
| ---------------------- | ---- | ------------ |
| `BorderColor` | `Color` | `BorderColor(Colors.Gray)` |
| `BorderWidth` | `double` | `BorderWidth(2)` |
| `CascadeInputTransparent` | `bool` | `CascadeInputTransparent(false)`, but an input-transparent view still blocks input to its content |
| `CharacterSpacing` | `double` | `CharacterSpacing(1)` |
| `Content` | `object` | `Content("Express")` |
| `ControlTemplate` | `ControlTemplate` | `ControlTemplate(...)`, see [Content](#content) |
| `CornerRadius` | `int` | `CornerRadius(8)` |
| `FontAttributes` | `FontAttributes` | `FontAttributes(FontAttributes.Bold)`, `Bold()`, `Italic()`, or `Font(bold: true, italic: true)` |
| `FontAutoScalingEnabled` | `bool` | `FontAutoScalingEnabled(false)` |
| `FontFamily` | `string` | `FontFamily("OpenSansSemibold")`, or `Font(family: "OpenSansSemibold")` |
| `FontSize` | `double` | `FontSize(18)` |
| `GroupName` | `string` | `GroupName("delivery")`, or `.RadioButtonGroupName("delivery")` on the layout |
| `IsChecked` | `bool` | `BindTwoWay(RadioButton.IsCheckedProperty, ...)`, or `IsChecked(true)` |
| `IsClippedToBounds` | `bool` | `new RadioButton { IsClippedToBounds = true }` |
| `Padding` | `Thickness` | `Padding(8, 4)`, `Paddings(left: 8)`. Only on iOS and Mac Catalyst. |
| `TextColor` | `Color` | `TextColor(Colors.SeaGreen)`, `TextColor(light: Colors.Black, dark: Colors.White)` |
| `TextTransform` | `TextTransform` | `Uppercase()`, `Lowercase()`, `TextTransform(TextTransform.None)` |
| `Value` | `object` | `Value("express")` |

## Examples

You can find a `RadioButton` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/TogglesAndRangesPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [RadioButton in .NET MAUI](/dotnet/maui/user-interface/controls/radiobutton)
- [CheckBox in C# Markup](checkbox.md)
- [BindableLayout in C# Markup](../layouts/bindablelayout.md)
