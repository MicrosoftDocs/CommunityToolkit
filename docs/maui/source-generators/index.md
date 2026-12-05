---
title: Bindable property source generators - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: "The BindableProperty and AttachedBindableProperty source generators write the BindableProperty boilerplate for you."
ms.date: 12/05/2026
---

# Bindable property source generators

The .NET MAUI Community Toolkit has two source generators that write the `BindableProperty` code for you:

| Attribute | Use it for |
| --------- | ---------- |
| [`[BindableProperty]`](bindable-property.md) | A property of a `BindableObject`, such as a custom `View`. |
| [`[AttachedBindableProperty<T>]`](attached-bindable-property.md) | An attached property, with its `Get{Name}` and `Set{Name}` methods. |

Both attributes live in the `CommunityToolkit.Maui` namespace and ship in the `CommunityToolkit.Maui` NuGet package.

## Get started

1. Add the [`CommunityToolkit.Maui` NuGet package](../get-started.md) and call `UseMauiCommunityToolkit()` as usual.
1. Use C# 13 or later for `partial` properties. Property initializers need C# 14 (diagnostic [`MCTSG016`](diagnostics.md#mctsg016)).
1. Add the `partial` modifier to the class, then add the attribute:

```csharp
using CommunityToolkit.Maui;

namespace BindablePropertySourceGeneratorSample;

public partial class CustomButton : Button
{
    [BindableProperty]
    public partial int Number { get; set; }
}
```

The generator writes the property body and a `public static readonly BindableProperty NumberProperty` field.

## In this section

- [`[BindableProperty]`](bindable-property.md): options, default values, read-only properties and callbacks.
- [`[AttachedBindableProperty<T>]`](attached-bindable-property.md): options, defaults, nullability and accessibility.
- [Using the generated properties with XAML source generation](xaml-source-generation.md): which XAML features fail in the same project, and the workaround.
- [Diagnostics](diagnostics.md): every `MCTSG005` to `MCTSG043` rule.
- [Upgrading from the experimental release](upgrade-from-experimental.md): what changed, and what to change in your code.

## Examples

You can find an example of both attributes in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Extensions/BindablePropertySourceGeneratorsPage.xaml).

## API

You can find the source code for the attributes over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/tree/main/src/CommunityToolkit.Maui/Primitives/BindablePropertySourceGeneratorPrimitives).
