---
title: Image in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Show a .NET MAUI Image in C# Markup from a file or a web address, choose how it fills its space, bind it to a view model, and react to taps.
ms.date: 12/25/2026
---

# Image in C# Markup

The following page shows a photo from the view model above the name and a description of the place:

```csharp
using CommunityToolkit.Maui.Markup;

class DestinationPage : ContentPage
{
    public DestinationPage(DestinationViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout()
            .Spacing(12)
            .Padding(16)
            .Children(
                new Image()
                    .Aspect(Aspect.AspectFill)
                    .Height(220)
                    .SemanticDescription("Two snowy mountains behind green hills")
                    .Bind(Image.SourceProperty, static (DestinationViewModel vm) => vm.Photo),
                new Label().Text("Mountain View Trail").FontSize(22).Bold(),
                new Label().Text("A short walk from the parking lot, open from May to October."));
    }
}

class DestinationViewModel
{
    public string Photo { get; } = "photo.png";
}
```

![A landscape with two snowy mountains, green hills and a yellow sun, above the bold name Mountain View Trail and a short description](../../images/markup/image-destination.png)

Each method returns the [`Image`](xref:Microsoft.Maui.Controls.Image), so you can chain them. Properties without a method, such as `IsAnimationPlaying`, go in the braces after `new Image`. [Properties](#properties) lists both kinds.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Source

`Source` sets the image to show. For a file, put the image in the *Resources/Images* folder of your project and use its name:

```csharp
new Image().Source("dotnet_bot.png");
```

The file name must be lowercase, start and end with a letter, and contain only letters, digits and underscores. For an SVG file, use the `.png` extension in your code.

For an image on the web, use its address:

```csharp
new Image()
    .Source("https://aka.ms/campus.jpg")
    .Height(200);
```

Android, iOS and Mac Catalyst keep a copy of the image and show it the next time, even when the image on the web has changed. To turn off this copy, use a `UriImageSource`:

```csharp
new Image().Source(new UriImageSource
{
    Uri = new Uri("https://aka.ms/campus.jpg"),
    CachingEnabled = false
});
```

iOS and Mac Catalyst can still show an earlier download, because they also follow the caching headers of the server. To always show the new image there, let the server send `Cache-Control: no-cache`, or change the address when the image changes.

For an image that your app creates or saves, such as a photo the user took, read it from a stream:

```csharp
new Image().Source(ImageSource.FromStream(
    static () => File.OpenRead(System.IO.Path.Combine(FileSystem.AppDataDirectory, "avatar.png"))));
```

An icon from an icon font is a `FontImageSource`. `FontFamily` is a font that your app registers with `ConfigureFonts` in *MauiProgram.cs*:

```csharp
new Image().Source(new FontImageSource
{
    FontFamily = "MaterialIcons",
    Glyph = "\ue87d",
    Color = Colors.Crimson,
    Size = 44
});
```

An animated GIF doesn't play until you set `IsAnimationPlaying`:

```csharp
new Image { IsAnimationPlaying = true }
    .Source("loading.gif");
```

### Show a loading indicator

`IsLoading` is `true` while the image loads. Bind an [`ActivityIndicator`](activityindicator.md) to it, with the image as `source`:

```csharp
new Grid()
    .Children(
        new Image()
            .Source("https://aka.ms/campus.jpg")
            .Height(200)
            .Row(0)
            .Column(0)
            .Assign(out Image photo),
        new ActivityIndicator()
            .Center()
            .Row(0)
            .Column(0)
            .Bind(
                ActivityIndicator.IsRunningProperty,
                static (Image image) => image.IsLoading,
                source: photo));
```

## Aspect

`Aspect` sets how the image fills its space:

```csharp
new Image()
    .Source("photo.png")
    .Aspect(Aspect.AspectFill)
    .Height(200);
```

| Value | What you see |
| ----- | ------------ |
| `AspectFit` | The whole image, with empty space at the sides or above and below. This is the default. |
| `AspectFill` | The image fills the space. Parts of it are cut off. |
| `Fill` | The image fills the space and can look stretched. |
| `Center` | The image in its own size, in the center. Parts that don't fit are cut off. |

Without a size from its layout or from you, a large image takes a lot of room. Set a size with `Height`, `Width` or `Size`.

## IsOpaque

`IsOpaque(true)` tells .NET MAUI that it may treat the image as fully opaque when it draws it. The default is `false`:

```csharp
new Image()
    .Source("photo.png")
    .IsOpaque(true);
```

## Bindings

`Bind` connects a property of the image to a property of the view model. The image changes when the view model raises `PropertyChanged`:

```csharp
new Image()
    .Bind(Image.SourceProperty, static (ProfileViewModel vm) => vm.AvatarUrl);
```

In this sample and the next ones, `ProfileViewModel` stands for your own view model. It must be the image's binding context: set it as the `BindingContext` of the page, as in the first sample.

The property can be a `string` with a file name or a web address, a `Uri`, or an `ImageSource`.

The lambda must name a property, such as `vm.AvatarUrl` or `vm.User.AvatarUrl`. Logic, such as `!vm.IsOnline`, compiles but throws an `InvalidOperationException`. To change the value, add `convert`. This image shows a default picture when the user has none:

```csharp
new Image()
    .Bind(
        Image.SourceProperty,
        static (ProfileViewModel vm) => vm.AvatarUrl,
        convert: static (string? url) => url ?? "dotnet_bot.png");
```

For more, see [Bindings](../bindings.md).

## Commands

An image has no `Command`, and `BindCommand` throws an `ArgumentException` on it. To run a command when the user taps the image, use `BindTapGesture`:

```csharp
new Image()
    .Source("photo.png")
    .SemanticDescription("Profile picture")
    .SemanticHint("Opens the photo")
    .BindTapGesture(static (ProfileViewModel vm) => vm.OpenPhotoCommand);
```

To run your own code without a command, use `TapGesture(HandlePhotoTapped)`. `HandlePhotoTapped` is a method without parameters.

For an image that works as a button, use an [`ImageButton`](imagebutton.md). It has `Clicked`, a command and a pressed state.

For more, see [Gestures](../gestures.md).

## Round picture

`ClipToEllipse` cuts the image to an ellipse, so a square image becomes a circle, for example for a profile picture:

```csharp
new Image()
    .Source("photo.png")
    .Aspect(Aspect.AspectFill)
    .Size(80)
    .ClipToEllipse();
```

`ClipToRoundRectangle` rounds the corners:

```csharp
new Image()
    .Source("photo.png")
    .Aspect(Aspect.AspectFill)
    .Size(160, 90)
    .ClipToRoundRectangle(12);
```

To give each corner its own radius, pass four numbers, such as `ClipToRoundRectangle(12, 12, 0, 0)` for round corners at the top.

A clip doesn't always cut the background color of the image, which can keep its square corners. For a line around the image or a round background, put it in a [`Border`](border.md). For other shapes, see [Clip](../appearance.md#clip).

For a shadow, set `Shadow` in the braces after `new Image`, see [Shadow](../appearance.md#shadow).

## Size and margin

```csharp
new Image()
    .Source("dotnet_bot.png")
    .Size(120, 120)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

## Position

An image fills the space that its layout gives it, unless you position it:

```csharp
new Image()
    .Source("dotnet_bot.png")
    .Height(120)
    .CenterHorizontal();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new Image()
    .Source("dotnet_bot.png")
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. Use it to show a different picture in each theme:

```csharp
new Image()
    .Height(120)
    .AppThemeBinding(Image.SourceProperty, "photo.png", "dotnet_bot.png");
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<Image>` holds property values that several images share:

```csharp
static class ImageStyles
{
    public static Style<Image> Thumbnail { get; } = new(
        (Image.AspectProperty, Aspect.AspectFill),
        (Image.WidthRequestProperty, 64.0),
        (Image.HeightRequestProperty, 64.0));
}
```

```csharp
new Image()
    .Source("photo.png")
    .Style(ImageStyles.Thumbnail);
```

Give each value the type of its property. A value of another type can be ignored without an error.

To use the style for every image of the app, add it in the constructor of your `App` class, after `InitializeComponent()`:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(ImageStyles.Thumbnail);
    }

    // Keep the rest of your App class.
}
```

For more, see [Styles](../styles.md).

## Disable or hide

`IsVisible(false)` hides the image. To show it only when the view model has something to show, bind `IsVisible`:

```csharp
new Image()
    .Source("share.png")
    .Bind(Image.IsVisibleProperty, static (ProfileViewModel vm) => vm.IsOnline);
```

## Accessibility and UI tests

A screen reader can't describe a picture by itself. Add a description:

```csharp
new Image()
    .Source("photo.png")
    .SemanticDescription("Two snowy mountains behind green hills")
    .AutomationId("PlacePhoto");
```

For a picture that is only decoration, hide it from screen readers with `AutomationIsInAccessibleTree(false)`:

```csharp
new Image()
    .Source("dotnet_bot.png")
    .AutomationIsInAccessibleTree(false);
```

`AutomationId` is the name that UI tests use to find the image. For more, see [Accessibility](../accessibility.md).

## Properties

`Image` itself declares these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsVisible`, are in the sections above.

| `Image` property | Type | In C# Markup |
| ---------------- | ---- | ------------ |
| `Aspect` | `Aspect` | `Aspect(Aspect.AspectFill)` |
| `IsAnimationPlaying` | `bool` | `new Image { IsAnimationPlaying = true }` |
| `IsLoading` | `bool` | Read-only: `true` while the image loads, see [Show a loading indicator](#show-a-loading-indicator) |
| `IsOpaque` | `bool` | `IsOpaque(true)` |
| `Source` | `ImageSource` | `Source("photo.png")` |

## Examples

You can find an `Image` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/SettingsPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [Image in .NET MAUI](/dotnet/maui/user-interface/controls/image)
- [ImageButton in C# Markup](imagebutton.md)
