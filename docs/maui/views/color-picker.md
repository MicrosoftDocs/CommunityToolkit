---
title: ColorPicker - .NET MAUI Community Toolkit
author: StephaneDelcroix
description: "The ColorPicker shows the selected color and lets the user pick another one with the color picker of the platform."
ms.date: 12/25/2026
---

# .NET MAUI ColorPicker

The `ColorPicker` is a compact control that shows the selected color. When the user taps it, it opens the color picker of the platform:

| Platform | Control | Color picker |
| --- | --- | --- |
| iOS and Mac Catalyst | `UIColorWell` | The system color picker (`UIColorPickerViewController`) |
| Windows | A button that shows a swatch of the color | The WinUI `Microsoft.UI.Xaml.Controls.ColorPicker`, in a flyout, with hexadecimal and channel input |
| Android | A button that shows a swatch of the color | A dialog with a preview, a labeled slider for red, green, blue and opacity, and a hexadecimal field |

The `ColorPicker` adds no dependency to your app.

![Screenshot of an open ColorPicker on iOS and on Android](../images/views/color-picker/color-picker-pickers.png "An open ColorPicker on iOS (left) and Android (right)")

![Screenshot of two ColorPickers on Mac Catalyst](../images/views/color-picker/color-picker-mac-catalyst.png "Two ColorPickers on Mac Catalyst")

## Basic usage

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the ColorPicker

The following example shows how to add a `ColorPicker` that binds its selected color to a view model, and shows that color in a `BoxView`. The view model has a `Color` property `AccentColor`, which raises `PropertyChanged` so that the `BoxView` follows it, and an `ICommand` property `AccentColorChangedCommand`.

```xml
<VerticalStackLayout Spacing="12">
    <toolkit:ColorPicker
        SelectedColor="{Binding AccentColor}"
        SupportsAlpha="False"
        Title="Accent color"
        SelectedColorChangedCommand="{Binding AccentColorChangedCommand}"
        HorizontalOptions="Start" />

    <BoxView HeightRequest="40" Color="{Binding AccentColor}" />
</VerticalStackLayout>
```

`SelectedColor` binds `TwoWay` by default, so the color the user picks updates `AccentColor`. Set `x:DataType` on the page, so that the bindings are compiled and also work in a trimmed app.

### C#

The following example shows how to add a `ColorPicker` in C#.

```csharp
using CommunityToolkit.Maui.Views;

var preview = new BoxView { HeightRequest = 40 };

var colorPicker = new ColorPicker
{
    SelectedColor = Colors.CornflowerBlue,
    SupportsAlpha = true,
    Title = "Choose a background color",
    HorizontalOptions = LayoutOptions.Start
};

colorPicker.SelectedColorChanged += (sender, e) => preview.Color = e.NewColor;

Content = new VerticalStackLayout
{
    Spacing = 12,
    Children = { colorPicker, preview }
};
```

## Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| `SelectedColor` | `Color` | The selected color. This property uses the `TwoWay` binding mode and has a default value of `Colors.Black`. A `null` value is converted to `Colors.Transparent`. |
| `SupportsAlpha` | `bool` | Determines whether the user can choose the opacity of the color. The default value is `true`. |
| `Title` | `string?` | The title of the color picker, which is also the accessible name of the `ColorPicker` when `SemanticProperties.Description` isn't set. |
| `SelectedColorChangedCommand` | `ICommand?` | Executes when `SelectedColor` changes. Its parameter is the new color. It isn't executed when its `CanExecute` returns `false`. |

When `SupportsAlpha` is `false`, the color that the user picks is opaque. A translucent color that your app sets stays translucent until the user picks another color.

A color that the user picks doesn't replace the binding or the `Style` that set `SelectedColor`: later changes of the source or of the `Style` still update the `ColorPicker`.

## Events

The `ColorPicker` defines a `SelectedColorChanged` event, which is raised when `SelectedColor` changes, whether the user picked a color or your app set it.

On iOS, Mac Catalyst and Windows, the color picker updates `SelectedColor` while the user drags in it, so the event is raised for every intermediate color. On Android, `SelectedColor` changes when the user taps **OK** in the dialog.

### SelectedColorChangedEventArgs

Event argument which contains the previous and the new selected color.

#### Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| `OldColor` | `Color` | The previous selected color. |
| `NewColor` | `Color` | The new selected color. |

## Platform notes

- **iOS and Mac Catalyst**: the system color picker can return wide color gamut (Display P3) colors. Their components are clamped to the 0 to 1 range of `Color`.
- **Android**: the hexadecimal field accepts `#AARRGGBB` when `SupportsAlpha` is `true`, and `#RRGGBB` when it's `false`. While its text isn't a valid color, the field shows an error and **OK** is disabled. The slider labels, the label of the hexadecimal field and its error message are in English. **OK** and **Cancel** are Android system strings, so Android picks their language.
- **Windows**: WinUI also has a `ColorPicker`, in `Microsoft.UI.Xaml.Controls`. In a Windows-specific C# file that imports both `Microsoft.UI.Xaml.Controls` and `CommunityToolkit.Maui.Views`, qualify the name or add a `using` alias.
- **Android and Windows**: the dialog or the flyout closes when the handler of the `ColorPicker` is disconnected. On iOS and Mac Catalyst, the system color picker stays open.

## Accessibility

The `ColorPicker` gets its accessible name from `SemanticProperties.Description` and, when that isn't set, from `Title`. `SemanticProperties.Hint` and `ToolTipProperties.Text` also take precedence over the defaults of the `ColorPicker`.

|Platform  |Behavior  |
|---------|---------|
| iOS and Mac Catalyst | VoiceOver reads the name of the `UIColorWell`; UIKit provides its value and opens the system color picker, which is accessible. |
| Android | TalkBack reads the name and the hexadecimal value of the selected color: as the state of the button from Android 11 (API 30), and after the name on earlier versions. In the dialog, each slider and the hexadecimal field has a label. From Android 11, TalkBack reads the value of a slider as a number from 0 to 255 rather than as a percentage. |
| Windows | Narrator reads the name, and the hexadecimal value of the selected color as help text when `SemanticProperties.Hint` isn't set. The tooltip is `Title` when `ToolTipProperties.Text` isn't set. |

## Examples

You can find an example of this feature in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Views/ColorPicker/).

## API

You can find the source code for `ColorPicker` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Views/ColorPicker).
