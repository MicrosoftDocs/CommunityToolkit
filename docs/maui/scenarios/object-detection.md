---
title: Detect objects in preview frames
author: bijington
description: Use FrameAnalysisCameraScenario to prepare CameraView preview frames for an object detection model.
ms.date: 12/06/2026
---

# Detect objects in preview frames

An object detector can use the same `FrameAnalysisCameraScenario` contract as [shared barcode scanning](shared-barcode-scanning.md). Choose a detector and model that support your app's target platforms. If the model needs color, request `Bgra8888` before starting preview.

```csharp
// detectionScenario is your FrameAnalysisCameraScenario implementation.
detectionScenario.PreferredFormat = CameraFrameFormat.Bgra8888;
cameraView.Scenario = detectionScenario;

await cameraView.StartCameraPreview(cancellationToken);
```

## Prepare the model input

In `OnFrameReceived`, use the frame's dimensions and row stride to read pixels, or call `CopyPixelsTo` to pack them into a buffer. Resize the image and convert its channel order and numeric values to the model's input format. Use `RotationDegrees` when available to account for the frame's orientation.

If you run inference asynchronously, copy the pixels into app-owned memory before returning from the callback. Keep at most one inference in flight and retain the copied pixels until it completes. Discard results from an earlier preview session after stopping or restarting preview.

## Display detections

For an overlay, map bounding boxes from model coordinates back to frame coordinates, reversing any resize, crop, or padding you applied. Then map them onto the displayed preview, accounting for rotation, mirroring, and preview scaling or cropping. Dispatch updates to the overlay to the UI thread.

For a detector that consumes native camera buffers, such as Apple Vision on iOS, see [integrating a platform camera scenario](platform-barcode-scanning.md).
