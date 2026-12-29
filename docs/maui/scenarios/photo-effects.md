---
title: Apply a grayscale photo effect
author: bijington
description: Use CameraPhotoEffect and SkiaSharp to apply a grayscale filter to a still photo captured by CameraView.
ms.date: 12/25/2026
---

# Apply a grayscale photo effect

Use `CameraPhotoEffect` to change each still photo before your app receives it, for example to apply a filter or add a watermark. Assign an instance to `CameraView.PhotoEffect`. The processed image is delivered through `CaptureImage`, `CaptureImageCommand` and the `MediaCaptured` event. A photo effect isn't a scenario: it doesn't affect the preview or video recordings, and it works next to `CameraView.Scenario`.

## Implement the effect

1. Complete the [example app setup](index.md#set-up-the-example-app).
1. Install the `SkiaSharp` NuGet package in the app project. The implementation below uses SkiaSharp 3.119.1.
1. Add *GrayscalePhotoEffect.cs* to the project with the implementation below.

Override `ApplyPhotoEffect(CameraPhoto photo, CancellationToken token)`. It returns a `ValueTask<Stream>`. These rules apply:

- **Input.** `photo.Stream` holds the encoded image (JPEG today; check `photo.ContentType` if your effect handles only some formats), positioned at its start. The toolkit owns it: read it before the returned task completes, and don't dispose it.
- **Result.** Return a readable stream with the encoded result. To deliver the photo unchanged, return `photo.Stream` itself. When you return a new stream, the toolkit disposes the input. It moves a seekable result to its start and gives it to your app, which owns it from then on.
- **Thread.** The toolkit calls the method on a background thread, once for each capture, before it raises `MediaCaptured` and before `CaptureImage` completes. Calls from the same view never overlap. A synchronous effect can return `ValueTask.FromResult`.
- **Cancellation.** The token is canceled when your app cancels the capture or the camera handler disconnects, for example because the page closed. Pass it to the asynchronous calls you make and check it between expensive steps. A canceled capture delivers no photo. If your effect throws `OperationCanceledException` after the capture's token was canceled, `CaptureImage` throws `OperationCanceledException` and the view raises no event.
- **Failure.** If the method throws, the capture fails: the view raises `MediaCaptureFailed` with the exception's message, and `CaptureImage` throws a `CameraException` whose `InnerException` is your exception. If it returns `null`, the capture fails the same way, with the message "The photo effect returned no stream."
- **Orientation.** A photo can store its orientation in metadata (EXIF) instead of rotating its pixels. If your effect decodes and re-encodes the image, apply or copy that orientation, or the result can look sideways.

This example decodes the photo, draws it through a grayscale color matrix, and encodes it as PNG. It doesn't copy EXIF metadata, so a photo that relies on an EXIF orientation can look sideways.

```csharp
using CommunityToolkit.Maui.Core;
using SkiaSharp;

namespace CameraScenariosDemo;

public sealed partial class GrayscalePhotoEffect : CameraPhotoEffect
{
    public override ValueTask<Stream> ApplyPhotoEffect(CameraPhoto photo, CancellationToken token = default)
    {
        using var input = new SKManagedStream(photo.Stream, disposeManagedStream: false);
        using var original = SKBitmap.Decode(input)
            ?? throw new InvalidDataException("Unable to decode the captured photo.");

        token.ThrowIfCancellationRequested();

        using var grayscale = new SKBitmap(original.Width, original.Height);
        using var canvas = new SKCanvas(grayscale);
        float[] matrix =
        [
            0.2126f, 0.7152f, 0.0722f, 0, 0,
            0.2126f, 0.7152f, 0.0722f, 0, 0,
            0.2126f, 0.7152f, 0.0722f, 0, 0,
            0, 0, 0, 1, 0
        ];
        using var filter = SKColorFilter.CreateColorMatrix(matrix);
        using var paint = new SKPaint { ColorFilter = filter };
        canvas.DrawBitmap(original, 0, 0, paint);
        canvas.Flush();

        token.ThrowIfCancellationRequested();

        using var image = SKImage.FromBitmap(grayscale);
        using var png = image.Encode(SKEncodedImageFormat.Png, 100)
            ?? throw new InvalidDataException("Unable to encode the filtered photo.");

        return ValueTask.FromResult<Stream>(new MemoryStream(png.ToArray(), writable: false));
    }
}
```

## Capture and display the photo

In *MainPage.xaml*, change the grid's `RowDefinitions` to `*,Auto,Auto,Auto,Auto`. Add the capture button and image below the status label, inside the grid.

```xaml
<Button x:Name="CaptureButton"
        Grid.Row="3"
        Text="Capture photo"
        IsEnabled="False"
        Clicked="OnCaptureClicked" />
<Image x:Name="CapturedPhoto"
       Grid.Row="4"
       Aspect="AspectFit"
       HeightRequest="180" />
```

In *MainPage.xaml.cs*, add `using System.IO;` next to `using CommunityToolkit.Maui.Views;`. In `OnStartCameraClicked`, change the line that creates the camera to assign the effect instead of a scenario:

```csharp
camera = new CameraView { PhotoEffect = new GrayscalePhotoEffect() };
```

Then add the following method inside `MainPage`.

```csharp
async void OnCaptureClicked(object? sender, EventArgs e)
{
    if (camera is null)
    {
        return;
    }

    CaptureButton.IsEnabled = false;

    try
    {
        using var photo = await camera.CaptureImage(CancellationToken.None);
        using var buffer = new MemoryStream();
        await photo.CopyToAsync(buffer);
        var png = buffer.ToArray();

        if (isPageVisible)
        {
            CapturedPhoto.Source = ImageSource.FromStream(
                () => new MemoryStream(png, writable: false));
            Status.Text = "Grayscale photo captured.";
        }
    }
    catch (Exception ex)
    {
        if (isPageVisible)
        {
            Status.Text = ex.Message;
        }
    }
    finally
    {
        CaptureButton.IsEnabled = isPageVisible;
    }
}
```

In `OnStartCameraClicked`, enable `CaptureButton` next to `Status.Text = "Camera ready.";`. Disable it in `OnDisappearing`. The image source opens a fresh stream from the encoded bytes whenever the image control needs to load them.

## Try it

Run the app, select **Start camera**, and point the camera at a colorful subject. Select **Capture photo**. The grayscale result appears below the button while the live preview continues. Each capture uses the `PhotoEffect` assigned when that capture starts, so you can choose a different effect for the next shot while the preview runs.
