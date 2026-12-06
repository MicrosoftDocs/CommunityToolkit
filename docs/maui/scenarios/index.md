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

## Set up the example app

Complete this setup once, then follow one of the example guides. The guides use a .NET MAUI app named `CameraScenariosDemo`. If your project has a different name, substitute its namespace in the C# and XAML.

1. Create a .NET MAUI app and add a version of the `CommunityToolkit.Maui.Camera` NuGet package that includes `CameraView.Scenario`.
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

   If your Mac Catalyst app uses App Sandbox, also add `com.apple.security.device.camera` with a value of `true` to its entitlements file.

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

Replace *MainPage.xaml.cs* with the following code, then add the `CreateScenario` method from the guide you choose inside the `MainPage` class.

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
                CameraHost.Content = camera;
            }

            await camera.StartCameraPreview(CancellationToken.None);
            if (isPageVisible)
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
