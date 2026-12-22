---
title: ScrollView extensions - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: The ScrollView extensions provide a series of extension methods that support configuring a ScrollView.
ms.date: 12/22/2026
---

# ScrollView extensions

The `ScrollView` extensions provide a series of extension methods that support configuring a `ScrollView`.

The extensions offer the following methods. To set what scrolls, see [`Content`](content-view-extensions.md#content).

## Orientation

The `Orientation` method sets the direction in which a `ScrollView` scrolls: `Vertical`, `Horizontal`, `Both` or `Neither`.

```csharp
new ScrollView().Orientation(ScrollOrientation.Horizontal);
```

## ScrollBarVisibility

The `ScrollBarVisibility` method sets the visibility of both the horizontal and vertical scroll bars.

```csharp
new ScrollView().ScrollBarVisibility(ScrollBarVisibility.Never);
```

## HorizontalScrollBarVisibility

The `HorizontalScrollBarVisibility` method sets the visibility of the horizontal scroll bar.

```csharp
new ScrollView().HorizontalScrollBarVisibility(ScrollBarVisibility.Never);
```

## VerticalScrollBarVisibility

The `VerticalScrollBarVisibility` method sets the visibility of the vertical scroll bar.

```csharp
new ScrollView().VerticalScrollBarVisibility(ScrollBarVisibility.Always);
```

## CascadeInputTransparent

The `CascadeInputTransparent` method sets whether an input-transparent `ScrollView` makes its children input transparent too. It has no effect while `InputTransparent` is `false`. Pass `true` or `false`. The .NET MAUI default is `true`.

```csharp
new ScrollView().InputTransparent(true).CascadeInputTransparent(false);
```

To go edge to edge or avoid the keyboard, see [`SafeAreaEdges`](layout-extensions.md#safeareaedges).

## API

You can find the source code for the `ScrollView` extension methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).
