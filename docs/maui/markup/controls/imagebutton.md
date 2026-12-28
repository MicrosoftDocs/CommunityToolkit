---
title: ImageButton in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Create a .NET MAUI ImageButton in C# Markup, give it an icon, run a command or an event handler when it's clicked, and set its look, size and position.
ms.date: 12/25/2026
---

# ImageButton in C# Markup

The following page shows three icon buttons that run commands of their view model:

```csharp
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

class PhotoPage : ContentPage
{
    public PhotoPage(PhotoViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new HorizontalStackLayout()
            .Spacing(16)
            .Center()
            .Children(
                CreateButton("heart.png", "Add to favorites")
                    .BindCommand(static (PhotoViewModel vm) => vm.FavoriteCommand),
                CreateButton("share.png", "Share")
                    .BindCommand(static (PhotoViewModel vm) => vm.ShareCommand),
                CreateButton("delete.png", "Delete")
                    .BindCommand(static (PhotoViewModel vm) => vm.DeleteCommand));
    }

    static ImageButton CreateButton(string icon, string description) =>
        new ImageButton()
            .Source(icon)
            .Size(56)
            .Padding(14, 14)
            .CornerRadius(12)
            .SemanticDescription(description)
            .BackgroundColor(light: Colors.Gainsboro, dark: Color.FromArgb("#262626"));
}

class PhotoViewModel
{
    public ICommand FavoriteCommand { get; } = new Command(static () => Console.WriteLine("Saved"));
    public ICommand ShareCommand { get; } = new Command(static () => Console.WriteLine("Shared"));
    public ICommand DeleteCommand { get; } = new Command(static () => Console.WriteLine("Deleted"));
}
```

![Three square buttons with rounded corners that show a heart, a share and a delete icon](../../images/markup/imagebutton-actions.png)

Each method returns the [`ImageButton`](xref:Microsoft.Maui.Controls.ImageButton), so you can chain them. Properties without a method go in the braces after `new ImageButton`. [Properties](#properties) lists the button's own properties.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Image

`Source` sets the image of the button. Put the file in the *Resources/Images* folder of your project. For an SVG file, use the `.png` extension in your code:

```csharp
new ImageButton()
    .Source("search.png");
```

`Source` also takes a web address and any `ImageSource`.

An icon from an icon font is a `FontImageSource`. `FontFamily` is a font that your app registers with `ConfigureFonts` in *MauiProgram.cs*. Set the `Color`: without one, the icon is white. An image button has no text, so add a description for screen readers:

```csharp
new ImageButton()
    .Source(new FontImageSource()
        .Glyph("\ue87d")
        .FontFamily("MaterialIcons")
        .Size(32)
        .Color(Colors.Crimson))
    .SemanticDescription("Add to favorites");
```

For an image that your app creates or saves, use `SourceFromStream`. You give it a function that opens a new stream each time the image loads:

```csharp
new ImageButton()
    .SourceFromStream(static () => File.OpenRead(
        System.IO.Path.Combine(FileSystem.AppDataDirectory, "avatar.png")))
    .Size(96)
    .SemanticDescription("Change your picture");
```

When you have to await the stream, the function takes a `CancellationToken` and returns a `Task<Stream>`. This image comes from a file in the *Resources/Raw* folder:

```csharp
new ImageButton()
    .SourceFromStream(static _ => FileSystem.OpenAppPackageFileAsync("photo.png"))
    .Size(120, 80)
    .SemanticDescription("Open the photo");
```

When the function returns `null` or throws an exception, the button shows no image, and your app gets no exception.

Give a button with an image from a stream a width, for example with `Size`. On iOS, a centered button with only a height can be 0 wide, so you don't see it.

`Image` and `ImageButton` share these ways to set an image. For caching, downloads with your own `HttpClient`, images from your view model, colors for each theme and the limits on Windows, see [Source](image.md#source) on the `Image` page.

`Aspect` sets how the image fills the button. The values are `AspectFit` (the default), `AspectFill`, `Fill` and `Center`:

```csharp
new ImageButton()
    .Source("photo.png")
    .Aspect(Aspect.AspectFill)
    .Size(120, 80);
```

`Padding` puts space between the edge of the button and its image. `IsOpaque(true)` tells .NET MAUI that it may treat the image as fully opaque when it draws it.

A button with text and an icon is a [`Button`](button.md#icon) with an `ImageSource`.

## Bindings

`Bind` connects a property of the button to a property of the view model. The button changes when the view model raises `PropertyChanged`:

```csharp
new ImageButton()
    .Bind(ImageButton.SourceProperty, static (TrackViewModel vm) => vm.FavoriteIcon);
```

In this sample and the next ones, `TrackViewModel` stands for your own view model. It must be the button's binding context: set it as the `BindingContext` of the page, as in the first sample.

The lambda must name a property, such as `vm.FavoriteIcon` or `vm.Track.Cover`. Logic, such as `!vm.IsBusy`, compiles but throws an `InvalidOperationException`. To change the value, add `convert`:

```csharp
new ImageButton()
    .Bind(
        ImageButton.SourceProperty,
        static (TrackViewModel vm) => vm.IsFavorite,
        convert: static (bool isFavorite) => isFavorite ? "heart.png" : "download.png");
```

For more, see [Bindings](../bindings.md).

## Commands

`BindCommand` runs a command of the view model when the button is clicked:

```csharp
new ImageButton()
    .Source("share.png")
    .BindCommand(static (TrackViewModel vm) => vm.ShareCommand);
```

To pass a parameter to the command, add `parameterGetter`:

```csharp
new ImageButton()
    .Source("delete.png")
    .BindCommand(
        static (TrackViewModel vm) => vm.DeleteCommand,
        parameterGetter: static (TrackViewModel vm) => vm.Title);
```

For a parameter that never changes, set `CommandParameter`:

```csharp
new ImageButton()
    .Source("share.png")
    .CommandParameter("mail")
    .BindCommand(static (TrackViewModel vm) => vm.ShareCommand);
```

### A command that you already have

`Command` sets a command that you already hold, for example from the view model that the page gets in its constructor. Add a second value to pass a parameter:

```csharp
class TrackPage : ContentPage
{
    public TrackPage(TrackViewModel viewModel)
    {
        Content = new ImageButton()
            .Source("share.png")
            .Size(48)
            .Padding(12, 12)
            .Center()
            .SemanticDescription("Share")
            .Command(viewModel.ShareCommand, "mail");
    }
}
```

`Command(command, parameter)` sets the parameter first, so `CanExecute` never gets `null` in its place. `Command` takes an `ICommand`, not a lambda. To run a lambda, use [`OnClicked`](#events). Use `BindCommand` when the command comes from the binding context, or can change.

### Run a command from a list

In a list, the binding context of a button is the item of its row. To run a command of the page's view model, pass the view model as `source`:

```csharp
class PlaylistPage : ContentPage
{
    public PlaylistPage(PlaylistViewModel viewModel)
    {
        Title = "Playlist";

        Content = new CollectionView()
            .ItemsSource(viewModel.Tracks)
            .ItemTemplate(new DataTemplate(() => new HorizontalStackLayout()
                .Children(
                    new ImageButton()
                        .Source("delete.png")
                        .Size(44)
                        .Padding(12, 12)
                        .SemanticDescription("Delete")
                        .BindCommand(
                            static (PlaylistViewModel vm) => vm.DeleteCommand,
                            source: viewModel,
                            parameterGetter: static (Track track) => track.Title),
                    new Label()
                        .CenterVertical()
                        .Bind(Label.TextProperty, static (Track track) => track.Title))));
    }
}
```

To pass the item itself as the parameter, see [Pass the whole item](../commands.md#pass-the-whole-item).

For more, see [Commands](../commands.md).

## Events

`ImageButton` has the events `Clicked`, `Pressed` and `Released`. `OnClicked`, `OnPressed` and `OnReleased` add a handler and return the button. The handler can be async, or return a `Task` as here:

```csharp
class RecipePage : ContentPage
{
    public RecipePage()
    {
        Content = new ImageButton()
            .Source("share.png")
            .Size(48)
            .Padding(12, 12)
            .Center()
            .SemanticDescription("Share")
            .OnClicked(() => Share.RequestAsync("Tomato soup with basil", "Share the recipe"));
    }
}
```

`Pressed` is raised when the finger or the mouse button goes down, and `Released` when it goes up.

For more, see [Events](../events.md).

## Border and corners

`BorderColor` and `BorderWidth` draw a border, and `CornerRadius` rounds all four corners. Set both the color and the width of a border. The *Styles.xaml* of the .NET MAUI app template gives every image button a transparent border with a width of 0, so one of them alone shows nothing:

```csharp
new ImageButton()
    .Source("search.png")
    .Size(48)
    .Padding(12, 12)
    .BorderColor(Colors.Gray)
    .BorderWidth(2)
    .CornerRadius(8);
```

For a round button, set the same width and height, and a `CornerRadius` of half of it:

```csharp
new ImageButton()
    .Source("heart.png")
    .Size(56)
    .Padding(14, 14)
    .CornerRadius(28)
    .SemanticDescription("Add to favorites")
    .BackgroundColor(Colors.Gainsboro);
```

`Shadow(Colors.Gray, offsetY: 4)` adds a shadow, see [Shadow](../appearance.md#shadow).

## Colors

`BackgroundColor` sets one color. `Background` takes a brush, for example a gradient:

```csharp
new ImageButton()
    .Source("download.png")
    .Size(48)
    .Padding(12, 12)
    .CornerRadius(8)
    .Background(new LinearGradientBrush(
        [new GradientStop(Colors.LightYellow, 0), new GradientStop(Colors.Gold, 1)],
        new Point(0, 0),
        new Point(1, 0)));
```

The color of an icon comes from the image file. `Opacity(0.5)` makes the whole button half transparent. For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new ImageButton()
    .Source("search.png")
    .Size(48, 48)
    .Padding(12, 12)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin-padding.md)]

## Position

A button fills the space that its layout gives it, unless you position it:

```csharp
new ImageButton()
    .Source("search.png")
    .Size(48)
    .End()
    .Bottom();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new ImageButton()
    .Source("search.png")
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`BackgroundColor` takes a `light` and a `dark` value. The button changes when the theme changes:

```csharp
new ImageButton()
    .Source("search.png")
    .BackgroundColor(light: Colors.Gainsboro, dark: Color.FromArgb("#262626"));
```

For a different image in each theme, use `AppThemeBinding` with `SourceProperty`:

```csharp
new ImageButton()
    .Size(120, 80)
    .AppThemeBinding(ImageButton.SourceProperty, "photo.png", "dotnet_bot.png");
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<ImageButton>` holds property values that several buttons share:

```csharp
static class ImageButtonStyles
{
    public static Style<ImageButton> Toolbar { get; } = new Style<ImageButton>(
            (ImageButton.WidthRequestProperty, 48.0),
            (ImageButton.HeightRequestProperty, 48.0),
            (ImageButton.PaddingProperty, new Thickness(12)),
            (ImageButton.CornerRadiusProperty, 8))
        .AddAppThemeBinding(ImageButton.BackgroundColorProperty,
            Colors.Gainsboro, Color.FromArgb("#262626"));
}
```

```csharp
new ImageButton()
    .Source("share.png")
    .Style(ImageButtonStyles.Toolbar);
```

Give each value the type of its property. `CornerRadius` is an `int`, so `8.0` is ignored without an error.

To use the style for every image button of the app, add it in the constructor of your `App` class, after `InitializeComponent()`. It replaces the whole `ImageButton` style in the app template's *Styles.xaml*, including the disabled look:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(ImageButtonStyles.Toolbar);
    }

    // Keep the rest of your App class.
}
```

To keep its values, see [Style every control of a type](../styles.md#style-every-control-of-a-type).

### Change the look while pressed

A trigger sets a property while `IsPressed` is `true`:

```csharp
new ImageButton()
    .Source("heart.png")
    .Style(new Style<ImageButton>()
        .Add(new Trigger(typeof(ImageButton))
        {
            Property = ImageButton.IsPressedProperty,
            Value = true,
            Setters = { new Setter { Property = ImageButton.ScaleProperty, Value = 0.9 } }
        }));
```

A second `Style` call replaces the first one. To use both on one button, add the trigger to the shared style.

For more, see [Styles](../styles.md).

## Disable or hide

A button is disabled when the `CanExecute` of its command returns `false`. When that result changes, call `ChangeCanExecute` on the `Command`: `((Command)ShareCommand).ChangeCanExecute()`.

Without a command, bind `IsEnabled`:

```csharp
new ImageButton()
    .Source("share.png")
    .Bind(ImageButton.IsEnabledProperty, static (TrackViewModel vm) => vm.CanShare);
```

For a value that doesn't change, use `IsEnabled(false)`. `IsVisible(false)` hides the button.

To change how a disabled button looks, use [visual states](../styles.md#visual-states).

## Accessibility and UI tests

An image button has no text for a screen reader to read. Always add a description, and a hint when the description isn't enough:

```csharp
new ImageButton()
    .Source("delete.png")
    .SemanticDescription("Delete")
    .SemanticHint("Removes the photo from the album")
    .AutomationId("DeleteButton");
```

`ToolTipText` adds a tooltip that says what the button does. It shows when the pointer rests on the button, and on Android when the user touches and holds it. iPhones and iPads don't show it:

```csharp
new ImageButton()
    .Source("share.png")
    .SemanticDescription("Share")
    .ToolTipText("Share this track");
```

`AutomationId` is the name that UI tests use to find the button. For more, see [Accessibility](../accessibility.md).

## Properties

`ImageButton` itself declares these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `ImageButton` property | Type | In C# Markup |
| ---------------------- | ---- | ------------ |
| `Aspect` | `Aspect` | `Aspect(Aspect.AspectFill)` |
| `BorderColor` | `Color` | `BorderColor(Colors.Gray)` |
| `BorderWidth` | `double` | `BorderWidth(2)` |
| `Command` | `ICommand` | `BindCommand(...)`, or `Command(saveCommand)` |
| `CommandParameter` | `object` | `BindCommand(..., parameterGetter: ...)`, or `CommandParameter("mail")` |
| `CornerRadius` | `int` | `CornerRadius(8)` |
| `IsLoading` | `bool` | Read-only: `true` while the image loads, see [Show a loading indicator](image.md#show-a-loading-indicator) |
| `IsOpaque` | `bool` | `IsOpaque(true)` |
| `IsPressed` | `bool` | Read-only: `true` while the button is pressed |
| `Padding` | `Thickness` | `Padding(12, 12)`, `Paddings(left: 12)` |
| `Source` | `ImageSource` | `Source("search.png")`, or `SourceFromStream(...)` |

## Examples

You can find an `ImageButton` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/ButtonsPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [ImageButton in .NET MAUI](/dotnet/maui/user-interface/controls/imagebutton)
- [Button in C# Markup](button.md)
- [Image in C# Markup](image.md)
