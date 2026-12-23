---
title: Obsolete APIs - .NET MAUI Community Toolkit Markup
author: TheCodeTraveler
description: The obsolete APIs of the .NET MAUI Community Toolkit Markup library, with what replaces each one.
ms.date: 12/22/2026
---

# C# Markup obsolete APIs

Each obsolete API names its replacement, and is removed in the .NET 12 release.

| ID | Obsolete | Replacement |
|---|---|---|
| [MCTM102](#MCTM102) | Text alignment calls by class name, such as `TextAlignmentExtensions_Label.TextCenter(label)` | `label.TextCenter()` |
| [MCTM103](#MCTM103) | Text alignment methods for `EntryCell` | An `Entry` in a `CollectionView` |

<a id="MCTM102"></a>

## MCTM102

The alignment methods of .NET MAUI's controls are now in the `CommunityToolkit.Maui.Markup` package. A call by the old, generated class name still compiles, with this warning. Only a project whose code names one of the old classes, such as `TextAlignmentExtensions_Label`, gets them.

```csharp
var label = new Label();

// Obsolete
TextAlignmentExtensions_Label.TextCenter(label);

// Use
label.TextCenter();
```

A file that imports the old class with `using static` and calls `label.TextCenter()` also needs `using CommunityToolkit.Maui.Markup;`, or it reports CS1061.

Your own controls that implement `ITextAlignment` aren't affected.

<a id="MCTM103"></a>

## MCTM103

`ListView` and `TableView`, the controls that use `EntryCell`, are obsolete in .NET MAUI. Use a `CollectionView` with an `Entry` in its `ItemTemplate`.

```csharp
// Obsolete
new EntryCell().TextCenter();

// Use
new CollectionView
{
    ItemTemplate = new DataTemplate(() => new Entry().TextCenter())
};
```
