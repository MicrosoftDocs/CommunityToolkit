---
title: StackLayout extensions - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: The StackLayout extensions provide a series of extension methods that support configuring stack layouts.
ms.date: 12/22/2026
---

# StackLayout extensions

The `StackLayout` extensions provide a series of extension methods that support configuring stack layouts.

The extensions offer the following methods. To add views, see [`Children`](layout-extensions.md#children).

## Spacing

The `Spacing` method sets the space between the children of a `StackLayout`, `VerticalStackLayout` or `HorizontalStackLayout`.

```csharp
new VerticalStackLayout().Spacing(12);
```

## Orientation

The `Orientation` method sets the direction in which a `StackLayout` arranges its children. It isn't available on `VerticalStackLayout` or `HorizontalStackLayout`.

```csharp
new StackLayout().Orientation(StackOrientation.Horizontal);
```

## API

You can find the source code for the `StackLayout` extension methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).
