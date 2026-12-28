---
title: DatePicker in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Create a .NET MAUI DatePicker in C# Markup, limit the dates the user can choose, format the date, bind it to a view model, and set its look.
ms.date: 12/25/2026
---

# DatePicker in C# Markup

The following page shows a `DatePicker` for the user's date of birth:

```csharp
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

class BirthdayPage : ContentPage
{
    public BirthdayPage(BirthdayViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout
        {
            Spacing = 12,
            Padding = 24,
            Children =
            {
                new Label().Text("Date of birth").Bold(),

                new DatePicker { Format = "dd MMM yyyy", MaximumDate = DateTime.Today }
                    .Bind(
                        DatePicker.DateProperty,
                        static (BirthdayViewModel vm) => vm.Birthday,
                        static (BirthdayViewModel vm, DateTime? date) => vm.Birthday = date),

                new Button()
                    .Text("Save", Colors.White)
                    .BackgroundColor(Colors.DarkGreen)
                    .BindCommand(static (BirthdayViewModel vm) => vm.SaveCommand)
            }
        };
    }
}

class BirthdayViewModel
{
    public DateTime? Birthday { get; set; } = new DateTime(1990, 6, 15);
    public ICommand SaveCommand { get; } = new Command(static () => Console.WriteLine("Saved"));
}
```

![The bold label Date of birth above a date picker that shows 15 Jun 1990, and a dark green Save button](../../images/markup/datepicker-birthday.png)

Each method returns the [`DatePicker`](xref:Microsoft.Maui.Controls.DatePicker), so you can chain them. Properties without a method, such as `Format`, go in the braces after `new DatePicker`. [Properties](#properties) lists both kinds.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Date range

`MinimumDate` and `MaximumDate` limit what the user can choose. This picker accepts dates in the next 30 days:

```csharp
new DatePicker { MinimumDate = DateTime.Today, MaximumDate = DateTime.Today.AddDays(30) };
```

The defaults are January 1, 1900, and December 31, 2100. A `Date` outside the range moves to the nearest limit, and a two-way binding writes the new date to the view model. A `MinimumDate` later than the `MaximumDate` is ignored, and so is a `MaximumDate` earlier than the `MinimumDate`.

On Windows, the date picker currently changes some dates when the page opens. A two-way binding writes the new date to the view model:

- A date before January 1 of the year 100 years ago, such as a date of birth in 1920, becomes that January 1, also with an earlier `MinimumDate` ([dotnet/maui#42469](https://github.com/dotnet/maui/issues/42469)). The issue shows a workaround.
- A date with the `Kind` `Utc` moves one day back in time zones behind UTC ([dotnet/maui#42470](https://github.com/dotnet/maui/issues/42470)). Use a date with the `Kind` `Unspecified`.

Don't use `DateTime.MinValue` as `MinimumDate`: on Windows, it currently crashes the app in time zones ahead of UTC ([dotnet/maui#42468](https://github.com/dotnet/maui/issues/42468)).

If you bind `MinimumDate` or `MaximumDate`, a date that nobody edited can currently change when your page switches to another item, also in the view model ([dotnet/maui#42473](https://github.com/dotnet/maui/issues/42473)). Set the page's `BindingContext` to `null` before the switch, and set it again afterwards.

## Date format

`Format` is a [standard](/dotnet/standard/base-types/standard-date-and-time-format-strings) or [custom](/dotnet/standard/base-types/custom-date-and-time-format-strings) .NET date format string. The default, `d`, shows the short date of the user's region. This format shows a date such as 12 Mar 2027:

```csharp
new DatePicker { Format = "dd MMM yyyy" };
```

Some formats currently look wrong:

- On Windows, `D` shows only the day of the week, commas disappear, and a format such as `ddd dd/MM/yyyy` shows a wrong date ([dotnet/maui#30154](https://github.com/dotnet/maui/issues/30154)). Formats such as `yyyy-MM-dd` and `dd.MM.yyyy` are right.
- On iOS, a format with `/` shows the names of days and months in English in every language ([dotnet/maui#42475](https://github.com/dotnet/maui/issues/42475)). Use spaces instead, such as `ddd d MMM yyyy`, which is also right on Windows.

On Mac Catalyst, `Format` has no effect.

## Selection

`Date` is today until you set it. `null` means that no date is chosen, also when it comes from the view model.

To open or close the calendar from code, keep the date picker in a field with [`Assign`](../assign-and-invoke.md#assign) and set its `IsOpen` property. On Mac Catalyst, this currently doesn't open or close the calendar ([dotnet/maui#42462](https://github.com/dotnet/maui/issues/42462)).

## Bindings

A date picker is for input, so pass a second lambda that writes the user's choice back:

```csharp
new DatePicker()
    .Bind(
        DatePicker.DateProperty,
        static (BookingViewModel vm) => vm.CheckIn,
        static (BookingViewModel vm, DateTime? date) => vm.CheckIn = date);
```

Without the second lambda, the user's choice doesn't reach the view model. The date picker changes when the view model raises `PropertyChanged`. To run code when the value changes, put it in the setter of your view model property.

`Date` is a `DateTime?`, so give the view model property the same type.

In this sample and the next ones, `BookingViewModel` stands for your own view model. It must be the date picker's binding context: set it as the `BindingContext` of the page, as in the first sample.

The first lambda must name a property. Logic in the lambda compiles but throws an `InvalidOperationException`. To change the value, add `convert`, and `convertBack` for the way back. Without `convertBack`, the user's choice doesn't reach the view model. This sample binds to a `DateOnly?`:

```csharp
new DatePicker()
    .Bind(
        DatePicker.DateProperty,
        static (BookingViewModel vm) => vm.CheckOut,
        static (BookingViewModel vm, DateOnly? day) => vm.CheckOut = day,
        convert: static (DateOnly? day) => day?.ToDateTime(TimeOnly.MinValue),
        convertBack: static (DateTime? date) =>
            date is DateTime value ? DateOnly.FromDateTime(value) : null);
```

`DatePicker` has no command property, and `BindCommand` throws an `ArgumentException` on it. For more, see [Bindings](../bindings.md).

## Events

`DatePicker` has the events `DateSelected`, `Opened` and `Closed`. `DateSelected` is raised when `Date` changes, whether the user or your code changes it. `Invoke` gives you the date picker, so you can subscribe in the same chain:

```csharp
class CheckInPage : ContentPage
{
    public CheckInPage()
    {
        Content = new DatePicker()
            .Invoke(datePicker => datePicker.DateSelected += HandleDateSelected);
    }

    void HandleDateSelected(object? sender, DateChangedEventArgs e)
    {
        Title = e.NewDate?.ToShortDateString();
    }
}
```

For more, see [Events](../events.md).

## Text and fonts

```csharp
new DatePicker()
    .Font(family: "OpenSansSemibold", size: 18);
```

| In C# Markup | Sets |
| ------------ | ---- |
| `TextColor(Colors.Black)` | The color of the date |
| `FontSize(18)` | The font size |
| `Bold()`, `Italic()` | Bold or italic text. The last one wins. For both, use `Font(bold: true, italic: true)`. |
| `Font(family, size, bold, italic)` | Several font properties at once. Each parameter is optional. |
| `new DatePicker { CharacterSpacing = 1 }` | Adds space between the characters |

`family` is a font name that your app registers with `ConfigureFonts` in *MauiProgram.cs*. On iOS, bold and italic have no effect on such a font, and the app template's *Styles.xaml* sets one. For more, see [Bold](../text-and-fonts.md#bold).

A `DatePicker` has no `Text` method and no text alignment methods such as `TextCenter`. On Mac Catalyst, the font and `CharacterSpacing` have no effect.

## Colors

Set the text color and the background color together, so that the date is readable in the light and the dark theme:

```csharp
new DatePicker()
    .TextColor(Colors.Black)
    .BackgroundColor(Colors.WhiteSmoke);
```

On Mac Catalyst, .NET MAUI currently ignores the text color ([dotnet/maui#20904](https://github.com/dotnet/maui/issues/20904)). Set no background color there, or the date can be hard to read in the dark theme.

On Android and iOS, `TextColor(null)` currently keeps the color that was set before ([dotnet/maui#42476](https://github.com/dotnet/maui/issues/42476)). To go back to the normal color, set the normal color in a [style](../styles.md) and call `ClearValue(DatePicker.TextColorProperty)`.

For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new DatePicker()
    .Width(200)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

## Position

A date picker fills the space that its layout gives it, unless you position it:

```csharp
new DatePicker()
    .CenterHorizontal();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

How wide a date is depends on its `Format` and on the user's language. If you position a date picker instead of letting it fill the width, check that the longest date fits.

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new DatePicker()
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

A date picker without colors of its own follows the theme. In an app without the styles of the app template's *Styles.xaml*, Android currently keeps the old text color when the theme changes while the page is open ([dotnet/maui#37718](https://github.com/dotnet/maui/issues/37718)). To choose the colors, use `AppThemeBinding`, which sets one value for the light theme and one for the dark theme:

```csharp
new DatePicker()
    .AppThemeBinding(DatePicker.TextColorProperty, Colors.Black, Colors.White)
    .AppThemeBinding(DatePicker.BackgroundColorProperty, Colors.WhiteSmoke, Colors.Black);
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<DatePicker>` holds property values that several date pickers share:

```csharp
static class DateStyles
{
    public static Style<DatePicker> Form { get; } = new Style<DatePicker>(
            (DatePicker.FontSizeProperty, 18.0),
            (DatePicker.FormatProperty, "dd MMM yyyy"))
        .AddAppThemeBinding(DatePicker.TextColorProperty, Colors.Black, Colors.White)
        .AddAppThemeBinding(DatePicker.BackgroundColorProperty, Colors.WhiteSmoke, Colors.Black);
}
```

```csharp
new DatePicker()
    .Style(DateStyles.Form);
```

Give each value the type of its property.

To use the style for every date picker of the app, add it in the constructor of your `App` class, after `InitializeComponent()`. It replaces the whole `DatePicker` style in the app template's *Styles.xaml*, including the disabled look:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(DateStyles.Form);
    }

    // Keep the rest of your App class.
}
```

To keep its values, see [Style every control of a type](../styles.md#style-every-control-of-a-type).

A second `Style` call replaces the first one. For more, see [Styles](../styles.md).

## Disable or hide

Bind `IsEnabled` to turn the date picker on and off:

```csharp
new DatePicker()
    .Bind(DatePicker.IsEnabledProperty, static (BookingViewModel vm) => vm.CanEdit);
```

For a value that doesn't change, use `IsEnabled(false)`. `IsVisible(false)` hides the date picker.

## Accessibility and UI tests

Say what the date picker is for, with a visible label next to it or with a hint:

```csharp
new DatePicker()
    .SemanticHint("Chooses the day you arrive")
    .AutomationId("CheckInDatePicker");
```

`AutomationId` is the name that UI tests use to find the date picker. For more, see [Accessibility](../accessibility.md).

## Properties

`DatePicker` itself declares these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `DatePicker` property | Type | In C# Markup |
| --------------------- | ---- | ------------ |
| `CharacterSpacing` | `double` | `new DatePicker { CharacterSpacing = 1 }` |
| `Date` | `DateTime?` | `Bind(...)`, or `new DatePicker { Date = new DateTime(2027, 3, 12) }` |
| `FontAttributes` | `FontAttributes` | `Bold()`, `Italic()`, or `Font(bold: true, italic: true)` |
| `FontAutoScalingEnabled` | `bool` | `new DatePicker { FontAutoScalingEnabled = false }` |
| `FontFamily` | `string` | `Font(family: "OpenSansSemibold")` |
| `FontSize` | `double` | `FontSize(18)` |
| `Format` | `string` | `new DatePicker { Format = "dd MMM yyyy" }` |
| `IsOpen` | `bool` | `new DatePicker { IsOpen = true }` |
| `MaximumDate` | `DateTime?` | `new DatePicker { MaximumDate = DateTime.Today }` |
| `MinimumDate` | `DateTime?` | `new DatePicker { MinimumDate = DateTime.Today }` |
| `TextColor` | `Color` | `TextColor(Colors.Black)` |

## Examples

You can find C# Markup pages in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/tree/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [DatePicker in .NET MAUI](/dotnet/maui/user-interface/controls/datepicker)
- [TimePicker in C# Markup](timepicker.md)
- [Picker in C# Markup](picker.md)
