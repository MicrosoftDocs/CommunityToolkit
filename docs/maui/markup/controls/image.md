---
title: Image in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Show a .NET MAUI Image in C# Markup from a file, a web address, a stream or an icon font, play a GIF, bind it to a view model, and react to taps.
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

Each method returns the [`Image`](xref:Microsoft.Maui.Controls.Image), so you can chain them. Properties without a method go in the braces after `new Image`. [Properties](#properties) lists both kinds.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Source

`Source` sets the image to show. For a file, put the image in the *Resources/Images* folder of your project and use its name:

```csharp
new Image().Source("dotnet_bot.png");
```

The file name must be lowercase, start and end with a letter, and contain only letters, digits and underscores. For an SVG file, use the `.png` extension in your code.

`Source` with a file name creates a `FileImageSource`. When your code creates that source itself, set the name with `File`:

```csharp
new Image().Source(new FileImageSource().File("dotnet_bot.png"));
```

### Images from the web

For an image on the web, use its address:

```csharp
new Image()
    .Source("https://aka.ms/campus.jpg")
    .Height(200);
```

Android, iOS and Mac Catalyst keep a copy of the image and show it the next time, even when the image on the web has changed. For an image that changes at the same address, use a `UriImageSource` and turn off the cache of .NET MAUI:

```csharp
new Image().Source(new UriImageSource()
    .Uri(new Uri("https://aka.ms/campus.jpg"))
    .CachingEnabled(false));
```

- `Uri` takes a full address. .NET MAUI ignores a relative one and logs a warning.
- `CachingEnabled` is `true` by default. iOS and Mac Catalyst have a cache of their own too, so they can still show an earlier download with `false`. It depends on the headers that the server sends. To always get the new picture there, the server sends `Cache-Control: no-cache`, or the address changes with the picture, for example with `?v=2`.
- On Windows, .NET MAUI 11 has no image cache, so `CachingEnabled` changes nothing there.
- `CacheValidity` sets how long a cached image stays valid. .NET MAUI 11 uses it only for the icons of map pins, and ignores it for other images.

### Images from a stream

For an image that your app creates or saves, such as a photo the user took, use `SourceFromStream`. You give it a function that opens the stream:

```csharp
new Image()
    .SourceFromStream(static () => File.OpenRead(
        System.IO.Path.Combine(FileSystem.AppDataDirectory, "avatar.png")));
```

When you have to await the stream, the function takes a `CancellationToken` and returns a `Task<Stream>`. This image comes from a file in the *Resources/Raw* folder:

```csharp
new Image()
    .SourceFromStream(static _ => FileSystem.OpenAppPackageFileAsync("photo.png"));
```

For a photo that the user picked, pass `_ => photo.OpenReadAsync()`, where `photo` is a `FileResult`, for example from `MediaPicker`. To download an image with your own `HttpClient`, for example to send a sign-in header, copy the data into a `MemoryStream`:

```csharp
HttpClient httpClient = new();

new Image()
    .SourceFromStream(async token => new MemoryStream(
        await httpClient.GetByteArrayAsync("https://aka.ms/campus.jpg", token)));
```

- .NET MAUI calls the function each time it loads the image, and can close the stream afterwards. Open a new stream in each call. A stream that you opened before works only once.
- When the function returns `null` or throws an exception, you see no image, and your app gets no exception.
- On Windows, the stream must be able to seek. With .NET MAUI 11.0.20 and earlier, a stream that can't, such as the one of `HttpClient.GetStreamAsync`, shows no image.
- `() => ...` runs on a background thread, so it can't touch controls. `_ => ...` normally runs on the UI thread, also after an `await`, so slow work in it freezes the page. Put slow work, such as resizing a picture, into `Task.Run`.
- The token is canceled when the image is no longer needed, for example when `Source` changes before the image has loaded.

`SourceFromStream` sets the image once. For bytes that can change in your view model, bind `Source` and create the image source in `convert`:

```csharp
new Image()
    .Bind(
        Image.SourceProperty,
        static (ProfileViewModel vm) => vm.Avatar,
        convert: static (byte[]? avatar) =>
            avatar is null ? null : ImageSource.FromStream(() => new MemoryStream(avatar)));
```

`ProfileViewModel` stands for your own view model, see [Bindings](#bindings).

### Icons from a font

An icon from an icon font is a `FontImageSource`. `FontFamily` is a font that your app registers with `ConfigureFonts` in *MauiProgram.cs*, and `Glyph` is the character of the icon in that font:

```csharp
new Image()
    .Source(new FontImageSource()
        .Glyph("\ue87d")
        .FontFamily("MaterialIcons")
        .Size(44)
        .Color(Colors.Crimson))
    .SemanticDescription("Favorite");
```

Set a `Color`. Without one, the icon is white, so you can't see it on a white page. `Size` is 30 by default. With `FontAutoScalingEnabled(true)`, the icon follows the text size setting of the device. The default is `false`, and Windows ignores the setting.

To give the icon a color for each theme, use `AppThemeBinding` on the `FontImageSource`:

```csharp
new Image()
    .Source(new FontImageSource()
        .Glyph("\ue87d")
        .FontFamily("MaterialIcons")
        .AppThemeBinding(FontImageSource.ColorProperty, Colors.Crimson, Colors.HotPink))
    .SemanticDescription("Favorite");
```

### Animated images

An animated GIF stands still until `IsAnimationPlaying` is `true`:

```csharp
new Image()
    .Source("loading.gif")
    .IsAnimationPlaying(true);
```

To start and stop it from your view model, bind the property:

```csharp
new Image()
    .Source("loading.gif")
    .Bind(Image.IsAnimationPlayingProperty, static (ProfileViewModel vm) => vm.IsSyncing);
```

When the property changes back to `false`, Android stays on the current frame. iOS, Mac Catalyst and Windows show the first one.

On Windows, a GIF from a web address, a stream or a file outside your app plays as soon as it loads, also without `IsAnimationPlaying`. To stop it, set the property to `true` and back to `false` after the image has loaded.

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

`Shadow(Colors.Gray, offsetY: 4)` adds a shadow, see [Shadow](../appearance.md#shadow).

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

`BackgroundColor` and `Background` also take a `light` and a `dark` value, such as `BackgroundColor(light: Colors.White, dark: Colors.Black)`. For more, see [Light and dark theme](../theming.md).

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

For a picture that is only decoration, hide it from screen readers with `HideFromScreenReader`:

```csharp
new Image()
    .Source("dotnet_bot.png")
    .HideFromScreenReader();
```

`AutomationId` is the name that UI tests use to find the image. For more, see [Accessibility](../accessibility.md).

## Properties

`Image` itself declares these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsVisible`, are in the sections above.

| `Image` property | Type | In C# Markup |
| ---------------- | ---- | ------------ |
| `Aspect` | `Aspect` | `Aspect(Aspect.AspectFill)` |
| `IsAnimationPlaying` | `bool` | `IsAnimationPlaying(true)` |
| `IsLoading` | `bool` | Read-only: `true` while the image loads, see [Show a loading indicator](#show-a-loading-indicator) |
| `IsOpaque` | `bool` | `IsOpaque(true)` |
| `Source` | `ImageSource` | `Source("photo.png")`, or `SourceFromStream(...)` |

## Examples

You can find an `Image` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/ImagesPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [Image in .NET MAUI](/dotnet/maui/user-interface/controls/image)
- [ImageButton in C# Markup](imagebutton.md)
