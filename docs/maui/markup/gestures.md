---
title: Gestures in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: React to taps, swipes, pans and pinches on any .NET MAUI view in C# Markup, and run a command of your view model or your own code.
ms.date: 12/31/2026
---

# Gestures in C# Markup

A gesture lets a view that has no click event, such as an `Image`, a `Label` or a `Border`, react to touch. In the following page, a tap on the card runs a command of the view model:

```csharp
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

class TripPage : ContentPage
{
    public TripPage(TripViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new Border()
            .Padding(16)
            .Margin(16)
            .CenterVertical()
            .Content(new VerticalStackLayout()
                .Spacing(8)
                .Children(
                    new Image()
                        .Source("photo.png"),

                    new Label()
                        .FontSize(20)
                        .Bold()
                        .Bind(Label.TextProperty, static (TripViewModel vm) => vm.Title)))
            .BackgroundColor(light: Colors.WhiteSmoke, dark: Colors.DarkSlateGray)
            .Bind(SemanticProperties.DescriptionProperty, static (TripViewModel vm) => vm.Title)
            .SemanticHint("Opens the trip")
            .BindTapGesture(static (TripViewModel vm) => vm.OpenCommand);
    }
}

class TripViewModel
{
    public string Title { get; } = "Three days in the mountains";

    public ICommand OpenCommand { get; } = new Command(static () => Console.WriteLine("Opened"));
}
```

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

C# Markup has these methods for gestures:

| Gesture | Runs a command | Runs your code |
| ------- | -------------- | -------------- |
| Tap or click | [`BindTapGesture`](#bindtapgesture) | [`TapGesture`](#tapgesture) |
| Swipe | [`BindSwipeGesture`](#bindswipegesture) | [`SwipeGesture`](#swipegesture) |
| Pan: move a finger over the view | | [`PanGesture`](#pangesture) |
| Pinch: move two fingers together or apart | | [`PinchGesture`](#pinchgesture) |

They work on every control and layout, but not on a page. A `Span` supports only taps. Each method returns the view, so you can chain it with other methods.

Don't add gestures to controls that already react to touch, such as a [`Button`](controls/button.md), an [`Entry`](controls/entry.md) or a [`Switch`](controls/switch.md). Use their own [commands](commands.md) and [events](events.md).

In the samples below, `PhotoViewModel` stands for your own view model. It must be the binding context of the view: set it as the `BindingContext` of the page, as in the first sample.

## BindTapGesture

`BindTapGesture` runs a command when the user taps the view, or clicks it with a mouse:

```csharp
new Image()
    .Source("photo.png")
    .BindTapGesture(static (PhotoViewModel vm) => vm.OpenCommand);
```

The lambda names the command, such as `vm.OpenCommand`. Logic in the lambda compiles but throws an `InvalidOperationException`.

For a double tap, set `numberOfTapsRequired`:

```csharp
new Image()
    .Source("photo.png")
    .BindTapGesture(static (PhotoViewModel vm) => vm.LikeCommand, numberOfTapsRequired: 2);
```

Windows recognizes no more than two taps.

To pass a parameter to the command, add `parameterGetter`:

```csharp
new Label()
    .Bind(Label.TextProperty, static (PhotoViewModel vm) => vm.Photographer)
    .BindTapGesture(
        static (PhotoViewModel vm) => vm.ShowPhotosCommand,
        parameterGetter: static (PhotoViewModel vm) => vm.Photographer);
```

The command doesn't run while its `CanExecute` returns `false`, but the view doesn't look disabled.

### Tap a row of a list

In a list, the binding context of a view is the item of its row. To run a command of the page's view model, pass the view model as `source`:

```csharp
class AlbumPage : ContentPage
{
    public AlbumPage(AlbumViewModel viewModel)
    {
        Content = new CollectionView()
            .ItemsSource(viewModel.Photos)
            .ItemTemplate(() => new Image()
                .Height(200)
                .Bind(Image.SourceProperty, static (Photo photo) => photo.File)
                .BindTapGesture(
                    static (AlbumViewModel vm) => vm.OpenCommand,
                    source: viewModel,
                    parameterGetter: static (Photo photo) => photo.File));
    }
}
```

To pass the whole item, return it from `parameterGetter`:

```csharp
class FavoritesPage : ContentPage
{
    public FavoritesPage(AlbumViewModel viewModel)
    {
        Content = new CollectionView()
            .ItemsSource(viewModel.Photos)
            .ItemTemplate(() => new Image()
                .Height(200)
                .Bind(Image.SourceProperty, static (Photo photo) => photo.File)
                .BindTapGesture(
                    static (AlbumViewModel vm) => vm.ShareCommand,
                    source: viewModel,
                    parameterGetter: static (Photo photo) => photo));
    }
}
```

To let the user choose rows of a list, you don't need a gesture. Use the [selection of the CollectionView](controls/collectionview.md).

### Read from another object

`source` reads the command from another object than the binding context, and `parameterSource` reads the parameter. Both also take a [relative source](relative-bindings.md), for example in a row whose code doesn't hold the view model. In `BindTapGesture` and `BindSwipeGesture`, `Relative.Self` is the gesture recognizer, not the view. To read the view that has the gesture, use `Relative.Ancestor`:

```csharp
new Image()
    .Source("photo.png")
    .BindTapGesture(
        static (PhotoViewModel vm) => vm.OpenCommand,
        parameterGetter: static (Image image) => image.Source,
        parameterSource: Relative.Ancestor<Image>());
```

### Tap a part of a text

A `Span` in a [`Label`](controls/label.md) can have its own tap, for example to show your terms of use:

```csharp
new Label()
    .FormattedText(
    [
        new Span().Text("By signing up, you accept our "),
        new Span()
            .Text("terms of use")
            .Underline()
            .BindTapGesture(static (PhotoViewModel vm) => vm.ShowTermsCommand),
        new Span().Text(".")
    ]);
```

Don't set `Padding` on a label with a tappable span. With `Padding`, taps on the text currently miss the span on iOS ([dotnet/maui#42422](https://github.com/dotnet/maui/issues/42422)). Use `Margin` instead.

To open a web address, use [`Hyperlink`](controls/label.md#links) instead.

## TapGesture

`TapGesture` runs your code when the user taps the view:

```csharp
class PhotoPage : ContentPage
{
    public PhotoPage()
    {
        Content = new Image()
            .Source("photo.png")
            .TapGesture(HandlePhotoTapped);
    }

    void HandlePhotoTapped()
    {
        Title = "You tapped the photo";
    }
}
```

`TapGesture` also has `numberOfTapsRequired`. Your method gets no parameters. When you need the position of the tap or the mouse button, handle the `Tapped` event of a `TapGestureRecognizer`:

```csharp
class MapPage : ContentPage
{
    public MapPage()
    {
        Content = new Image()
            .Source("photo.png")
            .Invoke(image => image.GestureRecognizers.Add(
                new TapGestureRecognizer().Invoke(tap => tap.Tapped += HandleMapTapped)));
    }

    async void HandleMapTapped(object? sender, TappedEventArgs e)
    {
        if (sender is Image map && e.GetPosition(map) is Point position)
        {
            await DisplayAlertAsync("Map", $"Tap at {position.X:F0}, {position.Y:F0}.", "OK");
        }
    }
}
```

### React to the secondary mouse button

A right click needs a `TapGestureRecognizer` with `Buttons`. `BindCommand` works on it:

```csharp
new Image()
    .Source("photo.png")
    .Invoke(static image => image.GestureRecognizers.Add(
        new TapGestureRecognizer { Buttons = ButtonsMask.Secondary }
            .BindCommand(static (PhotoViewModel vm) => vm.ShowMenuCommand)));
```

This works with a mouse on Android, Mac Catalyst and Windows.

To show a menu on a right click, use the `ContextFlyout` method, which works on Windows and Mac Catalyst. See [Menus](pages/menus.md).

## BindSwipeGesture

`BindSwipeGesture` runs a command when the user swipes over the view:

```csharp
new Image()
    .Source("photo.png")
    .BindSwipeGesture(
        static (PhotoViewModel vm) => vm.NextCommand,
        direction: SwipeDirection.Left);
```

Always pass `direction`. Without it, no swipe is recognized.

`threshold` is the shortest swipe that counts, in device-independent units. The default is 100. iOS and Mac Catalyst currently ignore it ([dotnet/maui#20039](https://github.com/dotnet/maui/issues/20039)).

`BindSwipeGesture` can also pass a parameter to the command, as in [BindTapGesture](#bindtapgesture):

```csharp
new Image()
    .Source("photo.png")
    .BindSwipeGesture(
        static (PhotoViewModel vm) => vm.DeleteCommand,
        parameterGetter: static (PhotoViewModel vm) => vm.File,
        direction: SwipeDirection.Up,
        threshold: 200);
```

For a list with buttons that appear when the user swipes a row, use a [`SwipeView`](controls/swipeview.md).

## SwipeGesture

`SwipeGesture` runs your event handler. Call it once for each direction:

```csharp
class GalleryPage : ContentPage
{
    readonly string[] photos = ["photo.png", "dotnet_bot.png"];
    int index;

    public GalleryPage()
    {
        Content = new Image()
            .Source(photos[index])
            .SwipeGesture(HandleSwiped, SwipeDirection.Left)
            .SwipeGesture(HandleSwiped, SwipeDirection.Right);
    }

    void HandleSwiped(object? sender, SwipedEventArgs e)
    {
        if (sender is Image image)
        {
            int step = e.Direction is SwipeDirection.Left ? 1 : -1;
            index = Math.Clamp(index + step, 0, photos.Length - 1);
            image.Source = photos[index];
        }
    }
}
```

Don't combine directions, such as `SwipeDirection.Left | SwipeDirection.Right`. On iOS and Mac Catalyst, `e.Direction` then has both values, so the handler can't know which way the user swiped.

## PanGesture

`PanGesture` tells you how far the finger moved since the gesture started. This page lets the user move a photo:

```csharp
class PuzzlePage : ContentPage
{
    readonly Image piece;
    double startX, startY;

    public PuzzlePage()
    {
        Content = new Grid()
            .Children(
                new Image()
                    .Source("photo.png")
                    .Size(200, 150)
                    .Center()
                    .Row(0)
                    .Column(0)
                    .Assign(out piece))
            .PanGesture(HandlePanUpdated);
    }

    void HandlePanUpdated(object? sender, PanUpdatedEventArgs e)
    {
        switch (e.StatusType)
        {
            case GestureStatus.Started:
                (startX, startY) = (piece.TranslationX, piece.TranslationY);
                break;

            case GestureStatus.Running:
                piece.TranslationX = startX + e.TotalX;
                piece.TranslationY = startY + e.TotalY;
                break;
        }
    }
}
```

The gesture is on the `Grid`, which doesn't move. To react only to two fingers, add `touchPoints: 2`.

## PinchGesture

`PinchGesture` tells you how much the user zooms in or out. This page zooms a photo to at most four times its size:

```csharp
class ZoomPage : ContentPage
{
    readonly Image photo;
    double startScale = 1;

    public ZoomPage()
    {
        Content = new Grid()
            .Children(
                new Image()
                    .Source("photo.png")
                    .Row(0)
                    .Column(0)
                    .Assign(out photo))
            .PinchGesture(HandlePinchUpdated);
    }

    void HandlePinchUpdated(object? sender, PinchGestureUpdatedEventArgs e)
    {
        switch (e.Status)
        {
            case GestureStatus.Started:
                startScale = photo.Scale;
                break;

            case GestureStatus.Running:
                photo.Scale = Math.Clamp(photo.Scale + ((e.Scale - 1) * startScale), 1, 4);
                break;
        }
    }
}
```

`e.ScaleOrigin` is the point between the two fingers, relative to the view: `0, 0` is its top left corner and `1, 1` its bottom right corner. A view can have only one pinch gesture. A second one throws an `InvalidOperationException`.

## Several gestures on one view

Each call adds a gesture. It doesn't replace an earlier one:

```csharp
new Image()
    .Source("photo.png")
    .BindTapGesture(static (PhotoViewModel vm) => vm.LikeCommand, numberOfTapsRequired: 2)
    .BindSwipeGesture(static (PhotoViewModel vm) => vm.NextCommand, direction: SwipeDirection.Left)
    .BindSwipeGesture(
        static (PhotoViewModel vm) => vm.PreviousCommand,
        direction: SwipeDirection.Right);
```

## Other gestures

.NET MAUI has more gestures, without a method in C# Markup. Add their recognizer with `Invoke`. This image reacts to a long press:

```csharp
new Image()
    .Source("photo.png")
    .Invoke(static image => image.GestureRecognizers.Add(
        new LongPressGestureRecognizer()
            .BindCommand(static (PhotoViewModel vm) => vm.ShowMenuCommand)));
```

| Recognizer | Reacts to |
| ---------- | --------- |
| [`LongPressGestureRecognizer`](/dotnet/maui/fundamentals/gestures/long-press) | A long press |
| [`PointerGestureRecognizer`](/dotnet/maui/fundamentals/gestures/pointer) | A mouse pointer that enters, moves over or leaves the view |
| [`DragGestureRecognizer`, `DropGestureRecognizer`](/dotnet/maui/fundamentals/gestures/drag-and-drop) | Drag and drop |

## Turn a tap off

A disabled view doesn't react to taps. To turn the tap on and off, bind `IsEnabled`:

```csharp
new Image()
    .Source("photo.png")
    .Bind(Image.IsEnabledProperty, static (PhotoViewModel vm) => vm.CanOpen)
    .BindTapGesture(static (PhotoViewModel vm) => vm.OpenCommand);
```

## Accessibility and UI tests

Nothing on the screen says that a view reacts to a gesture. Add a description and a hint for screen readers. A `Border` or a `ContentView` with a hint always needs a description too: on iOS, VoiceOver doesn't read the texts inside it.

```csharp
new Image()
    .Source("photo.png")
    .SemanticDescription("Photo of the mountains")
    .SemanticHint("Opens the photo")
    .AutomationId("TripPhoto")
    .BindTapGesture(static (PhotoViewModel vm) => vm.OpenCommand);
```

Not every user can swipe, pan or pinch. Offer another way to do the same, such as a button. For more, see [Accessibility](accessibility.md).

## Parameters

| Parameter | Use it to |
| --------- | --------- |
| `getter` | Name the command. This is the first lambda. |
| `source` | [Read the command from this object](#read-from-another-object) instead of the binding context |
| `parameterGetter` | Name the parameter of the command |
| `parameterSource` | [Read the parameter from this object](#read-from-another-object) instead of the binding context |
| `numberOfTapsRequired` | Set the number of taps. The default is 1. |
| `direction`, `threshold` | Choose the [swipes](#bindswipegesture) that count |
| `handlers`, `parameterHandlers` | Name the properties yourself, see [Bindings](bindings.md#name-the-properties-yourself) |
| `mode`, `commandBindingMode`, `parameterBindingMode` | Set the [binding mode](bindings.md#binding-mode) |

With a `parameterGetter`, the parameter for the mode of the command is `commandBindingMode`. Without one, it's `mode`.

With `handlers` and without `parameterHandlers`, the parameter of the command is read only when the binding context changes. To follow its changes, also name its property in `parameterHandlers`.

## API

You can find the source code for the gesture methods over on the .NET MAUI Community Toolkit GitHub repository:

- [`BindTapGesture`, `BindSwipeGesture`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/TypedGesturesExtensions.cs)
- [`TapGesture`, `SwipeGesture`, `PanGesture`, `PinchGesture`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/StringGesturesExtensions.cs)

## See also

- [Recognize a tap gesture in .NET MAUI](/dotnet/maui/fundamentals/gestures/tap)
- [Recognize a swipe gesture in .NET MAUI](/dotnet/maui/fundamentals/gestures/swipe)
- [Recognize a pan gesture in .NET MAUI](/dotnet/maui/fundamentals/gestures/pan)
- [Recognize a pinch gesture in .NET MAUI](/dotnet/maui/fundamentals/gestures/pinch)
- [Commands](commands.md)
- [Events](events.md)
