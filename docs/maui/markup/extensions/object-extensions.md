---
title: Object extensions - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: The Object Extensions provide a series of extension methods that support configuring any object.
ms.date: 12/23/2026
---

# Object extensions

The `Object` extensions provide a series of extension methods that support configuring any C# object (including reference types, value types, records, structs, etc).

The extensions offer the following methods:

## Assign

The `Assign` method makes it possible to assign a variable fluently. This is extremely useful for setting up a view-to-view binding.

This example binds the `TextColor` of the `Label` to be the inverse of its `BackgroundColor`:

```csharp
Content = new Label()
    .Assign(out var label)
    .Bind(
        Label.TextColorProperty,
        static (Label label) => label.BackgroundColor,
        source: label,
        converter: new ColorToInverseColorConverter());
```

## Invoke

The `Invoke` method runs an `Action` on an object and returns the same object.

One benefit is the ability to fluently configure other parts of your application.

To add an event handler, use the [`On<Event>` methods](events.md). Use `Invoke` and `+=` for a handler that you must remove later with `-=`, and for the events that your own controls or other libraries' controls declare:

```csharp
new CollectionView()
    .Invoke(collectionView => collectionView.SelectionChanged += HandleSelectionChanged);
```
