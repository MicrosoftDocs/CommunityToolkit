---
title: .NET MAUI Community Toolkit documentation
author: bijington
description: The .NET MAUI Community Toolkit is a collection of reusable elements for application development with .NET MAUI, including animations, behaviors, converters, effects, and helpers.
ms.date: 12/25/2026
---

# .NET Multi-platform App UI (.NET MAUI) Community Toolkit documentation

The .NET MAUI Community Toolkit is a collection of reusable elements for application development with [.NET MAUI][maui-url], including animations, behaviors, converters, effects, and helpers. It simplifies and demonstrates common developer tasks when building iOS, Android, macOS and WinUI applications using [.NET MAUI][maui-url].

The .NET MAUI Community Toolkit is available as a set of NuGet Packages for new or existing [.NET MAUI][maui-url] projects.

You can also preview the capabilities of the toolkit by running the sample app available in the .NET MAUI Community Toolkit repo.

Feel free to browse the documentation using the table of contents on the left side of this page.

[maui-url]: /dotnet/maui/ "Microsoft .NET MAUI documentation"

## Supported versions

The .NET MAUI Community Toolkit supports the platforms officially supported by [Microsoft](/dotnet/maui/supported-platforms):

* Android 7.0 (API 24) or higher. [MediaElement](views/MediaElement.md) requires Android 8.0 (API 26) or higher.
* iOS 15.0 or higher.
* macOS 14 or higher, using Mac Catalyst 17.0.
* Windows 10 version 1809 (10.0.17763) or higher, using [Windows UI Library (WinUI) 3](/windows/apps/winui/winui3/).

These versions match the minimum versions of .NET MAUI 11.

From CommunityToolkit.Maui v18.0.0, CommunityToolkit.Maui.Camera v9.0.0 and CommunityToolkit.Maui.MediaElement v13.0.0, the toolkit needs .NET MAUI 11.0.10 or later, because .NET MAUI 11.0.0 crashes on iOS 17 and earlier ([dotnet/maui#38662](https://github.com/dotnet/maui/pull/38662)). An app that references `Microsoft.Maui.Controls` 11.0.0 directly fails to restore with NU1605. Reference 11.0.10 or later. If your new project still references 11.0.0, add `<MauiVersion>11.0.20</MauiVersion>` (or a later version) to the first `PropertyGroup` of your project file.

## [Get started][get-started]

Follow the [Getting started guide][get-started] to install the **CommunityToolkit.Maui** NuGet packages into your existing or new [.NET MAUI][maui-url] projects.

[get-started]: get-started.md "Getting started guide"

## [Camera scenarios](scenarios/index.md)

Extend `CameraView` to scan barcodes, detect objects in preview frames, or apply effects to captured photos and the live preview.

## Open source

The .NET MAUI Community Toolkit is built as a set of open source projects hosted on GitHub by the community. Please feel free to join the team in contributing in any possible way that you can:

### CommunityToolkit.Maui

* [GitHub repository](https://github.com/CommunityToolkit/Maui)
* [Report an issue](https://github.com/CommunityToolkit/Maui/issues/new/choose)
* [Documentation repository](https://github.com/MicrosoftDocs/CommunityToolkit)
* [Report an issue with the documentation](https://github.com/MicrosoftDocs/CommunityToolkit/issues/new)

### CommunityToolkit.Maui.Markup

* [GitHub repository](https://github.com/CommunityToolkit/Maui.Markup)
* [Report an issue](https://github.com/CommunityToolkit/Maui.Markup/issues/new/choose)
* [Documentation repository](https://github.com/MicrosoftDocs/CommunityToolkit)
* [Report an issue with the documentation](https://github.com/MicrosoftDocs/CommunityToolkit/issues/new)
