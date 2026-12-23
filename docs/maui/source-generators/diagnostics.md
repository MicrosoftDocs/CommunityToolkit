---
title: Bindable property generator diagnostics - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: "The diagnostics MCTSG005 to MCTSG044 that the BindableProperty and AttachedBindableProperty generators report, with the fix for each."
ms.date: 12/23/2026
---

# Bindable property generator diagnostics

The `[BindableProperty]` and `[AttachedBindableProperty<T>]` generators report the diagnostics `MCTSG005` to `MCTSG044`. All use the category `BindablePropertyGenerator`. Each message says what is wrong and how to fix it, and its help link opens the matching section on this page.

- **Error** rules report code that cannot work as written. The rule adds an error on your line that says how to fix it. For a callback, the compiler error in the generated file stays until you fix the callback. Some Error rules report code that built in v17.0.0, such as [`MCTSG011`](#mctsg011), [`MCTSG012`](#mctsg012), [`MCTSG023`](#mctsg023), [`MCTSG024`](#mctsg024), [`MCTSG025`](#mctsg025), [`MCTSG040`](#mctsg040) and [`MCTSG044`](#mctsg044). They are listed in [Upgrading from the experimental release](upgrade-from-experimental.md#10-new-diagnostics).
- **Warning** rules report code that builds, but is clearly wrong at run time.
- **Info** rules report code that builds and works, but may surprise you.
- Analyzers report the rules, so they see members that other source generators write.
- A light bulb in the IDE offers the **code fix** where one is safe. It is offered only when its result builds without an `MCTSG` diagnostic.

In the messages, `{0}`, `{1}` and so on stand for values the analyzer fills in, such as the property name or the expected signature.

## All diagnostics

| ID | Severity | What's wrong | How to fix | Code fix |
| -- | -------- | ------------ | ---------- | -------- |
| [`MCTSG005`](#mctsg005) | Error | The property is `private`, `protected` or `private protected`. | Make it `public`, `internal` or `protected internal`. | Yes |
| [`MCTSG006`](#mctsg006) | Error | The property explicitly implements an interface member. | Remove the interface name and make the property `public`. | Yes |
| [`MCTSG007`](#mctsg007) | Error | The setter has an accessibility that the generator does not know. | Use `public`, `internal`, `protected internal`, `protected`, `private protected` or `private` for the setter, or update `CommunityToolkit.Maui`. | No |
| [`MCTSG008`](#mctsg008) | Error | The attached property name is empty, is not a valid identifier, or starts with a lowercase letter. | Use a non-empty identifier that starts with an uppercase letter, such as `Count`. | Yes, for a lowercase first letter |
| [`MCTSG009`](#mctsg009) | Error | An accessibility setting is not a valid `AccessModifier`, such as `BindablePropertyAccessibility = AccessModifier.None`. | Remove the setting to use the default `Public`, or choose another `AccessModifier`. | Yes |
| [`MCTSG010`](#mctsg010) | Error | A callback option names a member that cannot be found. | Correct the name, or add a static method with the delegate's signature. | Yes, for a simple name in a string |
| [`MCTSG011`](#mctsg011) | Error | A callback option names a member that is not `static`. | Make the callback `static`, and read the instance from its `bindable` parameter. | Yes |
| [`MCTSG012`](#mctsg012) | Error | A callback option names a method that cannot be converted to the delegate type. | Change the parameters and return type to the signature in the message, and cast the values inside the method. | Yes, when the change is mechanical |
| [`MCTSG013`](#mctsg013) | Error | A `static` host class uses `Protected`, `ProtectedInternal` or `PrivateProtected`. | Use `Private` instead of `Protected` or `PrivateProtected`, and `Internal` instead of `ProtectedInternal`. | Yes |
| [`MCTSG014`](#mctsg014) | Error | The same attached property name is declared twice on one class. | Remove the second attribute, or give it another name. | Yes, when both attributes are the same |
| [`MCTSG015`](#mctsg015) | Error | Two read-only properties would use the same key field. | Rename one so the names differ by more than the case of the first letter. | No |
| [`MCTSG016`](#mctsg016) | Error | The property has an initializer, and the language version is older than C# 14. | Set `LangVersion` to 14 or later, or remove the initializer. | No |
| [`MCTSG017`](#mctsg017) | Error | The property is `static`. | Remove `static`, or use `[AttachedBindableProperty<T>]` on the class. | Yes |
| [`MCTSG018`](#mctsg018) | Error | The property is not `partial`. | Add `partial` to the property and to every type that contains it. | Yes |
| [`MCTSG019`](#mctsg019) | Info | The attached property host is `file`-local. The generator puts the members into a separate internal type. | Remove `file` from the host. | Yes |
| [`MCTSG020`](#mctsg020) | Error | The property has no getter. | Add `get;`. | Yes |
| [`MCTSG021`](#mctsg021) | Error | The attribute is on an indexer. | Remove the attribute and write the indexer yourself. | No |
| [`MCTSG022`](#mctsg022) | Info | The initializer of a `[BindableProperty]`, or the `DefaultValue` of an `[AttachedBindableProperty<T>]`, is ignored because `DefaultValueCreatorMethodName` is set. | Remove the initializer or `DefaultValue`, or remove `DefaultValueCreatorMethodName`. | Yes |
| [`MCTSG023`](#mctsg023) | Error | A callback is in a `file`-local type that the generated code cannot reach. | Remove `file` from the type, or move the callback to a type that is not `file`-local. | Yes |
| [`MCTSG024`](#mctsg024) | Error | A callback is named through an unbound generic type such as `Other<>`. | Name a constructed type such as `Other<int>`. | No |
| [`MCTSG025`](#mctsg025) | Error | A callback is a `partial` method without an implementation, or has `[Conditional]`. C# cannot create a delegate from it. | Implement the partial method, or name a method without `[Conditional]`. | Yes, for a partial method |
| [`MCTSG026`](#mctsg026) | Info | An attached property attribute is on a record that is not `partial`, so it generates nothing. | Add `partial` to the record and every type that contains it. | Yes |
| [`MCTSG027`](#mctsg027) | Error | `[BindableProperty]` is on an override of a property that already has a `BindableProperty`. | Remove `[BindableProperty]` and `partial`, and call the base property in the accessors. | Yes |
| [`MCTSG028`](#mctsg028) | Error | An attached property uses a `file`-local type as its type or `DefaultValue`. | Remove `file` from the type, and make it `public` when the generated getter or setter is public. | Yes |
| [`MCTSG029`](#mctsg029) | Error | A `[BindableProperty]` property is in a `file`-local type. | Remove `file` from the type. | Yes |
| [`MCTSG030`](#mctsg030) | Error | A member has the name of the field that holds the bindable property, but it is not a `static readonly BindableProperty` field. | Make it a `static readonly BindableProperty` field, or rename it. | Yes, for a `BindableProperty` field |
| [`MCTSG031`](#mctsg031) | Error | A declared attached accessor does not match the attribute's type. | Declare it with the signature in the message, or change the attribute's type argument. | Yes, for a partial declaration |
| [`MCTSG032`](#mctsg032) | Error | The declared field has an initializer other than `Create{PropertyName}Property()`. | Initialize the field with `Create{PropertyName}Property()`, or remove the initializer. | Yes |
| [`MCTSG033`](#mctsg033) | Info | An attribute setting is ignored because you declared the member yourself. | Remove the setting, and put the accessibility or documentation on the declaration. | Yes |
| [`MCTSG034`](#mctsg034) | Error | The class has its own static constructor, so the generator cannot assign the declared field. | Initialize the field with `= Create{PropertyName}Property();`. | Yes |
| [`MCTSG035`](#mctsg035) | Error | An attached property has the name of a `[BindableProperty]` property of the same class. | Rename one of them. | No |
| [`MCTSG036`](#mctsg036) | Error | The attached property type is less accessible than the generated getter or setter. | Lower the accessor accessibility, or make the type more accessible. | Yes |
| [`MCTSG037`](#mctsg037) | Error | The host class does not derive from `BindableObject`. | Move the property to a `BindableObject`, or use `[ObservableProperty]` from `CommunityToolkit.Mvvm`. | Yes, for a view model |
| [`MCTSG038`](#mctsg038) | Error | The property type cannot be stored as `object`. | Use another type, or remove `[BindableProperty]`. | No |
| [`MCTSG039`](#mctsg039) | Error | A callback exists but is not accessible from the declaring type. | Make it `internal` or `public`. | Yes, for a callback in your project |
| [`MCTSG040`](#mctsg040) | Error | An attribute line in an XML documentation option uses a name that the generated file cannot reach. | Declare the type `public` or `internal`, or remove the line. | No |
| [`MCTSG041`](#mctsg041) | Error | A member uses the name that the generator reserves for the factory, `Create{PropertyName}Property`. | Remove or rename the member. | Yes |
| [`MCTSG042`](#mctsg042) | Info | Documentation is set for the `Get` or `Set` method of an accessor set to `AccessModifier.None`, which the generator does not write. | Remove the documentation setting, or give the accessor another accessibility. | Yes |
| [`MCTSG043`](#mctsg043) | Warning | The default value is a static field or property that holds a mutable object, so every object shares one instance. | Give each object its own instance, for example `[.. source]` for a collection. | Yes, for a collection |
| [`MCTSG044`](#mctsg044) | Error | The code in a callback option, such as a lambda, does not compile. | Correct the code, or move it to a `static` method and name that method with `nameof`. | No |

## Property declaration

Rules for a `[BindableProperty]` property.

### MCTSG005

**[BindableProperty] property has unsupported accessibility** (Error)

Message: `The [BindableProperty] property '{0}' is {1}, which the generator does not support; make it public, internal or protected internal`

The generator cannot write a private, protected or private protected bindable property. Make the property public, internal or protected internal; a private or protected setter still makes it a read-only bindable property.

Example that triggers it:

```csharp
public partial class Host : View
{
    [BindableProperty]
    protected partial string Text { get; set; }
}
```

How to fix it:

```csharp
public partial class Host : View
{
    [BindableProperty]
    protected internal partial string Text { get; set; }
}
```

Code fix titles:

- `Make 'Text' protected internal` (the closest supported accessibility, offered first)
- `Make 'Text' public`
- `Make 'Text' internal`

The generator still writes a read-only property when the setter is `private` or `protected`. Put the restriction on the setter, not on the property.

The code fix changes only this declaration. A `protected override` of the property in the same project must then become `protected internal override`, or the compiler reports CS0507. The fix is not offered for an override, for a property whose type is less accessible than the new accessibility, or for a property that is not `partial` yet (add `partial` first, and the fix appears).

### MCTSG006

**[BindableProperty] cannot be used on an explicit interface implementation** (Error)

Message: `The [BindableProperty] property '{0}' explicitly implements an interface member, which the generator does not support; declare it as a public property, which implements the interface member implicitly`

The generator cannot write an explicit interface implementation. Remove the interface name from the declaration and make the property public, so it implements the interface member implicitly.

Example that triggers it:

```csharp
public interface IHasText
{
    string Text { get; set; }
}

public partial class Host : View, IHasText
{
    [BindableProperty]
    partial string IHasText.Text { get; set; }
}
```

How to fix it:

```csharp
public partial class Host : View, IHasText
{
    [BindableProperty]
    public partial string Text { get; set; }
}
```

Code fix titles:

- `Implement 'Text' implicitly`

The fix removes the interface name and makes the property `public`. It is not offered when the type or a base type already has a member with that name, or when the property type is less accessible than `public`. The message shows the full name with its namespace, such as `Shared.IHasText.Text`.

### MCTSG007

**[BindableProperty] property has an unsupported setter** (Error)

This rule cannot fire in current C#. It guards against a setter accessibility that a future C# adds.

Message: `The setter of the [BindableProperty] property '{0}' has an accessibility that is not supported; use public, internal, protected internal, protected, private protected or private`

The generator writes a setter only with an accessibility that C# had when this version of the toolkit shipped, so it cannot write a setter with an accessibility added later. Use public, internal, protected internal, protected, private protected or private for the setter, or update CommunityToolkit.Maui to a version that supports the new accessibility.

There is no example, because current C# cannot trigger the rule.

Code fix: none. The rule is a guard, so there is nothing for a code fix to change today. A toolkit test fails when C# or Roslyn gains a new accessibility, so support is added before the rule is ever needed.

### MCTSG015

**Read-only properties share a key name** (Error)

Message: `The read-only property '{0}' would use the key '{1}', which another read-only property of '{2}' already uses; rename one of them so that they differ by more than the case of the first letter`

A read-only bindable property stores its BindablePropertyKey in a private field named after the property with a lowercase first letter, so two read-only properties whose names differ only in the case of the first letter would share that field. Rename one of them.

Example that triggers it:

```csharp
public partial class Host : View
{
    [BindableProperty]
    public partial int Item { get; private set; }

    [BindableProperty]
    public partial int item { get; private set; }
}
```

How to fix it:

```csharp
public partial class Host : View
{
    [BindableProperty]
    public partial int Item { get; private set; }

    [BindableProperty]
    public partial int Quantity { get; private set; }
}
```

Code fix: none. You must choose a new name.

`Item` and `item` would share `itemPropertyKey`. The rule applies to `[BindableProperty]` and `[AttachedBindableProperty<T>]` properties.

### MCTSG016

**[BindableProperty] initializer requires C# 14** (Error)

Message: `The initializer of '{0}' needs C# 14 because the generated property reads the 'field' keyword; set LangVersion to 14 or later, or remove the initializer`

The generated property reads the initializer through the 'field' keyword, which needs C# 14 or later. Set LangVersion to 14 or later, or remove the initializer.

Example that triggers it:

```csharp
// LangVersion 13
public partial class Host : View
{
    [BindableProperty]
    public partial int Number { get; set; } = 5;
}
```

How to fix it:

```csharp
// LangVersion 14 or later
public partial class Host : View
{
    [BindableProperty]
    public partial int Number { get; set; } = 5;
}
```

Code fix: none. The real fix is the `LangVersion` project setting, which a code fix cannot change reliably. Removing the initializer would change the default value.

### MCTSG017

**[BindableProperty] property cannot be static** (Error)

Message: `The [BindableProperty] property '{0}' is static, but a bindable property stores a value for each instance; remove 'static', or use [AttachedBindableProperty<T>] on the class for an attached property`

BindableObject stores bindable property values per instance, so a [BindableProperty] property cannot be static. Remove 'static', or declare an attached property with [AttachedBindableProperty&lt;T&gt;] on the class.

Example that triggers it:

```csharp
public partial class Host : View
{
    [BindableProperty]
    public static partial int Number { get; set; }
}
```

How to fix it:

```csharp
public partial class Host : View
{
    [BindableProperty]
    public partial int Number { get; set; }
}
```

Code fix titles:

- `Remove 'static' from 'Number'` (when the property is already `partial`)
- `Remove 'static' from 'Number' and make it partial` (when it is not; the fix also adds `partial` to the property and its containing types)

The fix does not convert the property, because that changes every call site.

There is no fix when `partial` can't be added: an accessor has a body, or the property has no getter.

### MCTSG018

**[BindableProperty] property must be partial** (Error)

Message: `The [BindableProperty] property '{0}' {1}; {2}`

The generator writes the implementation of a partial property, so the property and every type that contains it must be partial. Add the 'partial' modifier, and put [BindableProperty] on the declaration without accessor bodies.

Example that triggers it:

```csharp
public class Host : View
{
    [BindableProperty]
    public int Number { get; set; }
}
```

How to fix it:

```csharp
public partial class Host : View
{
    [BindableProperty]
    public partial int Number { get; set; }
}
```

Code fix titles:

- `Make 'Number' partial`

The fix adds `partial` to the property and to every containing type that lacks it, and keeps any initializer. It is offered only when:

- every accessor has no body;
- the property has a getter;
- the property is not `abstract`, `extern` or `override`;
- the project uses C# 13 or later (C# 14 or later when there is an initializer).

The same message appears when `[BindableProperty]` is on the implementing part of a partial property. Move the attribute to the defining declaration. There is no fix for that case.

### MCTSG020

**[BindableProperty] property needs a getter** (Error)

Message: `The [BindableProperty] property '{0}' has no getter; add 'get;' so the generated property can return the bindable value`

A bindable property must return its value, so the generated property needs a getter. Add 'get;' to the declaration.

Example that triggers it:

```csharp
public partial class Host : View
{
    [BindableProperty]
    public partial int Number { set; }
}
```

How to fix it:

```csharp
public partial class Host : View
{
    [BindableProperty]
    public partial int Number { get; set; }
}
```

Code fix titles:

- `Add a getter to 'Number'`

The fix inserts `get;` before the `set` or `init` accessor.

### MCTSG021

**[BindableProperty] cannot be used on an indexer** (Error)

Message: `[BindableProperty] is not supported on the indexer '{0}'; remove the attribute and write the indexer's implementation`

A bindable property holds one value per object, so an indexer cannot be one. Remove [BindableProperty] and implement the indexer's accessors yourself.

Example that triggers it:

```csharp
public partial class Host : View
{
    [BindableProperty]
    public partial int this[int index] { get; set; }
}
```

How to fix it:

```csharp
public partial class Host : View
{
    int[] values = new int[10];

    public int this[int index]
    {
        get => values[index];
        set => values[index] = value;
    }
}
```

Code fix: none. No implementation can be generated, and removing only the attribute leaves the `partial` indexer without a body (CS9248).

### MCTSG022

**[BindableProperty] initializer or [AttachedBindableProperty] DefaultValue is ignored** (Info)

Message: `The {3} '{2}' of '{0}' is ignored because DefaultValueCreatorMethodName is set to '{1}'; remove one of them`

`{3}` is `initializer` for a `[BindableProperty]` and `DefaultValue` for an `[AttachedBindableProperty<T>]`.

When DefaultValueCreatorMethodName is set, the creator supplies each instance's default value, so the property initializer or the DefaultValue setting is never used. Remove the initializer or DefaultValue to keep the current behavior, or remove DefaultValueCreatorMethodName to use it.

.NET MAUI asks the creator first and uses `BindableProperty.DefaultValue` only when there is no creator, so the ignored value never reaches an object. The generator still passes the `DefaultValue` of an attached property on, so it stays only on `{PropertyName}Property.DefaultValue`.

The rule is reported on the property name of a `[BindableProperty]` and on the attribute of an `[AttachedBindableProperty<T>]`.

Example that triggers it:

```csharp
public partial class Host : View
{
    [BindableProperty(DefaultValueCreatorMethodName = nameof(CreateNumber))]
    public partial int Number { get; set; } = 5;

    static object CreateNumber(BindableObject bindable) => 10;
}
```

Attached property:

```csharp
[AttachedBindableProperty<int>("Level", DefaultValue = 5, DefaultValueCreatorMethodName = nameof(CreateLevel))]
public static partial class Host
{
    static object CreateLevel(BindableObject bindable) => 10;
}
```

How to fix it:

```csharp
public partial class Host : View
{
    [BindableProperty(DefaultValueCreatorMethodName = nameof(CreateNumber))]
    public partial int Number { get; set; }

    static object CreateNumber(BindableObject bindable) => 10;
}
```

```csharp
[AttachedBindableProperty<int>("Level", DefaultValueCreatorMethodName = nameof(CreateLevel))]
public static partial class Host
{
    static object CreateLevel(BindableObject bindable) => 10;
}
```

Code fix titles:

- `Remove the initializer of 'Number'` (the default; keeps today's behavior)
- `Remove DefaultValueCreatorMethodName from 'Number' to use its initializer`
- `Remove DefaultValue from the attached property 'Level'` (the default; keeps today's behavior)
- `Remove DefaultValueCreatorMethodName from the attached property 'Level' to use its DefaultValue`

This is an Info rule: the code builds, and the creator already wins. The second fix of each kind removes only the named argument and keeps the creator method.

### MCTSG027

**[BindableProperty] on an override hides the base BindableProperty** (Error)

Message: `'{0}' overrides a property that already has a BindableProperty, so [BindableProperty] registers a second '{2}Property' that hides '{1}.{2}Property'; remove both [BindableProperty] and 'partial' from the override and write accessors that call base.{2} (removing only the attribute leaves error CS9248)`

The base property already has a BindableProperty, and a second one with the same name would hide it, so bindings and styles would set a different property than the base class reads. Remove [BindableProperty] and 'partial' from the override, and implement its accessors by calling the base property.

Example that triggers it:

```csharp
public partial class Base : View
{
    [BindableProperty]
    public virtual partial string Text { get; set; }
}

public partial class Derived : Base
{
    [BindableProperty]
    public override partial string Text { get; set; }
}
```

How to fix it:

```csharp
public partial class Derived : Base
{
    public override string Text
    {
        get => base.Text;
        set => base.Text = value;
    }
}
```

Code fix titles:

- `Call the base property from 'Text'`

The fix writes `get => base.Text;`, `set => base.Text = value;` and `init => base.Text = value;`. It is not offered when the override has an initializer or the base property is `abstract`. Removing only the attribute leaves error CS9248.

### MCTSG029

**[BindableProperty] host is file-local** (Error)

Message: `The property '{0}' is declared in the file-local type '{1}'; the generated code is in another file and cannot see a file-local type, so declare '{1}' without 'file'`

The generated partial declaration is in another file, where a file-local type is not visible. Declare the type without 'file'.

Example that triggers it:

```csharp
file partial class Host : View
{
    [BindableProperty]
    public partial string Text { get; set; }
}
```

How to fix it:

```csharp
partial class Host : View
{
    [BindableProperty]
    public partial string Text { get; set; }
}
```

Code fix titles:

- `Remove 'file' from 'Host'`

### MCTSG037

**[BindableProperty] host must derive from BindableObject** (Error)

Message: `The property '{0}' is in '{1}', which does not derive from Microsoft.Maui.Controls.BindableObject; [BindableProperty] works only in a BindableObject, so derive '{1}' from a BindableObject such as ContentView, or use [ObservableProperty] for a view model property`

[BindableProperty] generates a BindableProperty, which only a BindableObject such as a View can store. Move the property to a BindableObject, or use [ObservableProperty] from CommunityToolkit.Mvvm for a view model property.

Example that triggers it:

```csharp
public partial class MainViewModel : ObservableObject
{
    [BindableProperty]
    public partial string Name { get; set; }
}
```

How to fix it:

```csharp
public partial class MainViewModel : ObservableObject
{
    [ObservableProperty]
    public partial string Name { get; set; }
}
```

Code fix titles:

- `Use [ObservableProperty] for 'Name'`

The fix replaces `[BindableProperty]` with `[ObservableProperty]` and adds the `using`. It is offered only when all of these hold:

- `CommunityToolkit.Mvvm` 8.4 or later is referenced;
- the class derives from `ObservableObject`, or has `[ObservableObject]` or `[INotifyPropertyChanged]`;
- the attribute has no arguments;
- the property is a non-static `partial` property with `{ get; set; }` (accessor modifiers are allowed);
- the project uses C# 14 or newer.

### MCTSG038

**[BindableProperty] type cannot be stored as object** (Error)

Message: `The property '{0}' cannot be a bindable property because a BindableProperty stores its value as object, and '{1}' cannot be stored as object; use a type that is not a ref struct or pointer, and do not return it by reference`

BindableObject stores every value as object, which a ref struct such as Span&lt;T&gt;, a pointer or a by-reference return cannot be. Use another type, such as an array or Memory&lt;T&gt;, or remove [BindableProperty].

Example that triggers it:

```csharp
public partial class Host : View
{
    [BindableProperty]
    public partial Span<char> Text { get; set; }
}
```

How to fix it:

```csharp
public partial class Host : View
{
    [BindableProperty]
    public partial char[] Text { get; set; }
}
```

Code fix: none. You must choose another type.

## Attached property

Rules for `[AttachedBindableProperty<T>]`.

### MCTSG008

**[AttachedBindableProperty] name is not valid** (Error)

Message: `The name {0} is not valid for an attached property; use a non-empty identifier that does not start with a lowercase letter`

The name becomes part of the generated members {Name}Property, Get{Name} and Set{Name}, so it must be a non-empty C# identifier that does not start with a lowercase letter, such as 'Count'.

Example that triggers it:

```csharp
[AttachedBindableProperty<int>("count")]
public static partial class Host
{
}
```

How to fix it:

```csharp
[AttachedBindableProperty<int>("Count")]
public static partial class Host
{
}
```

Code fix titles:

- `Rename the attached property to 'Count'`

The fix is offered only when the name is a string literal that starts with a lowercase letter, the result is a valid identifier, and no other attached property of the host has that name. It uppercases the letter with the invariant culture, so `item` becomes `Item` on a Turkish machine too. An empty or invalid name needs your choice, so it has no fix.

### MCTSG009

**[AttachedBindableProperty] accessibility is not valid** (Error)

Message: `{0} = {1} is not valid for the attached property '{2}'; use a defined AccessModifier ({3})`

The generated BindableProperty field must exist, so BindablePropertyAccessibility cannot be None, and every accessibility setting must be a defined AccessModifier value. Remove the setting to use the default Public, or choose another AccessModifier.

Example that triggers it:

```csharp
[AttachedBindableProperty<int>("Count", BindablePropertyAccessibility = AccessModifier.None)]
public static partial class Host
{
}
```

How to fix it:

```csharp
[AttachedBindableProperty<int>("Count")]
public static partial class Host
{
}
```

Code fix titles:

- `Remove BindablePropertyAccessibility to use its default`

The message lists the valid `AccessModifier` names for the setting.

### MCTSG013

**[AttachedBindableProperty] accessibility is not valid on a static class** (Error)

Message: `{0} = {1} is not valid for the attached property '{2}' because the host '{3}' is static and static classes cannot declare protected members; use {4}`

A static class cannot declare protected members, so Protected, ProtectedInternal and PrivateProtected cannot be used for the generated members of a static host. Use Private instead of Protected or PrivateProtected, and Internal instead of ProtectedInternal, which give the same access in a static class.

Example that triggers it:

```csharp
[AttachedBindableProperty<int>("Count", SetterAccessibility = AccessModifier.Protected)]
public static partial class Host
{
}
```

How to fix it:

```csharp
[AttachedBindableProperty<int>("Count", SetterAccessibility = AccessModifier.Private)]
public static partial class Host
{
}
```

Code fix titles:

- `Use the equivalent accessibility for a static class`

A static class cannot declare protected members and has no derived types, so these accessibilities give the same access as the replacements. The fix changes every protected setting of the attribute at once. It uses `Private` for `Protected` and `PrivateProtected`, and `Internal` for `ProtectedInternal`. The message lists the accessibilities a static class can use.

### MCTSG014

**[AttachedBindableProperty] name is declared twice** (Error)

Message: `The attached property '{0}' is already declared on '{1}'; remove this attribute, or give it another name`

Each attached property name creates {Name}Property, Get{Name} and Set{Name}, so a host can declare each name once, across the class and its constructors.

Example that triggers it:

```csharp
[AttachedBindableProperty<int>("Rank")]
[AttachedBindableProperty<int>("Rank")]
public static partial class Host
{
}
```

How to fix it:

```csharp
[AttachedBindableProperty<int>("Rank")]
public static partial class Host
{
}
```

Code fix titles:

- `Remove the duplicate attached property 'Rank'`

The fix is offered only when the two attributes are equivalent. When the type or the options differ, you choose which one to keep or rename.

### MCTSG019

**[AttachedBindableProperty] host is file-local** (Info)

Message: `The host '{0}' is {1}, so the generated members are emitted into a separate internal type that the host's own code cannot call; declare '{2}' as a partial type without 'file'`

A generated file cannot add members to a file-local type or to a type nested in one, so the generator writes them into a separate internal type that the host's own code cannot call. Declare the file-local type as a partial type without 'file' to get the members on the host itself.

Example that triggers it:

```csharp
[AttachedBindableProperty<int>("Count")]
file partial class Host : View
{
}
```

How to fix it:

```csharp
[AttachedBindableProperty<int>("Count")]
partial class Host : View
{
}
```

Code fix titles:

- `Remove 'file' from 'Host'`

The fix adds `partial` to the host or its containing types when they lack it. It is not offered when another type with that name would then clash.

### MCTSG026

**[AttachedBindableProperty] record host is not partial** (Info)

Message: `The record '{0}' or a type that contains it is not partial, so the [AttachedBindableProperty] attributes on the record itself generate nothing; add the 'partial' modifier`

The generator adds the attached property's members to a partial declaration of the record, so a record that is not partial, or that is inside a type that is not partial, gets nothing. Add 'partial' to the record and to every type that contains it.

Example that triggers it:

```csharp
[AttachedBindableProperty<int>("Count")]
public record Host;
```

How to fix it:

```csharp
[AttachedBindableProperty<int>("Count")]
public partial record Host;
```

Code fix titles:

- `Make 'Host' partial`

This is an Info rule: the code builds, but the attribute has no effect.

### MCTSG028

**Attached property uses a file-local type** (Error)

Message: `The attached property '{0}' uses the file-local type '{1}' as its type or DefaultValue, but the generated code is in another file and cannot see it; {2}`

The generated members use the attached property's type and DefaultValue in another file, where a file-local type is not visible. Declare the type without 'file', and make it public when the generated getter or setter is public.

Example that triggers it:

```csharp
[AttachedBindableProperty<Secret>("Value")]
public static partial class Host
{
}

file class Secret
{
}
```

How to fix it:

```csharp
[AttachedBindableProperty<Secret>("Value")]
public static partial class Host
{
}

public class Secret
{
}
```

Code fix titles:

- `Make 'Secret' public` (offered when the generated getter or setter is public, as in this example)
- `Remove 'file' from 'Secret'` (offered when the getter and setter are not public)

A public accessor can't use an internal type, so then the fix makes the type public.

### MCTSG035

**Attached property has the name of a [BindableProperty] property** (Error)

Message: `The attached property '{0}' has the same name as the [BindableProperty] property '{0}' of '{1}', so both would create '{0}Property'; rename one of them`

Both generators create a static field named {Name}Property on the class, so the names must differ. Rename the attached property or the bindable property.

Example that triggers it:

```csharp
[AttachedBindableProperty<int>("Level")]
public partial class Host : View
{
    [BindableProperty]
    public partial int Level { get; set; }
}
```

How to fix it:

```csharp
[AttachedBindableProperty<int>("Rank")]
public partial class Host : View
{
    [BindableProperty]
    public partial int Level { get; set; }
}
```

Code fix: none. You must choose a new name.

### MCTSG036

**Attached property type is less accessible than its generated accessor** (Error)

Message: `The type '{0}' used by the attached property '{1}' is less accessible than the generated {2}; set {3} to an accessibility no wider than '{0}', or to None, or make '{0}' more accessible`

The generated Get{Name} and Set{Name} methods use the property type in their signatures, so they cannot be more accessible than that type. Lower GetterAccessibility and SetterAccessibility, set them to None, or make the type more accessible.

Example that triggers it:

```csharp
[AttachedBindableProperty<Hidden>("Value")]
public static partial class Host
{
}

enum Hidden
{
    None,
}
```

How to fix it:

```csharp
[AttachedBindableProperty<Hidden>("Value", GetterAccessibility = AccessModifier.Internal, SetterAccessibility = AccessModifier.Internal)]
public static partial class Host
{
}

enum Hidden
{
    None,
}
```

Code fix titles:

- `Set GetterAccessibility and SetterAccessibility to Internal` (the default; never widens your public API)
- `Make 'Hidden' public` (when the type is in your project and its containing types are public)

The message shows the full name with its namespace, such as `Shared.Hidden`.

### MCTSG040

**Attribute line in the documentation uses a name the generated file cannot reach** (Error)

Message: `The attribute line in {0} uses '{1}', which the generated file cannot reach, so the line is left out; declare the type as public or internal, or remove the line`

An attribute line in an XML documentation option is copied onto the generated member in another file, so every name it uses must be reachable from there. Declare the type public or internal, or remove the line.

The analyzer checks the text of every XML documentation option, including text the generator does not write: the option of an accessor set to `AccessModifier.None`, a `Get` or `Set` method you declare or write yourself, and `BindablePropertyXmlDocumentation` when you declare the property field. It also checks an attribute line that `#if` disables inside the option's text.

In v17.0.0, the build accepted such code because the line never reached the compiler: the generator wrote no documentation for an accessor set to `None`, and the compiler skips a line inside a disabled `#if`. Remove that line, declare the type `public` or `internal`, or remove the option.

Example that triggers it:

```csharp
[AttachedBindableProperty<int>("Count", GetterMethodXmlDocumentation = "[FileLocalMarker]\n<summary>Gets the count.</summary>")]
public static partial class Host
{
}

file sealed class FileLocalMarkerAttribute : Attribute
{
}
```

How to fix it:

```csharp
[AttachedBindableProperty<int>("Count", GetterMethodXmlDocumentation = "<summary>Gets the count.</summary>")]
public static partial class Host
{
}
```

Code fix: none. The option can hold a constant, a concatenation or a raw string, so no edit is safe.

See [XML documentation](attached-bindable-property.md#xml-documentation).

### MCTSG042

**Documentation is ignored because the accessor is not generated** (Info)

Message: `'{0}' on the attached property '{1}' is ignored because {2} is None, so the generator writes no '{3}' method; remove '{0}', or set {2} to an accessibility that generates the method`

GetterAccessibility or SetterAccessibility set to None asks for no Get{Name} or Set{Name} method, so documentation for that method goes nowhere. Remove the documentation setting, or give the accessor an accessibility other than None.

Example that triggers it:

```csharp
[AttachedBindableProperty<int>("Count", GetterAccessibility = AccessModifier.None, GetterMethodXmlDocumentation = "<summary>Gets the count.</summary>")]
public static partial class Host
{
}
```

How to fix it:

```csharp
[AttachedBindableProperty<int>("Count", GetterAccessibility = AccessModifier.None)]
public static partial class Host
{
}
```

Code fix titles:

- `Remove 'GetterMethodXmlDocumentation' from the attribute`
- `Remove 'SetterMethodXmlDocumentation' from the attribute`

This is an Info rule: the code builds. A `Get` or `Set` method you declare is [`MCTSG033`](#mctsg033)'s, so a setting never gets both rules. [`MCTSG040`](#mctsg040) still checks the text.

See [XML documentation](attached-bindable-property.md#xml-documentation).

## Default values

Rules for the value that a new object starts with.

### MCTSG043

**Default value is a shared static instance** (Warning)

Message: `The default value of '{0}' is the static {1} '{2}', {3}, so every object shares one instance; {4}`

`{3}` is `returned by the creator '{creator}'` for a `DefaultValueCreatorMethodName`, and `used as its initializer` for a `[BindableProperty]` initializer.

`{4}` is `return a new instance instead` for a creator, and `give each object its own instance instead` for an initializer.

A static field or property holds one instance, so every object that uses it as the default value shares it, and a change made through one object shows up in all of them. Create a new instance for each object, for example by copying a collection with [.. source].

Example that triggers it, the shape of a shared `StateViews` list:

```csharp
public static class StateContainerDefaults
{
    public static IList<View> StateViews { get; } = new List<View>();
}

public partial class Host : View
{
    [BindableProperty(DefaultValueCreatorMethodName = nameof(CreateDefaultStateViews))]
    public partial IList<View> StateViews { get; set; }

    static IList<View> CreateDefaultStateViews(BindableObject bindable) => StateContainerDefaults.StateViews;
}
```

Every `Host` now adds its views to the one `StateContainerDefaults.StateViews` list.

How to fix it:

```csharp
static IList<View> CreateDefaultStateViews(BindableObject bindable) => [.. StateContainerDefaults.StateViews];
```

Or create an empty list: `=> [];`.

An initializer is reported when it is exactly such a static, because the generator then shares it too:

```csharp
static readonly IList<View> SharedViews = new List<View>();

[BindableProperty]
public partial IList<View> Views { get; set; } = SharedViews;
```

Fix it with `= [.. SharedViews];`, or `= [];`.

Code fix title:

- `Return a copy of 'StateContainerDefaults.StateViews'`

The code fix wraps the static in a collection expression. It is offered only for an array or a collection, and only when the result builds and keeps the collection type. A static declared as an interface, such as `IList<T>`, qualifies only when it is initialized with a `List<T>` or a collection expression. It is not offered for these cases:

- The return type, or the property type, cannot take a collection expression, such as `object`, `IDictionary<TKey, TValue>` or `ISet<T>`.
- The static is nullable, because copying `null` throws.
- The static is not a collection, such as a `Style` or a `Brush`. Create a new one yourself.
- The copy would change the type of the collection, such as an `ObservableCollection<T>` that is returned as `IList<T>`, or an `IList<T>` static that is initialized with one: a collection expression would build a `List<T>`, which raises no change notifications.
- The copy would change the type in another way: an array that is returned as any type but its own, such as `IList<T>`, or a `List<T>` that is returned as `IEnumerable<T>`, `IReadOnlyCollection<T>` or `IReadOnlyList<T>`. A `List<T>` returned as `IList<T>` or `ICollection<T>` is offered.
- The static is a `HashSet<T>` or `SortedSet<T>` that isn't created in its own initializer by a constructor call without arguments, such as `new()`, or by a collection expression without `with(...)` arguments. Examples are a set created with a comparer, in a static constructor or in another project: the copy would use the default comparer.

What the rule reports:

- Both attributes: the returned expression of the creator, in every `return` and in the expression body. It looks through parentheses, casts, `?:`, `??`, `switch` expression arms and `!`. The creator can be a method, or a lambda, an anonymous method or a method group in a delegate field or property. A name given with a qualified `nameof`, in a base class or in another part of a `partial` class works too.
- A `[BindableProperty]` initializer that is exactly such a static.
- A static field, or a static property that has a compiler-written backing field, such as `{ get; }` or `{ get; set; }`. A static property is reported only when it is declared in the same project, because the IDE and the build see different members of another project.
- The rule is reported on the `DefaultValueCreatorMethodName` argument of the attribute, with the returned expression as its related location. Each property gets its own diagnostic, also when two properties name the same creator.
- Your own immutable types, because the rule cannot tell. Return a new instance, or suppress the warning where the share is intended.

What the rule leaves alone:

- Value types and `Nullable<T>`, because each read gives a copy.
- Types that cannot change or that you cannot change through the type: `string`, `object`, `Type`, `Uri`, `Version`, delegates, `Microsoft.Maui.Graphics.Color`, everything in `System.Collections.Immutable`, everything in `System.Collections.Frozen`, `ReadOnlyCollection<T>`, `ReadOnlyObservableCollection<T>`, `ReadOnlySet<T>`, `ReadOnlyDictionary<TKey, TValue>`, `Microsoft.Maui.Easing`, `IEnumerable<T>`, `IEnumerable`, `IReadOnlyList<T>`, `IReadOnlyCollection<T>`, `IReadOnlyDictionary<TKey, TValue>` and `IReadOnlySet<T>`. Sharing one of these is safe, such as `Colors.Transparent`, `Easing.Linear` or `string.Empty`.
- A `readonly` field or a get-only property that is set to `null` or `default` in the same project, because there is no instance to share. Such a field of another project is reported, because the IDE and the build see different code of another project.
- A `const`.
- A static returned through a local variable or a helper method, such as `Copy(Shared)`.
- A `return` inside a lambda, an anonymous method or a local function in the creator.
- A creator written as [code in the callback string](bindable-property.md#code-in-a-callback-string), such as `"bindable => Shared"`.
- A static property with its own getter, because it may build a new instance on every read.
- An initializer that is ignored because a creator is set ([`MCTSG022`](#mctsg022)).

See [Default values](bindable-property.md#default-values) and [Default values of an attached property](attached-bindable-property.md#default-values).

## Callbacks

Rules for the callback options, such as `PropertyChangedMethodName`.

### MCTSG010

**Callback method was not found** (Error)

Message: `{0} names '{1}', but no static method, field or property with that name can be found from '{2}'; correct the name, or add a static method with the signature {3}`

The generated code calls the callback by name, so the name must resolve to a static method of the declaring type, its base types or containing types, or be qualified with another type. Use nameof(...) so the compiler checks the name, and give the method the delegate's signature.

Example that triggers it:

```csharp
public partial class Host : View
{
    [BindableProperty(PropertyChangedMethodName = "OnTextChangd")]
    public partial string Text { get; set; }
}
```

How to fix it:

```csharp
public partial class Host : View
{
    [BindableProperty(PropertyChangedMethodName = nameof(OnTextChanged))]
    public partial string Text { get; set; }

    static void OnTextChanged(BindableObject bindable, object oldValue, object newValue)
    {
    }
}
```

Code fix titles:

- `Generate method 'OnTextChangd'`

The message ends with the signature that the callback needs, for example `void (BindableObject bindable, object oldValue, object newValue)`. The signatures are listed in [`[BindableProperty]`](bindable-property.md#callbacks).

The fix adds a `private static` method with that signature and changes the string to `nameof(...)`, so the compiler checks the name from now on. The method body does nothing harmful: a change or changing callback is empty, a validate method returns `true`, a coerce method returns the value, and a creator returns the default of the type. The fix is offered only when the option is a string literal with a simple identifier. A name with dots or generics needs your choice.

### MCTSG011

**Callback method must be static** (Error)

Message: `{0} names '{1}', which is not static; declare it as a static method of '{2}'`

The generated code passes the callback to BindableProperty.Create in a static context, where no instance exists. Make the callback static and read the instance from its 'bindable' parameter.

Example that triggers it:

```csharp
public partial class Host : View
{
    [BindableProperty(PropertyChangedMethodName = nameof(OnTextChanged))]
    public partial string Text { get; set; }

    readonly Label label = new();

    void OnTextChanged(BindableObject bindable, object oldValue, object newValue) => label.Text = (string)newValue;
}
```

How to fix it:

```csharp
public partial class Host : View
{
    [BindableProperty(PropertyChangedMethodName = nameof(OnTextChanged))]
    public partial string Text { get; set; }

    readonly Label label = new();

    static void OnTextChanged(BindableObject bindable, object oldValue, object newValue)
    {
        var host = (Host)bindable;
        host.label.Text = (string)newValue;
    }
}
```

Code fix titles:

- `Make 'OnTextChanged' static`
- `Make 'OnTextChanged' static and read the instance from 'bindable'`

The first fix is for a method that uses no instance member. The second one is for a method that does. It adds a local variable that casts `bindable` to the host, and rewrites each instance member use through it. The second fix is offered only for a `[BindableProperty]` callback in the class or one of its base types. Neither fix is offered for a method that uses `base`, for a callback that is a field or property or comes from a referenced assembly, for a virtual, override or generic method, or when other code calls the method through an instance.

### MCTSG012

**Callback method has the wrong signature** (Error)

Message: `{0} names '{1}', which cannot be converted to {2}; use the signature {3}`

C# must convert the callback to the BindableProperty delegate, which takes object values. Change the parameters to the signature in the message and cast the values inside the method.

Example that triggers it:

```csharp
public partial class Host : View
{
    [BindableProperty(PropertyChangedMethodName = nameof(OnTextChanged))]
    public partial string Text { get; set; }

    static void OnTextChanged(BindableObject bindable, string oldValue, string newValue)
    {
        Console.WriteLine(newValue);
    }
}
```

How to fix it:

```csharp
public partial class Host : View
{
    [BindableProperty(PropertyChangedMethodName = nameof(OnTextChanged))]
    public partial string Text { get; set; }

    static void OnTextChanged(BindableObject bindable, object oldValue, object newValueObject)
    {
        var newValue = (string)newValueObject;
        Console.WriteLine(newValue);
    }
}
```

Code fix titles:

- `Change 'OnTextChanged' to the signature of BindingPropertyChangedDelegate`

The fix retypes the parameters to the delegate's types and adds a missing `bindable` parameter. For each retyped parameter that the body reads without a cast to your type, it adds a local variable at the top of the method. The local has your parameter's name and type, so your null checks and the rest of the body stay as they were. The parameter takes the delegate's name, or your name plus `Object` if the method already uses that name. The fix is offered only when:

- the method has the same number of parameters as the delegate, or lacks only `bindable`;
- no attribute on the method or its parameters names a parameter that gets a local variable, such as `[return: NotNullIfNotNull(nameof(value))]`;
- the return type is the delegate's, or the delegate returns `object`;
- each retyped value parameter has the property's type, the nullable form of it, or a base type or interface of it;
- a changed return type is the property's type or one the property's type holds without a numeric conversion;
- for a fix that changes the return type to `object`, each returned expression already has the method's return type. In a `T?` method it may also be `null`, a `T`, or a conditional or `switch` expression whose arms are each one of these or a `throw` expression. So `=> 1` in a `double` method, `=> new(4)` and `=> default` get no fix;
- nothing but the attribute refers to the method.

A `void` method for a `bool` delegate, or extra parameters, need your choice.

### MCTSG023

**Callback type is file-local** (Error)

Message: `{0} names '{1}', which the generated code cannot reach because it cannot see the file-local type '{2}'; move the callback to, or name it through, a type that is not file-local`

The generated code is in another file, where a file-local type is not visible, so it cannot call a callback through one. Declare the type without 'file', or move the callback to a type that is not file-local.

Example that triggers it:

```csharp
public partial class Host : View
{
    [BindableProperty(PropertyChangedMethodName = nameof(Callbacks.OnChanged))]
    public partial string Text { get; set; }
}

file static class Callbacks
{
    public static void OnChanged(BindableObject bindable, object oldValue, object newValue)
    {
    }
}
```

How to fix it:

```csharp
public partial class Host : View
{
    [BindableProperty(PropertyChangedMethodName = nameof(Callbacks.OnChanged))]
    public partial string Text { get; set; }
}

static class Callbacks
{
    public static void OnChanged(BindableObject bindable, object oldValue, object newValue)
    {
    }
}
```

Code fix titles:

- `Remove 'file' from 'Callbacks'`

The fix is not offered when another type with that name would then clash.

### MCTSG024

**Callback type is an unbound generic type** (Error)

Message: `{0} names '{1}' through an unbound generic type such as 'Other<>'; name a constructed type such as 'Other<int>'`

nameof accepts an unbound generic type such as 'Other&lt;&gt;', but the generated code must call the callback through a constructed type. Name a constructed type such as 'Other&lt;int&gt;'.

Example that triggers it:

```csharp
public partial class Host : View
{
    [BindableProperty(PropertyChangedMethodName = nameof(Callbacks<>.OnChanged))]
    public partial string Text { get; set; }
}

static class Callbacks<T>
{
    public static void OnChanged(BindableObject bindable, object oldValue, object newValue)
    {
    }
}
```

How to fix it:

```csharp
public partial class Host : View
{
    [BindableProperty(PropertyChangedMethodName = nameof(Callbacks<int>.OnChanged))]
    public partial string Text { get; set; }
}

static class Callbacks<T>
{
    public static void OnChanged(BindableObject bindable, object oldValue, object newValue)
    {
    }
}
```

Code fix: none. You must choose the type arguments.

### MCTSG025

**Callback method cannot be used as a delegate** (Error)

Message: `{0} names '{1}', which is a partial method without an implementation or has [Conditional], so C# cannot create a delegate from it; implement the partial method, or name a method without [Conditional]`

C# cannot create a delegate from a partial method that has no implementation, or from a method marked [Conditional]. Implement the partial method, or use a method without [Conditional].

Example that triggers it:

```csharp
public partial class Host : View
{
    [BindableProperty(PropertyChangedMethodName = nameof(OnTextChanged))]
    public partial string Text { get; set; }

    static partial void OnTextChanged(BindableObject bindable, object oldValue, object newValue);
}
```

How to fix it:

```csharp
public partial class Host : View
{
    [BindableProperty(PropertyChangedMethodName = nameof(OnTextChanged))]
    public partial string Text { get; set; }

    static partial void OnTextChanged(BindableObject bindable, object oldValue, object newValue);

    static partial void OnTextChanged(BindableObject bindable, object oldValue, object newValue)
    {
    }
}
```

Code fix titles:

- `Implement 'OnTextChanged'`

The fix adds an implementation with an empty body right after the definition. There is no fix for `[Conditional]`: removing it changes every other call of the method.

### MCTSG039

**Callback is not accessible** (Error)

Message: `{0} names '{1}', which exists but is not accessible from '{2}'; make it internal or public`

The generated code is part of the declaring type, so it can call only callbacks that the declaring type can access. Make the callback internal or public.

Example that triggers it:

```csharp
public partial class Host : View
{
    [BindableProperty(PropertyChangedMethodName = "Helpers.OnChanged")]
    public partial string Text { get; set; }
}

static class Helpers
{
    static void OnChanged(BindableObject bindable, object oldValue, object newValue)
    {
    }
}
```

How to fix it:

```csharp
static class Helpers
{
    internal static void OnChanged(BindableObject bindable, object oldValue, object newValue)
    {
    }
}
```

Code fix titles:

- `Make 'OnChanged' internal`

The fix is not offered for a member from a referenced assembly.

### MCTSG044

**Callback code does not compile** (Error)

Message: `The code in {0} does not compile: {1}; correct the code, or move it to a static method and name that method with nameof`

A callback string can hold code, such as a lambda. The generator copies it unchanged into a generated file that repeats the using directives of your file, and the compiler checks it there. Correct the code, or move it to a static method and name that method with nameof, so that the editor checks, completes and refactors it like any other code.

Example that triggers it:

```csharp
public partial class Host : View
{
    [BindableProperty(PropertyChangedMethodName = "(bindable, oldValue, newValue) => Aply((string)newValue)")]
    public partial string Text { get; set; }

    static void Apply(string text)
    {
    }
}
```

How to fix it:

```csharp
public partial class Host : View
{
    [BindableProperty(PropertyChangedMethodName = nameof(OnTextChanged))]
    public partial string Text { get; set; }

    static void OnTextChanged(BindableObject bindable, object oldValue, object newValue) => Apply((string)newValue);

    static void Apply(string text)
    {
    }
}
```

`{1}` is the compiler's own error, here `CS0103: The name 'Aply' does not exist in the current context`. Unless it is a syntax error, the build also shows it in the generated file with the copied code, for example `MyApp.Host-InlineCallbacks.g.cs`. Both errors go away together.

Common causes:

- A semicolon after the lambda.
- A missing `using` directive. The IDE can report a directive as unnecessary (`IDE0005`) when only a callback string needs it.
- A `file`-local type. No other file can use one, so remove `file`, or move the code to a `static` method of the class that has the property.
- A name that two `using` directives provide (`CS0104`). Write the full name.

Code fix: none. Only you know what the code should do.

See [Code in a callback string](bindable-property.md#code-in-a-callback-string).

## Declared fields and accessors

Rules for members that you declare next to a generated property. See [Using the generated properties with XAML source generation](xaml-source-generation.md).

### MCTSG030

**Declared bindable property field has the wrong shape** (Error)

Message: `The member '{0}' has the name of the field that holds the bindable property '{1}', but it is not a 'static readonly BindableProperty' field; make it a 'static readonly BindableProperty' field, or rename it`

The generator assigns a {Name}Property field that you declare, which XAML source generation needs, so a member with that name must be a static readonly BindableProperty field. Declare it as 'public static readonly BindableProperty {Name}Property;', or rename the member if it is not meant to be that field.

Example that triggers it:

```csharp
public partial class Host : View
{
    public static BindableProperty CaptionProperty;

    [BindableProperty]
    public partial string Caption { get; set; }
}
```

How to fix it:

```csharp
public partial class Host : View
{
    public static readonly BindableProperty CaptionProperty;

    [BindableProperty]
    public partial string Caption { get; set; }
}
```

Code fix titles:

- `Make 'CaptionProperty' static readonly`

The fix is offered for a single field of type `BindableProperty` that lacks `static` or `readonly`. For another type or kind of member, rename it or change its type.

### MCTSG031

**Declared attached property accessor does not match the property type** (Error)

Message: `The declared '{0}' for the attached property '{1}' does not have the signature that the generator writes for the attribute's type '{3}'; declare it as 'static {2}'`

When you declare Get{Name} or Set{Name} yourself, the generator implements it for the attribute's type, so the declaration must match exactly, including IsNullable for value types. Change the declaration to the signature in the message, or change the attribute's type argument.

Example that triggers it:

```csharp
[AttachedBindableProperty<int>("Level")]
public static partial class Host
{
    public static partial string GetLevel(BindableObject bindable);
}
```

How to fix it:

```csharp
[AttachedBindableProperty<int>("Level")]
public static partial class Host
{
    public static partial int GetLevel(BindableObject bindable);
}
```

Code fix titles:

- `Declare 'GetLevel' with the signature the generator writes`

The fix is offered only for a partial definition without a body. A method you wrote in full needs your own change.

### MCTSG032

**Declared bindable property field has an unexpected initializer** (Error)

Message: `The field '{0}' declared for the bindable property '{1}' has an initializer other than '{2}()'; the generator would not assign it, so declare it without an initializer or initialize it with '{2}()'`

The generator assigns a declared field only when it has no initializer or calls the generated factory Create{Name}Property(), so any other initializer would bypass the attribute's settings. Initialize the field with Create{Name}Property(), or remove the initializer.

Example that triggers it:

```csharp
public partial class Host : View
{
    public static readonly BindableProperty CaptionProperty = BindableProperty.Create(nameof(Caption), typeof(string), typeof(Host));

    [BindableProperty]
    public partial string Caption { get; set; }
}
```

How to fix it:

```csharp
public partial class Host : View
{
    public static readonly BindableProperty CaptionProperty = CreateCaptionProperty();

    [BindableProperty]
    public partial string Caption { get; set; }
}
```

Code fix titles:

- `Initialize 'CaptionProperty' with 'CreateCaptionProperty()'` (the default)
- `Remove the initializer of 'CaptionProperty'` (only when the class has no static constructor)

### MCTSG033

**Attribute setting is ignored because the member is declared in source** (Info)

Message: `'{0}' on the attached property '{1}' is ignored because '{2}' is declared in source; remove '{0}', and set the accessibility or documentation on '{2}' itself`

A member you declare keeps its own accessibility and documentation, so this attribute setting has no effect. Remove the setting, and put the accessibility or XML documentation on the declaration.

Example that triggers it:

```csharp
[AttachedBindableProperty<int>("Level", BindablePropertyAccessibility = AccessModifier.Internal)]
public static partial class Host
{
    public static readonly BindableProperty LevelProperty;
}
```

How to fix it:

```csharp
[AttachedBindableProperty<int>("Level")]
public static partial class Host
{
    internal static readonly BindableProperty LevelProperty;
}
```

Code fix titles:

- `Remove 'BindablePropertyAccessibility' from the attribute` (the default)
- `Move 'BindablePropertyAccessibility' to 'LevelProperty'`

This is an Info rule: the code builds, and the declaration already wins. Moving a documentation setting is offered only for a string literal when the member has no documentation comment.

### MCTSG034

**Declared bindable property field needs an initializer** (Error)

Message: `'{0}' declares its own static constructor, so the generator cannot assign '{1}'; initialize it with '= {2}()'`

A class has only one static constructor, and when you write it, the generator cannot add its own to assign the declared field. Initialize the field with '= Create{Name}Property();', the factory the generator writes.

Example that triggers it:

```csharp
public partial class Host : View
{
    public static readonly BindableProperty CaptionProperty;

    static Host()
    {
    }

    [BindableProperty]
    public partial string Caption { get; set; }
}
```

How to fix it:

```csharp
public partial class Host : View
{
    public static readonly BindableProperty CaptionProperty = CreateCaptionProperty();

    static Host()
    {
    }

    [BindableProperty]
    public partial string Caption { get; set; }
}
```

Code fix titles:

- `Initialize 'CaptionProperty' with 'CreateCaptionProperty()'`

### MCTSG041

**Member uses the name reserved for the generated factory** (Error)

Message: `The member '{0}' uses the name that the generator reserves for the factory of the bindable property '{1}'; remove or rename it, because the generator writes '{0}()' itself`

The generator writes Create{Name}Property() for every declared {Name}Property field, so a parameterless member with that name would clash with it. Remove or rename the member; a field initializer '= Create{Name}Property();' then calls the generated factory.

Example that triggers it:

```csharp
public partial class Host : View
{
    public static readonly BindableProperty CaptionProperty = CreateCaptionProperty();

    [BindableProperty]
    public partial string Caption { get; set; }

    static BindableProperty CreateCaptionProperty() => BindableProperty.Create(nameof(Caption), typeof(string), typeof(Host));
}
```

How to fix it:

```csharp
public partial class Host : View
{
    public static readonly BindableProperty CaptionProperty = CreateCaptionProperty();

    [BindableProperty]
    public partial string Caption { get; set; }
}
```

Code fix titles:

- `Remove 'CreateCaptionProperty'`

## Related

- [`[BindableProperty]`](bindable-property.md)
- [`[AttachedBindableProperty<T>]`](attached-bindable-property.md)
- [Using the generated properties with XAML source generation](xaml-source-generation.md): [`MCTSG030`](#mctsg030) to [`MCTSG034`](#mctsg034) and [`MCTSG041`](#mctsg041).
- [Upgrade from the experimental generators](upgrade-from-experimental.md)
