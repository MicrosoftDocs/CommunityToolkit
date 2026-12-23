---
title: BindableProperty attribute - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: "The [BindableProperty] attribute generates a BindableProperty and the property body for a partial property."
ms.date: 12/23/2026
---

# BindableProperty attribute

`[BindableProperty]` generates a `BindableProperty` for a `partial` property. It writes the property body and a `public static readonly BindableProperty {PropertyName}Property` field.

Rules:

- The property is an instance property of a `partial` type that derives from `BindableObject` (diagnostic [`MCTSG037`](diagnostics.md#mctsg037)).
- It has a getter, and is `public`, `internal` or `protected internal`.
- Its type can be stored as `object`: no pointer, `ref` or `ref struct` types ([`MCTSG038`](diagnostics.md#mctsg038)).
- It is not an indexer, a static property or an explicit interface implementation.

[`MCTSG005` to `MCTSG044`](diagnostics.md#all-diagnostics) report every case the generator cannot handle.

## Syntax

### C#

```csharp
using CommunityToolkit.Maui;

namespace BindablePropertySourceGeneratorSample;

public partial class CustomButton : Button
{
    [BindableProperty]
    public partial int Number { get; set; }
}
```

The generator writes `NumberProperty`, so you can use it like any other bindable property, for example as the target of a binding.

### XAML

Use the property as you would any other. This markup comes from the Sample app, where `Level` is a `[BindableProperty]` of `BindablePropertyDemoGauge`:

```xaml
<views:BindablePropertyDemoGauge x:Name="Gauge" Level="{Binding Level}" ChangeCount="{Binding ChangeCount}" Summary="{Binding Summary}" />
```

> [!IMPORTANT]
> With the default XAML source generator of .NET MAUI 11, XAML in the same project as the class fails to build for `{DynamicResource}`, `{x:Static}` and `VisualState` setters on the property. See [Using the generated properties with XAML source generation](xaml-source-generation.md).

## Options

All options are named arguments of the attribute, such as `[BindableProperty(DefaultBindingMode = BindingMode.TwoWay)]`.

| Option | Type | Default | Effect |
| ------ | ---- | ------- | ------ |
| `DefaultBindingMode` | `BindingMode` | `OneWay`. `OneWayToSource` for a [read-only](#read-only-properties) property. | The default binding mode. An explicit `BindingMode.Default` means `OneWay`. |
| `ValidateValueMethodName` | `string?` | `null` | Name of the method that validates a new value. It returns `false` to reject the value. |
| `PropertyChangedMethodName` | `string?` | `null` | Name of the method that runs after the value changed. |
| `PropertyChangingMethodName` | `string?` | `null` | Name of the method that runs just before the value changes. |
| `CoerceValueMethodName` | `string?` | `null` | Name of the method that coerces a new value, for example to keep it in a range. |
| `DefaultValueCreatorMethodName` | `string?` | `null` | Name of the method that creates the default value of each instance. The property initializer is then ignored ([`MCTSG022`](diagnostics.md#mctsg022)). The creator must not return a static field or property that holds a mutable object ([`MCTSG043`](diagnostics.md#mctsg043)). |

## Default values

The property initializer is the default value:

```csharp
[BindableProperty]
public partial int Level { get; set; } = 5;
```

The generator evaluates the initializer in one of two ways:

| Initializer | Result |
| ----------- | ------ |
| One shared value: a constant, an enum value, `null`, `default`, a `static readonly` field such as `TimeSpan.Zero`, or a struct constructor such as `new Thickness(4)`. | It becomes the `defaultValue` of `{PropertyName}Property`. A `static readonly` field of a value type or of an immutable type is shared on purpose. |
| Anything else, such as `new List<string>()`, `DateTime.Now`, or a value that needs a user-defined conversion. | It runs once for each instance through a generated creator. `{PropertyName}Property.DefaultValue` is `default` for the property type. `ClearValue` returns the property to the object the initializer made for that instance, with any changes made to it since, as it does for any default value creator. |

A static field or property that holds a mutable object, such as a `List<T>`, an array or a `Style`, is shared too, so every control would use the same instance. [`MCTSG043`](diagnostics.md#mctsg043) reports it, and the code fix copies a collection with `[.. Shared]`. Use `new List<string>()` or `[]` instead.

The Sample gives every control its own creation time:

```csharp
[BindableProperty]
public partial DateTime CreatedAt { get; set; } = DateTime.Now;
```

A value that needs a user-defined conversion also gets one value for each instance, with or without an explicit cast:

```csharp
public partial class ImageSourceInitializerHost : View
{
    [BindableProperty]
    public partial ImageSource Source { get; set; } = "a.png";
}

public partial class ExplicitImageSourceCastHost : View
{
    [BindableProperty]
    public partial ImageSource Source { get; set; } = (ImageSource)"a.png";
}
```

In both classes, each instance gets its own `FileImageSource`, and `SourceProperty.DefaultValue` is `null`.

> [!NOTE]
> An initializer that reads a `static readonly` field of the declaring class is only shared when that field is already assigned when the property is created. A field that a static constructor assigns gives a creator instead. If you declare `{PropertyName}Property = Create{PropertyName}Property();` yourself (see [XAML source generation](xaml-source-generation.md)), so does a field declared after it, or in another file or partial declaration. The initializer then runs once for each instance.

To create the default yourself, name a method. The method must be `static object {MethodName}(BindableObject bindable)`:

```csharp
[BindableProperty(DefaultValueCreatorMethodName = nameof(CreateDefaultMargin))]
public new partial Thickness Margin { get; set; }

static object CreateDefaultMargin(BindableObject bindable) => Options.DefaultPopupSettings.Margin;
```

A creator must not return a static field or property that holds a mutable object. Every instance would share it, and [`MCTSG043`](diagnostics.md#mctsg043) reports it. Return a new instance, or a value type such as `Thickness`, which is copied.

This is how the toolkit's `Popup` creates its default `Margin`. On the creator path, `MarginProperty.DefaultValue` is `default` for `Thickness`, because each instance gets its own value.

## Read-only properties

A property with no setter, or with a `private`, `protected` or `private protected` setter, is read-only. The generator then:

- Calls `BindableProperty.CreateReadOnly`.
- Keeps a private `BindablePropertyKey` field named `{camelCasePropertyName}PropertyKey`. The first letter is lower case, so `Count` gives `countPropertyKey`. This name does not change between releases.
- Defaults the binding mode to `OneWayToSource`, like .NET MAUI's `CreateReadOnly`. Set `DefaultBindingMode = BindingMode.OneWay` to change it.

A `private`, `protected` or `private protected` setter writes through the key. A get-only property has no setter, so set it from the declaring type with `SetValue(summaryPropertyKey, value)`:

```csharp
[BindableProperty]
public partial int ChangeCount { get; private set; }

[BindableProperty]
public partial string Summary { get; }

void UpdateSummary(string summary) => SetValue(summaryPropertyKey, summary);
```

> [!NOTE]
> Two read-only properties whose names differ only by the case of the first letter would share a key name ([`MCTSG015`](diagnostics.md#mctsg015)).

## Callbacks

Name each callback with `nameof`. The callback is a `static` method, or a `static` field or property that holds a delegate. The name can be qualified, such as `Helpers.OnCountChanged`. The member must be accessible from the declaring type, and a method that another source generator writes is found too.

| Option | Signature |
| ------ | --------- |
| `ValidateValueMethodName` | `static bool {MethodName}(BindableObject bindable, object value)` |
| `CoerceValueMethodName` | `static object {MethodName}(BindableObject bindable, object value)` |
| `PropertyChangedMethodName` | `static void {MethodName}(BindableObject bindable, object oldValue, object newValue)` |
| `PropertyChangingMethodName` | `static void {MethodName}(BindableObject bindable, object oldValue, object newValue)` |
| `DefaultValueCreatorMethodName` | `static object {MethodName}(BindableObject bindable)` |

This example is from the Sample app:

```csharp
public partial class BindablePropertyDemoGauge : Label
{
    public const int MinimumLevel = 0;
    public const int MaximumLevel = 10;

    [BindableProperty(DefaultBindingMode = BindingMode.TwoWay, PropertyChangedMethodName = nameof(OnLevelChanged), CoerceValueMethodName = nameof(CoerceLevel))]
    public partial int Level { get; set; } = 5;

    [BindableProperty]
    public partial int ChangeCount { get; private set; }

    static object CoerceLevel(BindableObject bindable, object value)
        => Math.Clamp((int)value, MinimumLevel, MaximumLevel);

    static void OnLevelChanged(BindableObject bindable, object oldValue, object newValue)
    {
        var gauge = (BindablePropertyDemoGauge)bindable;
        gauge.ChangeCount++;
    }
}
```

A name that cannot be used is reported as an error on the attribute argument: not found ([`MCTSG010`](diagnostics.md#mctsg010)), not accessible ([`MCTSG039`](diagnostics.md#mctsg039)), not `static` ([`MCTSG011`](diagnostics.md#mctsg011)), wrong signature ([`MCTSG012`](diagnostics.md#mctsg012)), and the cases in [`MCTSG023`](diagnostics.md#mctsg023) to [`MCTSG025`](diagnostics.md#mctsg025).

### Code in a callback string

A callback option can also hold code, such as a lambda:

```csharp
// Card.xaml contains <Label x:Name="TitleLabel" />
public partial class Card : ContentView
{
    public Card() => InitializeComponent();

    [BindableProperty(PropertyChangedMethodName = "(bindable, oldValue, newValue) => ((Card)bindable).TitleLabel.Text = (string)newValue")]
    public partial string Title { get; set; }
}
```

The code can use what your file can use, except a `file`-local type: its `using` directives, the private members of the class, and members that source generators write, such as `x:Name` elements. The code is static, so reach instance members through `bindable`, as the example does. Code that does not compile is reported on the argument ([`MCTSG044`](diagnostics.md#mctsg044)).

Prefer `nameof` and a method. The editor does not complete or refactor code inside a string. It can also report a `using` directive as unnecessary (`IDE0005`) when only such code needs it. Keep that directive.

> [!NOTE]
> In v18.0.0, callback code cannot use everything listed here. The example above builds there, but setting `Title` throws a `NullReferenceException`. Use a later release.

## Attributes you put on the property

`[Obsolete]` and `[Experimental]` on the property are copied to the generated `{PropertyName}Property` field. Code that uses the field gets the same diagnostic as code that uses the property.

## Examples

You can find an example of this attribute in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Extensions/BindablePropertySourceGeneratorsPage.xaml).

## API

You can find the source code for `BindablePropertyAttribute` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Primitives/BindablePropertySourceGeneratorPrimitives/BindablePropertyAttribute.shared.cs).
