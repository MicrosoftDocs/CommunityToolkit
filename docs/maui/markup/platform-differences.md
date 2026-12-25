---
title: Platform and device differences in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Use a different font size, spacing or other value on Android, iOS, Mac Catalyst, Windows, phones and tablets with OnPlatform and OnIdiom in .NET MAUI C# Markup.
ms.date: 12/25/2026
---

# Platform and device differences in C# Markup

`OnPlatform` chooses a value for the platform that your app runs on, and `OnIdiom` for the type of device, such as a phone or a tablet. They do what `{OnPlatform}` and `{OnIdiom}` do in XAML. Each one returns a value, so you can pass it to any method:

```csharp
using CommunityToolkit.Maui.Markup;
using static CommunityToolkit.Maui.Markup.MarkupValues;

class ReadingPage : ContentPage
{
    public ReadingPage()
    {
        Content = new VerticalStackLayout()
            .Spacing(OnIdiom(12.0, tablet: 20))
            .Padding(OnIdiom(16, tablet: 48))
            .Children(
                new Label()
                    .Text("Today's story")
                    .FontSize(OnPlatform(24.0, iOS: 28))
                    .Bold(),

                new Label()
                    .Text("The city library opens its new reading room on Monday.")
                    .FontSize(OnIdiom(16.0, tablet: 20, desktop: 18)));
    }
}
```

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

To use the short names, add `using static CommunityToolkit.Maui.Markup.MarkupValues;` at the top of the file. For the whole project, write `global using static CommunityToolkit.Maui.Markup.MarkupValues;` in one file. Without the line, you get the error CS0305. If your class has its own method with the same name, write `MarkupValues.OnPlatform(...)`.

## OnPlatform

The first value is the default. Then name the platforms that get another value: `android`, `iOS`, `macCatalyst` and `windows`.

```csharp
using static CommunityToolkit.Maui.Markup.MarkupValues;

new Label().Text("Welcome").FontSize(OnPlatform(15.0, android: 16, iOS: 14));
```

- Mac Catalyst doesn't use the `iOS` value, as in XAML. Set `macCatalyst` too.
- C# takes the type of the values from the default. `OnPlatform(15, iOS: 14.5)` doesn't compile, because `15` is an `int`. Write `15.0`.
- `null` and `default` mean that the platform has no value of its own. For zero, write `0` or `Thickness.Zero`.

For another platform, such as Tizen, or to use `null` on one platform, pass pairs of a platform and a value:

```csharp
using static CommunityToolkit.Maui.Markup.MarkupValues;

new Border()
    .Set(
        VisualElement.ShadowProperty,
        OnPlatform(new Shadow { Brush = Colors.Gray }, (DevicePlatform.Android, null)));
```

When the values have different types, name the type of the result:

```csharp
using static CommunityToolkit.Maui.Markup.MarkupValues;

new BoxView().Background(OnPlatform<Brush>(Colors.SeaGreen, windows: Brush.Transparent));
```

## OnIdiom

The first value is the default. Then name the types of device that get another value: `phone`, `tablet`, `desktop`, `tv` and `watch`.

```csharp
using static CommunityToolkit.Maui.Markup.MarkupValues;

new Label().Text("Welcome").Padding(OnIdiom(8, tablet: 24));
```

To use `null` on one type of device, make `null` the default and name the others:

```csharp
using static CommunityToolkit.Maui.Markup.MarkupValues;

Shadow cardShadow = new() { Brush = Colors.Gray };

new Border().Set(
    VisualElement.ShadowProperty,
    OnIdiom<Shadow?>(null, tablet: cardShadow, desktop: cardShadow));
```

## When the values are read

- The value is chosen once, when the code runs.
- All values are created, on every platform and device. To choose between two views, write a condition instead: `View title = DeviceInfo.Platform == DevicePlatform.WinUI ? new Button() : new Label();`
- In a [binding](bindings.md), use `OnPlatform` and `OnIdiom` in `convert`. In the getter, a call that names a value, such as `tablet:`, can fail to compile (error CS9307):

```csharp
using static CommunityToolkit.Maui.Markup.MarkupValues;

new Label().Bind(
    Label.FontSizeProperty,
    getter: static (SettingsViewModel vm) => vm.TextSize,
    convert: static size => size * OnIdiom(1.0, tablet: 1.5));
```

`SettingsViewModel` stands for your own view model.

## Examples

You can find these methods in action in the .NET MAUI Community Toolkit Markup Sample Application: [`OnPlatform`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/SettingsPage.cs) and [`OnIdiom`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/LayoutsPage.cs).

## API

You can find the source code for `OnPlatform` and `OnIdiom` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/MarkupValues.cs).

## See also

- [Size, margin and position](size-and-position.md)
- [Light and dark theme](theming.md)
- [Resources](resources.md)
- [Device information in .NET MAUI](/dotnet/maui/platform-integration/device/information)
