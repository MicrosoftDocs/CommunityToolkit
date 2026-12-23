---
title: Detect objects in preview frames
author: bijington
description: Use FrameAnalysisCameraScenario to prepare CameraView preview frames for an object detection model.
ms.date: 12/11/2026
---

# Detect objects in preview frames

Use `FrameAnalysisCameraScenario` to detect an object in the live camera feed. This example locates a light-colored card on a dark background using a brightness threshold. It gives you a runnable detector with no additional NuGet package or model file.

## Add the detector

Complete the [example app setup](index.md#set-up-the-example-app), then add *BrightObjectScenario.cs* to the project. The scenario samples the grayscale pixels and reports the smallest rectangle that contains the bright samples. Requiring a minimum number of samples filters out small highlights.

```csharp
using CommunityToolkit.Maui.Core;
using Microsoft.Maui.ApplicationModel;
using Microsoft.Maui.Graphics;

namespace CameraScenariosDemo;

public sealed partial class BrightObjectScenario(Action<Rect?> showResult) : FrameAnalysisCameraScenario
{
    bool isAttached;

    protected override void OnAttached() => isAttached = true;

    protected override void OnDetached() => isAttached = false;

    public override void AnalyzeFrame(CameraFrame frame)
    {
        const int sampleStep = 4;
        const byte brightnessThreshold = 220;
        const int minimumSamples = 50;

        var left = frame.Width;
        var top = frame.Height;
        var right = 0;
        var bottom = 0;
        var brightSamples = 0;

        for (var y = 0; y < frame.Height; y += sampleStep)
        {
            var row = frame.GetRow(y);
            for (var x = 0; x < frame.Width; x += sampleStep)
            {
                if (row[x] < brightnessThreshold)
                {
                    continue;
                }

                left = Math.Min(left, x);
                top = Math.Min(top, y);
                right = Math.Max(right, x);
                bottom = y;
                brightSamples++;
            }
        }

        Rect? bounds = brightSamples >= minimumSamples
            ? new Rect(left, top, right - left + 1, bottom - top + 1)
            : null;

        MainThread.BeginInvokeOnMainThread(() =>
        {
            // A queued callback can run after the preview stopped
            if (isAttached)
            {
                showResult(bounds);
            }
        });
    }
}
```

The default `FrameFormat` is `Gray8`. Each pixel occupies one byte, and `GetRow` accounts for the frame's row stride. Read the frame inside the synchronous `AnalyzeFrame` call and publish only the computed rectangle. The toolkit never calls `AnalyzeFrame` during or after `OnDetached`. The `isAttached` check is still needed, because a callback you queued to the main thread can run after the preview stopped.

## Connect the detector to the page

Add this method inside `MainPage`. It displays the bounding box in camera-frame pixels.

```csharp
CameraScenario CreateScenario() => new BrightObjectScenario(bounds =>
{
    Status.Text = bounds is Rect box
        ? $"Object at ({box.X}, {box.Y}), {box.Width} × {box.Height} pixels"
        : "No bright object detected.";
});
```

## Try it

Run the app, select **Start camera**, and hold a white card against a dark, evenly lit background. Move the card and watch the coordinates change. Remove the card to clear the detection. Reflections and other bright areas can affect the result. Adjust `brightnessThreshold` for the lighting at your test location.

## Use a model-based detector

To detect object categories, replace the thresholding loop with inference from a model that supports your target platforms. Set `FrameFormat` to `CameraFrameFormat.Bgra8888` before starting preview if the model needs color. Resize the pixels and convert the channel order and numeric range to match the model's input. If inference runs asynchronously, copy pixels into app-owned memory with `CopyPixelsTo` before `AnalyzeFrame` returns and keep at most one inference in flight.

To draw boxes over the preview, reverse the model's resize, crop, or padding to recover frame coordinates. Then map those coordinates into the preview using rotation and preview scaling. With the default [`PreviewAspect`](../views/camera-view.md#previewaspect), `AspectFit`, scale by the smaller of the width and height ratios and offset by the bars. With `AspectFill`, scale by the larger ratio and offset by the part that is cut off. This works when the frame and the preview have the same shape. On Android, frames are usually 4:3, so with an `ImageCaptureResolution` of another shape, such as 1920 x 1080, the preview can show only the middle of the frame. Crop the frame coordinates to the preview's shape first. `CameraFrame.Rotation` says how far to rotate the frame clockwise to see the scene upright. Cast it to `int` to get degrees (0, 90, 180 or 270). Many model libraries take that angle as a parameter. Windows currently reports `CameraFrameRotation.None`: the toolkit doesn't follow device rotation there yet.

The toolkit doesn't mirror frames, but a front camera's preview is mirrored on Android, iOS and Mac Catalyst. Check `CameraView.SelectedCamera.Position` to know when to flip your overlay. Update the overlay on the main thread.
