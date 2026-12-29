---
title: Options - .NET MAUI Community Toolkit
author: VladislavAntonyuk
description: CommunityToolkit.Maui.Options allows to customize the CommunityToolkit.Maui.
ms.date: 12/25/2026
---

# CommunityToolkit.Maui.Options

`CommunityToolkit.Maui.Options` allows developers to customize `CommunityToolkit.Maui`. The toolkit may behave differently depending on these settings.

`Options` should be assigned at startup when calling `.UseMauiCommunityToolkit()`:

```cs
using CommunityToolkit.Maui;

var builder = MauiApp.CreateBuilder();
builder.UseMauiCommunityToolkit(options =>
{
    options.SetShouldSuppressExceptionsInConverters(false);
    options.SetShouldSuppressExceptionsInBehaviors(false);
    options.SetShouldSuppressExceptionsInAnimations(false);
});
```

## SetShouldSuppressExceptionsInConverters

When set to `true`, if a converter implementing `CommunityToolkit.Maui.Converters.BaseConverter` throws an `Exception`, the `Exception` will be caught, logged via `Trace.TraceInformation()`, and a predetermined default value will be returned.

Default value is `false`.

### Example
This option is enabled when calling `.UseMauiCommunityToolkit()`:

```csharp
var builder = MauiApp.CreateBuilder();
builder.UseMauiCommunityToolkit(options =>
{
    options.SetShouldSuppressExceptionsInConverters(true);
});
```

### Default Return Values
When set to `true`, a default value will be returned when a `Converter` throws an `Exception`.

Two default values are included:

- `DefaultConvertReturnValue`: returned when `Convert` throws an `Exception`
- `DefaultConvertBackReturnValue`: returned when `ConvertBack` throws an `Exception`. One-way converters don't support it: setting it throws a `NotSupportedException`.

Here is an example setting the default values for `BoolToObjectConverter`:

XAML, with `xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"` on the page:
```xml
<ContentPage.Resources>
    <SolidColorBrush x:Key="TrueColorBrush">Green</SolidColorBrush>
    <SolidColorBrush x:Key="FalseColorBrush">Red</SolidColorBrush>
    <toolkit:BoolToObjectConverter x:Key="BoolToColorBrushConverter" 
                                TrueObject="{StaticResource TrueColorBrush}" 
                                FalseObject="{StaticResource FalseColorBrush}"
                                DefaultConvertReturnValue="{StaticResource FalseColorBrush}"
                                DefaultConvertBackReturnValue="False"/>
</ContentPage.Resources>
```

C#
```csharp
using CommunityToolkit.Maui.Converters;

var boolToColorBrushConverter = new BoolToObjectConverter
{
    TrueObject = new SolidColorBrush(Colors.Green),
    FalseObject = new SolidColorBrush(Colors.Red),
    DefaultConvertReturnValue = new SolidColorBrush(Colors.Red),
    DefaultConvertBackReturnValue = false
};
```

## SetShouldSuppressExceptionsInAnimations
When set to `true`, if an animation run by `AnimationBehavior` throws an `Exception`, the `Exception` will be caught and will be logged via `Trace.TraceInformation()`. Cancelling the token you pass to `AnimateCommand` never throws, with or without this option. From CommunityToolkit.Maui v18.0.0, the option also covers an exception that a `PropertyChanged` handler or the animation's `Easing` throws during the animation, because the animation's `Task` reports it. Through v17.0.0, that exception was thrown inside .NET MAUI's animation loop, where this option could not catch it.

Default value is `false`.

### Example
This option is enabled when calling `.UseMauiCommunityToolkit()`:

```csharp
var builder = MauiApp.CreateBuilder();
builder.UseMauiCommunityToolkit(options =>
{
    options.SetShouldSuppressExceptionsInAnimations(true);
});
```

## SetShouldSuppressExceptionsInBehaviors

When set to `true`, if a `Behavior` implementing `CommunityToolkit.Maui.Behaviors.BaseBehavior` throws an `Exception`, the `Exception` will be caught and will be logged via `Trace.TraceInformation()`. Exceptions of `AnimationBehavior` animations are covered by [SetShouldSuppressExceptionsInAnimations](#setshouldsuppressexceptionsinanimations) instead.

Default value is `false`.

### Example
This option is enabled when calling `.UseMauiCommunityToolkit()`:

```csharp
var builder = MauiApp.CreateBuilder();
builder.UseMauiCommunityToolkit(options =>
{
    options.SetShouldSuppressExceptionsInBehaviors(true);
});
```

## SetPopupDefaults

Sets the default settings of every `Popup`: its `Margin`, `Padding`, `HorizontalOptions`, `VerticalOptions` and `CanBeDismissedByTappingOutsideOfPopup`, the background color for the light and the dark theme, and the `OnInitializing` callback that runs each time a `Popup` is shown. A value that you set on a `Popup` takes precedence over the default values. See [Setting Popup Defaults](views/Popup.md#setting-popup-defaults) for the settings and for which value is used.

### Example

```csharp
var builder = MauiApp.CreateBuilder();
builder.UseMauiCommunityToolkit(options =>
{
    options.SetPopupDefaults(new DefaultPopupSettings
    {
        Margin = 72,
        BackgroundColor = Colors.Orange
    });
});
```

## SetPopupOptionsDefaults

Sets the default `PopupOptions`: the options of a `Popup` that is shown without `PopupOptions`, and the initial values of every `PopupOptions` that you create. See [Setting Popup Defaults](views/Popup.md#setting-popup-defaults).

### Example

```csharp
var builder = MauiApp.CreateBuilder();
builder.UseMauiCommunityToolkit(options =>
{
    options.SetPopupOptionsDefaults(new DefaultPopupOptionsSettings
    {
        PageOverlayColor = Colors.Orange
    });
});
```

## SetShouldUseStatusBarBehaviorOnAndroidModalPage

When set to `true`, the toolkit registers the `DialogFragmentService`, which gives the dialog of a modal page on Android the status bar color and style of the activity, and lays it out like the activity's window. See [Dialog Fragment Service](platform-specific/DialogFragment-customization.md).

Default value is `false`.

### Example

```csharp
var builder = MauiApp.CreateBuilder();
builder.UseMauiCommunityToolkit(options =>
{
    options.SetShouldUseStatusBarBehaviorOnAndroidModalPage(true);
});
```

## SetShouldEnableSnackbarOnWindows

Set it to `true` to use `Snackbar` and `Toast` on Windows. Without it, both throw an `InvalidOperationException` there. Packaged apps also need changes in *Package.appxmanifest*: see [Snackbar](alerts/snackbar.md#platform-specific-initialization).

Default value is `false`.

### Example

```csharp
var builder = MauiApp.CreateBuilder();
builder.UseMauiCommunityToolkit(options =>
{
    options.SetShouldEnableSnackbarOnWindows(true);
});
```
