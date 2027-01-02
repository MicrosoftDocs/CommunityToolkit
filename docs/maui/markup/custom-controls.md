---
title: Your own and third-party controls in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Use C# Markup with your own .NET MAUI controls and controls of other libraries. Get methods for their properties, write your own, make BindCommand work, and add text alignment.
ms.date: 12/31/2026
---

# Your own and third-party controls in C# Markup

C# Markup also works with controls that you write yourself and with controls of other libraries. In the following page, `StarRating` is the app's own control. `Rating` is a method that the build generates because of [`[GenerateMarkupExtensions]`](generate-markup-extensions.md), and `Center` is a C# Markup method that every view has:

```csharp
using CommunityToolkit.Maui.Markup;

class ReviewPage : ContentPage
{
    public ReviewPage()
    {
        Content = new StarRating()
            .Rating(4)
            .Center();
    }
}

[GenerateMarkupExtensions]
class StarRating : ContentView
{
    public static readonly BindableProperty RatingProperty = BindableProperty.Create(
        nameof(Rating), typeof(int), typeof(StarRating), 0);

    public StarRating()
    {
        Content = new Label()
            .FontSize(40)
            .TextColor(Colors.DarkOrange)
            .Bind(
                Label.TextProperty,
                static (StarRating view) => view.Rating,
                convert: static (int rating) => new string('★', rating).PadRight(5, '☆'),
                source: this);
    }

    public int Rating
    {
        get => (int)GetValue(RatingProperty);
        set => SetValue(RatingProperty, value);
    }
}
```

![Four filled stars and one empty star in dark orange](../images/markup/custom-controls-rating.png)

Inside the control, `source: this` binds the label to the property of the control. For how to write a control and its bindable properties, see [ContentView in .NET MAUI](/dotnet/maui/user-interface/controls/contentview) and [Bindable properties](/dotnet/maui/fundamentals/bindable-properties).

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

## Methods for the properties of your control

| You want | Use |
| -------- | --- |
| A method for each property of your control, or of a control of another library | [`[GenerateMarkupExtensions]`](generate-markup-extensions.md) |
| To set one bindable property that has no method | [`Set`](generate-markup-extensions.md#set-any-bindable-property) |
| A method that does more, such as setting several properties, or a method for a .NET MAUI property | [Your own extension method](#write-your-own-extension-method) |

## Methods that work on your control

Your control has all methods of the .NET MAUI class that it derives from. They return your own type, so you can call your own methods after them.

| Your control derives from | Methods |
| ------------------------- | ------- |
| Any view | [Size, margin and position](size-and-position.md), [colors, visibility and transforms](appearance.md), [`Style`](styles.md), [`Behaviors`](assign-and-invoke.md#behaviors), [`Bind` and `BindTwoWay`](bindings.md), [`AppThemeBinding`](theming.md), [`BackgroundColor` and `Background` for each theme](theming.md#colors-for-each-theme), [gestures](gestures.md), [events](events.md), [accessibility](accessibility.md) |
| `ContentView`, `Border` | Also `Content`, `Padding`, `Paddings` |
| A layout, such as `Grid` | Also `Children`, `Padding`, `Paddings`, and the methods of that layout, such as `RowDefinitions` |
| `ContentView`, `ContentPage` | Also [`ControlTemplate`](data-templates.md#control-templates). Inside your class, write `this.ControlTemplate(...)`. |
| A page, such as `ContentPage` or `TabbedPage` | [`Bind` and `BindTwoWay`](bindings.md), `BackgroundColor`, `Padding`, [events](events.md), and the methods on the pages of [ContentPage](pages/contentpage.md), [NavigationPage](pages/navigationpage.md), [TabbedPage](pages/tabbedpage.md) and [FlyoutPage](pages/flyoutpage.md) |
| `CollectionView`, `CarouselView` | Also the methods for [items](controls/collectionview.md) and [templates](data-templates.md). On a `CollectionView`, also `BindCommand`. |
| `Border`, `BoxView` or `GraphicsView` | Also the methods on the page of that control: [Border](controls/border.md), [BoxView](controls/boxview.md) or [GraphicsView](controls/graphicsview.md) |
| `Shape` | Also the methods that [every shape](controls/shapes.md#properties) has, such as `Fill` and `Stroke` |
| `Label` | Also `Padding`, `Text`, `TextColor` (one color, or a `light` and a `dark` color), `FontSize`, `Bold`, `TextCenter` and the other methods for [text and fonts](text-and-fonts.md) |
| `Button` | Also `Padding`, `BindCommand`, [the methods for text and fonts that a `Button` has](text-and-fonts.md#which-controls), and the methods for its [command, icon and border](controls/button.md#properties) |
| `Entry`, `Editor`, `SearchBar` | Also `Placeholder`, `BindCommand`, [the methods for text and fonts that these controls have](text-and-fonts.md#which-controls), and the other methods on the pages of [Entry](controls/entry.md#properties), [Editor](controls/editor.md#properties) and [SearchBar](controls/searchbar.md#properties) |
| Another control, such as `Image`, `Slider` or `Picker` | Also the methods on the [page of that control](markup.md#controls-layouts-and-pages) |

Two things are different for your own class:

- **Styles:** A `Style<Label>` doesn't compile with `Style` on a class that derives from `Label`. Write a style for your own class, such as `Style<TitleLabel>`, or pass the .NET MAUI style in it: `.Style(LabelStyles.Title.MauiStyle)`. A style for every `Label` of the app changes your class only when the style has [`ApplyToDerivedTypes(true)`](styles.md#applytoderivedtypes).
- **Text, fonts and images:** `Text`, `TextColor`, `FontSize`, `Bold`, `Italic`, `Font`, `Placeholder` and `Source` set the properties of .NET MAUI's own classes. When your control doesn't derive from such a class but implements an interface such as `IText`, the methods compile but throw a `NotSupportedException`. Add [`[GenerateMarkupExtensions]`](generate-markup-extensions.md#names-that-c-markup-already-has) when your control has the matching public `BindableProperty` field, or write your own method.

## Write your own extension method

Write a method yourself when the build can't generate what you need, for example for properties of a .NET MAUI control that you often set together. Follow the pattern of C# Markup:

- Name the method for what it sets, such as `Truncate`, not `SetTruncate`.
- Give it a name that C# Markup doesn't use. Otherwise the call can fail to compile with the error CS0121, or use C# Markup's method instead of yours without a warning.
- A type parameter, such as `TLabel`, keeps the type of the control. When a class derives from `Label`, the chain still knows its type.
- Return the control that the method gets, so the chain goes on.

In the `where` line, use the most general class that has the properties. A method for `InputView` works on `Entry`, `Editor` and `SearchBar`.

```csharp
static class LabelExtensions
{
    public static TLabel Truncate<TLabel>(this TLabel label, int maxLines)
        where TLabel : Label
    {
        label.MaxLines = maxLines;
        label.LineBreakMode = LineBreakMode.TailTruncation;
        return label;
    }
}
```

```csharp
new Label()
    .Text("The museum opens its new building on Saturday, with free entry for families.")
    .Truncate(1);
```

### Your method has the same name as a C# Markup method

A new version of C# Markup can add a method that your app already has, such as `Spacing`. When the parameters are the same too, the compiler can report [CS0121](/dotnet/csharp/language-reference/compiler-messages/overload-resolution): the call is ambiguous.

- When both methods do the same, delete yours.
- To keep yours, move the `using` line of its namespace below the `namespace` line of the file that calls it, for example `using Contoso.Extensions;` below `namespace Contoso.Pages;`. The compiler then takes your method. This also works when your project imports both namespaces with `global using`.
- For a single call, write the class of the method that you want: `StackExtensions.Spacing(layout, 8)`.

Do the same when the other method comes from a library that you use.

## Bind the properties of your control

`Bind` and `BindTwoWay` work with every bindable property, also with your own:

```csharp
new StarRating()
    .Bind(StarRating.RatingProperty, static (ProductViewModel vm) => vm.AverageRating);
```

When the user can change the value in your control, create the property with `BindingMode.TwoWay`:

```csharp
class QuantityView : ContentView
{
    public static readonly BindableProperty QuantityProperty = BindableProperty.Create(
        nameof(Quantity), typeof(int), typeof(QuantityView), 1, BindingMode.TwoWay);

    public QuantityView()
    {
        Content = new HorizontalStackLayout()
            .Spacing(12)
            .Children(
                new Button()
                    .Text("-")
                    .SemanticDescription("One less")
                    .OnClicked(() => Quantity = Math.Max(1, Quantity - 1)),

                new Label()
                    .CenterVertical()
                    .Bind(
                        Label.TextProperty,
                        static (QuantityView view) => view.Quantity,
                        source: this),

                new Button()
                    .Text("+")
                    .SemanticDescription("One more")
                    .OnClicked(() => Quantity++));
    }

    public int Quantity
    {
        get => (int)GetValue(QuantityProperty);
        set => SetValue(QuantityProperty, value);
    }
}
```

On the page, `BindTwoWay` writes the user's change to the view model:

```csharp
new QuantityView()
    .BindTwoWay(QuantityView.QuantityProperty, static (ProductViewModel vm) => vm.Quantity);
```

`BindTwoWay` also works without `BindingMode.TwoWay` in the property. Other bindings need it: a binding in XAML, and `Bind` with [a second lambda](bindings.md#bind-with-a-second-lambda). For a control that you can't change, add `mode: BindingMode.TwoWay` to `Bind`.

## Use BindCommand on your control

`BindCommand` must know which properties of a control hold the command and its parameter. Here is a card with these two properties. It runs the command when the user taps it:

```csharp
using System.Windows.Input;

class ProductCard : Border
{
    public static readonly BindableProperty CommandProperty = BindableProperty.Create(
        nameof(Command), typeof(ICommand), typeof(ProductCard));

    public static readonly BindableProperty CommandParameterProperty = BindableProperty.Create(
        nameof(CommandParameter), typeof(object), typeof(ProductCard));

    public ProductCard()
    {
        this.TapGesture(() =>
        {
            if (Command?.CanExecute(CommandParameter) is true)
            {
                Command.Execute(CommandParameter);
            }
        });
    }

    public ICommand? Command
    {
        get => (ICommand?)GetValue(CommandProperty);
        set => SetValue(CommandProperty, value);
    }

    public object? CommandParameter
    {
        get => GetValue(CommandParameterProperty);
        set => SetValue(CommandParameterProperty, value);
    }
}
```

Register the two properties with `RegisterForCommand` when the app starts, in *MauiProgram.cs*:

```csharp
using CommunityToolkit.Maui.Markup;

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        DefaultBindableProperties.RegisterForCommand(
            (ProductCard.CommandProperty, ProductCard.CommandParameterProperty));

        return MauiApp.CreateBuilder()
            .UseMauiApp<App>()
            .UseMauiCommunityToolkitMarkup()
            .Build();
    }
}
```

Then `BindCommand` works as on a button:

```csharp
new ProductCard()
    .Stroke(Colors.Gray)
    .Content(new Label().Text("Blue teapot"))
    .Padding(16)
    .BindCommand(
        static (ProductViewModel vm) => vm.OpenCommand,
        parameterGetter: static (ProductViewModel vm) => vm.ProductId);
```

- Without `RegisterForCommand`, `BindCommand` throws an `ArgumentException`.
- A second call for the same control replaces the first one.
- Classes that derive from your control need no call of their own.
- To register several controls, separate the pairs with commas.

`RegisterForCommand` also works for controls of other libraries, and for .NET MAUI controls that `BindCommand` doesn't know. Name the control, because another type, such as a base class, can declare its command properties. After this call, `BindCommand` works on every `CarouselView`, and the command runs when another item is shown:

```csharp
DefaultBindableProperties.RegisterForCommand<CarouselView>(
    CarouselView.CurrentItemChangedCommandProperty,
    CarouselView.CurrentItemChangedCommandParameterProperty);
```

Without `RegisterForCommand`, you can bind the command property with `Bind`: `.Bind(ProductCard.CommandProperty, static (ProductViewModel vm) => vm.OpenCommand)`.

## Align the text in your control

C# Markup generates the methods for [text alignment](text-and-fonts.md#text-alignment), such as `TextCenter`, for each class of your app that implements `ITextAlignment`. It needs no attribute.

In this sample, `PriceTag` is such a class, and the page centers its text with `TextCenter`:

```csharp
class SalePage : ContentPage
{
    public SalePage()
    {
        Content = new PriceTag { Price = 19.95m }
            .Size(160, 80)
            .BackgroundColor(Colors.DarkGreen)
            .TextCenter();
    }
}

class PriceTag : ContentView, ITextAlignment
{
    readonly Label priceLabel;

    public PriceTag()
    {
        Content = new Label()
            .Font(size: 24, bold: true)
            .TextColor(Colors.White)
            .Assign(out priceLabel);
    }

    public decimal Price
    {
        get;
        set
        {
            field = value;
            priceLabel.Text = $"{value:C}";
        }
    }

    public TextAlignment HorizontalTextAlignment
    {
        get => priceLabel.HorizontalTextAlignment;
        set => priceLabel.HorizontalTextAlignment = value;
    }

    public TextAlignment VerticalTextAlignment
    {
        get => priceLabel.VerticalTextAlignment;
        set => priceLabel.VerticalTextAlignment = value;
    }
}
```

- Your class gets the methods for each alignment property that has a `set` that your app's code can use. `TextCenter` sets both properties, so it needs both.
- A class gets no methods when it's `private`, `protected` or `file`, or is inside such a class or a generic class.
- A generic control works too, and you don't pass type arguments. On a class that derives from it, the methods return the generic type. To get your class back, pass the type arguments. For a class `IntBox` that derives from `Box<int>`, write `.TextCenter<IntBox, int>()`.
- Call the methods on the control, as in `.TextCenter()`, not through the generated class. The name of that class can change.
- In a UI library, give each control that gets these methods its own class name, also `internal` ones. When you add a second control with the same class name, apps that were built against the older version throw a `TypeLoadException` until they're built again.

A class that derives from `Label`, `Entry`, `Editor`, `Picker`, `SearchBar` or `SearchHandler` has the methods already.

## Controls of other libraries

A control of another library has all methods of the .NET MAUI class that it derives from, as in the [table above](#methods-that-work-on-your-control). For example, a control that derives from `Entry` also has `Text`, `Placeholder` and `TextCenter`.

To get methods for the properties of the other library's control, opt it in with [`[GenerateMarkupExtensions]`](generate-markup-extensions.md#a-control-of-another-library). The [`AvatarView`](../views/AvatarView.md) of the .NET MAUI Community Toolkit derives from `Border`, so it also has the methods for every view and for a [Border](controls/border.md). It's in the `CommunityToolkit.Maui` NuGet package:

```csharp
using CommunityToolkit.Maui.Markup;
using CommunityToolkit.Maui.Views;

[assembly: GenerateMarkupExtensions(typeof(AvatarView))]
```

```csharp
using CommunityToolkit.Maui.Views;

new AvatarView()
    .Text("AS")
    .TextColor(Colors.White)
    .Size(48)
    .BackgroundColor(Colors.DarkGreen)
    .Center()
    .SemanticDescription("Ana Silva");
```

`AvatarView` has a `Text` and a `TextColor` of its own, and the attribute makes C# Markup's `Text` and `TextColor` methods set them. Without it, they throw a `NotSupportedException`.

## Bind without naming the property

The bindings on this page name the property, and we recommend that you do the same. Your control then doesn't need a default property. To register one anyway, see [Register a default property](default-bindings.md#register-a-default-property).

## API

You can find the source code for `RegisterForCommand` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/DefaultBindableProperties.cs). The [`GenerateMarkupExtensions` generator](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup.SourceGenerators/SourceGenerators/GenerateMarkupExtensionsGenerator.cs) makes the methods for your controls. The code that generates the text alignment methods is in [TextAlignmentExtensionsGenerator.cs](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup.SourceGenerators/SourceGenerators/TextAlignmentExtensionsGenerator.cs).

## See also

- [Generate methods for any control](generate-markup-extensions.md)
- [ContentView in C# Markup](controls/contentview.md)
- [Commands in C# Markup](commands.md)
- [Assign, Invoke and Behaviors in C# Markup](assign-and-invoke.md)
- [ContentView in .NET MAUI](/dotnet/maui/user-interface/controls/contentview)
