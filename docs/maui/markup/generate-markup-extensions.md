---
title: Generate Markup methods for any control - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Use [GenerateMarkupExtensions] to get C# Markup methods for your own controls and for controls from other libraries, and Set for any bindable property.
ms.date: 12/23/2026
---

# Generate Markup methods for any control

C# Markup's methods are written for .NET MAUI's controls. Add `[GenerateMarkupExtensions]` to get methods for your own controls and for controls from other libraries, such as CommunityToolkit.Maui. Your app's build generates them as `internal` extension methods.

## Opt in a control

Put the attribute on a control in the project that calls the methods:

```csharp
using CommunityToolkit.Maui.Markup;

namespace MyApp;

[GenerateMarkupExtensions]
public class PriceTag : Label
{
    public static readonly BindableProperty CurrencyProperty =
        BindableProperty.Create(nameof(Currency), typeof(string), typeof(PriceTag), "USD");

    public string Currency
    {
        get => (string)GetValue(CurrencyProperty);
        set => SetValue(CurrencyProperty, value);
    }
}
```

For a control in another project or package, name it in an assembly attribute, in any file of the project that calls the methods:

```csharp
using CommunityToolkit.Maui.Markup;
using CommunityToolkit.Maui.Views;

[assembly: GenerateMarkupExtensions(typeof(Expander))]
```

If the app is running when you opt in a control, restart it, because Hot Reload can't always register the control.

Then chain the methods. They're in the `CommunityToolkit.Maui.Markup` namespace, like the rest of C# Markup:

```csharp
new Expander()
    .IsExpanded(true)
    .Header(new Label().Text("Details"))
    .Set(Expander.ContentProperty, new Label().Text("Two items"))
    .Set(ToolTipProperties.TextProperty, "Order details");

new PriceTag()
    .Currency("EUR")
    .Text("9.99");
```

CS1955 ("cannot be used like a method") means that the project doesn't opt in the control, or that the property has no method.

Delete helpers of your own that set the same properties, or their calls can report [CS0121](/dotnet/csharp/language-reference/compiler-messages/overload-resolution).

Opt in every control that you use, also controls that share a base class. A method of a shared base class can't know that a control you didn't opt in replaces the property with `new`. [MCTM003](diagnostics.md#mctm003) warns about a call that sets the wrong property, except when the method comes from [a UI library whose internals your app uses](#ui-libraries).

## Set any bindable property

`Set` sets any `BindableProperty`, including attached properties, and returns the same object. It works without the attribute.

Pass the property's own type, such as `0.5f` for a `float` property: .NET MAUI converts some other types, and can ignore a value that it can't convert, without an exception.

```csharp
new Label()
    .Set(ToolTipProperties.TextProperty, "Order total")
    .Set(Label.TextProperty, null);
```

## What the methods look like

| Property | Method |
|---|---|
| Any | Named after the property, with one parameter. `CornerRadius` gives `CornerRadius(cornerRadius)`. |
| `bool` | Takes a value: `.IsExpanded(true)`. |
| `float` | Takes a `double`. |
| `enum` | Takes the enum. |
| `SaveCommand` and `SaveCommandParameter` | `SaveCommand(saveCommand)`, `SaveCommandParameter(saveCommandParameter)` and `SaveCommand(saveCommand, saveCommandParameter)`, which sets the parameter first. |

* The methods return the type you call them on, so a chain keeps a derived type.
* They cover the properties that the control and its base classes outside .NET MAUI declare. For a property that .NET MAUI declares, use C# Markup's method, `Set` or a plain assignment.
* `[SupportedOSPlatform]` on a property is copied to its method.

## Properties without a method

No method is generated for a property that:

* is read-only or `init`-only, or isn't public;
* is `[Obsolete]` or `[EditorBrowsable(EditorBrowsableState.Never)]`;
* is a delegate, such as `Action<T>`;
* has the name of a method or event of the control;
* replaces a .NET MAUI property with `new` ([MCTM003](diagnostics.md#mctm003) warns about a call that sets the wrong property);
* is declared by a base class outside .NET MAUI, when another control you opted in replaces it with `new` and another type, or makes it read-only;
* has a type that the build can't see, such as one from another source generator;
* is created by another source generator, for example from a field. CommunityToolkit.Maui's `[BindableProperty]` partial properties work, because the property itself is in your source;
* already has a C# Markup method.

Use `Set` or a plain assignment for these.

### Names that C# Markup already has

C# Markup's methods for `Text`, `TextColor`, `FontSize`, `Font`, `Bold`, `Italic`, `Padding`, `Paddings`, `Placeholder`, `PlaceholderColor`, `Source`, `Aspect`, `IsOpaque` and `SafeAreaEdges` work on a control you opted in, when the control has the matching public `BindableProperty` field. Without the attribute, they throw a `NotSupportedException` for a control that doesn't derive from the .NET MAUI class whose property they set. For your controls and other libraries' controls, the message names the attribute to add.

In earlier versions, `Text()` on such a control could throw an `InvalidCastException` instead, and `Text(null)` could do nothing. Both now throw the `NotSupportedException`.

Every project that calls these methods on such a control must opt it in. The build can't report a missing opt-in for them.

Other names set something else, and the build warns with [MCTM004](diagnostics.md#mctm004):

| Name | What C# Markup's method sets |
|---|---|
| `ItemsSource`, `ItemTemplate`, `EmptyView`, on a control that derives from a layout | The `BindableLayout` property |
| `Row`, `Column` | The `Grid` position |
| `Order`, `Grow` | The `FlexLayout` value |
| `Size` of type `double` | Width and height |
| `Spacing` of type `double`, on a control that derives from `Grid` | `RowSpacing` and `ColumnSpacing` |

## App launch

The generated code hands C# Markup one function at launch, whatever the number of controls. A control is initialized when your page first uses it.

## UI libraries

The generated methods are `internal`, so each app opts in the controls it uses. Text alignment methods for a library's own `ITextAlignment` controls stay `public`.

If a UI library grants `InternalsVisibleTo` to your app, the app reuses the methods that the library generated for a shared base class. Opt in every control with that base class in the library's own project too; opting it in only in your app isn't enough. Otherwise a call such as `new SfButton().CornerRadius(8)` sets the base class's property, the control's own property doesn't change, and the build doesn't warn.

## Update from an earlier version

Four cases can stop an app from compiling:

* **Your own extension method has the name of a new one and the same or similar parameters**, such as your own `Set<T>` or `Children(this Layout, params View[])`. A file that imports both namespaces reports [CS0121](/dotnet/csharp/language-reference/compiler-messages/overload-resolution). Delete your method.
* **Your own class has the name of a new C# Markup class**, such as `LayoutExtensions`, `ContentPageExtensions` or `EntryExtensions`, and your code names it, as in `EntryExtensions.MaxLength(entry, 10)`. A file that imports both namespaces reports [CS0104](/dotnet/csharp/language-reference/compiler-messages/using-directive-errors#namespace-and-type-naming-conflicts). Write your class's namespace or add a `using` alias. Calls of your extension methods, such as `entry.MaxLength(10)`, aren't affected.
* **A file imports an old text alignment class with `using static`**, such as `using static CommunityToolkit.Maui.Markup.TextAlignmentExtensions_Label;`, and has no `using CommunityToolkit.Maui.Markup;`. A call such as `label.TextCenter()` reports CS1061. Add `using CommunityToolkit.Maui.Markup;`. For `TextLeft` and `TextRight`, add `using CommunityToolkit.Maui.Markup.LeftToRight;` or `.RightToLeft;`, the namespace of the class that you import.
* **Your app treats warnings as errors.** The build can report [MCTM003](diagnostics.md#mctm003) where a call set the wrong property (use `.Set(...)` as the message says), [MCTM102](obsoletions.md#MCTM102) for a text alignment call by class name, and [MCTM103](obsoletions.md#MCTM103) for text alignment on an `EntryCell`. Suppressing CS0618 doesn't cover `MCTM102` and `MCTM103`.

.NET MAUI has classes named `LayoutExtensions` and `WindowExtensions` too. Code that names one, as in `LayoutExtensions.ComputeFrame(view, bounds)` or `WindowExtensions.CaptureAsync(window)`, and imports both namespaces also reports CS0104. Write `Microsoft.Maui.Layouts.LayoutExtensions` or `Microsoft.Maui.WindowExtensions`.

Two cases compile, but can call C# Markup's method instead of yours:

* **Your own extension method takes a base class, and you call it on a derived one.** For example, `this.Content(...)` in your own page no longer calls your `Content(this ContentPage, View)`, and `new VerticalStackLayout().Spacing(8)` no longer calls your `Spacing(this StackBase, double)`.
* **Your own `Children` method takes an `IEnumerable<IView>` or an array.** For example, `.Children([first, second])`, `.Children(labels)` with a `Label[]`, and `.Children(first, second)` when your method takes `params IView[]`, can call C# Markup's method.

This matters only when your method does something more, such as clearing the layout first. Then rename it. Calls from the namespace of your extension class, or from a namespace inside it, still use your method.
