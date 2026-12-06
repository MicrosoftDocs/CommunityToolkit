---
title: Scan barcodes with platform APIs
author: bijington
description: Use PlatformCameraScenario to integrate native barcode processing into the CameraView preview session.
ms.date: 12/06/2026
---

# Scan barcodes with platform APIs

Use `PlatformCameraScenario` when your barcode scanner needs the native camera pipeline. The .NET MAUI Community Toolkit sample defines a [shared `PlatformBarcodeScanningScenario` class](https://github.com/CommunityToolkit/Maui/blob/4ee36ac3b502df5aed065be8e73fd8adf44171fd/samples/CommunityToolkit.Maui.Sample/PlatformBarcodeScanningScenario.cs) with a bindable `Command`, and implements the camera integration separately for each platform.

## Add the platform implementations

1. Complete the [example app setup](index.md#set-up-the-example-app).
1. Copy the linked shared *PlatformBarcodeScanningScenario.cs* file into the project root and change its namespace to `CameraScenariosDemo`.
1. For each platform your app targets, copy the files in the following table into the corresponding `Platforms` folder. Preserve their filenames and give all copied files the `CameraScenariosDemo` namespace so the partial classes match.

| Target | Destination folder | Files to copy |
| --- | --- | --- |
| Android | `Platforms/Android` | [PlatformBarcodeScanningScenario.cs](https://github.com/CommunityToolkit/Maui/blob/4ee36ac3b502df5aed065be8e73fd8adf44171fd/samples/CommunityToolkit.Maui.Sample/Platforms/Android/PlatformBarcodeScanningScenario.cs), [BarcodeAnalyzer.cs](https://github.com/CommunityToolkit/Maui/blob/4ee36ac3b502df5aed065be8e73fd8adf44171fd/samples/CommunityToolkit.Maui.Sample/Platforms/Android/BarcodeAnalyzer.cs) |
| iOS | `Platforms/iOS` | [PlatformBarcodeScanningScenario.cs](https://github.com/CommunityToolkit/Maui/blob/4ee36ac3b502df5aed065be8e73fd8adf44171fd/samples/CommunityToolkit.Maui.Sample/Platforms/iOS/PlatformBarcodeScanningScenario.cs) |
| MacCatalyst | `Platforms/MacCatalyst` | [PlatformBarcodeScanningScenario.cs](https://github.com/CommunityToolkit/Maui/blob/4ee36ac3b502df5aed065be8e73fd8adf44171fd/samples/CommunityToolkit.Maui.Sample/Platforms/MacCatalyst/PlatformBarcodeScanningScenario.cs) |
| Windows | `Platforms/Windows` | [PlatformBarcodeScanningScenario.cs](https://github.com/CommunityToolkit/Maui/blob/4ee36ac3b502df5aed065be8e73fd8adf44171fd/samples/CommunityToolkit.Maui.Sample/Platforms/Windows/PlatformBarcodeScanningScenario.cs) |

Add the package references for the platforms you target to your app project file. Apple Vision and AVFoundation come from the Apple platform bindings.

```xml
<ItemGroup Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'android'">
  <PackageReference Include="Xamarin.Google.MLKit.BarcodeScanning" Version="117.3.0.3" />
</ItemGroup>
<ItemGroup Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'windows'">
  <PackageReference Include="ZXing.Net" Version="0.16.10" />
</ItemGroup>
```

## How the scanner attaches to preview

| Platform | Implementation |
| --- | --- |
| Android | In `OnAttached(IExecutorService, ResolutionSelector?)`, create a CameraX `ImageAnalysis` use case and set the analyzer on the supplied executor. Return that use case from `UseCase`. The sample uses ML Kit to detect barcodes. [Android sample](https://github.com/CommunityToolkit/Maui/blob/4ee36ac3b502df5aed065be8e73fd8adf44171fd/samples/CommunityToolkit.Maui.Sample/Platforms/Android/PlatformBarcodeScanningScenario.cs) |
| iOS and Mac Catalyst | Provide an `AVCaptureOutput` for the session. The sample uses an `AVCaptureVideoDataOutput` with Apple Vision. [iOS sample](https://github.com/CommunityToolkit/Maui/blob/4ee36ac3b502df5aed065be8e73fd8adf44171fd/samples/CommunityToolkit.Maui.Sample/Platforms/iOS/PlatformBarcodeScanningScenario.cs), [Mac Catalyst sample](https://github.com/CommunityToolkit/Maui/blob/4ee36ac3b502df5aed065be8e73fd8adf44171fd/samples/CommunityToolkit.Maui.Sample/Platforms/MacCatalyst/PlatformBarcodeScanningScenario.cs) |
| Windows | Override `OnAttached(MediaCapture, CancellationToken)` to start a `MediaFrameReader`. Return a disposable registration that unsubscribes from frame events and releases the reader. The toolkit disposes the registration when the session ends. The sample requests CPU memory to obtain software bitmaps for ZXing.Net. [Windows sample](https://github.com/CommunityToolkit/Maui/blob/4ee36ac3b502df5aed065be8e73fd8adf44171fd/samples/CommunityToolkit.Maui.Sample/Platforms/Windows/PlatformBarcodeScanningScenario.cs) |

Release resources owned by the scenario when the session detaches. Allow for callbacks that are already running when preview stops. Dispatch barcode results to the UI thread before invoking a command that updates the UI.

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
