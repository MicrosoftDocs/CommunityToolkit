---
title: Bindable property generator diagnostics - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: "The diagnostics MCTSG005 to MCTSG041 that the BindableProperty and AttachedBindableProperty generators report."
ms.date: 11/29/2026
---

# Bindable property generator diagnostics

The `[BindableProperty]` and `[AttachedBindableProperty<T>]` generators report the diagnostics `MCTSG005` to `MCTSG041`. All use the category `BindablePropertyGenerator`.

- **Error** rules report code that cannot work. Without the rule, the build fails inside the generated file or the generator stops. The rule puts the error on your line instead.
- **Info** rules report code that builds and works, but may surprise you.
- Analyzers report the rules, so they see members that other source generators write.

| ID | Severity | Meaning |
| -- | -------- | ------- |
| `MCTSG005` | Error | The property is `private`, `protected` or `private protected`. Use `public`, `internal` or `protected internal`. |
| `MCTSG006` | Error | The property explicitly implements an interface member. Declare it as a regular property. |
| `MCTSG007` | Error | The setter has an accessibility that is not supported. |
| `MCTSG008` | Error | The attached property name is empty, not an identifier, or starts with a lower case letter. |
| `MCTSG009` | Error | An accessibility option has a value that is not valid, such as `BindablePropertyAccessibility = AccessModifier.None`. |
| `MCTSG010` | Error | A callback option names a member that cannot be found. |
| `MCTSG011` | Error | A callback option names a member that is not `static`. |
| `MCTSG012` | Error | A callback option names a member that cannot be converted to the delegate type. |
| `MCTSG013` | Error | A `static` host class uses `Protected`, `ProtectedInternal` or `PrivateProtected`. |
| `MCTSG014` | Error | The same attached property name is declared twice on one class. |
| `MCTSG015` | Error | Two read-only properties would use the same key name. Rename one so they differ by more than the case of the first letter. |
| `MCTSG016` | Error | The property has an initializer, and the language version is older than C# 14. |
| `MCTSG017` | Error | The property is `static`. Bindable properties store a value for each instance. |
| `MCTSG018` | Error | The property is not `partial`. |
| `MCTSG019` | Info | The attached property host is `file`-local. The generated members go to a separate internal type. |
| `MCTSG020` | Error | The property has no getter. |
| `MCTSG021` | Error | The attribute is on an indexer. |
| `MCTSG022` | Info | The initializer is ignored because `DefaultValueCreatorMethodName` is set. |
| `MCTSG023` | Error | A callback is in a `file`-local type that the generated code cannot reach. |
| `MCTSG024` | Error | A callback is named through an unbound generic type such as `Other<>`. |
| `MCTSG025` | Error | A callback is a `partial` method without an implementation, or has `[Conditional]`. C# cannot create a delegate from it. |
| `MCTSG026` | Info | An attached property attribute is on a record that is not `partial`, so it generates nothing. |
| `MCTSG027` | Error | `[BindableProperty]` is on an override of a property that already has a `BindableProperty`. Write the accessors yourself and call `base`. |
| `MCTSG028` | Error | An attached property uses a `file`-local type as its type or `DefaultValue`. |
| `MCTSG029` | Error | A `[BindableProperty]` property is in a `file`-local type. |
| `MCTSG030` | Error | A member declared for a bindable property is not a `static readonly BindableProperty` field. |
| `MCTSG031` | Error | A declared attached accessor does not match the attribute type `T`. |
| `MCTSG032` | Error | A declared field has an initializer other than `Create{PropertyName}Property()`. |
| `MCTSG033` | Info | An attribute setting is ignored because you declared the member yourself. |
| `MCTSG034` | Error | The class has its own static constructor, so initialize the declared field with `= Create{PropertyName}Property();`. |
| `MCTSG035` | Error | An attached property has the name of a `[BindableProperty]` property of the same class. |
| `MCTSG036` | Error | The attached property type is less accessible than the generated getter or setter. |
| `MCTSG037` | Error | The host class does not derive from `BindableObject`. |
| `MCTSG038` | Error | The property type cannot be stored as `object`. |
| `MCTSG039` | Error | A callback exists but is not accessible from the declaring type. Make it `internal` or `public`. |
| `MCTSG040` | Error | An attribute line in an XML documentation option uses a name the generated file cannot reach. |
| `MCTSG041` | Error | A member uses the name that the generator reserves for the factory, `Create{PropertyName}Property`. |

## Related

- [`[BindableProperty]`](bindable-property.md)
- [`[AttachedBindableProperty<T>]`](attached-bindable-property.md)
- [Using the generated properties with XAML source generation](xaml-source-generation.md): `MCTSG030` to `MCTSG034` and `MCTSG041`.
