---
title: TimePicker in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Create a .NET MAUI TimePicker in C# Markup, format the time, bind it to a view model, react when the time changes, and set its look and position.
ms.date: 01/01/2027
---

# TimePicker in C# Markup

The following page shows a `TimePicker` for the time of a daily reminder:

```csharp
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

class ReminderPage : ContentPage
{
    public ReminderPage(ReminderViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout()
            .Spacing(12)
            .Padding(24)
            .Children(
                new Label().Text("Remind me every day at").Bold(),

                new TimePicker()
                    .FontSize(18)
                    .BindTwoWay(
                        TimePicker.TimeProperty,
                        static (ReminderViewModel vm) => vm.ReminderTime),

                new Button()
                    .Text("Save", Colors.White)
                    .BackgroundColor(Colors.DarkGreen)
                    .BindCommand(static (ReminderViewModel vm) => vm.SaveCommand));
    }
}

class ReminderViewModel
{
    public TimeSpan? ReminderTime { get; set; } = new TimeSpan(8, 30, 0);
    public ICommand SaveCommand { get; } = new Command(static () => Console.WriteLine("Saved"));
}
```

![The bold label Remind me every day at above a time picker that shows 8:30 AM, and a dark green Save button](../../images/markup/timepicker-reminder.png)

Each method returns the [`TimePicker`](xref:Microsoft.Maui.Controls.TimePicker), so you can chain them. Properties without a method go in the braces after `new TimePicker`. [Properties](#properties) lists the time picker's own properties.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Time format

`Format` is a [.NET date and time format string](/dotnet/standard/base-types/standard-date-and-time-format-strings), not a `TimeSpan` format. The default, `t`, shows the short time of the user's region, except on Windows. `HH:mm` shows 24 hours:

```csharp
new TimePicker().Format("HH:mm");
```

On Windows, a format with `H` shows 24 hours. Every other format, also the default, currently shows 12 hours. In languages without AM and PM, such as German, 19:05 then shows as `7 05 .` and 7:05 as `7 05` ([dotnet/maui#42474](https://github.com/dotnet/maui/issues/42474)). To show the short time of the user's region there too, set its format on Windows only:

```csharp
using System.Globalization;

var reminderTimePicker = new TimePicker();

if (OperatingSystem.IsWindows())
{
    reminderTimePicker.Format(CultureInfo.CurrentCulture.DateTimeFormat.ShortTimePattern);
}
```

On Android, write exactly `HH:mm` for 24 hours. With `H:mm`, the time picker shows 24 hours, but the clock that it opens currently has AM and PM ([dotnet/maui#42477](https://github.com/dotnet/maui/issues/42477)). On Mac Catalyst, `Format` has no effect.

## Selection

`Time` is a `TimeSpan?`: the time since midnight, less than 24 hours. It's midnight until you set it. Set it with hours and minutes, a `TimeOnly` or a `TimeSpan`:

```csharp
new TimePicker().Time(7, 30);

new TimePicker().Time(new TimeOnly(7, 30));

new TimePicker().Time(new TimeSpan(7, 30, 0));
```

`Time(hours, minutes)` throws an `ArgumentOutOfRangeException` for hours outside 0 to 23 or minutes outside 0 to 59. .NET MAUI ignores a `TimeSpan` outside one day. `null` means that no time is chosen, also when it comes from the view model. Mac Catalyst then shows midnight.

To open the clock from code, keep the time picker in a variable with [`Assign`](../assign-and-invoke.md#assign) and call `IsOpen`:

```csharp
class WakeUpPage : ContentPage
{
    public WakeUpPage()
    {
        Content = new VerticalStackLayout().Children(
            new TimePicker().Assign(out TimePicker wakeUpTimePicker),

            new Button()
                .Text("Choose a time")
                .IsVisible(!OperatingSystem.IsMacCatalyst())
                .OnClicked(() =>
                {
                    if (!OperatingSystem.IsMacCatalyst())
                    {
                        wakeUpTimePicker.IsOpen(true);
                    }
                }));
    }
}
```

`IsOpen(true)` in the chain of the time picker opens the clock when the page appears.

On Windows, `IsOpen` currently doesn't follow the clock ([dotnet/maui#42478](https://github.com/dotnet/maui/issues/42478)). The issue links to a handler that corrects this, which you can copy into your app. Without it:

- `IsOpen` stays `true` after the user closes the clock. To open the clock again, call `IsOpen(false)` and then `IsOpen(true)`.
- `IsOpen(false)` raises `Closed`, but doesn't close an open clock.
- `Opened` and `Closed` aren't raised when the user opens or closes the clock.

On Mac Catalyst, `IsOpen` currently opens nothing ([dotnet/maui#42462](https://github.com/dotnet/maui/issues/42462)). So the sample hides the button there. Keep the `if` too: without it, the build gives the warning [`MCTM022`](../diagnostics.md#mctm022).

## Bindings

`BindTwoWay` connects `Time` to a property of the view model, and saves the user's choice:

```csharp
new TimePicker()
    .BindTwoWay(TimePicker.TimeProperty, static (AlarmViewModel vm) => vm.Alarm);
```

The time picker changes when the view model raises `PropertyChanged`. To run code when the value changes, put it in the setter of your view model property.

`Time` is a `TimeSpan?`, so give the view model property the same type.

In this sample and the next ones, `AlarmViewModel` stands for your own view model. It must be the time picker's binding context: set it as the `BindingContext` of the page, as in the first sample.

The lambda must name a property. Logic in it is a [build error](../diagnostics.md#mctm008). To change the value, add `convert` and `convertBack`. This sample binds to a `TimeOnly?`:

```csharp
new TimePicker()
    .BindTwoWay(
        TimePicker.TimeProperty,
        static (AlarmViewModel vm) => vm.WakeUp,
        convert: static (TimeOnly? time) => time?.ToTimeSpan(),
        convertBack: static (TimeSpan? time) =>
            time is TimeSpan value ? TimeOnly.FromTimeSpan(value) : null);
```

To only show the value, use `Bind` with `mode: BindingMode.OneWay`. To do more with the user's choice than save it, give `Bind` [a second lambda](../bindings.md#bind-with-a-second-lambda).

`TimePicker` has no command property, and `BindCommand` throws an `ArgumentException` on it. For more, see [Bindings](../bindings.md).

## Events

`TimePicker` has the events `TimeSelected`, `Opened` and `Closed`. `TimeSelected` is raised when `Time` changes, whether the user or your code changes it. `OnTimeSelected`, `OnOpened` and `OnClosed` add a handler and return the time picker:

```csharp
class AlarmPage : ContentPage
{
    public AlarmPage()
    {
        Content = new TimePicker()
            .OnTimeSelected(e => Title = e.NewTime?.ToString(@"hh\:mm"));
    }
}
```

For more, see [Events](../events.md).

## Text and fonts

```csharp
new TimePicker()
    .Font(family: "OpenSansSemibold", size: 18);
```

| In C# Markup | Sets |
| ------------ | ---- |
| `TextColor(Colors.Black)` | The color of the time |
| `FontSize(18)` | The font size |
| `Bold()`, `Italic()` | Bold or italic text. The last one wins. For both, use `Font(bold: true, italic: true)`. |
| `Font(family, size, bold, italic)` | Several font properties at once. Each parameter is optional. |
| `FontFamily("OpenSansSemibold")` | The font |
| `FontAttributes(FontAttributes.Bold)` | Bold, italic, both or neither |
| `FontAutoScalingEnabled(false)` | Keeps the font size when the user changes the text size of the device |
| `CharacterSpacing(1)` | Adds space between the characters |

`family` is a font name that your app registers with `ConfigureFonts` in *MauiProgram.cs*. On iOS, bold and italic have no effect on such a font, and the app template's *Styles.xaml* sets one. For more, see [Bold](../text-and-fonts.md#bold).

A `TimePicker` has no `Text` method and no text alignment methods such as `TextCenter`. On Mac Catalyst, the font and `CharacterSpacing` have no effect.

## Colors

Set the text color and the background color together, so that the time is readable in the light and the dark theme:

```csharp
new TimePicker()
    .TextColor(Colors.Black)
    .BackgroundColor(Colors.WhiteSmoke);
```

On Mac Catalyst, .NET MAUI currently ignores the text color ([dotnet/maui#20904](https://github.com/dotnet/maui/issues/20904)). Set no background color there, or the time can be hard to read in the dark theme.

For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new TimePicker()
    .Width(160)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

## Position

A time picker fills the space that its layout gives it, unless you position it:

```csharp
new TimePicker()
    .CenterHorizontal();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

How wide a time is depends on its `Format` and on the user's language. If you position a time picker instead of letting it fill the width, check that the longest time fits.

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new TimePicker()
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

A time picker without colors of its own follows the theme. In an app without the styles of the app template's *Styles.xaml*, Android currently keeps the old text color when the theme changes while the page is open ([dotnet/maui#37718](https://github.com/dotnet/maui/issues/37718)). To choose the colors, pass a `light` and a `dark` value to `TextColor` and `BackgroundColor`:

```csharp
new TimePicker()
    .TextColor(light: Colors.Black, dark: Colors.White)
    .BackgroundColor(light: Colors.WhiteSmoke, dark: Colors.Black);
```

For a property without such a method, use `AppThemeBinding`. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<TimePicker>` holds property values that several time pickers share:

```csharp
static class TimeStyles
{
    public static Style<TimePicker> Form { get; } = new Style<TimePicker>(
            (TimePicker.FontSizeProperty, 18.0),
            (TimePicker.FormatProperty, "HH:mm"))
        .AddAppThemeBinding(TimePicker.TextColorProperty, Colors.Black, Colors.White)
        .AddAppThemeBinding(TimePicker.BackgroundColorProperty, Colors.WhiteSmoke, Colors.Black);
}
```

```csharp
new TimePicker()
    .Style(TimeStyles.Form);
```

Give each value the type of its property.

To use the style for every time picker of the app, add it in the constructor of your `App` class, after `InitializeComponent()`. It replaces the whole `TimePicker` style in the app template's *Styles.xaml*, including the disabled look:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(TimeStyles.Form);
    }

    // Keep the rest of your App class.
}
```

To keep its values, see [Style every control of a type](../styles.md#style-every-control-of-a-type).

A second `Style` call replaces the first one. For more, see [Styles](../styles.md).

## Disable or hide

Bind `IsEnabled` to turn the time picker on and off:

```csharp
new TimePicker()
    .Bind(TimePicker.IsEnabledProperty, static (AlarmViewModel vm) => vm.IsAlarmOn);
```

For a value that doesn't change, use `IsEnabled(false)`. `IsVisible(false)` hides the time picker.

## Accessibility and UI tests

Say what the time picker is for, with a visible label next to it or with a hint:

```csharp
new TimePicker()
    .SemanticHint("Chooses when the alarm rings")
    .AutomationId("AlarmTimePicker");
```

`AutomationId` is the name that UI tests use to find the time picker. For more, see [Accessibility](../accessibility.md).

## Properties

`TimePicker` itself declares these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `TimePicker` property | Type | In C# Markup |
| --------------------- | ---- | ------------ |
| `CharacterSpacing` | `double` | `CharacterSpacing(1)` |
| `FontAttributes` | `FontAttributes` | `FontAttributes(...)`, `Bold()`, `Italic()`, `Font(...)` |
| `FontAutoScalingEnabled` | `bool` | `FontAutoScalingEnabled(false)` |
| `FontFamily` | `string` | `FontFamily("OpenSansSemibold")`, `Font(family: "OpenSansSemibold")` |
| `FontSize` | `double` | `FontSize(18)` |
| `Format` | `string` | `Format("HH:mm")` |
| `IsOpen` | `bool` | `IsOpen(true)`, see [Selection](#selection) |
| `TextColor` | `Color` | `TextColor(Colors.Black)`, `TextColor(light: Colors.Black, dark: Colors.White)` |
| `Time` | `TimeSpan?` | `Time(8, 30)`, or `BindTwoWay(...)` |

## Examples

You can find a `TimePicker` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/PickersPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [TimePicker in .NET MAUI](/dotnet/maui/user-interface/controls/timepicker)
- [DatePicker in C# Markup](datepicker.md)
- [Picker in C# Markup](picker.md)
