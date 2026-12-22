---
title: Live preview effects
author: bijington
description: Use CameraPreviewEffect to change what the CameraView live preview shows, for example a grayscale filter, while a scenario keeps scanning.
ms.date: 12/11/2026
---

# Live preview effects

Use `CameraPreviewEffect` to change what the live preview (the viewfinder) shows, for example a grayscale or color filter. Assign an instance to `CameraView.PreviewEffect`. A preview effect isn't a scenario: it runs next to `CameraView.Scenario`, so a view can scan barcodes while it shows a filtered preview.

The effect changes only what the viewfinder shows. Photos, videos and the frames that a scenario analyzes stay unchanged. To give photos the same look, also set `CameraView.PhotoEffect` (see [Apply a grayscale photo effect](photo-effects.md)).

## Platform support

| Platform | Hook to override | Notes |
| --- | --- | --- |
| Android 12 (API 31) and later | `CreateRenderEffect()` | Returns an `Android.Graphics.RenderEffect`, or `null` for an unchanged preview. |
| iOS and Mac Catalyst | `ApplyPreviewEffect(CIImage frame)` | Returns a Core Image `CIImage`, or `null` (or `frame`) for an unchanged frame. |
| Windows | None | Not supported. The type is marked `[UnsupportedOSPlatform("windows")]`, so the build warns you. At run time the view reports a `CameraPreviewEffectException` through `ErrorOccurred`. |

To build without platform warnings (CA1416), mark your effect `[SupportedOSPlatform("android31.0")]` on Android and `[UnsupportedOSPlatform("windows")]`, and create it only after `OperatingSystem.IsAndroidVersionAtLeast(31)` on Android. The examples below do both.

## Implement the effect

Override the hook of each platform you target.

- **Android.** The toolkit calls `CreateRenderEffect()` on the main thread when the viewfinder starts showing the effect, and again after each `InvalidatePreviewEffect()` call. Keep it fast. Return a new `RenderEffect` from each call: the toolkit disposes the returned .NET object after it hands the native effect to the viewfinder. While an effect is set, the viewfinder draws through a `TextureView`. When the viewfinder drew through a `SurfaceView` before, setting the first effect while the preview runs makes the preview blink once.
- **iOS and Mac Catalyst.** The toolkit calls `ApplyPreviewEffect` on the main thread for each drawn frame (up to 30 frames per second). The frame is borrowed: don't keep it after the method returns.

```csharp
using System.Runtime.Versioning;
using CommunityToolkit.Maui.Core;

namespace CameraScenariosDemo;

#if ANDROID
[SupportedOSPlatform("android31.0")]
#endif
[UnsupportedOSPlatform("windows")]
public sealed partial class GrayscalePreviewEffect : CameraPreviewEffect
{
#if ANDROID
    protected override Android.Graphics.RenderEffect? CreateRenderEffect()
    {
        using var matrix = new Android.Graphics.ColorMatrix();
        matrix.SetSaturation(0);
        using var filter = new Android.Graphics.ColorMatrixColorFilter(matrix);
        return Android.Graphics.RenderEffect.CreateColorFilterEffect(filter);
    }
#elif IOS || MACCATALYST
    public override CoreImage.CIImage? ApplyPreviewEffect(CoreImage.CIImage frame)
    {
        using var filter = new CoreImage.CIColorControls { InputImage = frame, Saturation = 0 };
        return filter.OutputImage;
    }
#endif
}
```

## Use it next to a scenario

```csharp
camera.Scenario = CreateScenario();
camera.PhotoEffect = new GrayscalePhotoEffect();

#if ANDROID || IOS || MACCATALYST
if (OperatingSystem.IsIOS() || OperatingSystem.IsMacCatalyst() || OperatingSystem.IsAndroidVersionAtLeast(31))
{
    camera.PreviewEffect = new GrayscalePreviewEffect();
}
#endif
```

`CreateScenario` is the method from [Detect objects in preview frames](object-detection.md#connect-the-detector-to-the-page), and `GrayscalePhotoEffect` comes from [Apply a grayscale photo effect](photo-effects.md).

On iOS 15, a preview effect can't run next to a `PlatformCameraScenario` whose output is an `AVCaptureVideoDataOutput`.

A change applies at once, also while the preview runs. The one exception is turning an effect on during a recording on iOS and Mac Catalyst (see [Recording on iOS and Mac Catalyst](#recording-on-ios-and-mac-catalyst)). Set `PreviewEffect` to `null` to show the unchanged preview.

## Change a setting while the preview runs

When a setting that the effect uses changes, call `InvalidatePreviewEffect()`. It's `protected`: call it from your effect, for example in the setter of a property that the effect reads. You can call it from any thread.

- **Android.** The toolkit calls `CreateRenderEffect()` again on the main thread. Calls made before that update runs share one update.
- **iOS and Mac Catalyst.** `ApplyPreviewEffect` runs for every frame, so a new setting shows with the next frame. The call only matters after `ApplyPreviewEffect` threw: it makes the toolkit call it again.
- It does nothing while no viewfinder shows the effect.

## Threading

Both hooks run on the main thread. `InvalidatePreviewEffect()` is the only member you can call from another thread.

## Recording on iOS and Mac Catalyst

When a `FrameAnalysisCameraScenario` runs, the preview effect shares its video output. Otherwise the toolkit adds its own output while the effect is set. Changing the outputs during a video recording would end the recording, so:

- An effect that you turn on during a recording starts when the recording ends, unless `CameraView.Scenario` is a `FrameAnalysisCameraScenario`.
- Turning the effect off, or swapping it for another effect, applies at once.
- On iOS 15, the effect pauses while a video records and comes back when the recording ends.

## Errors

If the effect can't run here or one of its methods throws, the preview keeps running without it and `CameraView.ErrorOccurred` reports a `CameraPreviewEffectException`. Its `PreviewEffect` property holds the effect that failed.

## See also

- [Camera scenarios](index.md)
- [Apply a grayscale photo effect](photo-effects.md)
