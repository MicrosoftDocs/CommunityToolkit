---
title: CameraView - .NET MAUI Community Toolkit
author: bijington
description: "The CameraView provides the ability to connect to a camera, display a preview from the camera, take photos, and record videos."
ms.date: 12/25/2026
---

# CameraView

The `CameraView` provides the ability to connect to a camera, display a preview from the camera, take photos, and record videos. The `CameraView` also offers features to support controlling the flash and torch, adjusting zoom, saving captured media to a file, and offering different hooks for events.

The following sections will incrementally build on how to use the `CameraView` in a .NET MAUI application. They rely on the use of a [`CameraViewViewModel`](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/ViewModels/Views/CameraView/CameraViewViewModel.cs) that will be set as the `BindingContext` of the example [`CameraViewPage`](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Views/CameraView/CameraViewPage.xaml).

## Platform specific initialization

The `CameraView` is part of the `CommunityToolkit.Maui.Camera` nuget package. To first use the `CameraView` please refer to the [Getting started](../get-started.md?tabs=CommunityToolkitMauiCamera) section. The following platform specific setup is required.

<!-- markdownlint-disable MD025 -->
<!-- markdownlint-disable MD051 -->
### [Android](#tab/android)

The following permissions need to be added to the `Platforms/Android/AndroidManifest.xml` file:

```xml
<uses-permission android:name="android.permission.CAMERA" />
```

In case you plan to record video, request Microphone permissions:
```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

This should be added inside the `<manifest>` element. Below shows a more complete example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application android:allowBackup="true" android:icon="@mipmap/appicon" android:roundIcon="@mipmap/appicon_round" android:supportsRtl="true" />

    <uses-permission android:name="android.permission.CAMERA" />

    <!--Optional. Only for video recording-->
    <uses-permission android:name="android.permission.RECORD_AUDIO" />

</manifest>
```

> [!NOTE]
> From CommunityToolkit.Maui.Camera v9.0.0, the `CameraView` uses CameraX 1.5.3.1 (the `Xamarin.AndroidX.Camera.*` packages). If your app references a CameraX package directly, use version 1.5.3.1: an older version fails to restore with NU1605, and version 1.6 or later causes NU1608 warnings.

### [iOS](#tab/ios)

The following entries need to be added to the `Platforms/iOS/Info.plist` file:

```xml
<key>NSCameraUsageDescription</key>
<string>PROVIDE YOUR REASON HERE</string>
```

In case you plan to record video, request Microphone permissions:
```xml
<key>NSMicrophoneUsageDescription</key>
<string>PROVIDE YOUR REASON HERE</string>
```

This should be added inside the `<dict>` element. Below shows a more complete example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>UIDeviceFamily</key>
    <array>
        <integer>1</integer>
        <integer>2</integer>
    </array>
    <key>UIRequiredDeviceCapabilities</key>
    <array>
        <string>arm64</string>
    </array>
    <key>UISupportedInterfaceOrientations</key>
    <array>
        <string>UIInterfaceOrientationPortrait</string>
        <string>UIInterfaceOrientationLandscapeLeft</string>
        <string>UIInterfaceOrientationLandscapeRight</string>
    </array>
    <key>UISupportedInterfaceOrientations~ipad</key>
    <array>
        <string>UIInterfaceOrientationPortrait</string>
        <string>UIInterfaceOrientationPortraitUpsideDown</string>
        <string>UIInterfaceOrientationLandscapeLeft</string>
        <string>UIInterfaceOrientationLandscapeRight</string>
    </array>
    <key>XSAppIconAssets</key>
    <string>Assets.xcassets/appicon.appiconset</string>

    <key>NSCameraUsageDescription</key>
    <string>PROVIDE YOUR REASON HERE</string>

    <key>NSMicrophoneUsageDescription</key>
    <string>PROVIDE YOUR REASON HERE</string>
</dict>
</plist>
```

### [Mac Catalyst](#tab/mac)

The following entries need to be added to the `Platforms/MacCatalyst/Info.plist` file:

```xml
<key>NSCameraUsageDescription</key>
<string>PROVIDE YOUR REASON HERE</string>
```

In case you plan to record video, request Microphone permissions:
```xml
<key>NSMicrophoneUsageDescription</key>
<string>PROVIDE YOUR REASON HERE</string>
```

This should be added inside the `<dict>` element. Below shows a more complete example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>UIDeviceFamily</key>
    <array>
        <integer>1</integer>
        <integer>2</integer>
    </array>
    <key>UIRequiredDeviceCapabilities</key>
    <array>
        <string>arm64</string>
    </array>
    <key>UISupportedInterfaceOrientations</key>
    <array>
        <string>UIInterfaceOrientationPortrait</string>
        <string>UIInterfaceOrientationLandscapeLeft</string>
        <string>UIInterfaceOrientationLandscapeRight</string>
    </array>
    <key>UISupportedInterfaceOrientations~ipad</key>
    <array>
        <string>UIInterfaceOrientationPortrait</string>
        <string>UIInterfaceOrientationPortraitUpsideDown</string>
        <string>UIInterfaceOrientationLandscapeLeft</string>
        <string>UIInterfaceOrientationLandscapeRight</string>
    </array>
    <key>XSAppIconAssets</key>
    <string>Assets.xcassets/appicon.appiconset</string>

    <key>NSCameraUsageDescription</key>
    <string>PROVIDE YOUR REASON HERE</string>

    <key>NSMicrophoneUsageDescription</key>
    <string>PROVIDE YOUR REASON HERE</string>
</dict>
</plist>
```

New .NET MAUI apps use the App Sandbox on Mac Catalyst, which blocks the camera and the microphone. Also add the following entries inside the `<dict>` element of *Platforms/MacCatalyst/Entitlements.plist*. The second one is only needed when your app records videos:

```xml
<key>com.apple.security.device.camera</key>
<true/>
<key>com.apple.security.device.audio-input</key>
<true/>
```

More details can be found here: https://developer.apple.com/documentation/avfoundation/requesting-authorization-to-capture-and-save-media

### [Windows](#tab/windows)

No setup is required for the preview and photos. To record videos with sound, package the app and add `<DeviceCapability Name="microphone" />` to `<Capabilities>` in *Platforms/Windows/Package.appxmanifest*. In an unpackaged app, the default of the .NET MAUI template, videos have no sound.

-----
<!-- markdownlint-enable MD051 -->
<!-- markdownlint-enable MD025 -->

## Basic usage

The `CameraView` can be added to a .NET MAUI application in the following way.

### Request permissions

Developers must manually request Permissions.Camera and/or Permissions.Microphone:

```csharp
var cameraPermissionsRequest = await Permissions.RequestAsync<Permissions.Camera>();
```

In case you plan to record video, request Microphone permissions:

```csharp
var microphonePermissionsRequest = await Permissions.RequestAsync<Permissions.Microphone>();
```

> [!NOTE]
> A `CameraView` connects to its camera and starts its preview when it is shown, which can be before your app has the camera permission, for example while your app is still asking for it. A start that fails because the app doesn't have the permission is reported through the [`ErrorOccurred`](#events) event, and the preview stays stopped. On Android, the preview then starts by itself when the app resumes with the permission granted. On the other platforms, call `StartCameraPreview` again once the app has the permission. See [Start preview](#start-preview) for details.

### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

```xaml
<ContentPage
    x:Class="CommunityToolkit.Maui.Sample.Pages.CameraViewPage"
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit">
    
    <Grid ColumnDefinitions="*,*,*" RowDefinitions="*,30">
        <toolkit:CameraView 
            Grid.ColumnSpan="3" 
            Grid.Row="0" />
    </Grid>

</ContentPage>
```

The result will be a surface rendering the output of the default camera connected to the device.

## Access the current camera

The `SelectedCamera` property provides the ability to access the currently selected camera.

Changing `SelectedCamera` while the preview runs restarts the preview with the new camera. If the new camera can't be started, for example because another app is using it, the failure is reported through the `ErrorOccurred` event, and selecting another camera starts the preview with that camera. On Android, selecting another camera while a video recording runs doesn't end the recording: the change is applied when the recording is stopped or replaced. `StopCameraPreview` cancels a camera switch that is still waiting for the platform, see [Cancel pending starts](#cancel-pending-starts).

The following example shows how to bind the `SelectedCamera` property from the `CameraView` to a property on the `CameraViewViewModel` with the same name (`SelectedCamera`).

```xaml
<ContentPage
    x:Class="CommunityToolkit.Maui.Sample.Pages.CameraViewPage"
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
    xmlns:vm="clr-namespace:CommunityToolkit.Maui.Sample.ViewModels.Views"
    x:DataType="vm:CameraViewViewModel">
    
    <Grid ColumnDefinitions="*,*,*" RowDefinitions="*,Auto,Auto">
        <toolkit:CameraView 
            Grid.ColumnSpan="3" 
            Grid.Row="0" 
            SelectedCamera="{Binding SelectedCamera}" />
    </Grid>

</ContentPage>
```

To list the cameras of the device, call `GetAvailableCameras`. This example switches to the front camera, if there is one:

```csharp
using CommunityToolkit.Maui.Core;

var cameras = await Camera.GetAvailableCameras(CancellationToken.None);
if (cameras.FirstOrDefault(static camera => camera.Position is CameraPosition.Front) is CameraInfo frontCamera)
{
    Camera.SelectedCamera = frontCamera;
}
```

`Camera` is the name of the `CameraView` (`x:Name="Camera"`). In a view model, inject `ICameraProvider` from `CommunityToolkit.Maui.Core`: call `RefreshAvailableCameras`, then read `AvailableCameras`.

## Control Zoom

The `SelectedCamera` property provides both a `MinimumZoomFactor` and a `MaximumZoomFactor` property, these are read-only and provide developers with a programmatic way of determining what zoom can be applied to the current camera. In order to change the zoom on the current camera the `CameraView` provides the `ZoomFactor` property.

> [!NOTE]
> If a value is provided outside of the `MinimumZoomFactor` and `MaximumZoomFactor` the `CameraView` will clamp the value to keep it within the bounds.

> [!NOTE]
> On Android, `MinimumZoomFactor` and `MaximumZoomFactor` come from CameraX for each camera, in Debug and in Release (trimmed) apps. Earlier versions reported a range of 1 to 1 for every camera in Release apps ([#2389](https://github.com/CommunityToolkit/Maui/issues/2389)), which clamped every `ZoomFactor` to 1.

The following example shows how to add a `Slider` into the application and setup the following bindings:

- Bind the `Maximum` property of the `Slider` to the `MaximumZoomFactor` of the `SelectedCamera` property.
- Bind the `Minimum` property of the `Slider` to the `MinimumZoomFactor` of the `SelectedCamera` property.
- Bind the `Value` property of the `Slider` to the `CurrentZoom` property on the `CameraViewViewModel` class.

The final change involves binding the `ZoomFactor` property of the `CameraView` to the `CurrentZoom` property on the `CameraViewViewModel` class.

```xaml
<ContentPage
    x:Class="CommunityToolkit.Maui.Sample.Pages.CameraViewPage"
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
    xmlns:vm="clr-namespace:CommunityToolkit.Maui.Sample.ViewModels.Views"
    x:DataType="vm:CameraViewViewModel">
    
    <Grid ColumnDefinitions="*,*,*" RowDefinitions="*,Auto,Auto">
        <toolkit:CameraView 
            Grid.ColumnSpan="3" 
            Grid.Row="0"
            SelectedCamera="{Binding SelectedCamera}"
            ZoomFactor="{Binding CurrentZoom}" />

        <Slider 
            Grid.Column="0"
            Grid.Row="1"
            Value="{Binding CurrentZoom}"
            Maximum="{Binding SelectedCamera.MaximumZoomFactor, FallbackValue=1}"
            Minimum="{Binding SelectedCamera.MinimumZoomFactor, FallbackValue=1}"/>
    </Grid>

</ContentPage>
```

## Camera Flash Mode

The `CameraView` provides the ability to programmatically change the flash mode on the device, the possible options are:

- `Off` - the flash is off and will **not** be used.
- `On` - the flash is on and will **always** be used.
- `Auto` - the flash will automatically be used based on the lighting conditions.

The `SelectedCamera` property also provides the `IsFlashSupported` which makes it possible to determine whether the currently selected camera has a flash that can be controlled.

The following example shows how to add a `Picker` into the application and setup the following bindings:

- Bind the `IsVisible` property of the `Picker` to the `IsFlashSupported` of the `SelectedCamera` property.
- Bind the `ItemsSource` property of the `Picker` to the `FlashModes` property on the `CameraViewViewModel` class - a simple list of the possible values of the `CameraFlashMode` enum.
- Bind the `SelectedItem` property of the `Picker` to the `FlashMode` property on the `CameraViewViewModel` class.

The final change involves binding the `CameraFlashMode` property of the `CameraView` to the `FlashMode` property on the `CameraViewViewModel` class.

```xaml
<ContentPage
    x:Class="CommunityToolkit.Maui.Sample.Pages.CameraViewPage"
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
    xmlns:vm="clr-namespace:CommunityToolkit.Maui.Sample.ViewModels.Views"
    x:DataType="vm:CameraViewViewModel">
    
    <Grid ColumnDefinitions="*,*,*" RowDefinitions="*,Auto,Auto">
        <toolkit:CameraView 
            Grid.ColumnSpan="3" 
            Grid.Row="0"
            SelectedCamera="{Binding SelectedCamera}"
            ZoomFactor="{Binding CurrentZoom}"
            CameraFlashMode="{Binding FlashMode}" />

        <Slider 
            Grid.Column="0"
            Grid.Row="1"
            Value="{Binding CurrentZoom}"
            Maximum="{Binding SelectedCamera.MaximumZoomFactor, FallbackValue=1}"
            Minimum="{Binding SelectedCamera.MinimumZoomFactor, FallbackValue=1}"/>

        <Picker 
            Grid.Column="1"
            Grid.Row="1"
            Title="Flash"
            IsVisible="{Binding Path=SelectedCamera.IsFlashSupported, FallbackValue=false}"
            ItemsSource="{Binding FlashModes}"
            SelectedItem="{Binding FlashMode}" />
    </Grid>

</ContentPage>
```

## ImageCaptureResolution

The `CameraView` provides the ability to programmatically change resolution for images captured from the current camera.

> [!NOTE]
> The resolution can also change the preview. On Android, the preview uses a size that fits within it. On iOS and Mac Catalyst, the camera uses one format for the preview and photos.

The `SelectedCamera` property also provides the `SupportedResolutions` which makes it possible to determine which resolutions the current camera supports.

The following example shows how to add a `Picker` into the application and setup the following bindings:

- Bind the `ItemsSource` property of the `Picker` to the `SupportedResolutions` of the `SelectedCamera` property.
- Bind the `SelectedItem` property of the `Picker` to the `SelectedResolution` property on the `CameraViewViewModel` class.

The final change involves binding the `ImageCaptureResolution` property of the `CameraView` to the `SelectedResolution` property on the `CameraViewViewModel` class.

```xaml
<ContentPage
    x:Class="CommunityToolkit.Maui.Sample.Pages.CameraViewPage"
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
    xmlns:vm="clr-namespace:CommunityToolkit.Maui.Sample.ViewModels.Views"
    x:DataType="vm:CameraViewViewModel">
    
    <Grid ColumnDefinitions="*,*,*" RowDefinitions="*,Auto,Auto">
        <toolkit:CameraView 
            Grid.ColumnSpan="3" 
            Grid.Row="0"
            SelectedCamera="{Binding SelectedCamera}"
            ZoomFactor="{Binding CurrentZoom}"
            CameraFlashMode="{Binding FlashMode}"
            ImageCaptureResolution="{Binding SelectedResolution}" />

        <Slider 
            Grid.Column="0"
            Grid.Row="1"
            Value="{Binding CurrentZoom}"
            Maximum="{Binding SelectedCamera.MaximumZoomFactor, FallbackValue=1}"
            Minimum="{Binding SelectedCamera.MinimumZoomFactor, FallbackValue=1}"/>

        <Picker 
            Grid.Column="1"
            Grid.Row="1"
            Title="Flash"
            IsVisible="{Binding Path=SelectedCamera.IsFlashSupported, FallbackValue=false}"
            ItemsSource="{Binding FlashModes}"
            SelectedItem="{Binding FlashMode}" />

        <Picker 
            Grid.Column="2"
            Grid.Row="1"
            Title="Available Resolutions"
            ItemsSource="{Binding SelectedCamera.SupportedResolutions}"
            SelectedItem="{Binding SelectedResolution}" />
    </Grid>

</ContentPage>
```

## CaptureImage

The `CameraView` provides the ability to programmatically trigger an image capture. This is possible through both the `CaptureImage` method or the `CaptureImageCommand`.

The following example shows how to add a `Button` into the application and setup the following bindings:

- Bind the `Command` property of the `Button` to the `CaptureImageCommand` property on the `CameraView`.
- Set the `CommandParameter` to a `CancellationToken`. Without it, the command does nothing.

```xaml
<ContentPage
    x:Class="CommunityToolkit.Maui.Sample.Pages.CameraViewPage"
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
    xmlns:threading="clr-namespace:System.Threading;assembly=System.Runtime"
    xmlns:vm="clr-namespace:CommunityToolkit.Maui.Sample.ViewModels.Views"
    x:DataType="vm:CameraViewViewModel">
    
    <Grid ColumnDefinitions="*,*,*" RowDefinitions="*,Auto,Auto">
        <toolkit:CameraView
            x:Name="Camera" 
            Grid.ColumnSpan="3" 
            Grid.Row="0"
            SelectedCamera="{Binding SelectedCamera}"
            ZoomFactor="{Binding CurrentZoom}"
            CameraFlashMode="{Binding FlashMode}"
            ImageCaptureResolution="{Binding SelectedResolution}" />

        <Slider 
            Grid.Column="0"
            Grid.Row="1"
            Value="{Binding CurrentZoom}"
            Maximum="{Binding SelectedCamera.MaximumZoomFactor, FallbackValue=1}"
            Minimum="{Binding SelectedCamera.MinimumZoomFactor, FallbackValue=1}"/>

        <Picker 
            Grid.Column="1"
            Grid.Row="1"
            Title="Flash"
            IsVisible="{Binding Path=SelectedCamera.IsFlashSupported, FallbackValue=false}"
            ItemsSource="{Binding FlashModes}"
            SelectedItem="{Binding FlashMode}" />

        <Picker 
            Grid.Column="2"
            Grid.Row="1"
            Title="Available Resolutions"
            ItemsSource="{Binding SelectedCamera.SupportedResolutions}"
            SelectedItem="{Binding SelectedResolution}" />

        <Button
            Grid.Column="0"
            Grid.Row="2"
            Command="{Binding CaptureImageCommand, Source={x:Reference Camera}, x:DataType=toolkit:CameraView}"
            CommandParameter="{x:Static threading:CancellationToken.None}"
            Text="Capture Image" />
    </Grid>

</ContentPage>
```

> [!NOTE]
> In order to use the image that has been captured the `CameraView` provides the `MediaCaptured` event. Leave `e.Media` open in your handler and copy what you need. Disposing it makes an awaited `CaptureImage` throw a `CameraException` and raises `MediaCaptureFailed`.

> [!NOTE]
> `CaptureImage` throws an `OperationCanceledException` when its `CancellationToken` is cancelled, or the handler of the `CameraView` disconnects (for example because the page closed), before the image is delivered. A photo that arrives after that raises neither `MediaCaptured` nor `MediaCaptureFailed`.

> [!NOTE]
> `CaptureImage` ends with the platform's answer to the capture. A failure that a command reports through the `MediaCaptureFailed` event while the capture waits, for example a video recording that `StartVideoRecordingCommand` can't start, doesn't end the capture.

> [!NOTE]
> An exception that a `MediaCaptured` handler throws doesn't end the capture. The `CameraView` raises `MediaCaptureFailed` once, with that exception's message, and `CaptureImage` still returns the image. Handlers that subscribed after the one that threw aren't called for that image.

> [!IMPORTANT]
> **Breaking change in CommunityToolkit.Maui.Camera v9.0.0:** a `MediaCaptured` handler that throws is now reported the same way on every platform. Through v8.0.0:
>
> - iOS and Mac Catalyst: `CaptureImage` threw a `TargetInvocationException` that wrapped it, and `MediaCaptureFailed` wasn't raised.
> - Android: the exception ended the app.
> - Windows: `MediaCaptureFailed` reported "Exception has been thrown by the target of an invocation." instead of the handler's message.
>
> If your code caught that exception around `CaptureImage`, handle `MediaCaptureFailed` instead, or catch the exception in your handler.

> [!NOTE]
> An exception that a `MediaCaptureFailed` handler throws doesn't end the capture or the app. The `CameraView` writes it to the trace output and reports it through the `ErrorOccurred` event, with the handler's own exception, and doesn't raise `MediaCaptureFailed` again. `CaptureImage` still returns the image when the photo arrived, and throws a `CameraException` with the platform's failure reason when it didn't. Handlers that subscribed after the one that threw aren't called for that failure.
>
> `ErrorOccurred` is raised on the thread that raised `MediaCaptureFailed`. On Android, that is CameraX's thread for the result of a capture, so dispatch UI work to the main thread.

> [!IMPORTANT]
> **Breaking change in CommunityToolkit.Maui.Camera v9.0.0:** a `MediaCaptureFailed` handler that throws is now reported through `ErrorOccurred`. Through v8.0.0:
>
> - iOS, Mac Catalyst and Windows: `CaptureImage` threw a `TargetInvocationException` that wrapped it.
> - Android: the exception ended the app. When the camera wasn't initialized, `CaptureImage` threw a `TargetInvocationException` instead.
> - `CaptureImageCommand`, `StartVideoRecordingCommand` and `StopVideoRecordingCommand`: the exception ended the app.
>
> If your code caught that exception around `CaptureImage`, handle `ErrorOccurred` instead, or catch the exception in your handler.

The following example demonstrates how to use the `CaptureImage` method. It shows the photo in an `Image` of the page, `<Image x:Name="CapturedPhoto" />`:

> [!NOTE]
> The C# code below uses the Camera field defined above in XAML (`<toolkit:CameraView x:Name="Camera" />`)

```cs
using System.Diagnostics;

async void HandleCaptureButtonTapped(object? sender, EventArgs e)
{
    try
    {
        // Use the Camera field defined above in XAML (`<toolkit:CameraView x:Name="Camera" />`)
        var captureImageCTS = new CancellationTokenSource(TimeSpan.FromSeconds(3));
        using Stream stream = await Camera.CaptureImage(captureImageCTS.Token);

        // The Image can load its source more than once, so give it a new stream each time
        using var buffer = new MemoryStream();
        await stream.CopyToAsync(buffer);
        var photo = buffer.ToArray();
        CapturedPhoto.Source = ImageSource.FromStream(() => new MemoryStream(photo));
    }
    catch(Exception ex)
    {
        // Handle Exception
        Trace.WriteLine(ex);
    }
}
```


## Video Recording

The `CameraView` provides the ability to record videos. This is possible through both the `StartVideoRecording` method or the `StartVideoRecordingCommand`.

The following example shows how to add a `Button` into the application and setup the following bindings:

- Bind the `Command` property of the `Button` to the `StartVideoRecordingCommand` property on the `CameraView`.
- Set its `CommandParameter` to the `Stream` that receives the video.
- Bind a second `Button` to the `StopVideoRecordingCommand` property. Set its `CommandParameter` to a `CancellationToken`. Without it, the command does nothing.
- Handle the `Clicked` event of another `Button` with the `StartCameraRecording` method, which is shown below.

```xaml
<ContentPage
    x:Class="CommunityToolkit.Maui.Sample.Pages.CameraViewPage"
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
    xmlns:threading="clr-namespace:System.Threading;assembly=System.Runtime"
    xmlns:vm="clr-namespace:CommunityToolkit.Maui.Sample.ViewModels.Views"
    x:DataType="vm:CameraViewViewModel">
    
    <Grid ColumnDefinitions="*,*,*" RowDefinitions="*,Auto,Auto">
        <toolkit:CameraView
            x:Name="Camera" 
            Grid.ColumnSpan="3" 
            Grid.Row="0"
            SelectedCamera="{Binding SelectedCamera}"
            ZoomFactor="{Binding CurrentZoom}"
            CameraFlashMode="{Binding FlashMode}"
            ImageCaptureResolution="{Binding SelectedResolution}" />

        <Slider 
            Grid.Column="0"
            Grid.Row="1"
            Value="{Binding CurrentZoom}"
            Maximum="{Binding SelectedCamera.MaximumZoomFactor, FallbackValue=1}"
            Minimum="{Binding SelectedCamera.MinimumZoomFactor, FallbackValue=1}"/>

        <Picker 
            Grid.Column="1"
            Grid.Row="1"
            Title="Flash"
            IsVisible="{Binding Path=SelectedCamera.IsFlashSupported, FallbackValue=false}"
            ItemsSource="{Binding FlashModes}"
            SelectedItem="{Binding FlashMode}" />

        <Picker 
            Grid.Column="2"
            Grid.Row="1"
            Title="Available Resolutions"
            ItemsSource="{Binding SelectedCamera.SupportedResolutions}"
            SelectedItem="{Binding SelectedResolution}" />

        <Button Grid.Column="0"
                Grid.Row="2"
                Clicked="StartCameraRecording"
                Text="Record 3 Seconds" />

        <Button Grid.Column="1"
                Grid.Row="2"
                Command="{Binding StartVideoRecordingCommand, Source={x:Reference Camera}, x:DataType=toolkit:CameraView}"
                CommandParameter="{Binding RecordingStream}"
                Text="Start Recording" />

        <Button Grid.Column="2"
                Grid.Row="2"
                Command="{Binding StopVideoRecordingCommand, Source={x:Reference Camera}, x:DataType=toolkit:CameraView}"
                CommandParameter="{x:Static threading:CancellationToken.None}"
                Text="Stop Recording" />
    </Grid>

</ContentPage>
```

The `CameraViewViewModel` needs a `RecordingStream` property. This example uses the `CommunityToolkit.Mvvm` package. If you use the linked view model, add only the property to it:

```csharp
using CommunityToolkit.Mvvm.ComponentModel;

public partial class CameraViewViewModel : ObservableObject
{
    [ObservableProperty]
    public partial Stream RecordingStream { get; set; } = new MemoryStream();
}
```

> [!NOTE]
> You must provide a clean stream in order to record the video. Set `RecordingStream` to a new stream before each recording.

> [!NOTE]
> `StartVideoRecording` throws a `CameraException` when the recording can't start, for example on iOS and Mac Catalyst when the camera permission isn't granted, or on Windows when the camera can't be opened. It throws an `OperationCanceledException` when its token is cancelled, or `StopCameraPreview` is called, before the recording started. See [Cancel pending starts](#cancel-pending-starts). On Android, a recording also needs the microphone permission: without it, `StartVideoRecording` throws a `Java.Lang.SecurityException`.

A recording starts and ends as follows:

- **A second start joins the first.** On Android, iOS, Mac Catalyst and Windows, a `StartVideoRecording` that you call while an earlier one still waits for the platform to start the recording waits for that recording and returns when it has started. The stream of the second call receives no video. When the first start fails, the second call throws the same exception.
- **A start after a started recording replaces it.** The video goes to the stream of the latest `StartVideoRecording`, and the recording that ran before ends and its video is discarded. On Windows, the camera stays on between the two recordings, and the stream of the recording that ended goes back to the length and the position it had when that recording started, because Media Foundation writes into the stream while it records. On Android, an earlier version ignored the second start and kept the first recording. On Windows, an earlier version prepared a second recording without ending the first.
- **The camera is released while a start waits.** On Android, iOS and Mac Catalyst, when the handler of the `CameraView` is disconnected, for example because the page closed, a `StartVideoRecording` that still waits throws a `TaskCanceledException`.
- **The preview was stopped.** On Android, iOS, Mac Catalyst and Windows, a `StartVideoRecording` after your app called `StopCameraPreview`, or before it called `StartCameraPreview`, starts the camera itself, and then the recording. The camera is off again once the recording ends (`StopVideoRecording` returns or throws; on Android, iOS and Mac Catalyst a `StopVideoRecording` whose token was cancelled before the video was copied leaves it on until the next `StopVideoRecording`), unless your app started the preview: a preview that your app started keeps running, also when it calls `StartCameraPreview` while the recording runs. When the camera can't start, a preview that was stopped stays stopped. On iOS, Mac Catalyst and Windows, `StartVideoRecording` then throws the failure, for example a `CameraException` without a camera or when the camera can't be opened, and an `UnauthorizedAccessException` on Windows when the privacy settings block the camera. On Android, a `StartVideoRecording` without a camera returns without recording.
- **Stopping returns the video.** `StopVideoRecording` returns the `Stream` that received the video. A further `StopVideoRecording` after the one that returned the video returns `Stream.Null`. On Android, iOS and Mac Catalyst it throws a `CameraException` when the platform reports a recording that has no playable video.
- **A cancelled token doesn't keep the recording running.** The token of `StopVideoRecording` only cancels waiting for the video, not the stop. A token that is already cancelled, or that is cancelled while the stop waits for the video, still stops the recording that runs, and `StopVideoRecording` throws an `OperationCanceledException` instead of returning the video. Call `StopVideoRecording` again, with a token that isn't cancelled, to get the video. On Android, iOS and Mac Catalyst, a camera that the recording turned on stays on until then; on Windows it turns off with the cancelled stop. On Android, iOS and Mac Catalyst, a token that is cancelled while the video is being copied into your stream loses the video: the stream holds part of it, and the next `StopVideoRecording` returns `Stream.Null`. A cancelled token while nothing records returns `Stream.Null`, unless a cancelled stop left a video for the next `StopVideoRecording`: then it throws an `OperationCanceledException` again and keeps the video. A token that is cancelled while a start, or an earlier stop, still waits for the platform throws without stopping anything: a start that waits goes on and records. `StopVideoRecordingCommand` ends without an event in every one of these cases. Everything else is the same on Android, iOS, Mac Catalyst and Windows.
- **Stopping the preview ends the recording.** `StopCameraPreview` while a recording runs ends the recording. On Android, iOS and Mac Catalyst, a later `StopVideoRecording` returns the video recorded until the stop, or throws a `CameraException` when nothing playable was recorded. On Windows, it returns `Stream.Null`.
- **A failure to restore the camera after saving.** On Android, the camera switches to a video session for the recording and back to the photo session afterwards. When that switch back fails after the video was written, `StopVideoRecording` still returns the video, and the failure is reported through the `ErrorOccurred` event.

The following example demonstrates how to use the `StartVideoRecording` method:

> [!NOTE]
> The C# code below uses the Camera field defined above in XAML (`<toolkit:CameraView x:Name="Camera" />`)

```cs
using System.Diagnostics;
using CommunityToolkit.Maui.Storage;

async void StartCameraRecordingWithCustomStream(object? sender, EventArgs e)
{
    try
    {
        using var threeSecondVideoRecordingStream = new FileStream(Path.Combine(FileSystem.CacheDirectory, "recording.mp4"), FileMode.Create);
        await Camera.StartVideoRecording(threeSecondVideoRecordingStream, CancellationToken.None);

        await Task.Delay(TimeSpan.FromSeconds(3));

        await Camera.StopVideoRecording(CancellationToken.None);
        var result = await FileSaver.SaveAsync("recording.mp4", threeSecondVideoRecordingStream);
        result.EnsureSuccess();
    }
    catch(OperationCanceledException)
    {
        // StopCameraPreview was called before the recording started
    }
    catch(Exception ex)
    {
        // Handle Exception
        Trace.WriteLine(ex);
    }
}
```

To save the video, this example and the next one use [`FileSaver`](../essentials/file-saver.md). The video is an MP4 file on Android and Windows, and a QuickTime movie on iOS and Mac Catalyst: use a file name that ends in `.mov` there.

In case you want to record a short video and record video in `MemoryStream` you can use the next overload of VideoRecording:

```cs
using System.Diagnostics;
using CommunityToolkit.Maui.Storage;

async void StartCameraRecording(object? sender, EventArgs e)
{
    try
    {
        await Camera.StartVideoRecording(CancellationToken.None);

        await Task.Delay(TimeSpan.FromSeconds(3));

        var threeSecondVideoRecordingStream = await Camera.StopVideoRecording(CancellationToken.None);
        var result = await FileSaver.SaveAsync("recording.mp4", threeSecondVideoRecordingStream);
        result.EnsureSuccess();
    }
    catch(OperationCanceledException)
    {
        // StopCameraPreview was called before the recording started
    }
    catch(Exception ex)
    {
        // Handle Exception
        Trace.WriteLine(ex);
    }
}
```

> [!NOTE]
> The task returned by `StartVideoRecording` completes successfully only after the platform confirms the recording has started, not when the start command is issued; `await` the returned task to be sure the recording is active before proceeding. On Android, a `StartVideoRecording` without a camera returns without recording, and a recording without the camera permission records no video: `StopVideoRecording` then throws a `CameraException`.

## Start preview

The `CameraView` provides the ability to programmatically start the preview from the camera. This is possible through both the `StartCameraPreview` method or the `StartCameraPreviewCommand`.

The following example shows how to add a `Button` into the application and setup the following bindings:

- Bind the `Command` property of the `Button` to the `StartCameraPreviewCommand` property on the `CameraView`.
- Set the `CommandParameter` to a `CancellationToken`. Without it, the command does nothing.

```xaml
<ContentPage
    x:Class="CommunityToolkit.Maui.Sample.Pages.CameraViewPage"
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
    xmlns:threading="clr-namespace:System.Threading;assembly=System.Runtime"
    xmlns:vm="clr-namespace:CommunityToolkit.Maui.Sample.ViewModels.Views"
    x:DataType="vm:CameraViewViewModel">
    
    <Grid ColumnDefinitions="*,*,*" RowDefinitions="*,Auto,Auto">
        <toolkit:CameraView
            x:Name="Camera"  
            Grid.ColumnSpan="3" 
            Grid.Row="0"
            SelectedCamera="{Binding SelectedCamera}"
            ZoomFactor="{Binding CurrentZoom}"
            CameraFlashMode="{Binding FlashMode}"
            ImageCaptureResolution="{Binding SelectedResolution}" />

        <Slider 
            Grid.Column="0"
            Grid.Row="1"
            Value="{Binding CurrentZoom}"
            Maximum="{Binding SelectedCamera.MaximumZoomFactor, FallbackValue=1}"
            Minimum="{Binding SelectedCamera.MinimumZoomFactor, FallbackValue=1}"/>

        <Picker 
            Grid.Column="1"
            Grid.Row="1"
            Title="Flash"
            IsVisible="{Binding Path=SelectedCamera.IsFlashSupported, FallbackValue=false}"
            ItemsSource="{Binding FlashModes}"
            SelectedItem="{Binding FlashMode}" />

        <Picker 
            Grid.Column="2"
            Grid.Row="1"
            Title="Available Resolutions"
            ItemsSource="{Binding SelectedCamera.SupportedResolutions}"
            SelectedItem="{Binding SelectedResolution}" />

        <Button
            Grid.Column="0"
            Grid.Row="2"
            Command="{Binding CaptureImageCommand, Source={x:Reference Camera}, x:DataType=toolkit:CameraView}"
            CommandParameter="{x:Static threading:CancellationToken.None}"
            Text="Capture Image" />

        <Button
            Grid.Column="1"
            Grid.Row="2"
            Command="{Binding StartCameraPreviewCommand, Source={x:Reference Camera}, x:DataType=toolkit:CameraView}"
            CommandParameter="{x:Static threading:CancellationToken.None}"
            Text="Start Preview" />
    </Grid>

</ContentPage>
```

The following example demonstrates how to use the `StartCameraPreview` method:

> [!NOTE]
> The C# code below uses the Camera field defined above in XAML (`<toolkit:CameraView x:Name="Camera" />`)

```cs
using System.Diagnostics;

async void HandleStartCameraPreviewButtonTapped(object? sender, EventArgs e)
{

    try
    {
        var startCameraPreviewTCS = new CancellationTokenSource(TimeSpan.FromSeconds(3));

        // Use the Camera field defined above in XAML (`<toolkit:CameraView x:Name="Camera" />`)
        await Camera.StartCameraPreview(startCameraPreviewTCS.Token);
    }
    catch(OperationCanceledException)
    {
        // The token was cancelled, or StopCameraPreview was called, before the preview started
    }
    catch(Exception ex)
    {
        // Handle Exception
        Trace.WriteLine(ex);
    }
}
```

On Android, a `StartCameraPreview` that you call while the `CameraView` is still connecting to its camera waits for the connection, then starts the preview.

A preview that can't start doesn't throw an exception. `StartCameraPreview` and `StartCameraPreviewCommand` report it through the `ErrorOccurred` event on every platform. This includes a device without a camera, a camera permission that isn't granted, and a selected camera that can't be opened, for example because another app is using it. `StartCameraPreview` throws only an `OperationCanceledException` when the start is cancelled, an `InvalidOperationException` when the `CameraView` has no handler, for example before it is shown or after its handler was disconnected, and, on Android, the exception of a start that waited for a camera connection that failed and then failed as well (see below).

```cs
using System.Diagnostics;

Camera.ErrorOccurred += (sender, e) => Trace.WriteLine(e.Exception);
```

Each failure raises `ErrorOccurred` once. On Android, when the camera connection that a `StartCameraPreview` waited for fails, `ErrorOccurred` reports that failure. If the `StartCameraPreview` then fails as well, for example because the camera permission isn't granted, it throws the exception to its caller instead of raising `ErrorOccurred` a second time. `StartCameraPreviewCommand` doesn't report that failure again.

On Windows, a `StartCameraPreview` while the preview runs does nothing. A `StartCameraPreview` while an earlier start is still opening the camera releases the camera of that earlier start, which ends without reporting an error.

What happens next depends on why the start failed:

- **The selected camera can't be opened.** The preview stays stopped, but it follows `SelectedCamera`: selecting another camera starts the preview with that camera. This holds until `StopCameraPreview` is called.
- **The camera permission isn't granted.** The preview stays stopped, and selecting another camera doesn't start it. Call `StartCameraPreview` again once the app has the permission. On Android, the preview also starts by itself when the app resumes with the permission granted, for example after the user allowed it in the permission dialog or in the app's settings. This lets a `CameraView` that connects while your app asks for the permission start its preview without another call. A failure of that automatic start is reported through `ErrorOccurred`. Only the last start counts: `StopCameraPreview`, or a later `StartCameraPreview`, cancels it.

## Stop preview

The `CameraView` provides the ability to programmatically stop the preview from the camera. This is possible through both the `StopCameraPreview` method or the `StopCameraPreviewCommand`.

The following example shows how to add a `Button` into the application and setup the following bindings:

- Bind the `Command` property of the `Button` to the `StopCameraPreviewCommand` property on the `CameraView`.

```xaml
<ContentPage
    x:Class="CommunityToolkit.Maui.Sample.Pages.CameraViewPage"
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
    xmlns:threading="clr-namespace:System.Threading;assembly=System.Runtime"
    xmlns:vm="clr-namespace:CommunityToolkit.Maui.Sample.ViewModels.Views"
    x:DataType="vm:CameraViewViewModel">
    
    <Grid ColumnDefinitions="*,*,*" RowDefinitions="*,Auto,Auto">
        <toolkit:CameraView
            x:Name="Camera"  
            Grid.ColumnSpan="3" 
            Grid.Row="0"
            SelectedCamera="{Binding SelectedCamera}"
            ZoomFactor="{Binding CurrentZoom}"
            CameraFlashMode="{Binding FlashMode}"
            ImageCaptureResolution="{Binding SelectedResolution}" />

        <Slider 
            Grid.Column="0"
            Grid.Row="1"
            Value="{Binding CurrentZoom}"
            Maximum="{Binding SelectedCamera.MaximumZoomFactor, FallbackValue=1}"
            Minimum="{Binding SelectedCamera.MinimumZoomFactor, FallbackValue=1}"/>

        <Picker 
            Grid.Column="1"
            Grid.Row="1"
            Title="Flash"
            IsVisible="{Binding Path=SelectedCamera.IsFlashSupported, FallbackValue=false}"
            ItemsSource="{Binding FlashModes}"
            SelectedItem="{Binding FlashMode}" />

        <Picker 
            Grid.Column="2"
            Grid.Row="1"
            Title="Available Resolutions"
            ItemsSource="{Binding SelectedCamera.SupportedResolutions}"
            SelectedItem="{Binding SelectedResolution}" />

        <Button
            Grid.Column="0"
            Grid.Row="2"
            Command="{Binding CaptureImageCommand, Source={x:Reference Camera}, x:DataType=toolkit:CameraView}"
            CommandParameter="{x:Static threading:CancellationToken.None}"
            Text="Capture Image" />

        <Button
            Grid.Column="1"
            Grid.Row="2"
            Command="{Binding StartCameraPreviewCommand, Source={x:Reference Camera}, x:DataType=toolkit:CameraView}"
            CommandParameter="{x:Static threading:CancellationToken.None}"
            Text="Start Preview" />

        <Button
            Grid.Column="2"
            Grid.Row="2"
            Command="{Binding StopCameraPreviewCommand, Source={x:Reference Camera}, x:DataType=toolkit:CameraView}"
            Text="Stop Preview" />
    </Grid>

</ContentPage>
```

The following example demonstrates how to use the `StopCameraPreview` method:

> [!NOTE]
> The C# code below uses the Camera field defined above in XAML (`<toolkit:CameraView x:Name="Camera" />`)

```cs
using System.Diagnostics;

void HandleStopCameraPreviewButtonTapped(object? sender, EventArgs e)
{

    try
    {
        // Use the Camera field defined above in XAML (`<toolkit:CameraView x:Name="Camera" />`)
        Camera.StopCameraPreview();
    }
    catch(Exception ex)
    {
        // Handle Exception
        Trace.WriteLine(ex);
    }
}
```

### Cancel pending starts

`StopCameraPreview` also cancels what is still waiting for the platform to start:

- A `StartCameraPreview` or `StartVideoRecording` (both overloads) that hasn't completed.
- The start that the `CameraView` makes when it connects to its camera.
- A camera switch, which is a change of `SelectedCamera`.
- On Android, the restart of the preview for a new `ImageCaptureResolution`, and the automatic start that waits for the camera permission.

None of these is reported as a failure. The preview stays stopped until you call `StartCameraPreview` or `StartVideoRecording` again.

A caller that awaits a cancelled `StartCameraPreview` or `StartVideoRecording` gets an `OperationCanceledException`, as when its own token is cancelled. This happens, for example, when your app calls `StopCameraPreview` in `OnDisappearing`, or from a stop button, while the camera is still starting. The commands don't report it as an error. On iOS and Mac Catalyst, `StartCameraPreview` with a token that is already cancelled also throws an `OperationCanceledException`, and doesn't start the preview. On Windows, a `StartCameraPreview` that its own token cancels after the camera has opened stops the preview that it had shown, and releases the camera.

> [!IMPORTANT]
> Catch the `OperationCanceledException` when you await these methods, in particular in an `async void` handler, where an exception that escapes ends the app. Call the start again if you still need the preview or the recording after a `StopCameraPreview` interrupted its start.

## Custom platform view

If your app sets `CameraViewHandler.PlatformViewFactory`, the `CameraView` shows the camera in the platform view that your factory returns:

- **Android:** the `PreviewView` keeps what your app set on it, such as its `ScaleType` and `ImplementationMode`. On Android 12 (API 31) and later, while a `PreviewEffect` is set, the `CameraView` switches it to `ImplementationMode.Compatible`, because a `SurfaceView` doesn't show the effect. The `CameraView` gives your mode back when the preview session ends. On Android 8.0 through 12 (API 26 through 31), the `PreviewView` that the `CameraView` creates itself renders through a `TextureView` (`ImplementationMode.Compatible`), because removing a `SurfaceView` preview there can crash the app. Android 12L (API 32) fixed this crash. To use a `SurfaceView` there anyway, return your own `PreviewView` from the factory.
- **iOS and Mac Catalyst:** the `CameraView` adds its preview to the `UIView`, behind the subviews of your app, and the preview follows the size of the `UIView`.
- **Windows:** only a `MediaPlayerElement` can show the preview, and it keeps what your app set on it, such as its `Stretch`. With any other element, the camera works without a visible preview, and a warning is written to the trace output.

The view stays your app's. When the handler disconnects, the `CameraView` releases the camera, and on iOS and Mac Catalyst it removes its preview from the `UIView`, but it doesn't dispose your view.

## Camera scenarios

Use `CameraView.Scenario` to add shared frame analysis or native camera processing to the live preview, `CameraView.PhotoEffect` to change captured photos, and `CameraView.PreviewEffect` to change what the live preview shows (see [Live preview effects](../scenarios/preview-effects.md)). A scenario that fails is reported through the `ErrorOccurred` event. See [Camera scenarios](../scenarios/index.md) for setup and examples. On Android, while your app hasn't called `SetExtensionMode`, a session that runs a `Scenario` binds without the default `Auto` camera extension when that extension can't run the scenario. A mode that your app sets with `SetExtensionMode` is kept even when it can't run the scenario: the preview then runs without the scenario and `ErrorOccurred` fires. See [Errors](../scenarios/index.md#errors).

## Properties

| Property | Type | Description | Default Value |
|---------|---------|---------|---------|
| `CameraFlashMode` | `CameraFlashMode` | Gets or sets the flash mode for the camera. This is a bindable property. | `CameraFlashMode.Off` |
| `ImageCaptureResolution` | `Size` | Gets or sets the resolution for image capture. It can also change the preview, see [ImageCaptureResolution](#imagecaptureresolution). This is a bindable property with two-way binding. | `Size.Zero` |
| `IsAvailable` | `bool` | Gets whether the camera is available on the device. This is a read-only bindable property. | `false` |
| `IsBusy` | `bool` | This is a read-only bindable property. The camera view doesn't set this value yet: it is always `false` ([CommunityToolkit/Maui#3614](https://github.com/CommunityToolkit/Maui/issues/3614)). Use a property of your view model to show that a capture is running. | `false` |
| `IsTorchOn` | `bool` | Gets or sets whether the camera torch (flashlight) is enabled. This is a bindable property. | `false` |
| `PhotoEffect` | `CameraPhotoEffect?` | Gets or sets the [photo effect](../scenarios/photo-effects.md) that changes each captured still photo before your app receives it. This is a bindable property. | `null` |
| `PreviewEffect` | `CameraPreviewEffect?` | Gets or sets the [preview effect](../scenarios/preview-effects.md) that changes what the live preview shows. A change applies at once, except that turning it on during a recording on iOS or Mac Catalyst can wait until the recording ends. Not supported on Windows. This is a bindable property. | `null` |
| `Scenario` | `CameraScenario?` | Gets or sets the [camera scenario](../scenarios/index.md) that processes the live preview. A change applies the next time a preview session starts. This is a bindable property. | `null` |
| `SelectedCamera` | `CameraInfo?` | Gets or sets the currently selected camera device. This is a bindable property with two-way binding. | `null` |
| `ZoomFactor` | `float` | Gets or sets the camera zoom factor. The value is automatically clamped to the selected camera's `MinimumZoomFactor` and `MaximumZoomFactor`. This is a bindable property with two-way binding. | `1f` |

## Commands

| Command | Command Parameter | Description |
|---------|---------|---------|
| `CaptureImageCommand` | `CancellationToken` | Triggers an image capture. The captured image is returned via the `MediaCaptured` event. A capture that fails is reported through the `MediaCaptureFailed` event. |
| `StartCameraPreviewCommand` | `CancellationToken` | Starts the camera preview display. A preview that can't start is reported through the `ErrorOccurred` event. |
| `StartVideoRecordingCommand` | `Stream` | Starts video recording into the `Stream`. A recording that can't start is reported through the `MediaCaptureFailed` event. |
| `StopCameraPreviewCommand` | — | Stops the camera preview display, and cancels a start that is still in progress. A failure is reported through the `ErrorOccurred` event. |
| `StopVideoRecordingCommand` | `CancellationToken` | Stops video recording. The video is written to the `Stream` that was passed to `StartVideoRecordingCommand`. A failure is reported through the `MediaCaptureFailed` event. |

Without a `CancellationToken` as `CommandParameter`, `CaptureImageCommand`, `StartCameraPreviewCommand` and `StopVideoRecordingCommand` do nothing.

The commands let no exception escape. `ICommand.Execute` can't return the task of the work that a command starts, so an exception would reach no caller and end the app. Each failure is reported once, through the event in the table above. A command whose token is cancelled ends without an event, and so does a start that `StopCameraPreview` cancels.

## Events

| Event | Type | Description |
|---------|---------|---------|
| `MediaCaptured` | `EventHandler<MediaCapturedEventArgs>` | Raised when an image is successfully captured. The `MediaCapturedEventArgs` contains a `Media` property of type `Stream` with the captured image data. Don't dispose it in your handler: disposing it makes an awaited `CaptureImage` throw a `CameraException` and raises `MediaCaptureFailed`. |
| `MediaCaptureFailed` | `EventHandler<MediaCaptureFailedEventArgs>` | Raised when an image capture fails, when a `MediaCaptured` handler throws (with that exception's message), and when `StartVideoRecordingCommand` or `StopVideoRecordingCommand` fails. The `MediaCaptureFailedEventArgs` contains a `FailureReason` property with the error message. An exception that a handler of this event throws is reported through `ErrorOccurred`, and this event isn't raised again for it. |
| `ErrorOccurred` | `EventHandler<ErrorOccurredEventArgs>` | Raised when the camera reports an error that no caller can catch, or a failure that `StartCameraPreview` reports instead of throwing. This covers connecting the camera when the `CameraView` is shown, switching to the camera in `SelectedCamera`, applying `ImageCaptureResolution`, a preview that can't start, the automatic start on Android once the camera permission is granted and, on Windows, updating `IsAvailable`. The `ErrorOccurredEventArgs` contains an `Exception` property with the exception. A start that `StopCameraPreview` cancels isn't an error and isn't reported. Each failure is reported once. On Android, it is also raised when the camera can't switch back to the photo session at the end of `StopVideoRecording`, whether or not the video could be saved. It reports an exception that a `MediaCaptureFailed` handler throws, on the thread that raised `MediaCaptureFailed`. An exception that an `ErrorOccurred` handler throws while reporting it is written to the trace output and ignored. For a failing `Scenario`, it reports a `CameraScenarioException`: when the scenario can't be attached to the camera, when its `OnAttached` or `OnDetached` method throws and, once for each preview session, when its frames can't be read or `AnalyzeFrame` throws. See [Errors](../scenarios/index.md#errors). For a failing `PreviewEffect`, it reports a `CameraPreviewEffectException`: when the effect can't be shown and, once for each preview session, when one of its methods throws. See [Errors](../scenarios/preview-effects.md#errors). |

## Methods

| Method | Return Type | Description |
|---------|---------|---------|
| `CaptureImage(CancellationToken)` | `Task<Stream>` | Captures a single image from the camera and returns it. The image is also delivered via the `MediaCaptured` event. Throws a `CameraException` when the capture fails, for example when the preview hasn't started, when a `PhotoEffect` throws (its exception is the `InnerException`) or when a `MediaCaptured` handler disposes the image, and raises the `MediaCaptureFailed` event with the same reason. A `MediaCaptured` handler that throws doesn't make it throw: it returns the image. A `MediaCaptureFailed` handler that throws doesn't change the result. Throws an `OperationCanceledException` when the token is cancelled, or the handler of the `CameraView` disconnects (for example because the page closed), before the image is delivered. A photo that arrives after that raises neither `MediaCaptured` nor `MediaCaptureFailed`. |
| `GetAvailableCameras(CancellationToken)` | `ValueTask<IReadOnlyList<CameraInfo>>` | Retrieves a list of available camera devices on the device. |
| `StartCameraPreview(CancellationToken)` | `Task` | Starts displaying the camera preview. A preview that can't start is reported through the `ErrorOccurred` event. Throws an `OperationCanceledException` when the token is cancelled, or `StopCameraPreview` is called, before the preview started. |
| `StartVideoRecording(CancellationToken)` | `Task` | Starts recording video to an internal `MemoryStream`. Throws a `CameraException` when the recording can't start (on Android without the microphone permission, a `Java.Lang.SecurityException`), and an `OperationCanceledException` when the token is cancelled, or `StopCameraPreview` is called, before the recording started. When it has to turn the camera on and can't, it throws the platform's failure instead, such as an `UnauthorizedAccessException` on Windows when the privacy settings block the camera; on Android, a start without a camera returns without recording. See [Video Recording](#video-recording). |
| `StartVideoRecording(Stream, CancellationToken)` | `Task` | Starts recording video to the provided `Stream`. Throws a `CameraException` when the recording can't start (on Android without the microphone permission, a `Java.Lang.SecurityException`), and an `OperationCanceledException` when the token is cancelled, or `StopCameraPreview` is called, before the recording started. When it has to turn the camera on and can't, it throws the platform's failure instead, such as an `UnauthorizedAccessException` on Windows when the privacy settings block the camera; on Android, a start without a camera returns without recording. See [Video Recording](#video-recording). |
| `StopCameraPreview()` | `void` | Stops displaying the camera preview, and cancels a start of the preview or of a recording that is still in progress. |
| `StopVideoRecording(CancellationToken)` | `Task<Stream>` | Stops video recording and returns the `Stream` that received the video, or `Stream.Null` when no recording runs. A cancelled token stops the recording that runs, then throws an `OperationCanceledException`; the next `StopVideoRecording` returns the video. Two exceptions: a token cancelled while a start, or an earlier stop, still waits stops nothing; and on Android, iOS and Mac Catalyst, a token cancelled while the video is copied into your stream leaves only part of it there, and the next `StopVideoRecording` returns `Stream.Null`. On Android, iOS and Mac Catalyst, throws a `CameraException` when the recording failed without a usable video. A recording that the platform ended early returns the video recorded until then. See [Video Recording](#video-recording). |
| `StopVideoRecording<TStream>(CancellationToken)` | `Task<TStream>` | Like `StopVideoRecording`, and casts the stream to `TStream`, the type that you passed to `StartVideoRecording`. Throws an `InvalidCastException` when the result has another type, such as `Stream.Null` when no recording runs. |
| `SetExtensionMode(int, CancellationToken)` | `Task` | Android only. Sets the CameraX extension mode, for example `ExtensionMode.Night`. |

On Android, `SetExtensionMode` turns on a camera extension, such as Night or HDR. A camera that doesn't offer the extension works without it. `Camera` is the name of the `CameraView`:

```csharp
#if ANDROID
await Camera.SetExtensionMode(AndroidX.Camera.Extensions.ExtensionMode.Night);
#endif
```

## CameraInfo

The `CameraInfo` class represents information about a camera device available on the system.

| Property | Type | Description |
|---------|---------|---------|
| `DeviceId` | `string` | The unique identifier of the camera device. |
| `IsFlashSupported` | `bool` | Whether the camera supports flash. |
| `MaximumZoomFactor` | `float` | The maximum supported zoom factor. |
| `MinimumZoomFactor` | `float` | The minimum supported zoom factor. |
| `Name` | `string` | The name of the camera device. |
| `Position` | `CameraPosition` | The physical position of the camera on the device (`Front`, `Rear`, or `Unknown`). |
| `SupportedResolutions` | `IReadOnlyList<Size>` | The list of resolutions supported by the camera for image capture. |

## CameraFlashMode

The `CameraFlashMode` enum defines the available flash modes.

| Value | Description |
|---------|---------|
| `Off` | The flash is off and will not be used. |
| `On` | The flash is on and will always be used. |
| `Auto` | The flash will automatically be used based on the lighting conditions. |

## CameraPosition

The `CameraPosition` enum defines the possible physical positions of a camera on a device.

| Value | Description |
|---------|---------|
| `Unknown` | The camera position is unknown. |
| `Front` | The camera is at the front of the device (facing the user). |
| `Rear` | The camera is at the rear of the device (facing away from the user). |

## Examples

You can find an example of this feature in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Views/CameraView/CameraViewPage.xaml.cs).

## API

You can find the source code for `CameraView` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui.Camera/Views/CameraView.shared.cs).
