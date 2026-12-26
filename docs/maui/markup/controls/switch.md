---
title: Switch in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Create a .NET MAUI Switch in C# Markup, bind it to a view model in both directions, react when the user toggles it, and set its colors, size and position.
ms.date: 12/25/2026
---

# Switch in C# Markup

The following page shows a setting with a switch that turns push notifications on or off:

```csharp
using System.ComponentModel;
using CommunityToolkit.Maui.Markup;
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

class NotificationsPage : ContentPage
{
    public NotificationsPage(NotificationsViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new Grid()
            .ColumnDefinitions(Star, Auto)
            .ColumnSpacing(12)
            .Padding(24)
            .Top()
            .Children(
                new Label().Text("Push notifications").FontSize(18)
                    .Row(0).Column(0).CenterVertical(),

                new Switch()
                    .Row(0).Column(1)
                    .SemanticDescription("Push notifications")
                    .Bind(
                        Switch.IsToggledProperty,
                        static (NotificationsViewModel vm) => vm.IsPushEnabled,
                        static (NotificationsViewModel vm, bool isOn) => vm.IsPushEnabled = isOn));
    }
}

class NotificationsViewModel : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler? PropertyChanged;

    public bool IsPushEnabled
    {
        get;
        set { field = value; PropertyChanged?.Invoke(this, new(nameof(IsPushEnabled))); }
    } = true;
}
```

![A settings row with the text Push notifications on the left and a switch that is on at the right](../../images/markup/switch-settings.png)

Each method returns the [`Switch`](xref:Microsoft.Maui.Controls.Switch), so you can chain them. Properties without a method, such as `Shadow`, go in the braces after `new Switch`. [Properties](#properties) lists the switch's own properties.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Label

A `Switch` shows no text. Put a [`Label`](label.md) next to it, as in the first sample. Screen readers don't connect the two by themselves, so also give the switch a `SemanticDescription`.

## Bindings

`Bind` connects `IsToggled` to a property of the view model. The second lambda saves the user's choice:

```csharp
new Switch()
    .Bind(
        Switch.IsToggledProperty,
        static (SettingsViewModel vm) => vm.IsDarkModeEnabled,
        static (SettingsViewModel vm, bool isOn) => vm.IsDarkModeEnabled = isOn);
```

Without the second lambda, the user's change doesn't reach the view model. The switch changes when the view model raises `PropertyChanged`.

In this sample and the next ones, `SettingsViewModel` stands for your own view model. It must be the switch's binding context: set it as the `BindingContext` of the page, as in the first sample.

The lambda must name a property, such as `vm.IsMuted`. Logic, such as `!vm.IsMuted`, compiles but throws an `InvalidOperationException`. For a switch that shows the opposite value, add `convert` and `convertBack`:

```csharp
new Switch()
    .Bind(
        Switch.IsToggledProperty,
        static (SettingsViewModel vm) => vm.IsMuted,
        static (SettingsViewModel vm, bool isMuted) => vm.IsMuted = isMuted,
        convert: static (bool isMuted) => !isMuted,
        convertBack: static (bool isSoundOn) => !isSoundOn);
```

For a value that doesn't come from a view model, use `IsToggled`:

```csharp
new Switch()
    .IsToggled(true);
```

For more, see [Bindings](../bindings.md).

## Events

A `Switch` raises `Toggled` when `IsToggled` changes, whether the user, your code or a binding changes it. `OnToggled` adds a handler and returns the switch. The handler can be async:

```csharp
class LocationPage : ContentPage
{
    public LocationPage()
    {
        Content = new Switch()
            .Center()
            .OnToggled(async e =>
            {
                if (e.Value)
                {
                    await DisplayAlertAsync("Location", "Your location is now shared.", "OK");
                }
            });
    }
}
```

`e.Value` is the new value of `IsToggled`.

A `Switch` has no command, and `BindCommand` throws an `ArgumentException` on it. With a view model, bind `IsToggled` and do the work in the setter of the property.

For more, see [Events](../events.md).

## Colors

`OnColor` colors the switch when it's on, `OffColor` when it's off, and `ThumbColor` colors the handle:

```csharp
new Switch()
    .OnColor(Colors.SeaGreen)
    .OffColor(Colors.Gray)
    .ThumbColor(Colors.White);
```

The handle has the same color when the switch is on and off. With a white handle, set `OffColor` too. On Windows in the light theme, the default color of a switch that's off is almost white.

`BackgroundColor` colors the area behind the switch, not the switch. For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new Switch()
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

To draw a larger switch, use `Scale(1.5)`, with a margin for the extra size. `Width` and `Height` may change only the space around it.

## Position

A switch can fill the space that its layout gives it, so position it where you want it:

```csharp
new Switch()
    .End()
    .CenterVertical();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new Switch()
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. The switch changes when the theme changes:

```csharp
new Switch()
    .IsToggled(true)
    .OffColor(Colors.Gray)
    .ThumbColor(Colors.White)
    .AppThemeBinding(Switch.OnColorProperty, Colors.DarkGreen, Colors.SeaGreen);
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<Switch>` holds property values that several switches share:

```csharp
static class SwitchStyles
{
    public static Style<Switch> Setting { get; } = new Style<Switch>(
            (View.VerticalOptionsProperty, LayoutOptions.Center),
            (Switch.OffColorProperty, Colors.Gray),
            (Switch.ThumbColorProperty, Colors.White))
        .AddAppThemeBinding(Switch.OnColorProperty, Colors.DarkGreen, Colors.SeaGreen);
}
```

```csharp
new Switch()
    .Style(SwitchStyles.Setting);
```

Give each value the type of its property.

To use the style for every switch of the app, add it in the constructor of your `App` class, after `InitializeComponent()`. It replaces the whole `Switch` style in the app template's *Styles.xaml*, including the disabled look:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(SwitchStyles.Setting);
    }

    // Keep the rest of your App class.
}
```

To keep its values, see [Style every control of a type](../styles.md#style-every-control-of-a-type).

A second `Style` call replaces the first one.

For more, see [Styles](../styles.md).

## Disable or hide

To disable a switch while a setting isn't available, bind `IsEnabled`:

```csharp
new Switch()
    .Bind(Switch.IsEnabledProperty, static (SettingsViewModel vm) => vm.IsSignedIn);
```

For a value that doesn't change, use `IsEnabled(false)`. `IsVisible(false)` hides the switch.

In the app template's *Styles.xaml*, a disabled switch is gray, also when you set your own colors. If you replace that style, use [visual states](../styles.md#visual-states) to give a disabled switch its own look.

## Accessibility and UI tests

A switch has no text, so tell screen readers what it turns on or off:

```csharp
new Switch()
    .SemanticDescription("Dark mode")
    .SemanticHint("Changes the colors of the app")
    .AutomationId("DarkModeSwitch");
```

`AutomationId` is the name that UI tests use to find the switch. For more, see [Accessibility](../accessibility.md).

## Properties

`Switch` itself declares these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `Switch` property | Type | In C# Markup |
| ----------------- | ---- | ------------ |
| `IsToggled` | `bool` | `Bind(Switch.IsToggledProperty, ...)`, or `IsToggled(true)` |
| `OffColor` | `Color` | `OffColor(Colors.Gray)` |
| `OnColor` | `Color` | `OnColor(Colors.SeaGreen)` |
| `ThumbColor` | `Color` | `ThumbColor(Colors.White)` |

## Examples

You can find a `Switch` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/TogglesAndRangesPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [Switch in .NET MAUI](/dotnet/maui/user-interface/controls/switch)
- [CheckBox in C# Markup](checkbox.md)
