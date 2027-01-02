---
title: DatePicker in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Create a .NET MAUI DatePicker in C# Markup, limit the dates the user can choose, format the date, bind it to a view model, and set its look.
ms.date: 01/01/2027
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

        Content = new VerticalStackLayout()
            .Spacing(12)
            .Padding(24)
            .Children(
                new Label().Text("Date of birth").Bold(),

                new DatePicker()
                    .Format("dd MMM yyyy")
                    .MaximumDate(DateTime.Today)
                    .BindTwoWay(
                        DatePicker.DateProperty,
                        static (BirthdayViewModel vm) => vm.Birthday),

                new Button()
                    .Text("Save", Colors.White)
                    .BackgroundColor(Colors.DarkGreen)
                    .BindCommand(static (BirthdayViewModel vm) => vm.SaveCommand));
    }
}

class BirthdayViewModel
{
    public DateTime? Birthday { get; set; } = new DateTime(1990, 6, 15);
    public ICommand SaveCommand { get; } = new Command(static () => Console.WriteLine("Saved"));
}
```

![The bold label Date of birth above a date picker that shows 15 Jun 1990, and a dark green Save button](../../images/markup/datepicker-birthday.png)

Each method returns the [`DatePicker`](xref:Microsoft.Maui.Controls.DatePicker), so you can chain them. Properties without a method go in the braces after `new DatePicker`. [Properties](#properties) lists the date picker's own properties.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Date range

`MinimumDate` and `MaximumDate` limit what the user can choose. `Range` sets both. This picker accepts dates in the next 30 days:

```csharp
new DatePicker().Range(DateTime.Today, DateTime.Today.AddDays(30));
```

For one limit, use `MinimumDate` or `MaximumDate`, or pass `null` for the other end of `Range`:

```csharp
new DatePicker().MaximumDate(DateTime.Today);
```

The defaults are January 1, 1900, and December 31, 2100. `null` means no limit, but Windows then allows 100 years before or after today. A `Date` outside the range moves to the nearest limit, and a two-way binding can write that date to the view model.

To set both limits, prefer `Range`. .NET MAUI ignores a `MinimumDate` later than the current `MaximumDate`, and a `MaximumDate` earlier than the current `MinimumDate`, so two separate calls can lose a limit. `Range` sets them in an order that works. When its first day is after its last day, it throws an `ArgumentOutOfRangeException`.

Set the limits before you bind `Date`. When a limit that you set later moves the date, a two-way binding writes the new date to the view model, and a one-way binding stops updating the date picker.

`Range`, `MinimumDate` and `MaximumDate` also take `DateOnly` values:

```csharp
new DatePicker().Range(new DateOnly(2027, 1, 1), new DateOnly(2027, 12, 31));
```

On Windows, the date picker currently changes some dates when the page opens. A two-way binding writes the new date to the view model:

- A date before January 1 of the year 100 years ago, such as a date of birth in 1920, becomes that January 1, also with an earlier `MinimumDate` ([dotnet/maui#42469](https://github.com/dotnet/maui/issues/42469)). The issue shows a workaround.
- A date with the `Kind` `Utc` moves one day back in time zones behind UTC ([dotnet/maui#42470](https://github.com/dotnet/maui/issues/42470)). Use a date with the `Kind` `Unspecified`.

Don't use `DateTime.MinValue` as `MinimumDate`: on Windows, it currently crashes the app in time zones ahead of UTC ([dotnet/maui#42468](https://github.com/dotnet/maui/issues/42468)).

If you bind `MinimumDate` or `MaximumDate`, a date that nobody edited can currently change when your page switches to another item, also in the view model ([dotnet/maui#42473](https://github.com/dotnet/maui/issues/42473)). Set the page's `BindingContext` to `null` before the switch, and set it again afterwards.

## Date format

`Format` is a [standard](/dotnet/standard/base-types/standard-date-and-time-format-strings) or [custom](/dotnet/standard/base-types/custom-date-and-time-format-strings) .NET date format string. The default, `d`, shows the short date of the user's region. This format shows a date such as 12 Mar 2027:

```csharp
new DatePicker().Format("dd MMM yyyy");
```

Some formats currently look wrong:

- On Windows, `D` shows only the day of the week, commas disappear, and a format such as `ddd dd/MM/yyyy` shows a wrong date ([dotnet/maui#30154](https://github.com/dotnet/maui/issues/30154)). Formats such as `yyyy-MM-dd` and `dd.MM.yyyy` are right.
- On iOS, a format with `/` shows the names of days and months in English in every language ([dotnet/maui#42475](https://github.com/dotnet/maui/issues/42475)). Use spaces instead, such as `ddd d MMM yyyy`, which is also right on Windows.

On Mac Catalyst, `Format` has no effect. For the default, pass `"d"`, not `null`: with `null`, Android also shows the time.

## Selection

`Date` is today until you set it. The `Date` method takes a `DateTime` or a `DateOnly`, and drops the time of day:

```csharp
new DatePicker().Date(DateTime.Today.AddDays(7));

new DatePicker().Date(new DateOnly(2027, 3, 12));
```

`null` means that no date is chosen, also when it comes from the view model. Mac Catalyst then shows today.

To open the calendar from code, keep the date picker in a variable with [`Assign`](../assign-and-invoke.md#assign) and call `IsOpen`:

```csharp
class ArrivalPage : ContentPage
{
    public ArrivalPage()
    {
        Content = new VerticalStackLayout().Children(
            new DatePicker().Assign(out DatePicker arrivalDatePicker),

            new Button()
                .Text("Choose a date")
                .IsVisible(!OperatingSystem.IsMacCatalyst())
                .OnClicked(() =>
                {
                    if (!OperatingSystem.IsMacCatalyst())
                    {
                        arrivalDatePicker.IsOpen(true);
                    }
                }));
    }
}
```

`IsOpen(true)` in the chain of the date picker opens the calendar when the page appears. On Mac Catalyst, `IsOpen` currently doesn't open or close the calendar ([dotnet/maui#42462](https://github.com/dotnet/maui/issues/42462)). So the sample hides the button there. Keep the `if` too: without it, the build gives the warning [`MCTM022`](../diagnostics.md#mctm022).

## Bindings

`BindTwoWay` connects `Date` to a property of the view model, and saves the user's choice:

```csharp
new DatePicker()
    .BindTwoWay(DatePicker.DateProperty, static (BookingViewModel vm) => vm.CheckIn);
```

The date picker changes when the view model raises `PropertyChanged`. To run code when the value changes, put it in the setter of your view model property.

`Date` is a `DateTime?`, so give the view model property the same type. A date picker has no time of day, so the binding sets the time in your property to midnight.

In this sample and the next ones, `BookingViewModel` stands for your own view model. It must be the date picker's binding context: set it as the `BindingContext` of the page, as in the first sample.

The lambda must name a property. Logic in it is a [build error](../diagnostics.md#mctm008). To change the value, add `convert` and `convertBack`. This sample binds to a `DateOnly?`:

```csharp
new DatePicker()
    .BindTwoWay(
        DatePicker.DateProperty,
        static (BookingViewModel vm) => vm.CheckOut,
        convert: static (DateOnly? day) => day?.ToDateTime(TimeOnly.MinValue),
        convertBack: static (DateTime? date) =>
            date is DateTime value ? DateOnly.FromDateTime(value) : null);
```

To only show the value, use `Bind` with `mode: BindingMode.OneWay`. To do more with the user's choice than save it, give `Bind` [a second lambda](../bindings.md#bind-with-a-second-lambda).

`DatePicker` has no command property, and `BindCommand` throws an `ArgumentException` on it. For more, see [Bindings](../bindings.md).

## Events

`DatePicker` has the events `DateSelected`, `Opened` and `Closed`. `DateSelected` is raised when `Date` changes, whether the user or your code changes it. `OnDateSelected`, `OnOpened` and `OnClosed` add a handler and return the date picker:

```csharp
class CheckInPage : ContentPage
{
    public CheckInPage()
    {
        Content = new DatePicker()
            .OnDateSelected(e => Title = e.NewDate?.ToShortDateString());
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
| `FontFamily("OpenSansSemibold")` | The font |
| `FontAttributes(FontAttributes.Bold)` | Bold, italic, both or neither |
| `FontAutoScalingEnabled(false)` | Keeps the font size when the user changes the text size of the device |
| `CharacterSpacing(1)` | Adds space between the characters |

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

A date picker without colors of its own follows the theme. In an app without the styles of the app template's *Styles.xaml*, Android currently keeps the old text color when the theme changes while the page is open ([dotnet/maui#37718](https://github.com/dotnet/maui/issues/37718)). To choose the colors, pass a `light` and a `dark` value to `TextColor` and `BackgroundColor`:

```csharp
new DatePicker()
    .TextColor(light: Colors.Black, dark: Colors.White)
    .BackgroundColor(light: Colors.WhiteSmoke, dark: Colors.Black);
```

For a property without such a method, use `AppThemeBinding`. For more, see [Light and dark theme](../theming.md).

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
| `CharacterSpacing` | `double` | `CharacterSpacing(1)` |
| `Date` | `DateTime?` | `Date(new DateTime(2027, 3, 12))`, or `BindTwoWay(...)` |
| `FontAttributes` | `FontAttributes` | `FontAttributes(...)`, `Bold()`, `Italic()`, `Font(...)` |
| `FontAutoScalingEnabled` | `bool` | `FontAutoScalingEnabled(false)` |
| `FontFamily` | `string` | `FontFamily("OpenSansSemibold")`, `Font(family: "OpenSansSemibold")` |
| `FontSize` | `double` | `FontSize(18)` |
| `Format` | `string` | `Format("dd MMM yyyy")` |
| `IsOpen` | `bool` | `IsOpen(true)`, see [Selection](#selection) |
| `MaximumDate` | `DateTime?` | `MaximumDate(DateTime.Today)`, or `Range(...)`, see [Date range](#date-range) |
| `MinimumDate` | `DateTime?` | `MinimumDate(DateTime.Today)`, or `Range(...)`, see [Date range](#date-range) |
| `TextColor` | `Color` | `TextColor(Colors.Black)`, `TextColor(light: Colors.Black, dark: Colors.White)` |

## Examples

You can find a `DatePicker` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/PickersPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [DatePicker in .NET MAUI](/dotnet/maui/user-interface/controls/datepicker)
- [TimePicker in C# Markup](timepicker.md)
- [Picker in C# Markup](picker.md)
