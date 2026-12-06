---
title: Scan barcodes in shared code
author: bijington
description: Use FrameAnalysisCameraScenario and ZXing.Net to decode barcodes from CameraView preview frames.
ms.date: 12/06/2026
---

# Scan barcodes in shared code

Use `FrameAnalysisCameraScenario` to run the same decoder on Android, iOS, Mac Catalyst, and Windows. The sample app's `SharedBarcodeScanningScenario` uses ZXing.Net to decode QR codes and other barcode formats from grayscale preview frames.

## Add the scanner

1. Complete the [example app setup](index.md#set-up-the-example-app).
1. Install the `ZXing.Net` NuGet package in the app project. The toolkit sample uses version `0.16.10`.
1. Copy the linked *SharedBarcodeScanningScenario.cs* file into the project root and change its namespace to `CameraScenariosDemo`. The file contains the decoder, its reusable pixel buffer, and the bindable command that reports the result.

[SharedBarcodeScanningScenario.cs](https://github.com/CommunityToolkit/Maui/blob/4ee36ac3b502df5aed065be8e73fd8adf44171fd/samples/CommunityToolkit.Maui.Sample/SharedBarcodeScanningScenario.cs)

The scenario overrides `OnFrameReceived` and uses `CopyPixelsTo` to pack each grayscale frame into a buffer of `frame.Width * frame.Height` bytes. The callback borrows the frame for the duration of the call. Frames can be skipped while the decoder is busy. The sample uses the main thread to invoke the command and checks that the result still belongs to the active session.

## Connect the scanner to the page

Add this method inside `MainPage`. The command receives the decoded text and displays it in the page's status label.

```csharp
CameraScenario CreateScenario() => new SharedBarcodeScanningScenario
{
    Command = new Command<string>(code => Status.Text = code)
};
```

## Try it

Run the app on a camera-equipped device, select **Start camera**, and point it at a QR code. The decoded text appears below the preview. The sample also accepts Code 128, EAN-13, and EAN-8 barcodes.
