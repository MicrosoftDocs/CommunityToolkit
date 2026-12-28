---
title: AttachedBindableProperty attribute - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: "The [AttachedBindableProperty<T>] attribute generates an attached BindableProperty with its Get and Set methods."
ms.date: 12/25/2026
---

# AttachedBindableProperty attribute

`[AttachedBindableProperty<T>]` generates an attached `BindableProperty` on a `partial` class. An attached property lets one class assign a value to an object of another class.

The generator writes these members:

- `public static readonly BindableProperty {PropertyName}Property`, created with `BindableProperty.CreateAttached`.
- `static T Get{PropertyName}(BindableObject bindable)`
- `static void Set{PropertyName}(BindableObject bindable, T value)`

Both methods throw `ArgumentNullException` when `bindable` is `null`.

Rules:

- Put the attribute on a `partial` class, or on one of its constructors.
- Repeat the attribute to declare more properties. Each name can be declared once per class ([`MCTSG014`](diagnostics.md#mctsg014)), and it cannot be the name of a `[BindableProperty]` property of the same class ([`MCTSG035`](diagnostics.md#mctsg035)).
- The name is a valid C# identifier that does not start with a lower case letter, such as `Rating` ([`MCTSG008`](diagnostics.md#mctsg008)).
- `T` is not a nullable type. Set `IsNullable` instead.

[`MCTSG005` to `MCTSG043`](diagnostics.md#all-diagnostics) report every case the generator cannot handle.

## Syntax

### C#

The examples on this page need `using CommunityToolkit.Maui;`.

This example is from the Sample app. It declares two attached properties on a `static` class. The Sample also declares the two property fields and the getters, so its own XAML can use them (see [XAML source generation](xaml-source-generation.md)). A class that only C# code or another project uses needs neither.

```csharp
[AttachedBindableProperty<int>("Emphasis", DefaultValue = 0, PropertyChangedMethodName = nameof(OnEmphasisChanged))]
[AttachedBindableProperty<double>("AppliedFontSize", SetterAccessibility = AccessModifier.Private)]
public static partial class BindablePropertyDemoEmphasis
{
    const double baseFontSize = 12;
    const double fontSizePerEmphasisStep = 4;

    static void OnEmphasisChanged(BindableObject bindable, object oldValue, object newValue)
    {
        var appliedFontSize = baseFontSize + ((int)newValue * fontSizePerEmphasisStep);

        if (bindable is Label label)
        {
            label.FontSize = appliedFontSize;
        }

        SetAppliedFontSize(bindable, appliedFontSize);
    }
}
```

Use the generated members from C#:

```csharp
BindablePropertyDemoEmphasis.SetEmphasis(label, 3);
int emphasis = BindablePropertyDemoEmphasis.GetEmphasis(label);
```

The attribute also works on a constructor, so the host does not need a class-level attribute:

```csharp
public partial class GlobalConstructorHost : View
{
    [AttachedBindableProperty<int>("Rank")]
    public GlobalConstructorHost()
    {
    }
}
```

### XAML

`views` is the XML namespace of the class, for example `xmlns:views="clr-namespace:MyLittleApp.Views"`. Set `x:DataType` on the page, so that the bindings are compiled and also work in a trimmed app.

```xaml
<Label Text="Emphasis 3" views:BindablePropertyDemoEmphasis.Emphasis="3" />
<Label Text="Emphasis from the ViewModel" views:BindablePropertyDemoEmphasis.Emphasis="{Binding Emphasis}" />
```

> [!IMPORTANT]
> With the default XAML source generator of .NET MAUI 11, XAML in the same project as the class fails to build for the attached property unless you declare its field and getter. See [Using the generated properties with XAML source generation](xaml-source-generation.md).

## Options

`PropertyName` is the constructor argument. Every other option is a named argument, such as `[AttachedBindableProperty<int>("Rating", DefaultValue = 3)]`.

| Option | Type | Default | Effect |
| ------ | ---- | ------- | ------ |
| `PropertyName` | `string` | Required | Name of the attached property. |
| `IsNullable` | `bool` | `false` | Allows `null`. See [Nullable properties](#nullable-properties). |
| `DefaultValue` | `T?` | The default of `T` | Default value. It must be allowed as an attribute argument. See [Default values](#default-values). It is ignored when `DefaultValueCreatorMethodName` is set ([`MCTSG022`](diagnostics.md#mctsg022)). |
| `DefaultBindingMode` | `BindingMode` | `OneWay`. `OneWayToSource` for a [read-only](#read-only-properties) property. | The default binding mode. An explicit `BindingMode.Default` means `OneWay`. |
| `ValidateValueMethodName` | `string?` | `null` | Name of the method that validates a new value. |
| `PropertyChangedMethodName` | `string?` | `null` | Name of the method that runs after the value changed. |
| `PropertyChangingMethodName` | `string?` | `null` | Name of the method that runs just before the value changes. |
| `CoerceValueMethodName` | `string?` | `null` | Name of the method that coerces a new value. |
| `DefaultValueCreatorMethodName` | `string?` | `null` | Name of the method that creates the default value for each target. It must not return a static field or property that holds a mutable object ([`MCTSG043`](diagnostics.md#mctsg043)). |
| `BindablePropertyXmlDocumentation` | `string?` | `null` | Replaces the XML documentation of the `{PropertyName}Property` field. |
| `GetterMethodXmlDocumentation` | `string?` | `null` | Replaces the XML documentation of `Get{PropertyName}`. |
| `SetterMethodXmlDocumentation` | `string?` | `null` | Replaces the XML documentation of `Set{PropertyName}`. |
| `BindablePropertyAccessibility` | `AccessModifier` | `Public` | Accessibility of the `{PropertyName}Property` field. `None` is not valid ([`MCTSG009`](diagnostics.md#mctsg009)). |
| `GetterAccessibility` | `AccessModifier` | `Public` | Accessibility of `Get{PropertyName}`. `None` generates no getter, and `GetterMethodXmlDocumentation` is then ignored ([`MCTSG042`](diagnostics.md#mctsg042)). |
| `SetterAccessibility` | `AccessModifier` | `Public` | Accessibility of `Set{PropertyName}`. `Protected`, `PrivateProtected`, `Private` and `None` make the property read-only. `None` generates no setter, and `SetterMethodXmlDocumentation` is then ignored ([`MCTSG042`](diagnostics.md#mctsg042)). |

`AccessModifier` has these values:

| Value | Generates |
| ----- | --------- |
| `Public` | `public` |
| `Internal` | `internal` |
| `ProtectedInternal` | `protected internal` |
| `Protected` | `protected` |
| `PrivateProtected` | `private protected` |
| `Private` | `private` |
| `None` | No member. For `SetterAccessibility`, it also makes the property read-only. |

A `static` class cannot declare protected members, so `ProtectedInternal`, `Protected` and `PrivateProtected` are not valid there ([`MCTSG013`](diagnostics.md#mctsg013)). `T` must be at least as accessible as the generated getter and setter ([`MCTSG036`](diagnostics.md#mctsg036)). For an internal type on a public class, set `GetterAccessibility` and `SetterAccessibility` to `Internal` or `None`.

## Default values

`DefaultValue` takes a constant, a `typeof` expression, or a one-dimensional array of those. For any other value, such as a `Color`, `decimal` or `DateTime`, name a creator method. When both are set, the creator decides the value and `DefaultValue` is ignored ([`MCTSG022`](diagnostics.md#mctsg022)).

The creator is `static object {MethodName}(BindableObject bindable)`.

A creator must not return a static field or property that holds a mutable object, such as a `List<T>`. Every target would share it, and [`MCTSG043`](diagnostics.md#mctsg043) reports it. Return a new instance instead.

A non-empty array default is not shared. Each target gets its own copy, and the `{PropertyName}Property.DefaultValue` still holds the array:

```csharp
[AttachedBindableProperty<string[]>("Tags", DefaultValue = new[] { "a" })]
public partial class ArrayDefaultHost : View
{
}
```

`ArrayDefaultHost.GetTags(first)` and `ArrayDefaultHost.GetTags(second)` return different arrays that both contain `"a"`. Reading the same target twice returns the same array, and `ClearValue` restores the default.

## Nullable properties

`T` is `notnull`, so `[AttachedBindableProperty<string?>]` does not compile. Set `IsNullable = true` instead:

```csharp
[AttachedBindableProperty<int>("NullableViaFlag", IsNullable = true)]
[AttachedBindableProperty<int>("NullableWithDefault", IsNullable = true, DefaultValue = 3)]
public partial class NullableValueHost : View
{
}
```

- For a reference type, `Get{PropertyName}` and `Set{PropertyName}` use `T?`.
- For a value type such as `int`, the property is registered as `int?`. Its default is `null` unless you set `DefaultValue`, and `Set{PropertyName}(bindable, null)` stores `null`.
- `[AttachedBindableProperty<int?>("Name")]` behaves the same way, but the compiler warns with `CS8714` because `T` is `notnull`. Prefer `IsNullable = true`.

## Read-only properties

The property is read-only when `SetterAccessibility` is `Protected`, `PrivateProtected`, `Private` or `None`. The generator then:

- Calls `BindableProperty.CreateAttachedReadOnly`.
- Keeps a private `BindablePropertyKey` field named `{camelCasePropertyName}PropertyKey`. The first letter is lower case, so `Rating` gives `ratingPropertyKey`. This name does not change between releases.
- Defaults the binding mode to `OneWayToSource`. Set `DefaultBindingMode = BindingMode.OneWay` to change it.

With `SetterAccessibility = AccessModifier.None`, there is no `Set{PropertyName}`. Set the value from the declaring class with `bindable.SetValue(ratingPropertyKey, value)`.

## Callbacks

Name each callback with `nameof`. The callback is a `static` method, or a `static` field or property that holds a delegate. The name can be qualified, such as `Helpers.OnRatingChanged`. The member must be accessible from the declaring class.

| Option | Signature |
| ------ | --------- |
| `ValidateValueMethodName` | `static bool {MethodName}(BindableObject bindable, object value)` |
| `CoerceValueMethodName` | `static object {MethodName}(BindableObject bindable, object value)` |
| `PropertyChangedMethodName` | `static void {MethodName}(BindableObject bindable, object oldValue, object newValue)` |
| `PropertyChangingMethodName` | `static void {MethodName}(BindableObject bindable, object oldValue, object newValue)` |
| `DefaultValueCreatorMethodName` | `static object {MethodName}(BindableObject bindable)` |

Errors for a callback that cannot be used are [`MCTSG010`](diagnostics.md#mctsg010) to [`MCTSG012`](diagnostics.md#mctsg012), [`MCTSG023`](diagnostics.md#mctsg023) to [`MCTSG025`](diagnostics.md#mctsg025) and [`MCTSG039`](diagnostics.md#mctsg039).

## XML documentation

Give the whole XML text. A line that starts with `//`, `/*`, a preprocessor directive, or `[` followed by a letter, `_`, `@` or nothing stays as written; any other line gets `///`. Such a `[` line is read as an attribute list, also when it is prose such as a Markdown link, so start a prose line like that with `///`. Blank lines and lines inside a `/* */` block stay as written. You can write the text with or without the prefix. An attribute list that starts a line becomes an attribute on the generated member. This includes a list that continues over several lines, and its continuation lines get no `///`:

```csharp
[AttachedBindableProperty<int>("Plain",
    BindablePropertyXmlDocumentation = "<summary>Property without slashes</summary>",
    GetterMethodXmlDocumentation = "<summary>\nGetter\nwithout slashes\n</summary>",
    SetterMethodXmlDocumentation = "/// <summary>Already prefixed</summary>")]
public partial class DocsHost : View
{
}
```

An attribute line in any documentation option that uses a name the generated file cannot reach is reported as [`MCTSG040`](diagnostics.md#mctsg040), even when the generator writes no such text, such as the documentation of an accessor set to `None`. Documentation for a `Get` or `Set` method that `None` leaves unwritten is reported as [`MCTSG042`](diagnostics.md#mctsg042).

## Examples

You can find an example of this attribute in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Views/BindablePropertyDemoEmphasis.cs).

## API

You can find the source code for `AttachedBindablePropertyAttribute<T>` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Primitives/BindablePropertySourceGeneratorPrimitives/AttachedBindablePropertyAttribute.shared.cs).
