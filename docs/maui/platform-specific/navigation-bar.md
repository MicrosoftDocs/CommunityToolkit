---
title: Android NavigationBar - .NET MAUI Community Toolkit
author: bijington
description: The NavigationBar provides the ability to customize the appearance of the Navigation Bar on the Android platform.
ms.date: 12/25/2026
---

# Android NavigationBar

The `NavigationBar` provides the ability to customize the appearance of the [Navigation Bar](https://developer.android.com/design/ui/mobile/guides/foundations/system-bars#navigation-bar) on the Android platform.

The feature provides the ability to set:

## Bar Color

The `Color` property makes it possible to provide any [`Color`](xref:Microsoft.Maui.Graphics.Color) to use in setting the background color of the navigation bar.

Before Android 15 (API 35), the color is the navigation bar color of the window. From Android 15 on, Android draws the window behind the navigation bar and ignores that color, so the toolkit shows the color in a view on top of the window that covers the navigation bar: at the bottom, or, with three-button navigation in landscape, at the right or left edge. The view follows the navigation bar when the window rotates, or when the navigation bar is hidden or shown.

## Bar Style

The `Style` property makes it possible to customize the foreground color of the navigation with the following allowed values:

* `Default` - this is the default. A page that doesn't set `Style` leaves the navigation bar as the system shows it. When you set `Default` yourself, the foreground is light, as with `LightContent`.
* `LightContent` - the foreground will apply the light theme color.
* `DarkContent` - the foreground will apply the dark theme color.

> [!NOTE]
> `Style` changes nothing on Android 7 (API 24 and 25). Light navigation bars need Android 8.0 (API 26).

From Android 15 on, when Android enforces edge-to-edge (Android 16 does for every app that targets it), it forces light navigation bars on a window that has a light background and no navigation bar color of its own, whatever the app asks for. Setting a `Style` gives the window a transparent navigation bar color, which stops that: with three-button navigation, Android then draws a scrim behind the navigation bar that matches the style. With gesture navigation, Android may tint the gesture handle to contrast with what is behind it, whatever the style.

When a page clears its `Color` or `Style` (`ClearValue`), every window that still shows that value gets back the navigation bar color or appearance it had before the `NavigationBar` first changed it.

## Syntax

The following examples show how to use the `NavigationBar` to set the background color to `DarkSlateBlue` and the foreground style to `LightContent`.

![Navigation Bar sample](../images/navigation-bar/navigation-bar-sample.png "Example of the navigation bar feature")

### XAML

#### Including the XAML namespace

> [!NOTE]
> This is a different namespace to the standard toolkit namespace due to the platform specific nature of the feature and its usage.

In order to use this feature in XAML the following `xmlns` needs to be added into your page or view:

```xaml
xmlns:droid="clr-namespace:CommunityToolkit.Maui.PlatformConfiguration.AndroidSpecific;assembly=CommunityToolkit.Maui"
```

Therefore the following:

```xaml
<ContentPage
    x:Class="CommunityToolkit.Maui.Sample.Pages.NavigationBarPage"
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml">

</ContentPage>
```

Would be modified to include the `xmlns` as follows:

```xaml
<ContentPage
    x:Class="CommunityToolkit.Maui.Sample.Pages.NavigationBarPage"
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:droid="clr-namespace:CommunityToolkit.Maui.PlatformConfiguration.AndroidSpecific;assembly=CommunityToolkit.Maui">

</ContentPage>
```

#### Using the NavigationBar

The `NavigationBar` can be used as follows in XAML:

```xaml
<ContentPage 
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:droid="clr-namespace:CommunityToolkit.Maui.PlatformConfiguration.AndroidSpecific;assembly=CommunityToolkit.Maui"
    x:Class="CommunityToolkit.Maui.Sample.Pages.NavigationBarPage"
    droid:NavigationBar.Color="DarkSlateBlue"
    droid:NavigationBar.Style="LightContent">
    
</ContentPage>
```

### C#

The `NavigationBar` can be used as follows in C#:

```csharp
using CommunityToolkit.Maui.Core;
using CommunityToolkit.Maui.PlatformConfiguration.AndroidSpecific;

class NavigationBarPage : ContentPage
{
    public NavigationBarPage()
    {
        this.On<Microsoft.Maui.Controls.PlatformConfiguration.Android>().SetColor(Colors.DarkSlateBlue);
        this.On<Microsoft.Maui.Controls.PlatformConfiguration.Android>().SetStyle(NavigationBarStyle.LightContent);
    }
}
```

## Examples

You can find an example of this feature in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/PlatformSpecific/NavigationBarPage.xaml).

## API

You can find the source code for `NavigationBar` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/PlatformConfiguration/AndroidSpecific/NavigationBar.shared.cs).
