---
title: DrawingView - .NET MAUI Community Toolkit
author: VladislavAntonyuk
description: "The DrawingView allows to draw lines, save the image and restore it by settings the list of lines."
ms.date: 12/31/2026
---

# DrawingView

The `DrawingView` provides a surface that allows for the drawing of lines through the use of touch or mouse interaction. The result of a users drawing can be saved out as an image.
A common use case for this is to provide a signature box in an application.

## Basic usage

`DrawingView` allows to set line color, line width and bind to the collection of lines.

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the DrawingView

```xml
<toolkit:DrawingView
            Lines="{Binding MyLines}"
            LineColor="Red"
            LineWidth="5" />
```

Set `x:DataType` on the page, so that the bindings are compiled and also work in a trimmed app. `MyLines` is an `ObservableCollection<IDrawingLine>` property of the view model.

### C#

```csharp
using System.Collections.ObjectModel;
using CommunityToolkit.Maui.Core;
using CommunityToolkit.Maui.Views;

var drawingView = new DrawingView
{
    Lines = new ObservableCollection<IDrawingLine>(),
    LineColor = Colors.Red,
    LineWidth = 5
};
```

The following screenshot shows the resulting DrawingView on Android:

![Screenshot of an DrawingView on Android](../images/views/drawingview-android.gif "DrawingView on Android")

## MultiLine usage

By default `DrawingView` supports only 1 line. To enable `MultiLine` set `IsMultiLineModeEnabled` to true. Make sure `ShouldClearOnFinish` is false.

### XAML

```xaml
<toolkit:DrawingView
            Lines="{Binding MyLines}"
            IsMultiLineModeEnabled="true"
            ShouldClearOnFinish="false" />
```

### C#

```csharp
using System.Collections.ObjectModel;
using CommunityToolkit.Maui.Core;
using CommunityToolkit.Maui.Views;

var drawingView = new DrawingView
{
    Lines = new ObservableCollection<IDrawingLine>(),
    IsMultiLineModeEnabled = true,
    ShouldClearOnFinish = false,
};
```

The following screenshot shows the resulting DrawingView on Android:

![Screenshot of an DrawingView with multi-line on Android](../images/views/drawingview-multiline-android.gif "DrawingView on Android")

## Saving the result out to an image

The .NET MAUI Community Toolkit offers several options for saving the resulting drawing out to an image, these options are as follows:

### Saving from the `DrawingView`

The `DrawingView` provides the `GetImageStream` method that will generate an image and return the contents in a `Stream`.

The following example will export the drawing to an image at a desired width of 400 and a desired height of 300. The desired dimensions will be adjusted to make sure the aspect ratio of the drawing is retained.

```csharp
await drawingView.GetImageStream(desiredWidth: 400, desiredHeight: 300);
```

> [!NOTE]
> When the image is scaled to fit the desired size, its size is rounded to whole pixels, so the side that limits the scale is exactly the desired size on Android, iOS, Mac Catalyst and Windows. On Android, earlier versions could give an image one pixel smaller than the desired size.

> [!NOTE]
> By default the `GetImageStream` method will return an image that contains the lines drawn, this will not match the full surface that user sees. In order to generate an image that directly matches the surface displayed in the application the `GetImageStream` method with the `DrawingViewOutputOption` parameter must be used.

The following example shows how to generate an image that directly matches the DrawingView surface displayed in an application:

```csharp
using CommunityToolkit.Maui.Core;

await drawingView.GetImageStream(desiredWidth: 400, desiredHeight: 300, imageOutputOption: DrawingViewOutputOption.FullCanvas);
```

### Saving from the `DrawingViewService`

Using the `DrawingView` methods can make it difficult to build an application using the MVVM pattern, to help deal with this the .NET MAUI Community Toolkit also provides the `DrawingViewService` class that will also allow the ability to generate an image stream.

#### `ImageLineOptions.JustLines`

The following example shows how to generate an image stream of a desired width of 1920 and height of 1080 and a blue background. Developers can use the `ImageLineOptions.JustLines` method to provide suitable options to only export the lines drawn. To export the entire canvas see [`ImageLineOptions.FullCanvas`](./DrawingView.md#imagelineoptionsfullcanvas)

```csharp
using CommunityToolkit.Maui.Core.Views;

await using var stream = await DrawingViewService.GetImageStream(
    ImageLineOptions.JustLines(MyLines, new Size(1920, 1080), Brush.Blue));
```

#### `ImageLineOptions.FullCanvas`

In order to generate an image that directly matches the DrawingView surface the `ImageLineOptions.FullCanvas` method can be used as follows.

```csharp
using CommunityToolkit.Maui.Core.Views;

await using var stream = await DrawingViewService.GetImageStream(
    ImageLineOptions.FullCanvas(MyLines, new Size(1920, 1080), Brush.Blue, new Size(CanvasWidth, CanvasHeight)));
```

For the purpose of this example the `CanvasWidth` and `CanvasHeight` properties have been data bound to the `Width` and `Height` properties of the `DrawingView` respectively. For the full solution please refer to the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Views/DrawingViewPage.xaml).

## Pointer handling

A line that is released outside the `DrawingView` still ends with `DrawingLineCompleted`. If the system takes the pointer away, the line ends with `DrawingLineCancelled`. On Windows, a line follows the pointer that started it: while it is drawn, another pointer (a second finger, a palm or a pen) doesn't start a new line and doesn't extend, end or cancel the line.

> [!NOTE]
> Earlier versions of the Windows `DrawingView` never ended a line that was released outside the view, and a second pointer (a palm or a pen) started a new line that replaced the first. Apps that handled these cases themselves can remove that code.

The user can't draw on a `DrawingView` while it is disabled, which is while its own `IsEnabled` or that of a parent is `false`. If it is disabled while a line is drawn, that line is removed and ends with `DrawingLineCancelled`. A line that is already completed isn't cancelled, so you can disable the `DrawingView` in a `DrawingLineCompleted` handler, for example to accept only one line. Through CommunityToolkit.Maui v18.0.0, the user could still draw on a disabled `DrawingView` on Android, iOS and Mac Catalyst.

## Handle event when Drawing Line Completed

`DrawingView` allows to subscribe to the events like `DrawingLineCompleted`. The corresponding command `DrawingLineCompletedCommand` is also available.

### XAML

```xaml
<toolkit:DrawingView
            Lines="{Binding MyLines}"
            DrawingLineCompletedCommand="{Binding DrawingLineCompletedCommand}"
            DrawingLineCompleted="OnDrawingLineCompletedEvent" />
```

Set `x:DataType` on the page, so that the bindings are compiled and also work in a trimmed app. `OnDrawingLineCompletedEvent` is a method in the code-behind with the parameters `object? sender` and `DrawingLineCompletedEventArgs e`.

### C#

```csharp
using System.Collections.ObjectModel;
using CommunityToolkit.Maui.Core;
using CommunityToolkit.Maui.Views;

var gestureImage = new Image { HeightRequest = 200, WidthRequest = 200 };
var drawingView = new DrawingView
{
    Lines = new ObservableCollection<IDrawingLine>(),
    DrawingLineCompletedCommand = new Command<IDrawingLine>(async (line) =>
    {
        var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));

        var stream = await line.GetImageStream(gestureImage.Width, gestureImage.Height, Colors.Gray.AsPaint(), cts.Token);
        gestureImage.Source = ImageSource.FromStream(() => stream);
    })
};
drawingView.DrawingLineCompleted += async (s, e) =>
{
    var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));

    var stream = await e.LastDrawingLine.GetImageStream(gestureImage.Width, gestureImage.Height, Colors.Gray.AsPaint(), cts.Token);
    gestureImage.Source = ImageSource.FromStream(() => stream);
};
```

## Use within a ScrollView

When using the `DrawingView` inside a `ScrollView` the touch interaction with the `ScrollView` can sometimes be intercepted on iOS. This can be prevented by setting the `ShouldDelayContentTouches` property to `false` on iOS as per the following example:

```xaml
<ContentPage
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
    xmlns:ios="clr-namespace:Microsoft.Maui.Controls.PlatformConfiguration.iOSSpecific;assembly=Microsoft.Maui.Controls">

    <ScrollView ios:ScrollView.ShouldDelayContentTouches="false">

        <toolkit:DrawingView HeightRequest="200" />

    </ScrollView>

</ContentPage>
```

For more information please refer to [ScrollView content touches](/dotnet/maui/ios/platform-specifics/scrollview-content-touches).

## Advanced usage

To get the full benefits, the `DrawingView` provides the methods to get the image stream of the drawing lines.
### XAML

```xml
<toolkit:DrawingView
            x:Name="DrawingViewControl"
            Lines="{Binding MyLines}"
            IsMultiLineModeEnabled="true"
            ShouldClearOnFinish="false"
            DrawingLineCompletedCommand="{Binding DrawingLineCompletedCommand}"
            DrawingLineCompleted="OnDrawingLineCompletedEvent"
            LineColor="Red"
            LineWidth="5"
            HorizontalOptions="Fill"
            VerticalOptions="Fill">
            <toolkit:DrawingView.Background>
                    <LinearGradientBrush StartPoint="0,0"
                                         EndPoint="0,1">
                        <GradientStop Color="Blue"
                                      Offset="0"/>
                        <GradientStop Color="Yellow"
                                      Offset="1"/>
                    </LinearGradientBrush>
            </toolkit:DrawingView.Background>
</toolkit:DrawingView>
```

Set `x:DataType` on the page, so that the bindings are compiled and also work in a trimmed app.

### C#

```csharp
using System.Collections.ObjectModel;
using CommunityToolkit.Maui.Core;
using CommunityToolkit.Maui.Core.Views;
using CommunityToolkit.Maui.Views;

var gestureImage = new Image { HeightRequest = 200, WidthRequest = 200 };
var drawingView = new DrawingView
{
    Lines = new ObservableCollection<IDrawingLine>(),
    IsMultiLineModeEnabled = true,
    ShouldClearOnFinish = false,
    DrawingLineCompletedCommand = new Command<IDrawingLine>(async (line) =>
    {
        var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));

        var stream = await line.GetImageStream(gestureImage.Width, gestureImage.Height, Colors.Gray.AsPaint(), cts.Token);
        gestureImage.Source = ImageSource.FromStream(() => stream);
    }),
    LineColor = Colors.Red,
    LineWidth = 5,
    Background = Brush.LightYellow
};
drawingView.DrawingLineCompleted += async (s, e) =>
{
    var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));

    var stream = await e.LastDrawingLine.GetImageStream(gestureImage.Width, gestureImage.Height, Colors.Gray.AsPaint(), cts.Token);
    gestureImage.Source = ImageSource.FromStream(() => stream);
};

// get stream from lines collection
var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));
var lines = drawingView.Lines;
var stream1 = await DrawingView.GetImageStream(
                ImageLineOptions.JustLines(lines, new Size(gestureImage.Width, gestureImage.Height), Colors.Black.AsPaint()),
                cts.Token);

// get stream from the current DrawingView
var stream2 = await drawingView.GetImageStream(gestureImage.Width, gestureImage.Height, cts.Token);
```

## Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| Lines | `ObservableCollection<IDrawingLine>` | Collection of `IDrawingLine` that are currently on the `DrawingView`. The default is an empty collection. This property uses the `TwoWay` binding mode. |
| IsMultiLineModeEnabled | `bool` | Toggles multi-line mode. The default value is `false`. When true, multiple lines can be drawn on the `DrawingView` while the tap/click is released in-between lines. Note: when `ShouldClearOnFinish` is also enabled, the lines are cleared after the tap/click is released. Additionally, `DrawingLineCompletedCommand` will be fired after each line that is drawn. |
| ShouldClearOnFinish | `bool` | Indicates whether the `DrawingView` is cleared after releasing the tap/click and a line is drawn. The default value is `false`. Note: when `IsMultiLineModeEnabled` is also enabled, this might cause unexpected behavior. |
| DrawingLineStartedCommand | `ICommand` | This command is invoked whenever the drawing of a line on the `DrawingView` has started. Its parameter is the `PointF` where the line starts. |
| DrawingLineCancelledCommand | `ICommand` | This command is invoked whenever the drawing of a line on the `DrawingView` has cancelled. Its parameter is `null`. |
| DrawingLineCompletedCommand | `ICommand` | This command is invoked whenever the drawing of a line on the `DrawingView` has completed. Its parameter is the drawn `IDrawingLine`. Note that this is fired after the tap or click is lifted. When `IsMultiLineModeEnabled` is enabled this command is fired multiple times. |
| PointDrawnCommand | `ICommand` | This command is invoked whenever the drawing of a point on the `DrawingView` has completed. Its parameter is the `PointF`. |
| DrawingLineStarted | `EventHandler<DrawingLineStartedEventArgs>` | `DrawingView` event occurs when drawing line started. |
| DrawingLineCancelled | `EventHandler<EventArgs>` | `DrawingView` event occurs when drawing line cancelled. |
| DrawingLineCompleted | `EventHandler<DrawingLineCompletedEventArgs>` | `DrawingView` event occurs when drawing line completed. |
| PointDrawn | `EventHandler<PointDrawnEventArgs>` | `DrawingView` event occurs when point drawn. |
| LineColor | `Color` | The color that is used by default to draw a line on the `DrawingView`. The default value is `Colors.Black`. |
| LineWidth | `float` | The width that is used by default to draw a line on the `DrawingView`. The default value is `5`. |
| DrawAction | `Action<ICanvas, RectF>?` | Your own drawing on the `DrawingView`, above the background and below the lines. The default value is `null`. |

### DrawingLine

The `DrawingLine` contains the list of points and allows configuring each line style individually.

#### Properties

|Property  |Type  |Description  |Default value
|---------|---------|---------|---------|
| LineColor | `Color` | The color that is used to draw the line on the `DrawingView`. | `Colors.Black` |
| LineWidth | `float` | The width that is used to draw the line on the `DrawingView`. | `5` |
| Points | `ObservableCollection<PointF>` | The collection of `PointF` that makes the line. | `new()` |
| Granularity | `int` | The granularity of this line. Min value is 5. The higher the value, the smoother the line, the slower the program. | `5` |
| ShouldSmoothPathWhenDrawn | `bool` | Enables or disables if this line is smoothed (anti-aliased) when drawn. | `true` |

#### Custom IDrawingLine

There are 3 steps to replace the default `DrawingLine` with the custom implementation:
1. Create a custom class which implements `IDrawingLine`. The shortest way is to derive from `DrawingLine`:
    ```csharp
    using CommunityToolkit.Maui.Core.Views;

    public class MyDrawingLine : DrawingLine;
    ```
1. Create a custom class which implements `IDrawingLineAdapter`:
    ```csharp
    using CommunityToolkit.Maui.Core;
    using CommunityToolkit.Maui.Core.Handlers;
    using CommunityToolkit.Maui.Core.Views;

    public class MyDrawingLineAdapter : IDrawingLineAdapter
    {
        public IDrawingLine ConvertMauiDrawingLine(MauiDrawingLine mauiDrawingLine) => new MyDrawingLine
        {
            Points = mauiDrawingLine.Points,
            LineColor = mauiDrawingLine.LineColor,
            LineWidth = mauiDrawingLine.LineWidth,
            Granularity = mauiDrawingLine.Granularity,
            ShouldSmoothPathWhenDrawn = mauiDrawingLine.ShouldSmoothPathWhenDrawn
        };
    }
    ```
1. Set the custom `IDrawingLineAdapter` on the `IDrawingViewHandler` of your `DrawingView`:
    ```csharp
    using CommunityToolkit.Maui.Core.Handlers;

    drawingView.HandlerChanged += (sender, e) =>
    {
        if (drawingView.Handler is IDrawingViewHandler handler)
        {
            handler.SetDrawingLineAdapter(new MyDrawingLineAdapter());
        }
    };
    ```

### DrawingLineStartedEventArgs

Event argument which contains last drawing point.

#### Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| Point | `PointF` | Last drawing point. |


### DrawingLineCompletedEventArgs

Event argument which contains last drawing line.

#### Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| LastDrawingLine | `IDrawingLine` | Last drawing line. |

### PointDrawnEventArgs

Event argument which contains last drawing point.

#### Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| Point | `PointF` | Last drawing point. |

## Methods

|Method  |Description  |
|---------|---------|
| GetImageStream | Retrieves a `Stream` containing an image of the `Lines` that are currently drawn on the `DrawingView`. |
| GetImageStream (static) | Retrieves a `Stream` containing an image of the collection of `IDrawingLine` that is provided as a parameter. |
| Clear | Removes all lines from `Lines`. |

Without lines, `GetImageStream` returns `Stream.Null`. Check for it before you save or show the image.

## Examples

You can find an example of this feature in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Views/DrawingViewPage.xaml.cs).

## API

You can find the source code for `DrawingView` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Views/DrawingView).
