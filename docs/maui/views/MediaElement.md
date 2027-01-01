---
title: MediaElement - .NET MAUI Community Toolkit
description: "This article explains how to use MediaElement to play video and audio in a .NET MAUI application."
author: jfversluis
ms.author: joverslu
ms.date: 12/31/2026
---

# MediaElement

`MediaElement` is a control for playing video and audio. Media that's supported by the underlying platform can be played from the following sources:

- The web, using a URI (HTTP or HTTPS).
- A resource embedded in the platform application, using the `embed://` URI scheme.
- Files that come from the app's local filesystem, using the `filesystem://` URI scheme.
- Any valid source via a `Stream`.

`MediaElement` can use the platform playback controls, which are referred to as transport controls. However, they are disabled by default and can be replaced with your own transport controls. The following screenshot shows `MediaElement` playing a video with the platform transport controls on iOS:

![A video playing in a MediaElement on iOS, with the platform buttons for full screen, AirPlay, mute, pause and 10-second skips on top of it, and a position bar at the bottom.](../images/views/mediaelement-transport-controls.png)

> [!NOTE]
> `MediaElement` is available on iOS, Android 8.0 (API 26) or higher, Windows, and macOS.

The `MediaElement` uses the following platform implementations.

|Platform| Platform media player implementation |
|--------|-----------------------|
| Android | [ExoPlayer](https://developer.android.com/media/media3/exoplayer), big thank you to the [Android Libraries](https://github.com/dotnet/android-libraries) maintainers! |
| iOS/macOS | [AVPlayer](xref:AVFoundation.AVPlayer) |
| Windows | [MediaPlayer](xref:Windows.Media.Playback.MediaPlayer) |

## Getting started

To use the `MediaElement` feature of the .NET MAUI Community Toolkit, the following steps are required.

### Install NuGet package

Before you are able to use `MediaElement` inside your application you will need to install the `CommunityToolkit.Maui.MediaElement` NuGet package and add an initialization line in your *MauiProgram.cs*. As follows:

**Package name:** `CommunityToolkit.Maui.MediaElement`

**Package url:** https://www.nuget.org/packages/CommunityToolkit.Maui.MediaElement

### Initializing the package

First, add the `using` statement to the top of your *MauiProgram.cs* file:

```csharp
using CommunityToolkit.Maui;
```

To use the `MediaElement`, call the `UseMauiCommunityToolkitMediaElement` method on the `MauiAppBuilder` in the *MauiProgram.cs* file, as the example below shows.

> [!IMPORTANT]
> If you require Rich Media Notifications or background playback on Android, set `isAndroidForegroundServiceEnabled` to `true` when calling `UseMauiCommunityToolkitMediaElement`. When you pass the constant `true`, the toolkit automatically adds the required Android manifest entries for the foreground service and notifications, so you don't need to add permissions to *AndroidManifest.xml*. For a value that's only known at run time, see [Foreground service on Android](#foreground-service-on-android). If you do not need background playback, you can set this to `false`. If you fail to call this method, an exception will be thrown when trying to use the `MediaElement`.

```csharp
var builder = MauiApp.CreateBuilder();
builder
    .UseMauiApp<App>()
    .UseMauiCommunityToolkitMediaElement(isAndroidForegroundServiceEnabled: true); // Set to `false` if Rich Notifications and background playback is not required
```

For more information on how to do this, please refer to the [Get Started](../get-started.md?tabs=CommunityToolkitMauiMediaElement#adding-the-nuget-packages) page.

### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

In C#, `MediaElement` and `MediaSource` need `using CommunityToolkit.Maui.Views;`. `AndroidViewType`, `AudioInterruptionMode`, `MediaElementState` and the event args need `using CommunityToolkit.Maui.Core;`.

### Platform specific initialization

To access the `MediaElement` functionality, the following platform specific setup is required.

<!-- markdownlint-disable MD025 -->
### [Android](#tab/android)

When using `MediaElement` it is essential to perform the following steps:

#### 1. Add `ResizeableActivity` and `LaunchMode` to Activity

```csharp
[Activity(Theme = "@style/Maui.SplashTheme", ResizeableActivity = true, MainLauncher = true, LaunchMode = LaunchMode.SingleTask, ConfigurationChanges = ConfigChanges.ScreenSize | ConfigChanges.Orientation | ConfigChanges.UiMode | ConfigChanges.ScreenLayout | ConfigChanges.SmallestScreenSize | ConfigChanges.Density)]
public class MainActivity : MauiAppCompatActivity
{
}
```

For a full example of this method included in an application please refer to the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Platforms/Android/MainActivity.cs)

#### 2. Raise the minimum Android version

In the project file, change the Android `SupportedOSPlatformVersion` from 24.0 to 26.0:

```xml
<SupportedOSPlatformVersion Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'android'">26.0</SupportedOSPlatformVersion>
```

### [Mac Catalyst](#tab/mac)

Edit the `Info.plist` for `MacCatalyst` and add the following keys.
```xml
<key>UIBackgroundModes</key>
<array>
    <string>bluetooth-central</string>
    <string>audio</string>
</array>
<key>NSLocalNetworkUsageDescription</key>
<string></string>
```

### [iOS](#tab/ios)

Edit the `Info.plist` for `iOS` and add the following keys.
```xml
<key>UIBackgroundModes</key>
<array>
    <string>audio</string>
</array>
```

### [Windows](#tab/windows)

No setup is required.

-----
<!-- markdownlint-enable MD025 -->

## Supported Formats

The supported multimedia formats can be different per platform. In some cases it can even be dependent on what decoders are available or installed on the operating system that is used while running your app. For more detailed information on which formats are supported on each platform, please refer to the links below.

|Platform| Link | Notes |
|--------|------|-------|
| Android | [ExoPlayer Supported Formats](https://developer.android.com/media/media3/exoplayer/supported-formats) | |
| iOS/macOS | [iOS/macOS Supported Formats](https://stackoverflow.com/a/45898816/1506387) | No official documentation on this exists |
| Windows | [Windows Supported Formats](/windows/uwp/audio-video-camera/supported-codecs) | On Windows the supported formats are very much dependent on what codecs are installed on the user's machine |

> [!IMPORTANT]
> If the user is using a Windows N edition, no video playback is supported by default. Windows N editions have no video playback formats installed by design.

## Common scenarios

The following sections cover common usage scenarios for the `MediaElement`.

### Play remote media

A `MediaElement` can play remote media files using the HTTP and HTTPS URI schemes. This is accomplished by setting the `Source` property to the URI of the media file:

```xaml
<toolkit:MediaElement Source="https://test-videos.co.uk/vids/bigbuckbunny/mp4/h264/1080/Big_Buck_Bunny_1080_10s_30MB.mp4"
              ShouldShowPlaybackControls="True" />
```

> [!IMPORTANT]
> When playing remote sources from HTTP endpoints, you will likely need to disable operating system security measures that prevent access to insecure web endpoints. This is true for at least iOS and Android.

By default, the media that is defined by the `Source` property doesn't immediately start playing after the media is opened. To enable automatic media playback, set the `ShouldAutoPlay` property to `true`.

Platform provided media playback controls are disabled by default, and can be enabled by setting the `ShouldShowPlaybackControls` property to `true`.

### Use Rich Media Notifications
A `MediaElement` can show rich media notifications on Android, iOS, Mac Catalyst, and Windows when media is playing in the background. To enable rich media notifications, the following steps are required:
1. Enable background video playback by setting the `isAndroidForegroundServiceEnabled` parameter to `true` when calling the `UseMauiCommunityToolkitMediaElement` method in *MauiProgram.cs*. Refer to the **Initializing the package** section above for more information.
2. Platform specific setup as described in the [Platform specific initialization](#platform-specific-initialization) section.
3. Set the `MetadataTitle`, `MetadataArtist`, and `MetadataArtworkUrl` properties to provide metadata for the media that is playing as described in the [Using Metadata](#using-metadata) section.

### Foreground service on Android
To enable background playback on Android, set the `isAndroidForegroundServiceEnabled` parameter to `true` when calling the `UseMauiCommunityToolkitMediaElement` method in *MauiProgram.cs*. When you pass the constant `true`, the toolkit automatically adds the required Android manifest entries for the foreground service and notifications, so you don't need to add permissions to *AndroidManifest.xml*.

A `true` that's only known at run time, for example from a variable, enables the service but adds no manifest entries. In that case, add these permissions to *AndroidManifest.xml* yourself:

- `android.permission.FOREGROUND_SERVICE`
- `android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK`
- `android.permission.MEDIA_CONTENT_CONTROL`
- `android.permission.POST_NOTIFICATIONS`

Since CommunityToolkit.Maui.MediaElement v13.0.0, Media3, the Android player library that MediaElement uses, also adds the `android.permission.WAKE_LOCK` permission and an exported `BluetoothValidationActivity` to the merged manifest, whatever the value of `isAndroidForegroundServiceEnabled`. Only system apps can start that activity, because it requires the `android.permission.BLUETOOTH_PRIVILEGED` permission.

If Android refuses to start the foreground service while a `Source` is applied, for example on Android 12 and later when the app is in the background, the `MediaElement` reports it once through the `MediaFailed` event without setting `CurrentState` to `Failed`, as described in [Handle exceptions thrown while the source changes](#handle-exceptions-thrown-while-the-source-changes). The media plays without the notification, and the next change of `Source` tries to start the service again. Through CommunityToolkit.Maui.MediaElement v12.0.0, setting `Source` threw the exception, for example `ForegroundServiceStartNotAllowedException`. If your code caught it around the assignment of `Source`, handle the `MediaFailed` event instead.

### Using Metadata

A `MediaElement` can use metadata for `MediaElement.MetadataTitle`, `MediaElement.MetadataArtist` and `MediaElement.MetadataArtworkUrl`. You can set
the title or artist to show what is currently playing on lockscreen controls for Windows, Mac Catalyst, iOS, and Android. You can set a local or 
remote URL with artwork for the lockscreen. It should be at least 1080P for best quality to be displayed. It must be a URL and be either `.jpg` or
 `.png` 

```xaml
<toolkit:MediaElement 
    x:Name="mediaElement"
    MetadataTitle="Title"
    MetadataArtist="Artist"
    MetadataArtworkUrl="http://www.myownpersonaldomain.com/image.jpg" />
```

```csharp
    mediaElement.MetadataTitle="Title";
    mediaElement.MetadataArtist="Artist";
    mediaElement.MetadataArtworkUrl="http://www.myownpersonaldomain.com/image.jpg";
```

> [!IMPORTANT]
> You can set the metadata in either XAML or code behind. If you are setting it in code behind you need to set the source in code behind. The source should
be set last. If you set the metadata in XAML or in constructor this note can be safely ignored.

### Using TextureView

A `MediaElement` can use `TextureView` on Android Platform. The platform default behavior is to use `SurfaceView`. Using Texture View adds support
to allow transparencies and other effects. This is set by changing the builder to use

```csharp
.UseMauiCommunityToolkitMediaElement(isAndroidForegroundServiceEnabled: false, static options => 
{
				options.SetDefaultAndroidViewType(AndroidViewType.TextureView);
})
```

You can also set it for each `MediaElement` in C#, when you create it. Using it this way overrides the default view type that you set in `UseMauiCommunityToolkitMediaElement`. `AndroidViewType` currently can't be set in XAML in a .NET MAUI 11 app ([CommunityToolkit/Maui#3613](https://github.com/CommunityToolkit/Maui/issues/3613)).

```csharp
using CommunityToolkit.Maui.Core;
using CommunityToolkit.Maui.Views;

var mediaElement = new MediaElement
{
    AndroidViewType = AndroidViewType.TextureView
};
```

> [!IMPORTANT]
> We do not recommend using TextureView unless you have a specific need for it. It has possible performance related issues if enabled and is recommended only for those that need transparencies and other advanced features.

### Display video inside a `Border` on Android 10 and 11

On Android 10 and 11 (API 29 and 30), the video of a `MediaElement` that uses the default `SurfaceView` isn't visible when the `MediaElement` is inside a .NET MAUI `Border`: the audio plays, but the area of the video shows the background of the page. The `Border` draws its content into a hardware layer, and on these Android versions a `SurfaceView` can't show its video through that layer. For more information, see [dotnet/maui#40186](https://github.com/dotnet/maui/issues/40186).

To display the video, either:

- Use `TextureView` for this `MediaElement`, as described in [Using TextureView](#using-textureview). `border` is the name of the `Border` (`x:Name="border"`):

    ```csharp
    using CommunityToolkit.Maui.Core;
    using CommunityToolkit.Maui.Views;

    border.Content = new MediaElement
    {
        AndroidViewType = AndroidViewType.TextureView,
        Source = MediaSource.FromResource("video.mp4")
    };
    ```

- Or remove the hardware layer from the `Border` on Android:

    ```csharp
    border.HandlerChanged += (sender, e) =>
    {
    #if ANDROID
        if (border.Handler?.PlatformView is Android.Views.View platformView)
        {
            platformView.SetLayerType(Android.Views.LayerType.None, null);
        }
    #endif
    };
    ```

### Play local media

Local media can be played from the following sources:

- A resource embedded in the platform application, using the `embed://` URI scheme.
- Files that come from the app's local filesystem, using the `filesystem://` URI scheme.

> [!NOTE]
> The shorthand `embed://` and `filesystem://` only work when `Source` is set from a string in XAML. In code, please use `MediaSource.FromResource()` and `MediaSource.FromFile()` respectively. Using these methods, you can omit the `embed://` and `filesystem://` prefixes. The rest of the path should be the same. Stream-backed sources don't have an equivalent URI-style XAML shorthand. To use a stream source with XAML, bind `Source` to a `MediaSource` instance created in code.

### Play media embedded in the app package

A `MediaElement` can play media files that are embedded in the app package, using the `embed://` URI scheme. Media files are embedded in the app package by placing them in the platform project.

To enable a media file for playback from the local resources add the file to the `Resources/Raw` folder of your .NET MAUI project. When a file is added in the root, the URI would be `embed://MyFile.mp4`.

You can also place files in sub folders. If `MyFile.mp4` would be in `Resources/Raw/MyVideos` then the URI to use it with `MediaElement` would be `embed://MyVideos/MyFile.mp4`.

An example of how to use this syntax in XAML can be seen below.

```xaml
<toolkit:MediaElement Source="embed://MyFile.mp4"
              ShouldShowPlaybackControls="True" />
```

### Play media from a Stream

You can play media from a `Stream`, which enables scenarios where end-to-end capture and playback remains in memory.

Consider for example capturing a video using [`MediaPicker`](/dotnet/maui/platform-integration/device-media/picker):

```csharp
var videoResult = await MediaPicker.Default.CaptureVideoAsync(new MediaPickerOptions
{
    Title = "Capture Video"
});

if (videoResult is null)
{
    return;
}
```

`videoResult` is a `FileResult`, and its stream can be read by a `MediaElement`.


```xaml
<toolkit:MediaElement x:Name="MyMediaElement" />
```

Copying it to a new stream lets you reset the position to 0 so the `MediaElement` can read it correctly. Keep that stream alive for the duration of playback, and dispose it when it's no longer needed.

```csharp
await using var stream = await videoResult.OpenReadAsync();
var memoryStream = new MemoryStream();
await stream.CopyToAsync(memoryStream);
memoryStream.Position = 0;

MyMediaElement.Source = MediaSource.FromStream(memoryStream);
```

This may be particularly useful for scenarios with security requirements that don't allow saving data outside the app's sandboxed environment.

## Understand MediaSource types

A `MediaElement` can play media by setting its `Source` property to a remote or local media file. The `Source` property is of type `MediaSource`, and this class defines four static methods:

- `FromFile`, returns a `FileMediaSource` instance from a `string` argument.
- `FromUri`, returns a `UriMediaSource` instance from a `Uri` argument.
- `FromResource`, returns a `ResourceMediaSource` instance from a `string` argument.
- `FromStream`, returns a `StreamMediaSource` instance from a `Stream` argument.

In addition, the `MediaSource` class also has implicit operators that return `MediaSource` instances from `string` and `Uri` arguments.

> [!NOTE]
> When the `Source` property is set in XAML, a type converter is invoked to return a `MediaSource` instance from a `string` or `Uri`.

The `MediaSource` class also has these derived classes:

- `FileMediaSource`, which is used to specify a local media file from a `string`. This class has a `Path` property that can be set to a `string`. In addition, this class has implicit operators to convert a `string` to a `FileMediaSource` object, and a `FileMediaSource` object to a `string`.
- `UriMediaSource`, which is used to specify a remote media file from a URI. This class has a `Uri` property that can be set to a `Uri`.
- `ResourceMediaSource`, which is used to specify an embedded file that is provided through the app's resource files. This class has a `Path` property that can be set to a `string`.
- `StreamMediaSource`, which is used to specify a `Stream`. On iOS, Mac Catalyst and Windows the stream must support seeking (`Stream.CanSeek` is `true`). Otherwise the media fails to open and `MediaFailed` is raised. On Android, a stream that can't seek is read only once: the media can't loop or play again after `Stop`. The stream of `HttpClient.GetStreamAsync` can't seek. Copy it to a `MemoryStream` first, or use `UriMediaSource` for a URL.

> [!NOTE]
> When a `FileMediaSource` object is created in XAML, a type converter is invoked to return a `FileMediaSource` instance from a `string`.

## Change video aspect ratio

The `Aspect` property determines how video media will be scaled to fit the display area. By default, this property is set to the `AspectFit` enumeration member, but it can be set to any of the [`Aspect`](xref:Microsoft.Maui.Aspect) enumeration members:

- `AspectFit` indicates that the video will be letterboxed, if required, to fit into the display area, while preserving the aspect ratio.
- `AspectFill` indicates that the video will be clipped so that it fills the display area, while preserving the aspect ratio.
- `Fill` indicates that the video will be stretched to fill the display area.

## Determine full screen state

The `MediaElement` class defines a read-only bindable property named `FullScreenState`, of type `MediaElementScreenState`. This property indicates whether the `MediaElement` is shown full screen.

> [!NOTE]
> The user enters full screen from the platform's playback controls. The controls are hidden by default, so set `ShouldShowPlaybackControls` to `true` to let the user reach full screen.

The `MediaElementScreenState` enumeration defines the following members:

- `Default` indicates that the `MediaElement` is shown in the page, where it's laid out. It's also the value while the `MediaElement` has no handler.
- `FullScreen` indicates that the `MediaElement` is shown full screen.

To find out whether the `MediaElement` is full screen, compare `FullScreenState` with `MediaElementScreenState.FullScreen`. Don't compare it with `MediaElementScreenState.Default`: more members, such as picture-in-picture, might be added to the enumeration in the future.

`MediaElement` has no method that enters or exits full screen, and an app can't set `FullScreenState`.

When `FullScreenState` changes, the `MediaElement` raises the `FullScreenStateChanged` event. Its `FullScreenStateChangedEventArgs` has the `PreviousState` and the `NewState`. `FullScreenStateChanged` is raised on the UI thread, once `FullScreenState` has its new value.

When `FullScreenState` changes:

- On every platform, `FullScreenState` changes back to `Default` when the handler of the `MediaElement` is disconnected, for example when the user leaves its page while it's shown full screen.
- On Android, `FullScreenState` also changes to `Default` when the `MediaElement` is removed from the window while it's shown full screen.
- On Android and Windows, `FullScreenState` changes as soon as the `MediaElement` has moved into or out of full screen.
- On iOS and Mac Catalyst, `FullScreenState` changes when the full screen transition has finished. It doesn't change when the user cancels the transition, for example by releasing a swipe down on the full screen player before it's dismissed.
- On iOS, `FullScreenState` is `Default` while the video plays in picture-in-picture.
- On every platform, `FullScreenState` follows the `MediaElement`, not the window: it doesn't change when the window is full screen on its own, for example when the app changes the presenter of its `AppWindow` on Windows, or when the user clicks the green button of the window on Mac Catalyst.

The following XAML shows a `MediaElement` with an event handler that's invoked when it enters or exits full screen:

```xaml
<toolkit:MediaElement
    x:Name="mediaElement"
    ShouldAutoPlay="True"
    ShouldShowPlaybackControls="True"
    Source="https://test-videos.co.uk/vids/bigbuckbunny/mp4/h264/1080/Big_Buck_Bunny_1080_10s_30MB.mp4"
    FullScreenStateChanged="OnFullScreenStateChanged" />
```

The code-behind file has the handler for the `FullScreenStateChanged` event. `FullScreenStateChangedEventArgs` and `MediaElementScreenState` are in the `CommunityToolkit.Maui.Core` namespace.

```csharp
void OnFullScreenStateChanged(object? sender, FullScreenStateChangedEventArgs e) =>
    System.Diagnostics.Debug.WriteLine($"Full Screen State Changed. Old State: {e.PreviousState}, New State: {e.NewState}");
```

## Determine `MediaElement` status

The `MediaElement` class defines a read-only bindable property named `CurrentState`, of type `MediaElementState`. This property indicates the current status of the control, such as whether the media is playing or paused, or if it's not yet ready to play the media.

The `MediaElementState` enumeration defines the following members:

- `None` indicates that the `MediaElement` contains no media.
- `Opening` indicates that the `MediaElement` is validating and attempting to load the specified source.
- `Buffering` indicates that the `MediaElement` is loading the media for playback. Its `Position` property does not advance during this state. If the `MediaElement` was playing video, it continues to display the last displayed frame.
- `Playing` indicates that the `MediaElement` is playing the media source.
- `Paused` indicates that the `MediaElement` does not advance its `Position` property. If the `MediaElement` was playing video, it continues to display the current frame.
- `Stopped` indicates that the `MediaElement` contains media but it is not being played or paused. Its `Position` property does not advance. The `Stop()` method resets it to 0 (on Windows, only when the media can seek), but it isn't reset when the media plays to its end.
- `Failed` indicates that the `MediaElement` failed to load or play the media. This can occur while trying to load a new media item, when attempting to play the media item or when the media playback is interrupted due to a failure. Use the `MediaFailed` event to retrieve additional details.

`CurrentState` can also become `Paused` without a call to `Pause`, for example:

- In every mode, when the headphones, or another device that plays audible media, are disconnected. See [Headphones and other output devices](#headphones-and-other-output-devices).
- On Android, while a phone call or another short interruption silences the media of a `MediaElement` that has the audio focus. See [Share audio with other apps](#share-audio-with-other-apps).

It's generally not necessary to examine the `CurrentState` property when using the `MediaElement` transport controls. However, this property becomes important when implementing your own transport controls.

## Share audio with other apps

Set the `AudioInterruptionMode` property to choose what a `MediaElement` does to audio that other apps play, for example the user's music. By default, a `MediaElement` on iOS stops the music as soon as it's created, even if it's muted or never plays.

A muted background video that leaves the user's music alone, but takes over when the user unmutes it, needs `InterruptWhenAudible`:

```xaml
<toolkit:MediaElement
    x:Name="mediaElement"
    AudioInterruptionMode="InterruptWhenAudible"
    ShouldAutoPlay="True"
    ShouldLoopPlayback="True"
    ShouldMute="True"
    Source="https://media.w3.org/2010/05/sintel/trailer.mp4" />
```

To play the sound, for example from a button, unmute the media:

```csharp
mediaElement.ShouldMute = false;
```

> [!NOTE]
> Media is *audible* while `ShouldMute` is `false` and `Volume` is above `0`. Otherwise it's *silent*. Media without a sound track counts as audible too, so mute it.

In C#, the `AudioInterruptionMode` enumeration is in the `CommunityToolkit.Maui.Core` namespace. You can change the property while the media plays:

```csharp
mediaElement.AudioInterruptionMode = AudioInterruptionMode.MixWithOthers;
```

The `AudioInterruptionMode` enumeration defines the following members:

- `Default` keeps what each platform did before this property existed, except that [disconnected headphones](#headphones-and-other-output-devices) pause the media on every platform.
- `DoNotMix` stops the audio of other apps on iOS and Android when the media starts to play, even if it's silent.
- `MixWithOthers` plays the media together with the audio of other apps.
- `InterruptWhenAudible` leaves the audio of other apps alone while the media is silent. On iOS and Android, it stops that audio as soon as audible media plays.

The table shows what happens to the audio of other apps:

|Mode  |iOS  |Android  |Windows  |
|---------|---------|---------|---------|
| `Default` | Stops as soon as the `MediaElement` is created | Keeps playing | Keeps playing |
| `DoNotMix` | Stops when the media starts to play | Stops when the media starts to play | Keeps playing |
| `MixWithOthers` | Keeps playing | Keeps playing | Keeps playing |
| `InterruptWhenAudible` | Stops when audible media plays | Stops when audible media plays | Keeps playing |

Muting the media again doesn't resume the audio that other apps stopped.

On Windows, no mode stops the audio of other apps.

### iOS and Mac Catalyst

`MediaElement` sets up the audio on Mac Catalyst in the same way as on iOS. Whether that stops the audio of other apps there is up to macOS.

All `MediaElement`s of an app share one [audio session](https://developer.apple.com/documentation/avfaudio/avaudiosession):

- The `MediaElement`s that play decide the session together. `Default`, `DoNotMix` and an audible `InterruptWhenAudible` win over `MixWithOthers`, which wins over a silent `InterruptWhenAudible`.
- Every mode except `Default` takes the session when playback starts, so opening a page with paused media doesn't stop other apps' audio. While the media is paused, changing the mode, `ShouldMute` or `Volume` doesn't stop other apps' audio until the media plays, unless the new mode is `Default`. <!-- TODO(main session): the run on a real iPhone is pending: with music playing, opening a page with paused `DoNotMix` media must leave the music alone. Remove this comment before pushing; if the run fails, correct this bullet. -->
- `Default` takes the session as soon as the `MediaElement` is created, even if the media never plays. On iOS, that stops other apps' audio, whatever modes the other `MediaElement`s use.
- Pausing or muting the media doesn't give the audio back to other apps, and neither does calling `Dispose` on the `MediaElement`. The apps that were stopped are told that they can resume once the handler of every `MediaElement` that has played, or has used `Default`, is disconnected. For example, call `mediaElement.Handler?.DisconnectHandler()` when the user leaves the page for good.
- While `InterruptWhenAudible` media is silent, the session of the whole app can be in Apple's `Ambient` category. On iOS, Silent mode and locking the screen then silence all of the app's audio. For background playback and picture-in-picture, prefer another mode.
- While the modes in use let other apps' audio play, iOS may not show the title, the artwork and the controls of the media on the lock screen and in Control Center. Apple [excludes audio that mixes](https://developer.apple.com/videos/play/wwdc2022/110338/). Use `Default` or `DoNotMix` for media that needs them.
- If your app changes the category of the audio session after it created a `MediaElement`, for example to record audio, playing or unmuting the media leaves that category in place, and it then decides whether other apps' audio stops. Changing `AudioInterruptionMode` replaces it, at the latest when the media plays again. A category that was set before the `MediaElement` was created is replaced, at the latest when the media starts to play.

### Android

`DoNotMix` and `InterruptWhenAudible` take the [audio focus](https://developer.android.com/media/optimize/audio-focus): `DoNotMix` when the media starts to play, and `InterruptWhenAudible` once the media plays and is audible. `Default` and `MixWithOthers` don't take it.

Android tells the app that had the focus to stop, and that app doesn't resume by itself when your media ends. A `MediaElement` that has the audio focus also reacts when it loses it:

- When another app starts to play its own media, the `MediaElement` pauses, and its `CurrentState` becomes `Paused`.
- When the focus is lost for a moment, for example for a phone call, the media stops and `CurrentState` becomes `Paused`. Once the focus comes back, the media plays again and `CurrentState` becomes `Playing`.

Only one player has the audio focus at a time, so a `MediaElement` that takes it also pauses another `MediaElement` that has it. To play both, use `MixWithOthers` for one of them.

### Headphones and other output devices

<!-- TODO(main session): the run on a Mac with headphones is pending: it must show that macOS reports the disconnect to the Mac Catalyst app and that the media pauses. Remove this comment before pushing; if the run fails, correct this section. -->
On every platform and in every mode, `Default` included, audible media that plays is paused when the system reports that the headphones, or another device that played the sound, were unplugged or disconnected. The media stays paused until it's played again. `MediaElement` doesn't pause silent media then, but on iOS and Mac Catalyst the system's player may.

When other headphones take over from the disconnected ones, the media pauses on iOS and Mac Catalyst and keeps playing on Windows. Android reports no disconnect while another kind of external output, such as a Bluetooth headset, a USB device, or an HDMI display, is still connected: the media then keeps playing.

<!-- TODO(main session): the Windows VM run is still pending. It must show that Windows' "default audio device changed" event reaches the app and that the media pauses, and that media without this change keeps playing through the speakers. Remove this comment before pushing; if the run fails, correct this section. -->
Windows doesn't report headphones in a jack that it doesn't list as a device of its own: the media then keeps playing. When the removed device was the computer's only audio output, playback fails instead: `MediaFailed` is raised and `CurrentState` changes to `Failed`. The media can play on by itself once an output is connected again, while `CurrentState` is still `Failed`.

> [!IMPORTANT]
> Through CommunityToolkit.Maui.MediaElement v13.0.0, media on Android and Windows kept playing through the speakers when the headphones were disconnected, unless your code paused it. In later releases, the media pauses. If your app should keep playing, call `Play` again.

## Handle exceptions thrown while the source changes

Changing the `Source` property raises events while the new source is applied: `StateChanged` (for example for `Opening`), `PropertyChanging` and `PropertyChanged` (for example of `CurrentState`, `Duration` and `Position`), and `MediaFailed` for a source that can't be applied. The code that sets `Source` is often .NET MAUI itself, from XAML or a binding, so it can't catch an exception that one of these handlers throws.

For that reason, an exception that one of these handlers throws doesn't reach the code that set `Source`. The `MediaElement` logs it and applies the source anyway. Once the change has ended, it reports the first of these exceptions once through the `MediaFailed` event. The `ErrorMessage` of the `MediaFailedEventArgs` names the type and the message of the exception, and `CurrentState` isn't set to `Failed`, because the source itself didn't fail. An exception that a `MediaFailed` handler throws while it receives that report is only logged.

```csharp
using System.Diagnostics;

mediaElement.MediaFailed += (sender, e) => Trace.WriteLine(e.ErrorMessage);
```

> [!IMPORTANT]
> An exception thrown by one of these handlers no longer reaches the code that sets `Source`. If your code caught it around the assignment of `Source`, handle the `MediaFailed` event instead.

This doesn't apply to the events that the player raises after the change has ended, for example `MediaOpened`, which every platform raises once the player has loaded the media and is ready to play it. An exception that a `MediaOpened` handler throws isn't reported through `MediaFailed`. On Android, iOS and Mac Catalyst it's logged, and the media stays open.

> [!NOTE]
> Through CommunityToolkit.Maui.MediaElement v12.0.0, `MediaOpened` on Android was raised while the source was applied, before the media was loaded. Since CommunityToolkit.Maui.MediaElement v13.0.0, it's raised once the media is ready to play, like on the other platforms, with `CurrentState`, `Duration` and `Position` already set. Media that failed to load can still open after a later call to `Play` loads it, so `MediaOpened` can follow `MediaFailed` for the same source. A call to `Stop` before the media opens delays `MediaOpened` until a later call to `Play`, except while `CurrentState` is still `Opening` because the image of `MetadataArtworkUrl` is downloading: the media then opens once the download ends.

## Implement custom transport controls

The transport controls of a media player include the buttons that perform the functions **Play**, **Pause**, and **Stop**. These buttons are generally identified with familiar icons rather than text, and the **Play** and **Pause** functions are generally combined into one button.

By default, the `MediaElement` playback controls are disabled. This enables you to control the `MediaElement` programmatically, or by supplying your own transport controls. In support of this, `MediaElement` includes `Play`, `Pause`, and `Stop` methods.

The following XAML example shows a page that contains a `MediaElement` and custom transport controls:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
             x:Class="MediaElementDemos.CustomTransportPage"
             Title="Custom transport">
    <Grid RowDefinitions="220, Auto">
        <toolkit:MediaElement x:Name="mediaElement"
                      Grid.Row="0"
                      ShouldAutoPlay="False"
                      Source="embed://MyFile.mp4" />
        <HorizontalStackLayout Grid.Row="1"
                     BindingContext="{x:Reference mediaElement}"
                     x:DataType="toolkit:MediaElement"
                     HorizontalOptions="Center"
                     Padding="10"
                     Spacing="10">
            <Button Text="Play"
                    HorizontalOptions="Center"
                    Clicked="OnPlayPauseButtonClicked">
                <Button.Triggers>
                    <DataTrigger TargetType="Button"
                                 Binding="{Binding CurrentState}"
                                 Value="{x:Static toolkit:MediaElementState.Playing}">
                        <Setter Property="Text"
                                Value="Pause" />
                    </DataTrigger>
                    <DataTrigger TargetType="Button"
                                 Binding="{Binding CurrentState}"
                                 Value="{x:Static toolkit:MediaElementState.Buffering}">
                        <Setter Property="IsEnabled"
                                Value="False" />
                    </DataTrigger>
                </Button.Triggers>
            </Button>
            <Button Text="Stop"
                    HorizontalOptions="Center"
                    Clicked="OnStopButtonClicked">
                <Button.Triggers>
                    <DataTrigger TargetType="Button"
                                 Binding="{Binding CurrentState}"
                                 Value="{x:Static toolkit:MediaElementState.Stopped}">
                        <Setter Property="IsEnabled"
                                Value="False" />
                    </DataTrigger>
                </Button.Triggers>
            </Button>
        </HorizontalStackLayout>
    </Grid>
</ContentPage>
```

In this example, the custom transport controls are defined as [`Button`](xref:Microsoft.Maui.Controls.Button) objects. However, there are only two `Button` objects, with the first `Button` representing **Play** and **Pause**, and the second `Button` representing **Stop**. [`DataTrigger`](xref:Microsoft.Maui.Controls.DataTrigger) objects are used to enable and disable the buttons, and to switch the first button between **Play** and **Pause**. For more information about data triggers, see [.NET MAUI Triggers](/dotnet/maui/fundamentals/triggers).

The code-behind file has the handlers for the [`Clicked`](xref:Microsoft.Maui.Controls.Button.Clicked) events:

```csharp
void OnPlayPauseButtonClicked(object? sender, EventArgs args)
{
    if (mediaElement.CurrentState == MediaElementState.Stopped ||
        mediaElement.CurrentState == MediaElementState.Paused)
    {
        mediaElement.Play();
    }
    else if (mediaElement.CurrentState == MediaElementState.Playing)
    {
        mediaElement.Pause();
    }
}

void OnStopButtonClicked(object? sender, EventArgs args)
{
    mediaElement.Stop();
}
```

The **Play** button can be pressed, once it becomes enabled, to begin playback. Pressing the **Pause** button results in playback pausing. Pressing the **Stop** button stops playback and returns the position of the media file to the beginning.

## Implement a custom volume control

Media playback controls implemented by each platform include a volume bar. This bar resembles a slider and shows the volume of the media. In addition, you can manipulate the volume bar to increase or decrease the volume.

A custom volume bar can be implemented using a [`Slider`](xref:Microsoft.Maui.Controls.Slider), as shown in the following example:

```xaml
<VerticalStackLayout>
    <toolkit:MediaElement x:Name="mediaElement"
                          HeightRequest="220"
                          ShouldAutoPlay="False"
                          Source="embed://MyFile.mp4" />
    <Slider Maximum="1.0"
            Minimum="0.0"
            Value="{Binding Volume, Source={x:Reference mediaElement}, x:DataType=toolkit:MediaElement}"
            Rotation="270"
            HeightRequest="100"
            WidthRequest="100" />
</VerticalStackLayout>
```

In this example, the [`Slider`](xref:Microsoft.Maui.Controls.Slider) data binds its `Value` property to the `Volume` property of the `MediaElement`. This is possible because `Slider.Value` binds two-way by default. Therefore, changing the `Value` property will result in the `Volume` property changing.

> [!NOTE]
> Setting `Volume` in code to a value below 0.0 or above 1.0 throws an `ArgumentOutOfRangeException`.

For more information about using a [`Slider`](xref:Microsoft.Maui.Controls.Slider), see [.NET MAUI Slider](/dotnet/maui/user-interface/controls/slider).

## Properties

|Property  |Type  |Description  |Default Value  |
|---------|---------|---------|---------|
| AudioInterruptionMode | `AudioInterruptionMode` | Determines whether the audio of other apps stops or keeps playing. This is a bindable property. See [Share audio with other apps](#share-audio-with-other-apps). | `AudioInterruptionMode.Default` |
| Aspect | [Aspect](xref:Microsoft.Maui.Aspect) | Determines the scaling mode for the (visual) media that is currently loaded. This is a bindable property. | `Aspect.AspectFit` |
| CurrentState | `MediaElementState` | Indicates the current status of the control. This is a read-only, bindable property. | `MediaElementState.None` |
| Duration | `TimeSpan` | Indicates the duration of the currently opened media. This is a read-only, bindable property. | `TimeSpan.Zero` |
| Position | `TimeSpan` | Describes the current progress through the media's playback time. This is a read-only, bindable property. If you want to set the `Position` use the `SeekTo()` method. | `TimeSpan.Zero` |
| FullScreenState | `MediaElementScreenState` | Indicates whether the control is shown full screen. This is a read-only, bindable property. See [Determine full screen state](#determine-full-screen-state). | `MediaElementScreenState.Default` |
| ShouldAutoPlay | `bool` | Indicates whether media playback will begin automatically when the `Source` property is set. This is a bindable property. | `false` |
| ShouldLoopPlayback | `bool` | Describes whether the currently loaded media source should resume playback from the start after reaching its end. This is a bindable property. | `false` |
| ShouldKeepScreenOn | `bool` | Determines whether the device screen should stay on during media playback. This is a bindable property. | `false` |
| ShouldMute | `bool` | Determines whether the audio is currently muted. This is a bindable property. | `false` |
| ShouldShowPlaybackControls | `bool` | Determines whether the platforms playback controls are displayed. This is a bindable property. Note that on iOS and Windows the controls are only shown for a brief period after interacting with the screen. There is no way of keeping the controls visible at all times. | `false` |
| Source | `MediaSource?` | The source of the media loaded into the control. A source without data, for example a `UriMediaSource` without a `Uri` or a `StreamMediaSource` without a stream, empties the player and reports `MediaElementState.None`, like a `null` source. | `null` |
| Speed | `double` | Determines the playback speed of the media. This is a bindable property. On Windows, a playback rate that the player reports after a newer `Speed` was set doesn't change `Speed` back. | `1` |
| MediaHeight | `int` | The height of the loaded media in pixels. This is a read-only, bindable property. Not reported for non-visual media and might not always be populated on iOS/macOS for live streamed content. | `0` |
| MediaWidth | `int` | The width of the loaded media in pixels. This is a read-only, bindable property. Not reported for non-visual media and might not always be populated on iOS/macOS for live streamed content. | `0` |
| Volume | `double` | Determines the media's volume, which is represented on a linear scale between 0 and 1. This is a bindable property with two-way binding. | `1` |
| MetadataTitle | `string` | The title of the media, which the media controls of the platform show, for example on the lock screen. This is a bindable property. See [Using Metadata](#using-metadata). | `""` |
| MetadataArtist | `string` | The artist of the media, which the media controls of the platform show, for example on the lock screen. This is a bindable property. See [Using Metadata](#using-metadata). | `""` |
| MetadataArtworkUrl | `string` | The URL of the artwork of the media, which the media controls of the platform show, for example on the lock screen. This is a bindable property. See [Using Metadata](#using-metadata). | `""` |
| AndroidViewType | `AndroidViewType` | Android only. The view that shows the video. Set it in C# when you create the `MediaElement`. | The value of `SetDefaultAndroidViewType`, otherwise `AndroidViewType.SurfaceView` |
| IsAndroidForegroundServiceEnabled | `bool` | Android only. Whether this `MediaElement` uses the foreground service. Set it in C# when you create the `MediaElement`. | The value passed to `UseMauiCommunityToolkitMediaElement` |

## Events

|Event  |Description  |
|---------|---------|
| StateChanged | Occurs when the `CurrentState` property value has changed. Its `MediaStateChangedEventArgs` has the `PreviousState` and the `NewState`. |
| MediaOpened | Occurs when the media stream has been validated and opened. |
| MediaEnded | Occurs when the `MediaElement` finishes playing its media. |
| MediaFailed | Occurs when there's an error associated with the media source. It is also raised once when an event handler threw an exception while `Source` changed, and on Android when the system refused to start the foreground service while `Source` changed. See [Handle exceptions thrown while the source changes](#handle-exceptions-thrown-while-the-source-changes) and [Foreground service on Android](#foreground-service-on-android). Since CommunityToolkit.Maui.MediaElement v13.0.0, on Android it's also raised when the player stops making progress, for example after 10 minutes of buffering that loads nothing. The `ErrorMessage` then names `ERROR_CODE_TIMEOUT`, error code 1003. |
| PositionChanged | Occurs when the `Position` property value has changed. |
| SeekCompleted | Occurs when the seek point of a requested seek operation is ready for playback. |
| FullScreenStateChanged | Occurs when the `FullScreenState` property value has changed: the `MediaElement` entered or exited full screen. See [Determine full screen state](#determine-full-screen-state). |

## Methods

|Method  |Description  |
|---------|---------|
| Play | Starts playing the loaded media. On Android, iOS and Mac Catalyst, media that played to its end starts again from its start. |
| Pause | Pauses playback of the current media. |
| Stop | Stops playback and resets the position of the current media to 0 (on Windows, only when the media can seek). |
| SeekTo | Takes a `TimeSpan` value to set the `Position` property to and takes a `CancellationToken` to cancel the `Task`. A position outside of the media is clamped to it: a position before the start seeks to the start, and a position beyond `Duration` seeks to the end. The seek then completes and raises `SeekCompleted` like any other. On iOS and Mac Catalyst, it throws an `InvalidOperationException` while the media isn't ready to play yet. On Windows, a `SeekTo` while no media is loaded, or while the loaded media can't seek, seeks nothing: its task completes, and `SeekCompleted` isn't raised. |

## Examples

You can find examples of this control in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Views/MediaElement).

## API

You can find the source code for `MediaElement` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui.MediaElement/MediaElement.shared.cs).

## Related links

- [.NET MAUI Triggers](/dotnet/maui/fundamentals/triggers)
- [.NET MAUI Slider](/dotnet/maui/user-interface/controls/slider)
- [Android ExoPlayer: Supported media formats](https://developer.android.com/media/media3/exoplayer/supported-formats)
- [iOS: Supported media formats](https://stackoverflow.com/a/45898816/1506387)
- [Windows: Supported codecs](/windows/uwp/audio-video-camera/supported-codecs)
- [.NET bindings for AndroidX Media3](https://github.com/dotnet/android-libraries)
