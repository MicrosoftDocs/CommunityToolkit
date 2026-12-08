---
title: Scan barcodes with platform APIs
author: bijington
description: Use PlatformCameraScenario to integrate native barcode processing into the CameraView preview session.
ms.date: 12/06/2026
---

# Scan barcodes with platform APIs

Use `PlatformCameraScenario` when your barcode scanner needs the native camera pipeline. The .NET MAUI Community Toolkit sample defines a [shared `PlatformBarcodeScanningScenario` class](https://github.com/CommunityToolkit/Maui/blob/5a5e26932ff30330abd94163541478dbd750b343/samples/CommunityToolkit.Maui.Sample/PlatformBarcodeScanningScenario.cs) with a bindable `Command`, and implements the camera integration separately for each platform.

## Add the platform implementations

1. Complete the [example app setup](index.md#set-up-the-example-app).
1. Copy the linked shared *PlatformBarcodeScanningScenario.cs* file into the project root and change its namespace to `CameraScenariosDemo`.
1. For each platform your app targets, copy the files in the following table into the corresponding `Platforms` folder. Preserve their filenames and give all copied files the `CameraScenariosDemo` namespace so the partial classes match.

| Target | Destination folder | Files to copy |
| --- | --- | --- |
| Android | `Platforms/Android` | [PlatformBarcodeScanningScenario.cs](https://github.com/CommunityToolkit/Maui/blob/5a5e26932ff30330abd94163541478dbd750b343/samples/CommunityToolkit.Maui.Sample/Platforms/Android/PlatformBarcodeScanningScenario.cs), [BarcodeAnalyzer.cs](https://github.com/CommunityToolkit/Maui/blob/5a5e26932ff30330abd94163541478dbd750b343/samples/CommunityToolkit.Maui.Sample/Platforms/Android/BarcodeAnalyzer.cs) |
| iOS | `Platforms/iOS` | [PlatformBarcodeScanningScenario.cs](https://github.com/CommunityToolkit/Maui/blob/5a5e26932ff30330abd94163541478dbd750b343/samples/CommunityToolkit.Maui.Sample/Platforms/iOS/PlatformBarcodeScanningScenario.cs) |
| MacCatalyst | `Platforms/MacCatalyst` | [PlatformBarcodeScanningScenario.cs](https://github.com/CommunityToolkit/Maui/blob/5a5e26932ff30330abd94163541478dbd750b343/samples/CommunityToolkit.Maui.Sample/Platforms/MacCatalyst/PlatformBarcodeScanningScenario.cs) |
| Windows | `Platforms/Windows` | [PlatformBarcodeScanningScenario.cs](https://github.com/CommunityToolkit/Maui/blob/5a5e26932ff30330abd94163541478dbd750b343/samples/CommunityToolkit.Maui.Sample/Platforms/Windows/PlatformBarcodeScanningScenario.cs) |

Add the package references for the platforms you target to your app project file. AVFoundation comes from the Apple platform bindings.

```xml
<ItemGroup Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'android'">
  <PackageReference Include="Xamarin.Google.MLKit.BarcodeScanning" Version="117.3.0.3" />
</ItemGroup>
<ItemGroup Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'windows'">
  <PackageReference Include="ZXing.Net" Version="0.16.10" />
</ItemGroup>
```

## How the scanner attaches to preview

Each platform overrides a `protected` method of `PlatformCameraScenario`. The toolkit passes a `PlatformCameraSession` with what the platform needs, and calls the method on the main thread when a preview session starts. Then it calls `OnAttached`.

| Platform | Implementation |
| --- | --- |
| Android | Override `CreateUseCase(PlatformCameraSession)`. Create a CameraX `ImageAnalysis` use case and set the analyzer on `session.AnalysisExecutor`, an `IExecutor` that runs off the main thread. The toolkit binds the use case and unbinds it when the session ends, but it doesn't dispose it. Release the use case and the ML Kit client in `OnDetached`. The sample uses ML Kit to detect barcodes. [Android sample](https://github.com/CommunityToolkit/Maui/blob/5a5e26932ff30330abd94163541478dbd750b343/samples/CommunityToolkit.Maui.Sample/Platforms/Android/PlatformBarcodeScanningScenario.cs) |
| iOS and Mac Catalyst | Override `CreateCaptureOutput(PlatformCameraSession)` and return a new `AVCaptureMetadataOutput`. The toolkit adds it to the capture session. Set the delegate and `MetadataObjectTypes` in `OnAttached`, because they need the output to be in a session. Release the output in `OnDetached`. [iOS sample](https://github.com/CommunityToolkit/Maui/blob/5a5e26932ff30330abd94163541478dbd750b343/samples/CommunityToolkit.Maui.Sample/Platforms/iOS/PlatformBarcodeScanningScenario.cs), [Mac Catalyst sample](https://github.com/CommunityToolkit/Maui/blob/5a5e26932ff30330abd94163541478dbd750b343/samples/CommunityToolkit.Maui.Sample/Platforms/MacCatalyst/PlatformBarcodeScanningScenario.cs) |
| Windows | Override `AttachToMediaCapture(PlatformCameraSession, CancellationToken)` to start a `MediaFrameReader` from `session.PreviewFrameSource`, the color source that the preview shows. Return a disposable registration that unsubscribes from frame events and releases the reader. The toolkit disposes the registration when the session ends. Override `MemoryPreference` to return `MediaCaptureMemoryPreference.Cpu` when you need software bitmaps, as ZXing.Net does in the sample. [Windows sample](https://github.com/CommunityToolkit/Maui/blob/5a5e26932ff30330abd94163541478dbd750b343/samples/CommunityToolkit.Maui.Sample/Platforms/Windows/PlatformBarcodeScanningScenario.cs) |

The create method runs once for each preview session, and one scenario instance has many sessions, so return a new native object each time. When the toolkit can't use what your create method returned, for example because CameraX can't bind the use case, the preview continues without the scenario and `CameraView.ErrorOccurred` reports a `CameraScenarioException`. `OnDetached` still runs once on Android, iOS and Mac Catalyst, so release what you created.

Callbacks you registered on a native executor or dispatch queue can still run after `OnDetached`. On Android, queue the release of what your analyzer uses on `session.AnalysisExecutor` with `Execute`. Dispatch barcode results to the UI thread before invoking a command that updates the UI. See [Lifecycle and threading](index.md#lifecycle-and-threading) for the full order.

## Connect the scanner to the page

Add this method inside `MainPage`. The platform implementations pass decoded text to the same command.

```csharp
CameraScenario CreateScenario() => new PlatformBarcodeScanningScenario
{
    Command = new Command<string>(code => Status.Text = code)
};
```

## Try it

Build for one of the configured targets, run on a camera-equipped device, and select **Start camera**. Hold a QR code in view until its text appears below the preview. Repeat on each target to exercise its native implementation.
