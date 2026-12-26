---
title: Your own and third-party controls in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Use C# Markup with your own .NET MAUI controls and controls of other libraries. Write your own extension methods, make BindCommand work, and add text alignment.
ms.date: 12/25/2026
---

# Your own and third-party controls in C# Markup

C# Markup also works with controls that you write yourself and with controls of other libraries. In the following page, `StarRating` is the app's own control. `Rating` is a method that the app adds for it, and `Center` is a C# Markup method that every view has:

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

static class StarRatingExtensions
{
    public static TStarRating Rating<TStarRating>(this TStarRating starRating, int rating)
        where TStarRating : StarRating
    {
        starRating.Rating = rating;
        return starRating;
    }
}
```

![Four filled stars and one empty star in dark orange](../images/markup/custom-controls-rating.png)

Inside the control, `source: this` binds the label to the property of the control. For how to write a control and its bindable properties, see [ContentView in .NET MAUI](/dotnet/maui/user-interface/controls/contentview) and [Bindable properties](/dotnet/maui/fundamentals/bindable-properties).

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

## Methods that work on your control

Your control has all methods of the .NET MAUI class that it derives from. They return your own type, so you can call your own methods after them.

| Your control derives from | Methods |
| ------------------------- | ------- |
| Any view | [Size, margin and position](size-and-position.md), [colors, visibility and transforms](appearance.md), [`Style`](styles.md), [`Behaviors`](assign-and-invoke.md#behaviors), [`Bind`](bindings.md), [`AppThemeBinding`](theming.md), [gestures](gestures.md), [accessibility](accessibility.md) |
| `ContentView`, `Border`, or a layout such as `Grid` | Also `Padding`, `Paddings` |
| `Label` | Also `Padding`, `Text`, `TextColor`, `FontSize`, `Bold`, `TextCenter` and the other methods for [text and fonts](text-and-fonts.md) |
| `Button` | Also `Padding`, `BindCommand`, and the methods for text and fonts, without the text alignment |
| `Entry`, `Editor`, `SearchBar` | Also `Placeholder`, and the methods for text and fonts |

Two things are different for your own class:

- **Styles:** A `Style<Label>` doesn't compile with `Style` on a class that derives from `Label`. Write a style for your own class, such as `Style<TitleLabel>`, or pass the .NET MAUI style in it: `.Style(LabelStyles.Title.MauiStyle)`. A style for every `Label` of the app changes your class only when the style has [`ApplyToDerivedTypes(true)`](styles.md#applytoderivedtypes).
- **Text, fonts and images:** `Text`, `TextColor`, `FontSize`, `Bold`, `Italic`, `Font`, `Placeholder` and `Source` set the properties of .NET MAUI's own classes. When your control doesn't derive from such a class but implements an interface such as `IText`, the methods compile but throw a `NotSupportedException`. Write your own method instead.

## Write your own extension method

`StarRatingExtensions` in the first sample shows the pattern of C# Markup:

- The method has the name of the property: `Rating`, not `SetRating`.
- The type parameter `TStarRating` keeps the type of the control. When a class derives from `StarRating`, the chain still knows its type.
- The method returns the control that it gets, so the chain goes on.

In the `where` line, use the most general class that has the property. A method for `InputView` works on `Entry`, `Editor` and `SearchBar`.

You can also write a method for a .NET MAUI control, for example for properties that you often set together:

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

## Bind the properties of your control

`Bind` works with every bindable property, also with your own:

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
        Content = new HorizontalStackLayout
        {
            Spacing = 12,
            Children =
            {
                new Button()
                    .Text("-")
                    .SemanticDescription("One less")
                    .Invoke(button => button.Clicked += (_, _) =>
                    {
                        if (Quantity > 1)
                        {
                            Quantity--;
                        }
                    }),

                new Label()
                    .CenterVertical()
                    .Bind(
                        Label.TextProperty,
                        static (QuantityView view) => view.Quantity,
                        source: this),

                new Button()
                    .Text("+")
                    .SemanticDescription("One more")
                    .Invoke(button => button.Clicked += (_, _) => Quantity++)
            }
        };
    }

    public int Quantity
    {
        get => (int)GetValue(QuantityProperty);
        set => SetValue(QuantityProperty, value);
    }
}
```

On the page, pass a second lambda to `Bind`. It writes the user's change to the view model:

```csharp
new QuantityView()
    .Bind(
        QuantityView.QuantityProperty,
        static (ProductViewModel vm) => vm.Quantity,
        static (ProductViewModel vm, int quantity) => vm.Quantity = quantity);
```

Without `BindingMode.TwoWay` in the property, the second lambda doesn't run. For a control that you can't change, add `mode: BindingMode.TwoWay` to `Bind`.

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
new ProductCard { Content = new Label().Text("Blue teapot"), Stroke = Colors.Gray }
    .Padding(16)
    .BindCommand(
        static (ProductViewModel vm) => vm.OpenCommand,
        parameterGetter: static (ProductViewModel vm) => vm.ProductId);
```

- Without `RegisterForCommand`, `BindCommand` throws an `ArgumentException`.
- Register each control only once. A second call for the same control also throws an `ArgumentException`.
- Classes that derive from your control need no call of their own.
- To register several controls, separate the pairs with commas.

`RegisterForCommand` also works for controls of other libraries, and for .NET MAUI controls that `BindCommand` doesn't know. For a `SearchBar`, register `(SearchBar.SearchCommandProperty, SearchBar.SearchCommandParameterProperty)`.

Without `RegisterForCommand`, you can bind the command property with `Bind`: `.Bind(ProductCard.CommandProperty, static (ProductViewModel vm) => vm.OpenCommand)`.

## Align the text in your control

C# Markup generates the methods for [text alignment](text-and-fonts.md#text-alignment), such as `TextCenter`, for each class of your app that implements `ITextAlignment`. Put the class in a namespace, such as `namespace ShoppingApp;` at the top of the file. Without a namespace, your app doesn't compile.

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

The generated code also needs these things from your class. Otherwise your app doesn't compile:

- `HorizontalTextAlignment` and `VerticalTextAlignment` are normal properties of the class, with a `public` or `internal` `set`.
- The class isn't `sealed`, and it isn't inside another class.

A class that derives from `Label`, `Entry`, `Editor`, `Picker` or `SearchBar` has the methods already.

## Controls of other libraries

A control of another library has all methods of the .NET MAUI class that it derives from, as in the [table above](#methods-that-work-on-your-control). For example, a control that derives from `Entry` also has `Text`, `Placeholder` and `TextCenter`.

The [`AvatarView`](../views/AvatarView.md) of the .NET MAUI Community Toolkit derives from `Border`, so it has the methods for every view and `Padding`. It's in the `CommunityToolkit.Maui` NuGet package and needs `using CommunityToolkit.Maui.Views;` at the top of the file:

```csharp
new AvatarView { TextColor = Colors.White }
    .Size(48)
    .BackgroundColor(Colors.DarkGreen)
    .Center()
    .SemanticDescription("Ana Silva")
    .Bind(AvatarView.TextProperty, static (ProfileViewModel vm) => vm.Initials);
```

Set the control's own properties in the braces, or with `Bind`. `AvatarView` has a `Text` and a `TextColor` of its own, so the sample sets `TextColor` in the braces and `Text` with `Bind`. The methods `Text`, `TextColor`, `Bold` and `Source` compile on an `AvatarView` but throw an exception, because they set the properties of .NET MAUI's own classes.

To write less, add [your own extension methods](#write-your-own-extension-method) for the control.

## Bind without naming the property

`DefaultBindableProperties.Register` sets the default property of a control. Only older code uses it, in `Bind` calls that don't name the property of the control. The bindings on this page name it, so they don't need `Register`. For more, see [Default property](bindings.md#default-property).

## API

You can find the source code for `RegisterForCommand` and `Register` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/DefaultBindableProperties.cs). The code that generates the text alignment methods is in [TextAlignmentExtensionsGenerator.cs](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup.SourceGenerators/SourceGenerators/TextAlignmentExtensionsGenerator.cs).

## See also

- [ContentView in C# Markup](controls/contentview.md)
- [Commands in C# Markup](commands.md)
- [Assign, Invoke and Behaviors in C# Markup](assign-and-invoke.md)
- [ContentView in .NET MAUI](/dotnet/maui/user-interface/controls/contentview)
