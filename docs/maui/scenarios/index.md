---
title: Camera scenarios
author: bijington
description: Extend CameraView with shared frame analysis, native camera processing, or effects for captured photos.
ms.date: 12/06/2026
---

# Camera scenarios

A scenario adds processing to a [`CameraView`](../views/camera-view.md). Set the bindable `CameraView.Scenario` property to one instance at a time. All scenario types derive from `CameraScenario` in the `CommunityToolkit.Maui.Core` namespace.

| Scenario type | When to use it | Examples |
| --- | --- | --- |
| `FrameAnalysisCameraScenario` | Process preview pixels with shared .NET code. | [Scan barcodes in shared code](shared-barcode-scanning.md), [detect objects in preview frames](object-detection.md) |
| `PlatformCameraScenario` | Integrate a native camera API with the preview session. | [Scan barcodes with platform APIs](platform-barcode-scanning.md) |
| `CameraEffectScenario` | Transform the encoded image from a still capture. | [Apply a grayscale photo effect](photo-effects.md) |

## Configure a scenario

Follow the [CameraView setup and permission steps](../views/camera-view.md#basic-usage). Set a frame analysis or platform scenario before starting the preview. To replace or remove it while preview is running, stop preview, assign the new scenario or `null`, and then restart preview.

The view selects a photo effect when each still capture starts. You can replace the effect between shots while preview is running.

You can assign a scenario in C# or use the `CameraView.Scenario` property element in XAML. This example uses the [grayscale photo effect](photo-effects.md). The `local` prefix maps to your app namespace, and `toolkit` maps to `http://schemas.microsoft.com/dotnet/2022/maui/toolkit`.

```xaml
<toolkit:CameraView x:Name="Camera">
    <toolkit:CameraView.Scenario>
        <local:GrayscalePhotoScenario />
    </toolkit:CameraView.Scenario>
</toolkit:CameraView>
```
