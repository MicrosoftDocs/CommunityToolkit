---
title: Generate methods for any control in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Use [GenerateMarkupExtensions] to get C# Markup methods for your own controls and controls of other libraries, and Set for any bindable property.
ms.date: 01/01/2027
---

# Generate methods for any control in C# Markup

C# Markup has methods for the controls of .NET MAUI. Add `[GenerateMarkupExtensions]` to get methods for your own controls and for controls of other libraries. In the following page, `PriceTag` is the app's own control. `Currency` and `Amount` are methods that the build generates from its properties:

```csharp
using CommunityToolkit.Maui.Markup;

class ProductPage : ContentPage
{
    public ProductPage()
    {
        Content = new PriceTag()
            .Currency("EUR")
            .Amount(19.95)
            .FontSize(32)
            .Center();
    }
}

[GenerateMarkupExtensions]
class PriceTag : Label
{
    public static readonly BindableProperty CurrencyProperty = BindableProperty.Create(
        nameof(Currency), typeof(string), typeof(PriceTag), "USD", propertyChanged: HandlePriceChanged);

    public static readonly BindableProperty AmountProperty = BindableProperty.Create(
        nameof(Amount), typeof(double), typeof(PriceTag), 0.0, propertyChanged: HandlePriceChanged);

    public string Currency
    {
        get => (string)GetValue(CurrencyProperty);
        set => SetValue(CurrencyProperty, value);
    }

    public double Amount
    {
        get => (double)GetValue(AmountProperty);
        set => SetValue(AmountProperty, value);
    }

    static void HandlePriceChanged(BindableObject bindable, object oldValue, object newValue)
    {
        PriceTag priceTag = (PriceTag)bindable;
        priceTag.Text = $"{priceTag.Amount:N2} {priceTag.Currency}";
    }
}
```

The methods are `internal`. Like the other methods of C# Markup, they're in the `CommunityToolkit.Maui.Markup` namespace.

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

## Your own control

Put `[GenerateMarkupExtensions]` on the class of the control, as in the first sample. The methods work in the project of the control. In another project, opt the control in as in the next section.

## A control of another library

Name the class of another project or package in an assembly attribute, in any file of the project that calls the methods, before the namespace and the classes. This example opts in the [`Expander`](../views/Expander.md) of the .NET MAUI Community Toolkit, which is in the `CommunityToolkit.Maui` NuGet package:

```csharp
using CommunityToolkit.Maui.Markup;
using CommunityToolkit.Maui.Views;

[assembly: GenerateMarkupExtensions(typeof(Expander))]
```

Then chain the methods:

```csharp
using CommunityToolkit.Maui.Views;

new Expander()
    .IsExpanded(true)
    .Header(new Label().Text("Order details"))
    .Set(Expander.ContentProperty, new Label().Text("Two items"));
```

`Expander` replaces the `Content` property of its base class with its own, so no `Content` method is generated. Use [`Set`](#set-any-bindable-property) for it. C# Markup's own `Content` method sets the property of the base class, and the build warns about that with [MCTM003](diagnostics.md#mctm003).

If the app is running when you opt in a control, restart it, because Hot Reload can't always register the control.

## What the methods look like

| Property | Method |
| -------- | ------ |
| Any | Has the name of the property and one parameter: `CornerRadius(cornerRadius)` |
| `bool` | Takes a value: `IsExpanded(true)` |
| `float` | Takes a `double` |
| `Color` or `Brush`, with a public `BindableProperty` field | Also a method that takes a value for each [theme](theming.md#colors-for-each-theme): `RippleColor(light: Colors.Black, dark: Colors.White)` |
| `DataTemplate` or `ControlTemplate` | Two methods. One takes the template, and one takes a lambda that creates its content: `CardTemplate(() => new StoryCard())`. See [Data templates](data-templates.md). |
| `SaveCommand` and `SaveCommandParameter` | `SaveCommand(saveCommand)`, `SaveCommandParameter(saveCommandParameter)`, and `SaveCommand(saveCommand, saveCommandParameter)`, which sets the parameter first |

- A property doesn't have to be bindable to get a method.
- The methods return the type that you call them on, so your chain keeps the type of a derived class.
- They cover the properties that the control and its base classes declare, but not the properties that .NET MAUI declares. For those, use the C# Markup method, `Set` or the braces.
- The methods with a `light` and a `dark` value are only for controls, layouts, pages and other [elements](xref:Microsoft.Maui.Controls.Element), not for a type such as a behavior.
- A `[SupportedOSPlatform]` attribute on a property is copied to its method.

## Properties without a method

No method is generated for a property that:

- is read-only or `init`-only, or isn't public
- is `[Obsolete]` or `[EditorBrowsable(EditorBrowsableState.Never)]`
- is a delegate, such as `Action<T>`
- has the name of a method or event of the control
- replaces a property of .NET MAUI with `new`
- is declared by a base class outside .NET MAUI, when another control that you opted in replaces it with `new` with another type, or makes it read-only
- has a type that the build can't see, such as one from another source generator
- is created by another source generator, for example from a field (the `[BindableProperty]` partial properties of the .NET MAUI Community Toolkit work)
- already has a C# Markup method with the same name that takes its type

Use `Set`, `Invoke` or the braces for these.

### Names that C# Markup already has

C# Markup's methods `Text`, `TextColor`, `FontSize`, `Font`, `Bold`, `Italic`, `Padding`, `Paddings`, `Placeholder`, `PlaceholderColor`, `SafeAreaEdges`, `Source`, `Aspect` and `IsOpaque` work on a control that you opt in, when the control has the matching public `BindableProperty` field, such as `TextProperty`. Without the attribute, they throw a `NotSupportedException` on a control that doesn't derive from the .NET MAUI class whose property they set. The build doesn't warn about a missing attribute, but the message of the exception names it.

With the attribute, `TextColor` and `PlaceholderColor` also take a `light` and a `dark` value. Without it, a call with two values doesn't compile on such a control.

Other names set something else on your control, and the build warns with [MCTM004](diagnostics.md#mctm004). For example:

| Property of your control | What the C# Markup method sets |
| ------------------------ | ------------------------------ |
| `ItemsSource`, `ItemTemplate` or `EmptyView`, on a control that derives from a layout | The `BindableLayout` property |
| `Row` or `Column` of type `int` | The position in a `Grid` |
| `Order` of type `int`, or `Grow` of type `float` | The value for a `FlexLayout` |
| `Size` of type `double` | Width and height |
| `Spacing` of type `double`, on a control that derives from `Grid` | `RowSpacing` and `ColumnSpacing` |

## Controls with a shared base class

Opt in every control that you use, also controls that share a base class. The method of a shared base class can't know that a control that you didn't opt in replaces the property with `new`. The build warns with [MCTM003](diagnostics.md#mctm003) about a call that sets the wrong property.

## UI libraries

The generated methods are `internal`, so each app opts in the controls that it uses. The [text alignment](custom-controls.md#align-the-text-in-your-control) methods for a library's own public `ITextAlignment` controls are `public`.

If a UI library grants `InternalsVisibleTo` to your app, your app uses the methods that the library generated for a shared base class. Then opt in every control with that base class in the library's project too. Opting it in only in your app isn't enough: the call sets the property of the base class, and the build doesn't warn.

## Set any bindable property

`Set` sets any `BindableProperty`, including an attached property, and returns the same object. It needs no attribute:

```csharp
using iOSPage = Microsoft.Maui.Controls.PlatformConfiguration.iOSSpecific.Page;

new ContentPage()
    .Title("Checkout")
    .Set(iOSPage.PrefersHomeIndicatorAutoHiddenProperty, true);
```

Pass a value of the property's own type, such as `0.5f` for a `float` property. .NET MAUI converts some other types, and can ignore a value that it can't convert, without an exception.

## Fix compile errors

| Error | Cause and fix |
| ----- | ------------- |
| CS1955: cannot be used like a method, or CS0311: cannot be used as type parameter | The project doesn't opt in the control, or the property has no method. |
| [CS0121](/dotnet/csharp/language-reference/compiler-messages/overload-resolution): the call is ambiguous | Your own extension method has the same name and receiver as a generated method, or as a C# Markup method such as `Set`, `Assign` or `TextColor` with two colors. Delete your method, or [keep it and choose which one to call](custom-controls.md#your-method-has-the-same-name-as-a-c-markup-method). |
| [CS0104](/dotnet/csharp/language-reference/compiler-messages/using-directive-errors#namespace-and-type-naming-conflicts): ambiguous reference | Your class has the name of a C# Markup class, such as `EntryExtensions`. Write its namespace or add a `using` alias. |
| CS1061 on a call such as `label.TextCenter()` | The file imports a text alignment class with `using static` and has no `using CommunityToolkit.Maui.Markup;`. Add it. For `TextLeft` and `TextRight`, add `using CommunityToolkit.Maui.Markup.LeftToRight;` or `.RightToLeft;`. See [MCTM102](obsoletions.md#MCTM102). |

## Examples

You can find the attribute and `Set` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/AnyControlPage.cs).

## API

You can find the source code over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup): [`GenerateMarkupExtensionsAttribute`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/GenerateMarkupExtensionsAttribute.cs), [`Set`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/BindableObjectExtensions.Set.cs) and the [source generator](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup.SourceGenerators/SourceGenerators/GenerateMarkupExtensionsGenerator.cs).

## See also

- [Your own and third-party controls](custom-controls.md)
- [Assign, Invoke and Behaviors in C# Markup](assign-and-invoke.md)
- [Obsolete APIs](obsoletions.md)
- [Bindable properties in .NET MAUI](/dotnet/maui/fundamentals/bindable-properties)
