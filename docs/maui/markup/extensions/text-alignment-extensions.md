---
title: TextAlignment extensions - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: The TextAlignment extensions provide a series of extension methods that support configuring the text alignment of controls implementing ITextAlignment.
ms.date: 12/22/2026
---

# TextAlignment extensions

The `TextAlignment` extensions provide a series of extension methods that support configuring the text alignment of controls implementing `ITextAlignment`.

## TextStart

The `TextStart` method sets the `ITextAlignment.HorizontalTextAlignment` property to `TextAlignment.Start`.

Here's an example setting `Label.HorizontalTextAlignment` to `TextAlignment.Start` using `TextStart`:

```cs
new Label().TextStart()
```

## TextCenterHorizontal

The `TextCenterHorizontal` method sets the `ITextAlignment.HorizontalTextAlignment` property to `TextAlignment.Center`.

Here's an example setting `Label.HorizontalTextAlignment` to `TextAlignment.Center` using `TextCenterHorizontal`:

```cs
new Label().TextCenterHorizontal()
```

## TextEnd

The `TextEnd` method sets the `ITextAlignment.HorizontalTextAlignment` property to `TextAlignment.End`.

Here's an example setting `Label.HorizontalTextAlignment` to `TextAlignment.End` using `TextEnd`:

```cs
new Label().TextEnd()
```

## TextJustify

The `TextJustify` method sets the `ITextAlignment.HorizontalTextAlignment` property to `TextAlignment.Justify`.

Here's an example setting `Label.HorizontalTextAlignment` to `TextAlignment.Justify` using `TextJustify`:

```cs
new Label().TextJustify()
```

## TextTop

The `TextTop` method sets the `ITextAlignment.VerticalTextAlignment` property to `TextAlignment.Start`.

Here's an example setting `Label.VerticalTextAlignment` to `TextAlignment.Start` using `TextTop`:

```cs
new Label().TextTop()
```

## TextCenterVertical

The `TextCenterVertical` method sets the `ITextAlignment.VerticalTextAlignment` property to `TextAlignment.Center`.

Here's an example setting `Label.VerticalTextAlignment` to `TextAlignment.Center` using `TextCenterVertical`:

```cs
new Label().TextCenterVertical()
```

## TextBottom

The `TextBottom` method sets the `ITextAlignment.VerticalTextAlignment` property to `TextAlignment.End`.

Here's an example setting `Label.VerticalTextAlignment` to `TextAlignment.End` using `TextBottom`:

```cs
new Label().TextBottom()
```

## TextCenter

The `TextCenter` method sets both the `ITextAlignment.HorizontalTextAlignment` property and the `ITextAlignment.VerticalTextAlignment` property to `TextAlignment.Center`.

Here's an example setting both `Label.VerticalTextAlignment` and `Label.HorizontalTextAlignment` to `TextAlignment.Center` using `TextCenter`:

```cs
new Label().TextCenter()
```

## LeftToRight

The `LeftToRight` namespace contains two extension methods, `TextLeft` and `TextRight`, which align to left-to-right script.

To use the `LeftToRight` extensions, we first need to add the following `using` directive:

```cs
using CommunityToolkit.Maui.Markup.LeftToRight;
```

### TextLeft

The `TextLeft` method sets the `ITextAlignment.HorizontalTextAlignment` property to `TextAlignment.Start`, aligning to left-to-right script.

Here's an example setting `Label.HorizontalTextAlignment` to `TextAlignment.Start` using `TextLeft`:

```cs
using CommunityToolkit.Maui.Markup.LeftToRight;

// ...

new Label().TextLeft()
```

### TextRight

The `TextRight` method sets the `ITextAlignment.HorizontalTextAlignment` property to `TextAlignment.End`, aligning to left-to-right script.

Here's an example setting `Label.HorizontalTextAlignment` to `TextAlignment.End` using `TextRight`:

```cs
using CommunityToolkit.Maui.Markup.LeftToRight;

// ...

new Label().TextRight()
```

## RightToLeft

The `RightToLeft` namespace contains two extension methods, `TextLeft` and `TextRight`, which align to right-to-left script.

To use the `LeftToRight` extensions, we first need to add the following `using` directive:

```cs
using CommunityToolkit.Maui.Markup.RightToLeft;
```

### TextLeft

The `TextLeft` method sets the `ITextAlignment.HorizontalTextAlignment` property to `TextAlignment.End`, aligning to right-to-left script.

Here's an example setting `Label.HorizontalTextAlignment` to `TextAlignment.End` using `TextLeft`:

```cs
using CommunityToolkit.Maui.Markup.RightToLeft;

// ...

new Label().TextLeft()
```

### TextRight

The `TextRight` method sets the `ITextAlignment.HorizontalTextAlignment` property to `TextAlignment.Start`, aligning to right-to-left script.

Here's an example setting `Label.HorizontalTextAlignment` to `TextAlignment.Start` using `TextRight`:

```cs
using CommunityToolkit.Maui.Markup.RightToLeft;

// ...

new Label().TextRight()
```

## Your own controls

A class that implements `ITextAlignment` itself gets the same extension methods. It gets the methods for each alignment property that has a setter your app's code can use. `TextCenter` sets both properties, so it needs both setters.

```cs
public class Badge : View, ITextAlignment
{
    public TextAlignment HorizontalTextAlignment { get; set; }
    public TextAlignment VerticalTextAlignment { get; set; }
}

// ...

new Badge().TextCenter()
```

A generic control works the same way, and you don't need to pass type arguments:

```cs
public class Box<T> : View, ITextAlignment
{
    public TextAlignment HorizontalTextAlignment { get; set; }
    public TextAlignment VerticalTextAlignment { get; set; }
}

// ...

new Box<int>().TextCenter()
```

On a class that derives from a generic control, the methods return the generic type, here `Box<int>`. To get the derived type back, pass the type arguments:

```cs
public class IntBox : Box<int>;

// ...

Box<int> box = new IntBox().TextCenter();
IntBox intBox = new IntBox().TextCenter<IntBox, int>();
```

A class gets no methods if it's `private`, `protected` or `file`, or is nested in such a class or in a generic class. To get them, make it a top-level `public` or `internal` class.

Call these methods as extension methods, such as `new Badge().TextCenter()`. Don't call them through the generated class, because its name changes when a second control has the same class name.

In a UI library, give each control that gets these methods its own class name, `internal` ones included. Adding a second one with the same class name breaks apps and packages built against the older version: calls to these methods on the first control throw `TypeLoadException` until the caller is rebuilt.
