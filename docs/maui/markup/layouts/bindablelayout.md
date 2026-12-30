---
title: BindableLayout in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Create the views of any .NET MAUI layout from a list with BindableLayout in C# Markup, with an item template, a template selector and an empty view.
ms.date: 12/25/2026
---

# BindableLayout in C# Markup

The following page creates one row for each item of a shopping list, and shows a text when the list is empty:

```csharp
using System.Collections.ObjectModel;
using CommunityToolkit.Maui.Markup;

class ShoppingPage : ContentPage
{
    public ShoppingPage(ShoppingViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new ScrollView
        {
            Content = new VerticalStackLayout { Spacing = 12 }
                .EmptyView("Your list is empty")
                .ItemTemplate(() => new Label()
                    .FontSize(18)
                    .Bind(Label.TextProperty, static (Product product) => product.Name))
                .Bind(BindableLayout.ItemsSourceProperty,
                    static (ShoppingViewModel vm) => vm.Products)
                .Padding(24)
        };
    }
}

record Product(string Name);

class ShoppingViewModel
{
    public ObservableCollection<Product> Products { get; } =
        [new("Coffee"), new("Oat milk"), new("Bananas"), new("Bread")];
}
```

![A list with the four items Coffee, Oat milk, Bananas and Bread](../../images/markup/bindablelayout-list.png)

[`BindableLayout`](xref:Microsoft.Maui.Controls.BindableLayout) isn't a view. It adds properties to a layout, and these methods set them. Each method returns the layout, so you can chain them.

A bindable layout creates a view for every item at once, so use it for short lists. It doesn't scroll by itself: put it in a [`ScrollView`](../controls/scrollview.md), as in the sample. For long lists, use a [`CollectionView`](../controls/collectionview.md).

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Layouts with a bindable layout

The methods work on every layout: `AbsoluteLayout`, `FlexLayout`, `Grid`, `HorizontalStackLayout`, `StackLayout`, `VerticalStackLayout` and your own classes that derive from `Layout`. In an `AbsoluteLayout` or a `Grid`, your item template must also give each view its position.

The layout's views are the items. When you set an item source or a template, the layout removes the views that you added yourself.

## ItemsSource

`ItemsSource` sets the list:

```csharp
new HorizontalStackLayout { Spacing = 8 }
    .ItemsSource(new[] { "Small", "Medium", "Large" });
```

Without an item template, the layout shows each item in a `Label`. With an `ObservableCollection`, the layout adds and removes views when the collection changes.

## ItemTemplate

`ItemTemplate` creates the view of one item. The view's binding context is the item:

```csharp
new VerticalStackLayout()
    .ItemTemplate(new DataTemplate(() => new Label()
        .Bind(Label.TextProperty, static (Product product) => product.Name)));
```

You can pass the lambda without `new DataTemplate`:

```csharp
new VerticalStackLayout()
    .ItemTemplate(() => new Label()
        .Bind(Label.TextProperty, static (Product product) => product.Name));
```

The lambda must return a view. A binding in it must name a public property of the item: a lambda that returns the item itself throws an `InvalidOperationException`.

To show the item itself, such as a `string`, use `BindingBase.Create`:

```csharp
new HorizontalStackLayout { Spacing = 8 }
    .ItemsSource(new[] { "Small", "Medium", "Large" })
    .ItemTemplate(() => new Label()
        .Bold()
        .Bind(Label.TextProperty, BindingBase.Create(static (string size) => size)));
```

## ItemTemplateSelector

`ItemTemplateSelector` chooses a template for each item. Don't also set `ItemTemplate`, because it wins over the selector:

```csharp
new VerticalStackLayout()
    .ItemTemplateSelector(new ProductTemplateSelector());
```

The selector returns the template to use for an item:

```csharp
class ProductTemplateSelector : DataTemplateSelector
{
    readonly DataTemplate offer = new(() => new Label()
        .Bold()
        .Bind(Label.TextProperty, static (Product product) => product.Name));

    readonly DataTemplate regular = new(() => new Label()
        .Bind(Label.TextProperty, static (Product product) => product.Name));

    protected override DataTemplate OnSelectTemplate(object item, BindableObject container) =>
        item is Product product && product.Name is "Coffee" ? offer : regular;
}
```

## EmptyView

`EmptyView` sets what the layout shows when the list is `null` or empty. It takes a `string` or a view:

```csharp
new VerticalStackLayout()
    .EmptyView(new Label().Text("Nothing to buy").CenterHorizontal());
```

## EmptyViewTemplate

`EmptyViewTemplate` creates the empty view from a template. It takes a `DataTemplate` or a lambda, and wins over `EmptyView`:

```csharp
new VerticalStackLayout()
    .EmptyViewTemplate(() => new Label().Text("Nothing to buy"));
```

## Bindings

`Bind` connects the list to a property of the view model. Bind `BindableLayout.ItemsSourceProperty` on the layout:

```csharp
new VerticalStackLayout()
    .ItemTemplate(() => new Label()
        .Bind(Label.TextProperty, static (Product product) => product.Name))
    .Bind(BindableLayout.ItemsSourceProperty, static (OrderViewModel vm) => vm.Items);
```

In this sample and the next ones, `OrderViewModel` stands for your own view model. It must be the layout's binding context: set it as the `BindingContext` of the page, as in the first sample.

For more, see [Bindings](../bindings.md).

## Commands

In the item template, the binding context is the item. To run a command of the page's view model, pass the view model as `source`:

```csharp
class OrderPage : ContentPage
{
    public OrderPage(OrderViewModel viewModel)
    {
        Content = new VerticalStackLayout()
            .ItemsSource(viewModel.Items)
            .ItemTemplate(() => new Button()
                .BindCommand(
                    static (OrderViewModel vm) => vm.RemoveCommand,
                    source: viewModel,
                    parameterGetter: static (Product product) => product.Name)
                .Bind(Button.TextProperty, static (Product product) => product.Name));
    }
}
```

`parameterGetter` must name a public property of the item. To pass the item, see [Pass the whole item](../commands.md#pass-the-whole-item). For more, see [Commands](../commands.md).

## Light and dark theme

Set theme colors on the views of the item template:

```csharp
new VerticalStackLayout()
    .ItemTemplate(() => new Label()
        .AppThemeBinding(Label.TextColorProperty, Colors.Black, Colors.White)
        .AppThemeBinding(Label.BackgroundColorProperty, Colors.WhiteSmoke, Colors.Black)
        .Bind(Label.TextProperty, static (Product product) => product.Name));
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<T>` gives every item the same look:

```csharp
static class ProductStyles
{
    public static Style<Label> Row { get; } = new(
        (Label.FontSizeProperty, 18.0),
        (Label.PaddingProperty, new Thickness(12)));
}
```

```csharp
new VerticalStackLayout()
    .ItemTemplate(() => new Label()
        .Style(ProductStyles.Row)
        .Bind(Label.TextProperty, static (Product product) => product.Name));
```

For more, see [Styles](../styles.md).

## Properties

A layout gets these attached properties from `BindableLayout`:

| Attached property | Type | In C# Markup |
| ----------------- | ---- | ------------ |
| `BindableLayout.EmptyView` | `object` | `EmptyView("Your list is empty")` |
| `BindableLayout.EmptyViewTemplate` | `DataTemplate` | `EmptyViewTemplate(...)` |
| `BindableLayout.ItemsSource` | `IEnumerable` | `ItemsSource(...)` |
| `BindableLayout.ItemTemplate` | `DataTemplate` | `ItemTemplate(...)` |
| `BindableLayout.ItemTemplateSelector` | `DataTemplateSelector` | `ItemTemplateSelector(...)` |

## Examples

You can find C# Markup pages in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/tree/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages).

## API

You can find the source code for the `BindableLayout` methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/BindableLayoutExtensions.cs).

## See also

- [BindableLayout in .NET MAUI](/dotnet/maui/user-interface/layouts/bindablelayout)
- [CollectionView in C# Markup](../controls/collectionview.md)
