---
title: SpeechToText - .NET MAUI Community Toolkit
author: VladislavAntonyuk
description: The SpeechToText provides the ability to convert speech to text.
ms.date: 12/30/2026
---

# SpeechToText

The `SpeechToText` API provides the ability to convert speech to text using online recognition, live from the microphone or from an audio file or stream. For offline recognition, you can use the `OfflineSpeechToText`.

![Screenshot of SpeechText implemented on macOS](../images/essentials/speech-to-text-mac.gif "SpeechToText on macOS")

The following preconditions required for the `SpeechToText`:
# [Android](#tab/android)

Add permissions to `AndroidManifest.xml`. Android 11 (API 30) and later also need the `<queries>` entry for the speech recognition service:

```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />

<queries>
    <intent>
        <action android:name="android.speech.RecognitionService" />
    </intent>
</queries>
```

For `OfflineSpeechToText`, Android 14 (API 34) or higher is required.

To recognize an audio file or stream, see [Recognize speech from an audio file or stream](#recognize-speech-from-an-audio-file-or-stream) for more requirements.

# [iOS/MacCatalyst](#tab/ios)

Add permissions to `Info.plist`

```xml
<key>NSSpeechRecognitionUsageDescription</key>  
<string>SpeechToText requires speech recognition usage</string>  
<key>NSMicrophoneUsageDescription</key>  
<string>SpeechToText requires microphone usage</string> 
```

New .NET MAUI apps use the App Sandbox on Mac Catalyst, which blocks the microphone. Also add the following entry inside the `<dict>` element of *Platforms/MacCatalyst/Entitlements.plist*:

```xml
<key>com.apple.security.device.audio-input</key>
<true/>
```

# [Windows](#tab/windows)

Add permissions to `Package.appxmanifest`

```xml
<Capabilities>
    <DeviceCapability Name="microphone" />
</Capabilities>
```

To listen with `SpeechToText`, the user must also turn on **Settings** > **Privacy & security** > **Speech** > **Online speech recognition** in Windows. When it's off, `StartListenAsync` throws a `PermissionException`. `OfflineSpeechToText` doesn't need this setting.

> [!NOTE]
> `OfflineSpeechToText`, and `RecognizeAsync` of both `SpeechToText` and `OfflineSpeechToText`, need `<BuiltInComInteropSupport>true</BuiltInComInteropSupport>` in the project file of a trimmed app (partial or full trimming), and they aren't available with Native AOT. See [Trimming and Native AOT](../trimming-and-native-aot.md#windows-offline-speech-to-text).

---

## Basic usage

The `SpeechToText` can be added to a .NET MAUI application in the following way.

> [!NOTE]
> The methods in this API accept a `CancellationToken` to cancel asynchronous operations. A `CancellationToken` can be obtained by creating a [`CancellationTokenSource`](/dotnet/api/system.threading.cancellationtokensource) and accessing its `.Token` property. You can also use `CancellationToken.None` if you don't need to cancel the operation. For more detail on how to provide a `CancellationToken` refer to the [Microsoft documentation](/dotnet/standard/threading/cancellation-in-managed-threads).

### Request permissions

Developers must manually request Permissions.Microphone and also call ISpeechToText.RequestPermissions():
    
```csharp
using System.Globalization;
using CommunityToolkit.Maui.Alerts;
using CommunityToolkit.Maui.Media;

static async Task<bool> ArePermissionsGranted(ISpeechToText speechToText)
{
    var microphonePermissionStatus = await Permissions.RequestAsync<Permissions.Microphone>();
    var isSpeechToTextRequestPermissionsGranted = await speechToText.RequestPermissions(CancellationToken.None);

    return microphonePermissionStatus is PermissionStatus.Granted
            && isSpeechToTextRequestPermissionsGranted;
}
```

### Speech To Text

In this example, `speechToText` is an `ISpeechToText` (see [Dependency Registration](#dependency-registration)) and `RecognitionText` is a `string` property that your page shows.

```csharp
async Task StartListening(CancellationToken cancellationToken)
{
    var isGranted = await ArePermissionsGranted(speechToText);
    if (!isGranted)
    {
        await Toast.Make("Permission not granted").Show(CancellationToken.None);
        return;
    }

    RecognitionText = string.Empty;

    // Remove the handlers of an earlier start first, so that each result is handled only once
    speechToText.RecognitionResultUpdated -= OnRecognitionTextUpdated;
    speechToText.RecognitionResultCompleted -= OnRecognitionTextCompleted;
    speechToText.RecognitionResultUpdated += OnRecognitionTextUpdated;
    speechToText.RecognitionResultCompleted += OnRecognitionTextCompleted;
    await speechToText.StartListenAsync(new SpeechToTextOptions	{ Culture = CultureInfo.CurrentCulture, ShouldReportPartialResults = true }, CancellationToken.None);
}

async Task StopListening(CancellationToken cancellationToken)
{
    await speechToText.StopListenAsync(CancellationToken.None);
}

void OnRecognitionTextUpdated(object? sender, SpeechToTextRecognitionResultUpdatedEventArgs args)
{
    // Windows reports only the new words. The other platforms report the whole text so far.
    RecognitionText = OperatingSystem.IsWindows() ? $"{RecognitionText} {args.RecognitionResult}" : args.RecognitionResult;
}

void OnRecognitionTextCompleted(object? sender, SpeechToTextRecognitionResultCompletedEventArgs args)
{
    // The final text can arrive before or after StopListenAsync completes, so the handlers are removed here
    speechToText.RecognitionResultUpdated -= OnRecognitionTextUpdated;
    speechToText.RecognitionResultCompleted -= OnRecognitionTextCompleted;

    RecognitionText = args.RecognitionResult.IsSuccessful ? args.RecognitionResult.Text : args.RecognitionResult.Exception.Message;
}
```

`StopListenAsync` ends the session, and `RecognitionResultCompleted` reports its text. The event can be raised before or after the returned `Task` completes. Keep its handler attached, and start no new session, until it is raised: the result of a session that a new one replaces isn't reported.

> [!NOTE]
> On Windows, `OfflineSpeechToText` raises `RecognitionResultCompleted` before the `Task` of `StopListenAsync` completes. If someone is still speaking, it listens until the phrase ends, which can take several seconds. Canceling the `CancellationToken` doesn't shorten this. Don't block the main thread on the `Task`, for example with `.Wait()`: a session that was started on the main thread raises the event there.

## Recognize speech from an audio file or stream

`RecognizeAsync` recognizes the speech in an audio file or stream and returns the recognized text. It uses each platform's own speech recognition on Android, iOS, Mac Catalyst and Windows.

There are three ways to call it:

- `ISpeechToText.RecognizeAsync`, through a registered `ISpeechToText`. It is a default interface member, so existing `ISpeechToText` implementations keep compiling. They return a failed result with `NotSupportedException`.
- `SpeechToText.RecognizeAsync`, the static method. Online recognition on Android, iOS and Mac Catalyst; on the PC on Windows.
- `OfflineSpeechToText.RecognizeAsync`, the static method. Offline recognition.

> [!IMPORTANT]
> `RecognizeAsync` never asks for a permission. Call `RequestPermissions` first: it asks for `RECORD_AUDIO` on Android and speech recognition on iOS and Mac Catalyst. Windows needs none.

### Use RecognizeAsync with dependency injection

Register the service as shown in [Dependency Registration](#dependency-registration), then inject it:

```csharp
public partial class MainPage : ContentPage
{
    readonly ISpeechToText speechToText;
    string? recognizedText;

    public MainPage(ISpeechToText speechToText)
    {
        InitializeComponent();
        this.speechToText = speechToText;
    }

    async Task RecognizeFile(CancellationToken cancellationToken)
    {
#if ANDROID
        if (!OperatingSystem.IsAndroidVersionAtLeast(33))
        {
            await Toast.Make("Recognizing speech from a file requires Android 13 (API 33) or later").Show(CancellationToken.None);
            return;
        }
#endif

        // Windows needs no permission
        var isGranted = OperatingSystem.IsWindows() || await speechToText.RequestPermissions(cancellationToken);
        if (!isGranted)
        {
            await Toast.Make("Permission not granted").Show(CancellationToken.None);
            return;
        }

        var pickedFile = await FilePicker.PickAsync(new PickOptions { PickerTitle = "Pick an audio file" });
        if (pickedFile is null)
        {
            return;
        }

        await using var audioStream = await pickedFile.OpenReadAsync();
        var result = await speechToText.RecognizeAsync(audioStream, new SpeechToTextOptions
        {
            Culture = CultureInfo.GetCultureInfo("en-US"),
            ShouldReportPartialResults = false
        }, cancellationToken);

        // RecognizeAsync throws only for a null argument, a busy instance or a cancellation; every other failure is in the result (see Errors)
        recognizedText = result.IsSuccessful ? result.Text : result.Exception.Message;
    }
}
```

### Use the static API

```csharp
async Task<string> RecognizeFile(FileResult pickedFile, CancellationToken cancellationToken)
{
    await using var audioStream = await pickedFile.OpenReadAsync();

    var result = await SpeechToText.RecognizeAsync(audioStream, new SpeechToTextOptions
    {
        Culture = CultureInfo.GetCultureInfo("en-US"),
        ShouldReportPartialResults = false
    }, cancellationToken);

    result.EnsureSuccess();
    return result.Text;
}
```

On Android, the platform compatibility analyzer warns (`CA1416`) when the app's minimum Android version is lower than 33, unless the call is guarded as in the dependency injection example. Guard `OfflineSpeechToText` with API 34 instead, also when it is the injected `ISpeechToText`. Through `ISpeechToText`, the analyzer checks API 33 only, and on Android 13 the offline call returns a failed result with `FeatureNotSupportedException`.

> [!NOTE]
> The Sample app's `SpeechToTextViewModel` shows the complete flow, including the file picker's audio file types for each platform: [SpeechToTextViewModel.cs](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/ViewModels/Essentials/SpeechToTextViewModel.cs).

### Options, events and result

- `Culture` is the spoken language of the audio.
- `ShouldReportPartialResults` is `true` by default. When it is `true`, `RecognitionResultUpdated` reports the text recognized so far. It can be raised on a background thread.
- `AutoStopSilenceTimeout` applies to live listening only.
- `CurrentState` stays `Stopped`, and `StateChanged` is not raised. Cancel the `CancellationToken` to stop the recognition.
- `RecognitionResultCompleted` is **not** raised. The final text is the `SpeechToTextResult` that the returned `Task` completes with.
- The result is successful when `IsSuccessful` is `true`. `Text` is then the recognized text. Otherwise `Exception` says why, and `EnsureSuccess` throws it. Every failure is reported this way, except a `null` argument, a busy instance and a cancellation (see [Errors](#errors)).

### The audio stream

- A seekable stream is read from its start.
- A non-seekable stream works too.
- The stream stays open. `RecognizeAsync` never disposes it, so dispose it yourself, for example with `await using`.
- The stream holds an audio file, not raw PCM audio. Each platform decodes it with its own codecs.

### Audio formats

WAV, M4A (AAC) and MP3 are tested on Android, iOS, Mac Catalyst and Windows. Other formats, such as ADTS AAC, FLAC, CAF, AIFF and AIFC, depend on the platform's codecs and are not tested on devices.

| Platform | Decoded with |
|---|---|
| Android | `MediaExtractor` and `MediaCodec`: the first audio track of the file, if the device has a decoder for it. |
| iOS and Mac Catalyst | Apple's audio decoders. The speech request reads the file itself. |
| Windows | Media Foundation, through the media transcoder. |

A format that the platform cannot decode fails with `NotSupportedException`.

### Platform requirements

# [Android](#tab/android)

- Android 13 (API 33) or later. `OfflineSpeechToText` needs Android 14 (API 34) or later, and the on-device language for the culture.
- The public API is marked with `[SupportedOSPlatform("android33.0")]` (`OfflineSpeechToText.RecognizeAsync`: `android34.0`). The platform compatibility analyzer warns at build time when the app's minimum Android version (`SupportedOSPlatformVersion`) is lower. Through `ISpeechToText`, it checks API 33 only, also for `OfflineSpeechToText.Default`. Below the minimum, `RecognizeAsync` also returns a failed result with `FeatureNotSupportedException` at run time.
- The app needs the `RECORD_AUDIO` permission, although no microphone is used.
- The app lists the `android.speech.RecognitionService` intent in the `<queries>` of `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />

<queries>
    <intent>
        <action android:name="android.speech.RecognitionService" />
    </intent>
</queries>
```

- Online recognition can send the audio to a server. Use `OfflineSpeechToText` to keep it on the device.
- Online recognition passes the culture to the recognition service, which can fall back to another language instead of failing for an unsupported culture. Offline recognition needs a culture that the device lists as an on-device language, for example `en-US`.
- Duration of the recognition:
  - Online recognition feeds the audio at about four times real time, so it takes at least a quarter as long as the audio.
  - Offline recognition feeds the audio at about real time, so it takes about as long as the audio.
  - Called right after `StopListenAsync`, `RecognizeAsync` first waits up to 10 seconds for the stopped session's result.
- When a session ends, its recognizer, and with it the system's connection to the recognition service, is kept for a while, so that a session that starts right after it reaches the service. This applies to `StartListenAsync` and `RecognizeAsync`, and also after `DisposeAsync`. The recognizer is released when a newer session of the same kind (online or offline) is in progress, in any instance, or about 15 seconds after the last session ended.
- The download of an offline language can wait for the user's consent. Only the `CancellationToken` limits it.

# [iOS/MacCatalyst](#tab/ios)

- The app needs the speech recognition authorization: add `NSSpeechRecognitionUsageDescription` to `Info.plist` and call `RequestPermissions` first. No microphone permission is needed.
- The recognizer maps a culture to a supported locale, for example `en` to `en-US`. A culture it cannot map fails with `NotSupportedException`.
- `SpeechToText` can send the audio to Apple's servers. They limit the requests per device and per app, and they stop after one minute of audio while still reporting the shortened text as complete. So `SpeechToText.RecognizeAsync` returns a failed result with `FeatureNotSupportedException` for audio longer than one minute, before any request. Split longer audio, or use `OfflineSpeechToText`.
- `OfflineSpeechToText` recognizes on the device, without the one-minute limit. It fails with `FeatureNotSupportedException` when the device has no on-device recognition for the culture.
- Server recognition can be unavailable, for example without a network connection. The result then fails with an `InvalidOperationException`.

# [Windows](#tab/windows)

- No permission is needed.
- Both `SpeechToText` and `OfflineSpeechToText` recognize the stream with `System.Speech`, on the PC.
- `System.Speech` uses only the desktop speech recognizers installed on the PC, which exist for en-US, en-GB, de-DE, es-ES, fr-FR, ja-JP, zh-CN and zh-TW. It does not use the recognizers of the Windows speech language packs.
- A culture with the same language as an installed recognizer falls back to it, for example en-AU to en-US. Any other culture fails with `NotSupportedException`.
- Trimmed apps must set `BuiltInComInteropSupport` to `true` in the project file. Otherwise `RecognizeAsync` fails with `NotSupportedException`. It isn't available with Native AOT.

```xml
<PropertyGroup>
    <BuiltInComInteropSupport>true</BuiltInComInteropSupport>
</PropertyGroup>
```

> [!WARNING]
> The desktop recognizers belong to Windows Speech Recognition, which Microsoft has [deprecated](/windows/whats-new/deprecated-features). They work on Windows 11 and Windows Server 2025 today. A future version of Windows may remove them, and `RecognizeAsync` would then fail on Windows. Desktop dictation is also less accurate than speech recognition on the other platforms.

---

### Errors

`RecognizeAsync` throws only for a usage error or a cancellation. Every other failure is a failed `SpeechToTextResult`: `IsSuccessful` is `false`, and `Exception` says why.

| Thrown | When |
|---|---|
| `ArgumentNullException` (by the call itself) | `stream` or `options` is `null`. |
| `InvalidOperationException` (the `Task` faults) | The instance is already recognizing another stream, or a listening session is active: from `StartListenAsync` until `StopListenAsync` or the session's end, also while `CurrentState` is still `Stopped`. `StartListenAsync` also throws it while a stream is being recognized. |
| `OperationCanceledException` (the `Task` is canceled) | The `CancellationToken` was canceled. |

| `Exception` of a failed result | When |
|---|---|
| `FeatureNotSupportedException` | The device or its operating system cannot recognize speech from a stream: below Android 13 or on an Android device without a speech recognition service, or for `OfflineSpeechToText` below Android 14 or without on-device recognition. On iOS and Mac Catalyst: `OfflineSpeechToText` without on-device recognition for the culture, or `SpeechToText` with more than one minute of audio. On Android: the speech recognition service did not read or recognize the whole stream. |
| `NotSupportedException` | The audio format or the culture is not supported (online recognition on Android can fall back to another language instead), or the platform does not support speech recognition. On Windows, also when built-in COM interop is off. Also for an `ISpeechToText` implementation that does not implement `RecognizeAsync`. |
| `PermissionException` | A missing permission: `RECORD_AUDIO` on Android, speech recognition on iOS and Mac Catalyst. |
| `TimeoutException` | The Android recognition service stopped responding. |
| `InvalidOperationException` | For example, the iOS or Mac Catalyst recognizer is not available right now (such as without a network). |
| Another exception | Any other failure, for example an `IOException` while reading the stream, or the platform's error from the recognition service. |

## Methods

|Method  |Description  |
|---------|---------|
| RequestPermissions | Asks for permission. |
| StartListenAsync | Starts the SpeechToText service. Throws `InvalidOperationException` while a stream is being recognized. (Real time speech recognition results will be surfaced via RecognitionResultUpdated and RecognitionResultCompleted) |
| StopListenAsync | Stops the SpeechToText service. (Speech recognition results will be surfaced via RecognitionResultCompleted, before or after the returned `Task` completes, see [Speech To Text](#speech-to-text).) |
| RecognizeAsync | Recognizes the speech in an audio file or stream and returns a `SpeechToTextResult`. (Partial results are surfaced via RecognitionResultUpdated. RecognitionResultCompleted is not raised.) |

## Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| CurrentState | `SpeechToTextState` | The current [listening state](#speechtotextstate). |

## Events

|EventName  |EventArgs  |Description  |
|---------|---------|---------|
| RecognitionResultUpdated | `SpeechToTextRecognitionResultUpdatedEventArgs` | Triggers when SpeechToText has real time updates, also while `RecognizeAsync` recognizes a stream. |
| RecognitionResultCompleted | `SpeechToTextRecognitionResultCompletedEventArgs` | Triggers when SpeechToText has completed. Not raised by `RecognizeAsync`. |
| StateChanged | `SpeechToTextStateChangedEventArgs` | Triggers when `CurrentState` has changed. Its `State` is the new state. |


### SpeechToTextState

|Value  |Description  |
|---------|---------|
| `Stopped` | Listening is stopped. `CurrentState` also stays `Stopped` for a while after `StartListenAsync`, on Android until the user begins to speak. |
| `Listening` | Listening is active. |
| `Silence` | Listening is active, but no sound is detected. iOS and Mac Catalyst never report this value. |

### SpeechToTextOptions

The `SpeechToTextOptions` class provides the ability to configure the speech recognition service.

#### Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| Culture | `CultureInfo` | The spoken language to use for speech recognition. |
| ShouldReportPartialResults | `bool` | Gets or sets if include partial results. `True` by default. |
| AutoStopSilenceTimeout | `TimeSpan` | The duration of continuous silence after which speech recognition will automatically stop. With the default, `TimeSpan.MaxValue`, the toolkit sets no limit. On Android, the speech recognition service then uses its own limit, and it can ignore the value that you set. Not used by `RecognizeAsync`. |


### SpeechToTextResult

The result returned from the `RecognitionResultCompleted` event and from `RecognizeAsync`. This can be used to verify whether the recognition was successful, and also access any exceptions that may have ocurred during the speech recognition.

#### Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| Text | `string` | The recognized text. |
| Exception | `Exception` | Gets the `Exception` if the speech recognition operation failed. |
| IsSuccessful | `bool` | Gets a value determining whether the operation was successful. |

#### Methods

|Method  |Description  |
|---------|---------|
| EnsureSuccess | Verifies whether the speech to text operation was successful. |

> [!WARNING]
> `EnsureSuccess` will throw an `Exception` if the recognition operation was unsuccessful.


## Dependency Registration

In case you want to inject service, you first need to register it.
Update `MauiProgram.cs` with the next changes:

```csharp
using CommunityToolkit.Maui;
using CommunityToolkit.Maui.Media;

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder
            .UseMauiApp<App>()
			.UseMauiCommunityToolkit();

        builder.Services.AddSingleton<ISpeechToText>(SpeechToText.Default);
        // For offline recognition
        // builder.Services.AddSingleton<ISpeechToText>(OfflineSpeechToText.Default);
        return builder.Build();
    }
}
```

> In case you need to register both `SpeechToText` and `OfflineSpeechToText`, you can use `KeyedService`.

Now you can inject the service like this:

```csharp
public partial class MainPage : ContentPage
{
    private readonly ISpeechToText speechToText;
    private CancellationTokenSource? cancellationTokenSource;

	public MainPage(ISpeechToText speechToText)
	{
		InitializeComponent();
        this.speechToText = speechToText;
	}
	
	public async void Listen(object? sender, EventArgs args)
	{
		cancellationTokenSource?.Cancel();
		cancellationTokenSource = new CancellationTokenSource();

		var isGranted = await Permissions.RequestAsync<Permissions.Microphone>() is PermissionStatus.Granted
			&& await speechToText.RequestPermissions(cancellationTokenSource.Token);
        if (!isGranted)
        {
            await Toast.Make("Permission not granted").Show(CancellationToken.None);
            return;
        }

        await speechToText.StartListenAsync(new SpeechToTextOptions { Culture = CultureInfo.CurrentCulture, ShouldReportPartialResults = true }, cancellationTokenSource.Token);
	}
}
```

## Examples

You can find an example of `SpeechToText` in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Essentials/SpeechToTextPage.xaml).

For offline recognition, you can use this sample: [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Essentials/OfflineSpeechToTextPage.xaml).

## API

You can find the source code for `SpeechToText` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui.Core/Essentials/SpeechToText/ISpeechToText.shared.cs).
