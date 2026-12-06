---
title: Apply a grayscale photo effect
author: bijington
description: Use CameraEffectScenario and SkiaSharp to apply a grayscale filter to a still photo captured by CameraView.
ms.date: 12/06/2026
---

# Apply a grayscale photo effect

Use `CameraEffectScenario` to transform an encoded still photo, for example to apply a filter or add a watermark. The processed image is delivered through `CaptureImage` or the `MediaCaptured` event.

## Implement the effect

1. Complete the [example app setup](index.md#set-up-the-example-app).
1. Install the `SkiaSharp` NuGet package in the app project. The implementation below uses SkiaSharp 3.119.1.
1. Add *GrayscalePhotoScenario.cs* to the project with the implementation below.

Override `ApplyPhotoEffect(Stream photo)`. The toolkit runs the override on a background thread. Use the input stream only during the call and leave it open. Return a readable stream positioned at the beginning of the encoded result. If you return the input stream to deliver the original photo, rewind it if needed. An exception fails a capture that is still waiting for the result.

This example decodes the photo, draws it through a grayscale color matrix, and encodes it as PNG. If your app needs the original EXIF metadata or orientation, handle those explicitly when re-encoding.

```csharp
using System.IO;
using CommunityToolkit.Maui.Core;
using SkiaSharp;

namespace CameraScenariosDemo;

public sealed class GrayscalePhotoScenario : CameraEffectScenario
{
    public override Stream ApplyPhotoEffect(Stream photo)
    {
        using var input = new SKManagedStream(photo, disposeManagedStream: false);
        using var original = SKBitmap.Decode(input)
            ?? throw new InvalidDataException("Unable to decode the captured photo.");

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

        using var image = SKImage.FromBitmap(grayscale);
        using var png = image.Encode(SKEncodedImageFormat.Png, 100)
            ?? throw new InvalidDataException("Unable to encode the filtered photo.");

        return new MemoryStream(png.ToArray(), writable: false);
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

In *MainPage.xaml.cs*, add `using System.IO;` and add the following methods inside `MainPage`.

```csharp
CameraScenario CreateScenario() => new GrayscalePhotoScenario();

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

In `OnStartCameraClicked`, enable `CaptureButton` inside the `if (isPageVisible)` block after `StartCameraPreview` completes. Disable it in `OnDisappearing`. The image source opens a fresh stream from the encoded bytes whenever the image control needs to load them.

## Try it

Run the app, select **Start camera**, and point the camera at a colorful subject. Select **Capture photo**. The grayscale result appears below the button while the live preview continues. Each capture uses the effect assigned when that capture starts, so you can choose a different effect for the next shot while preview is running.
