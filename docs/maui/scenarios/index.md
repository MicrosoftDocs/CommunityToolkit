---
title: Camera scenarios
author: bijington
description: Extend CameraView with shared frame analysis, native camera processing, or effects for captured photos and the live preview.
ms.date: 12/25/2026
---

# Camera scenarios

A scenario processes the live preview of a [`CameraView`](../views/camera-view.md). Set the bindable `CameraView.Scenario` property to one instance at a time. Both scenario types derive from `CameraScenario` in the `CommunityToolkit.Maui.Core` namespace. To change still photos instead, assign a photo effect to `CameraView.PhotoEffect`. The two work together, so a view can scan barcodes and apply a photo effect at the same time.

| Kind | Assign it to | When to use it | Examples |
| --- | --- | --- | --- |
| `FrameAnalysisCameraScenario` | `CameraView.Scenario` | Analyze preview pixels with shared .NET code. Override `AnalyzeFrame`. | [Scan barcodes in shared code](shared-barcode-scanning.md), [detect objects in preview frames](object-detection.md) |
| `PlatformCameraScenario` | `CameraView.Scenario` | Plug a native camera pipeline into the preview session. | [Scan barcodes with platform APIs](platform-barcode-scanning.md) |
| Photo effects: `CameraPhotoEffect` (not a scenario) | `CameraView.PhotoEffect` | Change the encoded image of each still photo. Override `ApplyPhotoEffect`. | [Apply a grayscale photo effect](photo-effects.md) |
| Preview effects: `CameraPreviewEffect` (not a scenario) | `CameraView.PreviewEffect` | Change what the live preview shows, next to a scenario. Override `CreateRenderEffect` (Android) or `ApplyPreviewEffect` (iOS, Mac Catalyst). | [Live preview effects](preview-effects.md) |

## Configure a scenario

Follow the [CameraView setup and permission steps](../views/camera-view.md#basic-usage). Set a scenario before starting the preview. A change made while the preview runs, including `null`, applies the next time a preview session starts. See [Lifecycle and threading](#lifecycle-and-threading) for when that happens and how to apply it now.

The view reads `PhotoEffect` when each still capture starts, so you can replace the effect between shots while the preview runs.

You can assign a scenario or a photo effect in C# or use the property elements in XAML. This example uses the [grayscale photo effect](photo-effects.md). The `local` prefix maps to your app namespace, and `toolkit` maps to `http://schemas.microsoft.com/dotnet/2022/maui/toolkit`.

```xaml
<toolkit:CameraView x:Name="Camera">
    <toolkit:CameraView.PhotoEffect>
        <local:GrayscalePhotoEffect />
    </toolkit:CameraView.PhotoEffect>
</toolkit:CameraView>
```

A scenario or photo effect inherits the `BindingContext` of its view, so its bindable properties can bind to your view model. Use one scenario instance for each `CameraView` that runs at the same time. If a second running view uses an instance that another view still has attached, the toolkit reports a `CameraScenarioException` through that view's `ErrorOccurred`, and its preview runs without the scenario. Another view can reuse an instance once the earlier view has stopped its preview or left the page. When a new page replaces the old one before the old one is gone, give each page its own instance.

## Lifecycle and threading

The view attaches a scenario each time a preview session starts and detaches it when the session ends. One instance has many sessions, so set up per-session resources in `OnAttached` and release them in `OnDetached`. The toolkit never disposes a scenario. If yours owns resources that outlive one session, release them yourself, for example by implementing `IDisposable`.

The order is the same on every platform:

1. The toolkit creates the native piece and adds it to the camera. For a `PlatformCameraScenario`, that is `CreateUseCase` on Android, `CreateCaptureOutput` on iOS and Mac Catalyst, and `AttachToMediaCapture` on Windows. A `FrameAnalysisCameraScenario` has nothing to create.
1. `OnAttached` runs. For a `FrameAnalysisCameraScenario`, `AnalyzeFrame` isn't called before `OnAttached` returns.
1. The preview runs. Frames reach `AnalyzeFrame`.
1. When the session ends, the toolkit removes the native piece, and then `OnDetached` runs.

The toolkit calls `OnAttached`, `OnDetached` and the create methods on the main thread. `AnalyzeFrame` runs on a background thread: a toolkit executor on Android, a serial dispatch queue on iOS and Mac Catalyst, and the frame reader's thread on Windows. Calls never overlap, and frames that arrive during a call are skipped, so slow analysis lowers the analysis rate but never slows the preview.

Keep these rules in mind:

- **Pairs.** Every `OnAttached` gets exactly one `OnDetached`, also when `OnAttached` throws. On Android, iOS and Mac Catalyst, a `PlatformCameraScenario` also gets an `OnDetached` call without `OnAttached` when the toolkit can't use what your create method returned, for example because CameraX can't bind the use case. Release only what exists.
- **New sessions.** A session ends and a new one starts when the preview stops and starts again and when the app switches cameras. On Android, it also happens when the capture resolution or extension mode changes and when a video recording starts or stops. On iOS 15, it also happens when a recording that paused frame analysis stops: the new session gets a fresh create call and the current `Scenario`, so per-session state starts over. On iOS and Mac Catalyst, a second `StartCameraPreview` without a stop starts a new session. On Windows, each start that opens the camera does.
- **No analysis after detach.** `AnalyzeFrame` doesn't run during or after `OnDetached`. The toolkit waits up to 1 second for a running call to return. If the call is still running, `OnDetached` runs anyway, so don't release what a slow call still uses without checking.
- **Recording.** A `FrameAnalysisCameraScenario` pauses analysis while a video recording runs on Android and on iOS 15. Other platforms keep analyzing.
- **Dispatch to the main thread.** Never wait for the main thread inside `AnalyzeFrame`. To call `CameraView` methods such as `StopCameraPreview`, or to show a result, dispatch first, for example with `MainThread.BeginInvokeOnMainThread`.
- **Applying a change now.** The toolkit reads `Scenario` and `FrameAnalysisCameraScenario.FrameFormat` when it attaches the scenario. To apply a change now, call `StopCameraPreview` and then `StartCameraPreview`.

## Errors

If a scenario can't be attached, or one of its methods throws, the preview keeps running and the view raises `CameraView.ErrorOccurred` with a `CameraScenarioException`. Its `InnerException` holds the original exception, and its `Scenario` property holds the scenario that failed.

- An attach failure is reported once for each failed start. The preview then runs without the scenario until the next session.
- **Android camera extensions.** On some devices, CameraX can't run frame analysis or a platform use case together with a camera extension mode such as `HDR` or `Night`; it reports this for each camera. When your app never calls `SetExtensionMode`, the toolkit's default `Auto` mode doesn't count: if the device's `Auto` extension can't run the scenario, the toolkit binds the photo session without the extension, and the scenario runs. When your app calls `SetExtensionMode` with a mode that can't run the scenario, the preview runs without the scenario and the view raises `ErrorOccurred` with a `CameraScenarioException`. Without a `Scenario`, nothing changes: the default `Auto` extension applies when the device offers it. Video recordings don't change.
- An exception from `OnAttached` or `OnDetached` is reported each time it happens.
- A failure while analyzing frames, such as an exception from `AnalyzeFrame` or a frame that can't be read, is reported once for each preview session. Frames keep coming.
- The view raises `ErrorOccurred` for scenario failures on the main thread.

## Frame metadata

A `CameraFrame` passed to `AnalyzeFrame` describes its pixels:

- **`Format`.** It says how each pixel is stored in `Pixels`. A frame has the `FrameFormat` that the scenario had when its current session started, so read `frame.Format`, not `FrameFormat`, before you read `Pixels`.
- **`FrameFormat`.** Set `FrameAnalysisCameraScenario.FrameFormat` before the preview starts. `Gray8` is the default and the cheapest, and it suits barcodes, text and brightness. Use `Bgra8888` when the analysis needs color. Any other value throws an `ArgumentOutOfRangeException`.
- **Gray8 range.** `Gray8` uses 0 for black to 255 for white on every platform. The toolkit expands the 16-235 video range that some iOS, Mac Catalyst and Windows cameras send.
- **`Rotation`.** It says how far to rotate the frame clockwise to see the scene upright, and `(int)frame.Rotation` is the angle in degrees: 0, 90, 180 or 270. It follows the device's orientation on Android, iOS and Mac Catalyst. Windows currently reports `CameraFrameRotation.None`: the toolkit doesn't follow device rotation there yet, and neither does its Windows preview.
- **`Timestamp`.** It is the time the camera captured the frame, as a `TimeSpan` on a steady clock. Subtract two timestamps from the same session to get the time between frames. It isn't the time of day, and values from different sessions or devices can't be compared.
- **No mirroring.** The toolkit doesn't rotate or mirror the pixels. A front camera's preview is mirrored on Android, iOS and Mac Catalyst, but its frames never are.
- **Borrowed pixels.** The pixels are valid only during the `AnalyzeFrame` call. Copy what you need to keep with `CopyPixelsTo`.

To unit-test an analyzer, create a frame with the `CameraFrame` constructor, set `Rotation` and `Timestamp` with an object initializer, and pass it to `AnalyzeFrame`.

## Set up the example app

Complete this setup once, then follow one of the example guides. The guides use a .NET MAUI app named `CameraScenariosDemo`. If your project has a different name, substitute its namespace in the C# and XAML.

1. Create a .NET MAUI app and add version 9.0.0 or later of the `CommunityToolkit.Maui.Camera` NuGet package.
1. In *MauiProgram.cs*, add `using CommunityToolkit.Maui;` and call `builder.UseMauiCommunityToolkitCamera();` before `builder.Build()`.
1. In *Platforms/Android/AndroidManifest.xml*, add the following element inside `<manifest>`, outside `<application>`:

   ```xml
   <uses-permission android:name="android.permission.CAMERA" />
   ```

1. For iOS and Mac Catalyst, add the following entries inside the top-level `<dict>` in *Platforms/iOS/Info.plist* and *Platforms/MacCatalyst/Info.plist*, respectively:

   ```xml
   <key>NSCameraUsageDescription</key>
   <string>The app uses the camera to run camera scenario examples.</string>
   ```

   A new .NET MAUI app uses the App Sandbox on Mac Catalyst, which blocks the camera. Also add the following entry inside the `<dict>` element of *Platforms/MacCatalyst/Entitlements.plist*:

   ```xml
   <key>com.apple.security.device.camera</key>
   <true/>
   ```

   For Windows, enable camera access in Windows privacy settings. See the [CameraView platform setup](../views/camera-view.md#platform-specific-initialization) for additional platform details.

### Add the preview page

Replace *MainPage.xaml* with the following markup. The page creates the camera view after requesting permission, so it can attach the scenario before the first preview starts.

```xaml
<ContentPage
    x:Class="CameraScenariosDemo.MainPage"
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml">
    <Grid Padding="16" RowDefinitions="*,Auto,Auto" RowSpacing="12">
        <ContentView x:Name="CameraHost" />
        <Button x:Name="StartButton"
                Grid.Row="1"
                Text="Start camera"
                Clicked="OnStartCameraClicked" />
        <Label x:Name="Status" Grid.Row="2" />
    </Grid>
</ContentPage>
```

Replace *MainPage.xaml.cs* with the following code, then follow the guide you choose. The scenario guides add a `CreateScenario` method to the `MainPage` class. The photo effect guide assigns the effect instead.

```csharp
using CommunityToolkit.Maui.Core;
using CommunityToolkit.Maui.Views;
using Microsoft.Maui.ApplicationModel;

namespace CameraScenariosDemo;

public partial class MainPage : ContentPage
{
    CameraView? camera;
    bool isPageVisible;

    public MainPage()
    {
        InitializeComponent();
    }

    protected override void OnAppearing()
    {
        base.OnAppearing();
        isPageVisible = true;
    }

    async void OnStartCameraClicked(object? sender, EventArgs e)
    {
        StartButton.IsEnabled = false;

        try
        {
            if ((OperatingSystem.IsAndroid() || OperatingSystem.IsIOS() || OperatingSystem.IsMacCatalyst())
                && await Permissions.RequestAsync<Permissions.Camera>() != PermissionStatus.Granted)
            {
                Status.Text = "Allow camera access in settings, then try again.";
                return;
            }

            if (!isPageVisible)
            {
                return;
            }

            if (camera is null)
            {
                camera = new CameraView { Scenario = CreateScenario() };
                camera.ErrorOccurred += (_, error) => Status.Text = error.Exception.Message;
                CameraHost.Content = camera;
            }

            Status.Text = string.Empty;
            await camera.StartCameraPreview(CancellationToken.None);

            // A camera or scenario that can't start is reported through ErrorOccurred, not through an exception.
            if (isPageVisible && string.IsNullOrEmpty(Status.Text))
            {
                Status.Text = "Camera ready.";
            }
        }
        catch (OperationCanceledException) when (!isPageVisible)
        {
            // Leaving the page stopped the pending preview.
        }
        catch (Exception ex)
        {
            Status.Text = ex.Message;
        }
        finally
        {
            StartButton.IsEnabled = true;
        }
    }

    protected override void OnDisappearing()
    {
        isPageVisible = false;
        if (camera?.Handler is not null)
        {
            camera.StopCameraPreview();
        }
        base.OnDisappearing();
    }
}
```
