---
title: Picker in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Create a .NET MAUI Picker in C# Markup, fill it with items from a view model, show a property of each item, bind the selected item, and set its look.
ms.date: 12/25/2026
---

# Picker in C# Markup

The following page shows a `Picker` for the country of a delivery:

```csharp
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

class DeliveryPage : ContentPage
{
    public DeliveryPage(DeliveryViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout
        {
            Spacing = 12,
            Padding = 24,
            Children =
            {
                new Label().Text("Ship to").Bold(),

                new Picker
                {
                    Title = "Select a country",
                    ItemDisplayBinding = BindingBase.Create(static (Country c) => c.Name)
                }
                .Bind(Picker.ItemsSourceProperty, static (DeliveryViewModel vm) => vm.Countries)
                .Bind(
                    Picker.SelectedItemProperty,
                    static (DeliveryViewModel vm) => vm.SelectedCountry,
                    static (DeliveryViewModel vm, Country? country) =>
                        vm.SelectedCountry = country),

                new Button()
                    .Text("Continue", Colors.White)
                    .BackgroundColor(Colors.DarkGreen)
                    .BindCommand(static (DeliveryViewModel vm) => vm.ContinueCommand)
            }
        };
    }
}

record Country(string Name, string Code);

class DeliveryViewModel
{
    public IList<Country> Countries { get; } = [new("Canada", "CA"), new("Japan", "JP")];
    public Country? SelectedCountry { get; set; }
    public ICommand ContinueCommand { get; } = new Command(static () => Console.WriteLine("Next"));

    public DeliveryViewModel() => SelectedCountry = Countries[0];
}
```

![The bold label Ship to above a picker that shows Canada, and a dark green Continue button](../../images/markup/picker-country.png)

Each method returns the [`Picker`](xref:Microsoft.Maui.Controls.Picker), so you can chain them. Properties without a method, such as `Title`, go in the braces after `new Picker`. [Properties](#properties) lists both kinds.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Items

Bind `ItemsSource` to a list of the view model:

```csharp
new Picker
{
    Title = "Language",
    ItemDisplayBinding = BindingBase.Create(static (Language language) => language.Name)
}
.Bind(Picker.ItemsSourceProperty, static (SettingsViewModel vm) => vm.Languages);
```

`ItemDisplayBinding` chooses the property that the picker shows for each item. Without it, the picker shows the result of `ToString`. Create it with `BindingBase.Create` and a lambda that names the property.

With an `ObservableCollection<T>`, the picker also shows the items that you add or remove later.

To show the values of an enum, use `Enum.GetValues`. Bind `SelectedItem` to a property of the enum type:

```csharp
new Picker { ItemsSource = Enum.GetValues<ShirtSize>() }
    .Bind(
        Picker.SelectedItemProperty,
        static (SettingsViewModel vm) => vm.ShirtSize,
        static (SettingsViewModel vm, ShirtSize size) => vm.ShirtSize = size);
```

For a few texts that never change, add them to `Items`:

```csharp
new Picker { Title = "Size", Items = { "Small", "Medium", "Large" } };
```

`Title` says what the user chooses. Each platform shows it differently. `TitleColor` sets its color.

## Selection

`SelectedItem` is the chosen item, and `SelectedIndex` is its position, starting at 0. Without a selection, `SelectedItem` is `null` and `SelectedIndex` is -1. Set `SelectedIndex` in the braces to choose an item at the start:

```csharp
new Picker { Title = "Size", Items = { "Small", "Medium", "Large" }, SelectedIndex = 1 };
```

To open or close the list from code, keep the picker in a field with [`Assign`](../assign-and-invoke.md#assign) and set its `IsOpen` property.

## Bindings

A picker is for input, so pass a second lambda that writes the user's choice back:

```csharp
new Picker { ItemDisplayBinding = BindingBase.Create(static (Language l) => l.Name) }
    .Bind(Picker.ItemsSourceProperty, static (SettingsViewModel vm) => vm.Languages)
    .Bind(
        Picker.SelectedItemProperty,
        static (SettingsViewModel vm) => vm.SelectedLanguage,
        static (SettingsViewModel vm, Language? language) => vm.SelectedLanguage = language);
```

Without the second lambda, the user's choice doesn't reach the view model. The picker can have no selection, so the lambda takes a value that can be `null`. To run code when the choice changes, put it in the setter of your view model property.

When the list loads after the page opens, or when you replace it, set the selected item in the view model after the new list is there. The picker changes it before that:

- While the list is empty, the picker currently clears the selection, and the second lambda gets `null` ([dotnet/maui#42472](https://github.com/dotnet/maui/issues/42472)).
- When you replace the list, the picker selects the item at the same position, and the second lambda writes it to the view model.

To bind the position instead of the item, bind `SelectedIndex`:

```csharp
new Picker { Items = { "Small", "Medium", "Large" } }
    .Bind(
        Picker.SelectedIndexProperty,
        static (SettingsViewModel vm) => vm.SelectedIndex,
        static (SettingsViewModel vm, int index) => vm.SelectedIndex = index);
```

In this sample and the next ones, `SettingsViewModel` stands for your own view model. It must be the picker's binding context: set it as the `BindingContext` of the page, as in the first sample.

The first lambda must name a public property. Logic in the lambda compiles but throws an `InvalidOperationException`. To change the value, add `convert`, and `convertBack` for the way back. Without `convertBack`, the user's choice doesn't reach the view model.

`Picker` has no command property, and `BindCommand` throws an `ArgumentException` on it. For more, see [Bindings](../bindings.md).

## Events

`Picker` has the events `SelectedIndexChanged`, `Opened` and `Closed`. `SelectedIndexChanged` is raised when the selection changes. `Invoke` gives you the picker, so you can subscribe in the same chain:

```csharp
class SizePage : ContentPage
{
    public SizePage()
    {
        Content = new Picker { Title = "Size", Items = { "Small", "Medium", "Large" } }
            .Invoke(picker => picker.SelectedIndexChanged += HandleSizeChanged);
    }

    void HandleSizeChanged(object? sender, EventArgs e)
    {
        if (sender is Picker picker)
            Title = picker.SelectedItem?.ToString();
    }
}
```

For more, see [Events](../events.md).

## Text and fonts

```csharp
new Picker { Title = "Size", Items = { "Small", "Large" } }
    .Font(family: "OpenSansSemibold", size: 18);
```

| In C# Markup | Sets |
| ------------ | ---- |
| `TextColor(Colors.Black)` | The color of the selected item |
| `FontSize(18)` | The font size |
| `Bold()`, `Italic()` | Bold or italic text. The last one wins. For both, use `Font(bold: true, italic: true)`. |
| `Font(family, size, bold, italic)` | Several font properties at once. Each parameter is optional. |
| `new Picker { CharacterSpacing = 1 }` | Adds space between the characters |

`Picker` has no `Text` method, because its text is the selected item. `family` is a font name that your app registers with `ConfigureFonts` in *MauiProgram.cs*. On iOS and Mac Catalyst, bold and italic have no effect on such a font, and the app template's *Styles.xaml* sets one. For more, see [Bold](../text-and-fonts.md#bold).

### Text alignment

These methods place the selected item inside the picker:

```csharp
new Picker { Title = "Size", Items = { "Small", "Large" }, SelectedIndex = 0 }
    .TextCenterHorizontal();
```

| In C# Markup | Places the text |
| ------------ | --------------- |
| `TextStart()`, `TextCenterHorizontal()`, `TextEnd()` | Horizontally |
| `TextTop()`, `TextCenterVertical()`, `TextBottom()` | Vertically |
| `TextCenter()` | In the middle, in both directions |

`TextCenter` moves the text, and `Center` moves the whole picker. For left and right, see [Text and fonts](../text-and-fonts.md#text-alignment).

## Colors

Set the text color and the background color together, so that the text is readable in the light and the dark theme:

```csharp
new Picker { Title = "Size", TitleColor = Colors.DimGray, Items = { "Small", "Large" } }
    .TextColor(Colors.Black)
    .BackgroundColor(Colors.WhiteSmoke);
```

For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new Picker { Title = "Size", Items = { "Small", "Large" } }
    .Width(200)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

## Position

A picker fills the space that its layout gives it, unless you position it:

```csharp
new Picker { Title = "Size", Items = { "Small", "Large" } }
    .Width(200)
    .CenterHorizontal();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new Picker { Title = "Size", Items = { "Small", "Large" } }
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

A picker without colors of its own follows the theme. In an app without the styles of the app template's *Styles.xaml*, Android currently keeps the old text color when the theme changes while the page is open ([dotnet/maui#37718](https://github.com/dotnet/maui/issues/37718)). To choose the colors, use `AppThemeBinding`, which sets one value for the light theme and one for the dark theme:

```csharp
new Picker { Title = "Size", Items = { "Small", "Large" } }
    .AppThemeBinding(Picker.TextColorProperty, Colors.Black, Colors.White)
    .AppThemeBinding(Picker.BackgroundColorProperty, Colors.WhiteSmoke, Colors.Black);
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<Picker>` holds property values that several pickers share:

```csharp
static class PickerStyles
{
    public static Style<Picker> Form { get; } = new Style<Picker>(
            (Picker.FontSizeProperty, 18.0),
            (Picker.TitleColorProperty, Colors.Gray))
        .AddAppThemeBinding(Picker.TextColorProperty, Colors.Black, Colors.White)
        .AddAppThemeBinding(Picker.BackgroundColorProperty, Colors.WhiteSmoke, Colors.Black);
}
```

```csharp
new Picker { Title = "Size", Items = { "Small", "Large" } }
    .Style(PickerStyles.Form);
```

Give each value the type of its property.

To use the style for every picker of the app, add it in the constructor of your `App` class, after `InitializeComponent()`. It replaces the whole `Picker` style in the app template's *Styles.xaml*, including the disabled look:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(PickerStyles.Form);
    }

    // Keep the rest of your App class.
}
```

To keep its values, see [Style every control of a type](../styles.md#style-every-control-of-a-type).

A second `Style` call replaces the first one. For more, see [Styles](../styles.md).

## Disable or hide

Bind `IsEnabled` to turn the picker on and off:

```csharp
new Picker { Title = "Size", Items = { "Small", "Large" } }
    .Bind(Picker.IsEnabledProperty, static (SettingsViewModel vm) => vm.CanEdit);
```

For a value that doesn't change, use `IsEnabled(false)`. `IsVisible(false)` hides the picker.

## Accessibility and UI tests

Say what the picker is for, with a visible label next to it or with a hint:

```csharp
new Picker { Title = "Size", Items = { "Small", "Large" } }
    .SemanticHint("Chooses the size of the shirt")
    .AutomationId("SizePicker");
```

`AutomationId` is the name that UI tests use to find the picker. For more, see [Accessibility](../accessibility.md).

## Properties

`Picker` itself declares these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `Picker` property | Type | In C# Markup |
| ----------------- | ---- | ------------ |
| `CharacterSpacing` | `double` | `new Picker { CharacterSpacing = 1 }` |
| `FontAttributes` | `FontAttributes` | `Bold()`, `Italic()`, or `Font(bold: true, italic: true)` |
| `FontAutoScalingEnabled` | `bool` | `new Picker { FontAutoScalingEnabled = false }` |
| `FontFamily` | `string` | `Font(family: "OpenSansSemibold")` |
| `FontSize` | `double` | `FontSize(18)` |
| `HorizontalTextAlignment` | `TextAlignment` | `TextStart()`, `TextCenterHorizontal()`, `TextEnd()` |
| `IsOpen` | `bool` | `new Picker { IsOpen = true }` |
| `ItemDisplayBinding` | `BindingBase` | `new Picker { ItemDisplayBinding = ... }`, see [Items](#items) |
| `Items` | `IList<string>` | `new Picker { Items = { "Small", "Large" } }` |
| `ItemsSource` | `IList` | `Bind(...)`, or `new Picker { ItemsSource = new[] { "Small", "Large" } }` |
| `SelectedIndex` | `int` | `new Picker { SelectedIndex = 0 }` |
| `SelectedItem` | `object` | `Bind(...)`, or `new Picker { SelectedItem = "Small" }` |
| `TextColor` | `Color` | `TextColor(Colors.Black)` |
| `Title` | `string` | `new Picker { Title = "Size" }` |
| `TitleColor` | `Color` | `new Picker { TitleColor = Colors.Gray }` |
| `VerticalTextAlignment` | `TextAlignment` | `TextTop()`, `TextCenterVertical()`, `TextBottom()` |

## Examples

You can find C# Markup pages in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/tree/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [Picker in .NET MAUI](/dotnet/maui/user-interface/controls/picker)
- [DatePicker in C# Markup](datepicker.md)
- [TimePicker in C# Markup](timepicker.md)
