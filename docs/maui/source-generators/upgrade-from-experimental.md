---
title: Upgrading from the experimental bindable property generators - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: "What changed in the BindableProperty and AttachedBindableProperty generators since they were experimental, and what to change in your code."
ms.date: 12/23/2026
---

# Upgrading from the experimental release

From CommunityToolkit.Maui v18.0.0, `[BindableProperty]` and `[AttachedBindableProperty<T>]` are no longer experimental. The same release also fixes bugs the toolkit found while testing them, and some fixes change behavior. This page lists every change that can break existing code.

| # | Change | You must change something when |
| - | ------ | ------------------------------ |
| 1 | [`MCTEXP001` is gone](#1-the-mctexp001-diagnostic-is-removed) | You use the `BindablePropertyAttributeExperimentalDiagnosticId` constant. |
| 2 | [Read-only properties default to `OneWayToSource`](#2-read-only-properties-default-to-onewaytosource) | You bind to a read-only property without setting `Mode`. |
| 3 | [Explicit casts create one value for each instance](#3-an-explicit-cast-creates-a-value-for-each-instance) | You rely on a shared `DefaultValue`. |
| 4 | [Array defaults are copied for each target](#4-array-defaults-of-attached-properties-are-copied-for-each-target) | You rely on all targets sharing one array. |
| 5 | [Nullable value types store `null`](#5-nullable-attached-properties-on-value-types-store-null) | You use `IsNullable` or `<int?>` on a value type. |
| 6 | [`Get` and `Set` check for `null`](#6-the-generated-get-and-set-methods-throw-for-a-null-bindable) | You pass a `null` bindable. |
| 7 | [Keyword-named properties register the plain name](#7-a-keyword-named-property-registers-the-plain-name) | You name a property with a keyword, such as `@event`. |
| 8 | [`[Obsolete]` and `[Experimental]` move to the field](#8-obsolete-and-experimental-are-copied-to-the-generated-field) | You use the `XProperty` field of an obsolete property. |
| 9 | [A qualified `nameof` calls that type's method](#9-a-callback-named-with-a-qualified-nameof-calls-that-types-method) | You name a callback with `nameof(Helpers.OnChanged)`. |
| 10 | [New diagnostics](#10-new-diagnostics) | An `MCTSG` Error rule now flags your code. The section lists the rules that flag code that built in v17.0.0. |

## 1. The MCTEXP001 diagnostic is removed

Before: using either attribute reported the `MCTEXP001` experimental diagnostic. You suppressed it with `NoWarn` or `#pragma`.

Now: the attributes are stable and report nothing.

What to change:

- Optional: remove `MCTEXP001` from `NoWarn` in your project file, and any `#pragma warning disable MCTEXP001`. They no longer do anything.

  ```xml
  <PropertyGroup>
      <NoWarn>MCTEXP001</NoWarn>
  </PropertyGroup>
  ```

- If your code uses the constant `BindablePropertyDiagnostic.BindablePropertyAttributeExperimentalDiagnosticId`, remove that code. The constant is `[Obsolete]`, so it reports `CS0618`, and it is removed in .NET 12.

## 2. Read-only properties default to OneWayToSource

Applies to both attributes.

Before: a read-only property defaulted to `BindingMode.OneWay`.

Now: it uses `BindingMode.OneWayToSource`, like .NET MAUI's `CreateReadOnly` and `CreateAttachedReadOnly`. A binding on it pushes the value to the binding source.

What to change: a binding that sets `Mode` is unchanged. A binding without `Mode` on a read-only property now uses `OneWayToSource`. To keep `OneWay`, set the mode in the attribute:

```csharp
[BindableProperty(DefaultBindingMode = BindingMode.OneWay)]
public partial int ExplicitOneWay { get; private set; }
```

An explicit `DefaultBindingMode = BindingMode.Default` means `OneWay`. A writable property is unchanged: it defaults to `OneWay`.

The toolkit's own `LazyView.HasLazyViewLoaded` changes the same way. It returns to the `OneWayToSource` it had before it used the generator.

## 3. An explicit cast creates a value for each instance

Applies to `[BindableProperty]`.

Before: an initializer with an explicit user-defined cast, such as `(ImageSource)"a.png"`, was handled as one shared default value.

Now: it goes to the default value creator, like the implicit form `"a.png"`. Each instance gets its own value, and `XProperty.DefaultValue` is `default` for the property type.

```csharp
[BindableProperty]
public partial ImageSource Source { get; set; } = (ImageSource)"a.png";
```

What to change: read the value from the instance, not from `SourceProperty.DefaultValue`.

An initializer that reads a static readonly field through a `global::`-qualified, alias-qualified (`Gfx::Colors.Red`) or generic type, such as `ImmutableArray<string>.Empty`, is now `XProperty.DefaultValue` itself. It no longer goes through a creator, and each instance gets the same value as before.

## 4. Array defaults of attached properties are copied for each target

Applies to `[AttachedBindableProperty<T>]`.

Before: a non-empty array in `DefaultValue` was one instance shared by every target.

Now: each target gets its own copy. `XProperty.DefaultValue` still holds the array.

What to change: nothing, unless code relied on every target seeing the same array. Set a value yourself to share one array.

## 5. Nullable attached properties on value types store null

Applies to `[AttachedBindableProperty<T>]` with `IsNullable = true`, or `T` written as `int?`.

Before: the property was registered as `typeof(int)`, and `Set{PropertyName}(bindable, null)` was ignored.

Now: it is registered as `typeof(int?)`. Its default is `null` unless you set `DefaultValue`, and `Set{PropertyName}(bindable, null)` stores `null`.

What to change: expect `null` from `Get{PropertyName}` after you set `null`, or when there is no `DefaultValue`. Through v17.0.0, it returned the earlier value instead: the last value set, the `DefaultValue`, or `0`. Prefer `IsNullable = true` over `<int?>`, which makes the compiler warn with `CS8714`.

## 6. The generated Get and Set methods throw for a null bindable

Applies to `[AttachedBindableProperty<T>]`.

Before: `Get{PropertyName}(null)` failed with a `NullReferenceException`.

Now: `Get{PropertyName}` and `Set{PropertyName}` throw `ArgumentNullException` for a `null` `bindable`.

What to change: nothing in correct code. Catch `ArgumentNullException` instead of `NullReferenceException` if you handled it.

This also applies to the toolkit's own attached properties on `DockLayout`, `StateContainer`, `StateView`, `MultiValidationBehavior` and `SetFocusOnEntryCompletedBehavior`, and to `Style` on the Android `NavigationBar`. Its `GetColor` and `SetColor` already threw `ArgumentNullException` in v17.0.0.

## 7. A keyword-named property registers the plain name

Applies to `[BindableProperty]`.

Before: a property such as `@event` registered the property name `@event`.

Now: it registers `event`, and `PropertyChanging` and `PropertyChanged` use `event`.

What to change: if your code compares a property name with `"@event"`, such as `e.PropertyName` in a `PropertyChanged` or `PropertyChanging` handler, or `eventProperty.PropertyName`, compare it with `nameof(@event)` instead. A binding with the path `event` now also updates when the value changes.

## 8. Obsolete and Experimental are copied to the generated field

Applies to `[BindableProperty]`.

Before: `[Obsolete]` and `[Experimental]` on a property did not reach its generated `XProperty` field.

Now: they are copied to the public `XProperty` field, so code that uses the field gets the same diagnostic as code that uses the property. They are not copied to the private key field.

What to change: replace uses of the field of an obsolete property with its replacement. For a field you declare yourself, put the attributes on it.

The toolkit's `RatingView.FillWhenTappedProperty` is now `[Obsolete]`, like `FillWhenTapped`. Use `FillOption` and `FillOptionProperty`.

## 9. A callback named with a qualified nameof calls that type's method

Applies to both attributes.

Before: a callback named with a qualified `nameof`, such as `nameof(Helpers.OnChanged)`, called a static method with the same name on the declaring class or its base class instead.

Now: it calls the method of the named type, `Helpers.OnChanged`.

What to change: nothing, if you meant the method of the named type. If you relied on the old behavior, name the method of the declaring class without a qualifier.

## 10. New diagnostics

[`MCTSG005` to `MCTSG044`](diagnostics.md#all-diagnostics) flag incorrect or invalid usage on your line, and each message says how to fix it. The rules below also flag code that built in v17.0.0, so the build can fail after the upgrade. [`MCTSG043`](diagnostics.md#mctsg043) is a Warning, so it fails the build only when your project treats warnings as errors:

- [`MCTSG011`](diagnostics.md#mctsg011), [`MCTSG012`](diagnostics.md#mctsg012), [`MCTSG023`](diagnostics.md#mctsg023), [`MCTSG024`](diagnostics.md#mctsg024) and [`MCTSG025`](diagnostics.md#mctsg025): a qualified `nameof` callback, such as `nameof(Helpers.OnChanged)`, that names a method the generated code cannot call. The method is not static, has the wrong signature, is marked `[Conditional]` or is a `partial` method without an implementation, or the type is file-local or an unbound generic. In v17.0.0, the build accepted it only when the host or its base class also had a static method of that name, and the generated code then called that method instead of the named one. See [section 9](#9-a-callback-named-with-a-qualified-nameof-calls-that-types-method).
- [`MCTSG040`](diagnostics.md#mctsg040): an attribute line in a `*XmlDocumentation` option that uses a name the generated file cannot reach. In v17.0.0, the build accepted such code because the line never reached the compiler: the generator wrote no documentation for an accessor set to `AccessModifier.None`, and the compiler skips a line inside a disabled `#if`.
- [`MCTSG043`](diagnostics.md#mctsg043) (Warning): a default value that is a static field or property holding a mutable object, such as a `List<T>`. In v17.0.0, the build accepted it, but every object shared that one instance.
- [`MCTSG044`](diagnostics.md#mctsg044): a callback lambda that uses an ambiguous name (v18.0.0 reports `MCTSG010`). For example, `Path` is ambiguous when your file has `using Microsoft.Maui.Controls.Shapes;` and the project has a global `using` for `System.IO`. In v17.0.0, the generated file saw only the global directive, so the build accepted it. Write the full name. If the directive in your file is an alias or is inside your namespace, the lambda now uses the type from your file, sometimes without an error.

What to change: fix the line the rule reports. Its message and its [section](diagnostics.md) give the fix, and most rules have a code fix.

## What stays the same

- The private key field of a read-only property keeps the name `{camelCasePropertyName}PropertyKey`.
- On the creator path, `XProperty.DefaultValue` stays `default` for the property type.
- Declaring the property field yourself is optional. See [XAML source generation](xaml-source-generation.md).
