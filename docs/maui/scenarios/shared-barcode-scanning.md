---
title: Scan barcodes in shared code
author: bijington
description: Use FrameAnalysisCameraScenario and ZXing.Net to decode barcodes from CameraView preview frames.
ms.date: 12/06/2026
---

# Scan barcodes in shared code

Use `FrameAnalysisCameraScenario` to run the same decoder on Android, iOS, Mac Catalyst, and Windows. The sample app's `SharedBarcodeScanningScenario` uses ZXing.Net to decode QR codes and other barcode formats from grayscale preview frames.

## Process a preview frame

Install the `ZXing.Net` NuGet package and derive a scenario from `FrameAnalysisCameraScenario`. Override `OnFrameReceived(CameraFrame frame)` to decode each frame. The default `PreferredFormat` is `Gray8`, which uses one byte per pixel. Use `CopyPixelsTo` to copy the pixels to a tightly packed buffer of `frame.Width * frame.Height` bytes. A decoder that reads the frame directly needs to account for `RowStride`, which can include padding.

The callback runs synchronously on a background thread. It borrows the read-only frame for the duration of the call. Reuse the destination buffer when the dimensions match, and dispatch decoded text to the UI thread. Frames can be skipped while the decoder is busy, and a callback already in progress can finish after preview stops. The sample checks that its session is still attached before executing the result command.

## Start scanning

This example uses the [sample's `SharedBarcodeScanningScenario`](https://github.com/CommunityToolkit/Maui/blob/4ee36ac3b502df5aed065be8e73fd8adf44171fd/samples/CommunityToolkit.Maui.Sample/SharedBarcodeScanningScenario.cs). `viewModel.OnCodeDetectedCommand` receives the decoded text.

```csharp
cameraView.Scenario = new SharedBarcodeScanningScenario
{
    Command = viewModel.OnCodeDetectedCommand
};

await cameraView.StartCameraPreview(cancellationToken);
```

Create a separate scenario instance for each camera view. For a decoder that needs color pixels, see [detect objects in preview frames](object-detection.md).
