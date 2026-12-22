---
title: FlexLayout extensions - .NET MAUI Community Toolkit
author: danielftz
description: The FlexLayout extensions provide a series of extension methods that support configuring a FlexLayout and positioning Views in it.
ms.date: 12/22/2026
---

# FlexLayout extensions

The FlexLayout extensions provide a series of extension methods that support configuring a `FlexLayout` and positioning a `View` in it. To add views, see [`Children`](layout-extensions.md#children).

The extensions offer the following methods:

## AlignContent

The `AlignContent` method sets how the lines of a wrapping `FlexLayout` are distributed on the cross axis.

```cs
new FlexLayout().AlignContent(FlexAlignContent.Center);
```

## AlignItems

The `AlignItems` method sets how the children of a `FlexLayout` are aligned on the cross axis.

```cs
new FlexLayout().AlignItems(FlexAlignItems.Center);
```

## AlignSelf

The `AlignSelf` extension method allows you to set how a `View` in `FlexLayout` is aligned on the cross axis. Setting this property overrides the `AlignItems` property set on the parent `FlexLayout` itself. For further detail refer to the [Microsoft documentation](/dotnet/maui/user-interface/layouts/flexlayout#alignself).

The following example sets the `AlignSelfProperty` for a `Label` to `FlexAlignSelf.Stretch`:

```cs
new Label().AlignSelf(FlexAlignSelf.Stretch);
```

## Basis

The `Basis` extension method allows you to set the amount of space that's allocated to a `View` in `FlexLayout` on the main axis. The size can be specified in device-independent units, as a fraction from 0 to 1 of the `FlexLayout` size, or based on the `View`'s requested width or height. For further detail refer to the [Microsoft documentation](/dotnet/maui/user-interface/layouts/flexlayout#basis).

The following example sets the `BasisProperty` for a `Label` to `new FlexBasis(50)`

```cs
new Label().Basis(50);
```

There is an additional overload for `Basis` that accepts both `float length` and `bool isRelative`.

When `isRelative` is `true`, `length` is a fraction from 0 to 1. A value outside that range throws an `ArgumentException`.

The following example makes a `Label` take half of the `FlexLayout`:

```cs
new Label().Basis(0.5f, isRelative: true);
```

## BasisPercentage

The `BasisPercentage` method sets the basis of a `View` as a percentage of the `FlexLayout` size, from 0 to 100, like `FlexLayout.Basis="50%"` in XAML. A value outside that range throws an `ArgumentException`.

```cs
new Label().BasisPercentage(50);
```

## Direction

The `Direction` method sets the direction in which a `FlexLayout` arranges its children.

```cs
new FlexLayout().Direction(FlexDirection.Column);
```

## Grow

The `Grow` extension method specifies the amount of available space a `View` in `FlexLayout` should use on the main axis. For further detail refer to the [Microsoft documentation](/dotnet/maui/user-interface/layouts/flexlayout#grow).

The following example sets the `GrowProperty` for a `Label` to `1f`

```cs
new Label().Grow(1f);
```

## JustifyContent

The `JustifyContent` method sets how the children of a `FlexLayout` are distributed on the main axis.

```cs
new FlexLayout().JustifyContent(FlexJustify.SpaceBetween);
```

## Order

The `Order` extension method allows you to change the order that the children of the FlexLayout are arranged.  Setting this property overrides the order that it appears in the `Children` collection. For further detail refer to the [Microsoft documentation](/dotnet/maui/user-interface/layouts/flexlayout#order).

The following example sets the `OrderProperty` for a `Label` to `1`

```cs
new Label().Order(1);
```

## Position

The `Position` method sets the `FlexLayout.Position` property. In .NET MAUI 11 it has almost no visible effect: it doesn't change how the `FlexLayout` arranges its children. .NET MAUI also ignores a value that is set before the `FlexLayout` has a parent, as in a fluent chain. To place a view at exact coordinates, use `AbsoluteLayout`.

```cs
new FlexLayout().Position(FlexPosition.Absolute);
```

## Shrink

The `Shrink` extension method allows you to indicate which `View` in `FlexLayout` is given priority in being displayed at their full sizes when the aggregate size of `Children` is greater than 
on the main axis. For further detail refer to the [Microsoft documentation](/dotnet/maui/user-interface/layouts/flexlayout#shrink).

The following example sets the `ShrinkProperty` for a `Label` to `0f`

```cs
new Label().Shrink(0f);
```

## Wrap

The `Wrap` method sets whether a `FlexLayout` wraps its children onto more lines.

```cs
new FlexLayout().Wrap(FlexWrap.Wrap);
```

## API

You can find the source code for the `FlexLayout` extension methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/FlexLayoutExtensions.cs).