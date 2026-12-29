---
title: Getting Started with the .NET Multi-platform App UI (.NET MAUI) Community Toolkit
author: bijington
description: The toolkit is available as a set of NuGet packages that can be added to any existing or new .NET MAUI project.
ms.date: 12/25/2026
---

# Getting Started with the .NET Multi-platform App UI (.NET MAUI) Community Toolkit

This article covers how to get started using the packages provided as part of the .NET MAUI Community Toolkit project.

## Adding the NuGet package(s)

The toolkit is available as a set of NuGet packages that can be added to any existing or new project using Visual Studio.

1. Open an existing project, or create a new project as per the [.NET MAUI setup documentation](/dotnet/maui/get-started/first-app)

2. In the Solution Explorer panel, right click on your project name and select **Manage NuGet Packages**. Search for **CommunityToolkit.Maui**, and choose the desired NuGet Package from the list.

    ![Manage NuGet Packages...](images/get-started/manage-nuget.png "Right click on the solution and select 'Manage NuGet Packages...'")

    > [!NOTE]
    > `CommunityToolkit.Maui`, `CommunityToolkit.Maui.Camera` and `CommunityToolkit.Maui.MediaElement` need .NET MAUI 11.0.10 or later. If your new project still references 11.0.0, the restore fails with `NU1605`: add `<MauiVersion>11.0.20</MauiVersion>` (or a later version) to the first `PropertyGroup` of your project file.

3. Choose the toolkit(s) that are most appropriate for your needs from the options below:

### [CommunityToolkit.Maui](#tab/CommunityToolkitMaui)

This package is a collection of Animations, Behaviors, Converters, and Custom Views for development with .NET MAUI. It simplifies and demonstrates common developer tasks building iOS, Android, macOS and Windows apps with .NET MAUI.

**Package name:** `CommunityToolkit.Maui`

**Package url:** https://www.nuget.org/packages/CommunityToolkit.Maui

#### Initializing the package

First the using statement needs to be added to the top of your *MauiProgram.cs* file

```csharp
using CommunityToolkit.Maui;
```

In order to use the toolkit correctly the `UseMauiCommunityToolkit` method must be called on the `MauiAppBuilder` class when bootstrapping an application the *MauiProgram.cs* file. The following example shows how to perform this.

```csharp
var builder = MauiApp.CreateBuilder();
builder
    .UseMauiApp<App>()
    .UseMauiCommunityToolkit();
```

To use the features of the toolkit please refer to the documentation pages for each specific feature.

### [Markup](#tab/CommunityToolkitMauiMarkup)

This package is a set of fluent helper methods and classes to simplify building declarative .NET MAUI user interfaces in C#.

**Package name:** `CommunityToolkit.Maui.Markup`

**Package url:** https://www.nuget.org/packages/CommunityToolkit.Maui.Markup

#### Initializing the package

First the using statement needs to be added to the top of your *MauiProgram.cs* file

```csharp
using CommunityToolkit.Maui.Markup;
```

In order to use the toolkit correctly the `UseMauiCommunityToolkitMarkup` method must be called on the `MauiAppBuilder` class when bootstrapping an application the *MauiProgram.cs* file. The following example shows how to perform this.

```csharp
var builder = MauiApp.CreateBuilder();
builder
    .UseMauiApp<App>()
    .UseMauiCommunityToolkitMarkup();
```

To use the features of the toolkit please refer to the documentation pages for each specific feature.

### [Maps](#tab/CommunityToolkitMauiMaps)

> [!WARNING]
> `CommunityToolkit.Maui.Maps` was deprecated in the toolkit's last .NET 10 release and is removed in the .NET 11 release. The package has no .NET 11 version. Use .NET MAUI's own `Map` from the `Microsoft.Maui.Controls.Maps` package instead. For the steps to move to it, see [Map](views/Map.md).

### [MediaElement](#tab/CommunityToolkitMauiMediaElement)

This package enables you to play audio and video in your .NET MAUI application.

`MediaElement` needs Android 8.0 (API 26) or later. Set the Android `SupportedOSPlatformVersion` in your project file to `26.0`.

**Package name:** `CommunityToolkit.Maui.MediaElement`

**Package url:** https://www.nuget.org/packages/CommunityToolkit.Maui.MediaElement

#### Initializing the package

First the using statement needs to be added to the top of your *MauiProgram.cs* file

```csharp
using CommunityToolkit.Maui;
```

In order to use the `MediaElement` correctly the `UseMauiCommunityToolkitMediaElement` method must be called on the `MauiAppBuilder` class when bootstrapping an application the *MauiProgram.cs* file. The following example shows how to perform this.
You must specify whether to enable the foreground service on Android by setting the `isAndroidForegroundServiceEnabled` parameter to true or false. If you require Rich Media Notifications or background playback on Android, set `isAndroidForegroundServiceEnabled` to `true` when calling `UseMauiCommunityToolkitMediaElement`.

Note: When you pass the constant `true`, the toolkit automatically adds the required Android manifest entries for the foreground service and notifications, so you don't need to add permissions to *AndroidManifest.xml*. For a value that's only known at run time, see [Foreground service on Android](views/MediaElement.md#foreground-service-on-android).

```csharp
var builder = MauiApp.CreateBuilder();
builder
    .UseMauiApp<App>()
    .UseMauiCommunityToolkitMediaElement(isAndroidForegroundServiceEnabled: true);
```

To use the features of the toolkit please refer to the documentation pages for each specific feature.

### [Camera](#tab/CommunityToolkitMauiCamera)

This package enables you to connect to a camera, display a preview from the camera and take photos.

**Package name:** `CommunityToolkit.Maui.Camera`

**Package url:** https://www.nuget.org/packages/CommunityToolkit.Maui.Camera

#### Initializing the package

First the using statement needs to be added to the top of your *MauiProgram.cs* file

```csharp
using CommunityToolkit.Maui;
```

In order to use the `CameraView` correctly, the `UseMauiCommunityToolkitCamera` method must be called on the `MauiAppBuilder` class when bootstrapping an application the *MauiProgram.cs* file. The following example shows how to perform this.

```csharp
var builder = MauiApp.CreateBuilder();
builder
    .UseMauiApp<App>()
    .UseMauiCommunityToolkitCamera();
```

To use the features of the toolkit please refer to the documentation pages for each specific feature.

----

> [!NOTE]
> `CommunityToolkit.Maui`, `CommunityToolkit.Maui.Camera` and `CommunityToolkit.Maui.MediaElement` each have an analyzer that fails the build when its setup call is missing from the method that calls `UseMauiApp`: `MCT001` (CommunityToolkit.Maui), `MCTC001` (Camera), `MCTME001` (MediaElement). Keep these calls in that method, also when you move other setup code into your own extension methods.

## Using the NuGet package(s)

4. Enable Toolkit in `MauiProgram.cs`:

```csharp
var builder = MauiApp.CreateBuilder();
builder.UseMauiApp<App>();
builder.UseMauiCommunityToolkit();
```

4.1. For advanced settings set [CommunityToolkit.Maui.Options](./options.md):

```csharp
builder.UseMauiCommunityToolkit(options =>
{
    options.SetShouldSuppressExceptionsInConverters(false);
    options.SetShouldSuppressExceptionsInBehaviors(false);
    options.SetShouldSuppressExceptionsInAnimations(false);
});
```

5. Check out the rest of the documentation to learn more about implementing specific features.

## Other resources

The [.NET MAUI Community Toolkit GitHub Repository](https://github.com/CommunityToolkit/Maui/tree/main/samples) contains the source code for a sample application that is designed to show how you can use the toolkit to build a .NET MAUI application. **Please note that you will be required to clone or download the repository and compile the source code in order to run the sample application.**

We recommend developers who are new to .NET MAUI to visit the [.NET MAUI](/dotnet/maui/) documentation.

Visit the [.NET MAUI Community Toolkit GitHub Repository](https://github.com/CommunityToolkit/Maui) to see the current source code, what is coming next, and clone the repository.  Community contributions are welcome!
