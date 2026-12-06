---
title: Scan barcodes with platform APIs
author: bijington
description: Use PlatformCameraScenario to integrate native barcode processing into the CameraView preview session.
ms.date: 12/06/2026
---

# Scan barcodes with platform APIs

Use `PlatformCameraScenario` when your barcode scanner needs the native camera pipeline. The .NET MAUI Community Toolkit sample defines a [shared `PlatformBarcodeScanningScenario` class](https://github.com/CommunityToolkit/Maui/blob/4ee36ac3b502df5aed065be8e73fd8adf44171fd/samples/CommunityToolkit.Maui.Sample/PlatformBarcodeScanningScenario.cs) with a bindable `Command`, and implements the camera integration separately for each platform.

## Connect to the native preview session

| Platform | Implementation |
| --- | --- |
| Android | In `OnAttached(IExecutorService, ResolutionSelector?)`, create a CameraX `ImageAnalysis` use case and set the analyzer on the supplied executor. Return that use case from `UseCase`. The sample uses ML Kit to detect barcodes. [Android sample](https://github.com/CommunityToolkit/Maui/blob/4ee36ac3b502df5aed065be8e73fd8adf44171fd/samples/CommunityToolkit.Maui.Sample/Platforms/Android/PlatformBarcodeScanningScenario.cs) |
| iOS and Mac Catalyst | Provide an `AVCaptureOutput` for the session. The sample uses an `AVCaptureVideoDataOutput` with Apple Vision. [iOS sample](https://github.com/CommunityToolkit/Maui/blob/4ee36ac3b502df5aed065be8e73fd8adf44171fd/samples/CommunityToolkit.Maui.Sample/Platforms/iOS/PlatformBarcodeScanningScenario.cs), [Mac Catalyst sample](https://github.com/CommunityToolkit/Maui/blob/4ee36ac3b502df5aed065be8e73fd8adf44171fd/samples/CommunityToolkit.Maui.Sample/Platforms/MacCatalyst/PlatformBarcodeScanningScenario.cs) |
| Windows | Override `OnAttached(MediaCapture, CancellationToken)` to start a `MediaFrameReader`. Return a disposable registration that unsubscribes from frame events and releases the reader. The toolkit disposes the registration when the session ends. The sample requests CPU memory to obtain software bitmaps for ZXing.Net. [Windows sample](https://github.com/CommunityToolkit/Maui/blob/4ee36ac3b502df5aed065be8e73fd8adf44171fd/samples/CommunityToolkit.Maui.Sample/Platforms/Windows/PlatformBarcodeScanningScenario.cs) |

Release resources owned by the scenario when the session detaches. Allow for callbacks that are already running when preview stops. Dispatch barcode results to the UI thread before invoking a command that updates the UI.

## Start scanning

Assign the sample scenario before starting preview. Each implementation passes the decoded text to the same command.

```csharp
cameraView.Scenario = new PlatformBarcodeScanningScenario
{
    Command = viewModel.OnCodeDetectedCommand
};

await cameraView.StartCameraPreview(cancellationToken);
```
