---
title: Apply a grayscale photo effect
author: bijington
description: Use CameraEffectScenario and SkiaSharp to apply a grayscale filter to a still photo captured by CameraView.
ms.date: 12/06/2026
---

# Apply a grayscale photo effect

Use `CameraEffectScenario` to transform an encoded still photo, for example to apply a filter or add a watermark. The processed image is delivered through `CaptureImage` or the `MediaCaptured` event.

## Implement the effect

Install the `SkiaSharp` NuGet package and override `ApplyPhotoEffect(Stream photo)`. The toolkit runs the override on a background thread. Use the input stream only during the call and leave it open. Return a readable stream positioned at the beginning of the encoded result. If you return the input stream to deliver the original photo, rewind it if needed. An exception fails a capture that is still waiting for the result.

This example decodes the photo, draws it through a grayscale color matrix, and encodes it as PNG. If your app needs the original EXIF metadata or orientation, handle those explicitly when re-encoding.

```csharp
using System.IO;
using CommunityToolkit.Maui.Core;
using SkiaSharp;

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

## Capture the photo

Assign the effect before calling `CaptureImage`. Dispose the returned stream after consuming it.

```csharp
cameraView.Scenario = new GrayscalePhotoScenario();
using Stream photo = await cameraView.CaptureImage(cancellationToken);
```

Each still capture uses the effect assigned when the capture starts. To change the effect for the next photo, assign a different scenario while preview is running.
