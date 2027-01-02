---
title: Relative bindings in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Bind to the view model of a parent page, a parent, the control itself or the templated parent with Relative in C# Markup, such as a command button inside an item template.
ms.date: 01/02/2027
---

# Relative bindings in C# Markup

With a relative source, a binding reads from a parent of the control, or from the control itself. The most common case is a button in a list row that runs a command of the page's view model. In the following page, the row is a class of its own, so it has no reference to that view model:

```csharp
using System.Collections.ObjectModel;
using CommunityToolkit.Maui.Markup;

class CartPage : ContentPage
{
    public CartPage(CartViewModel viewModel)
    {
        BindingContext = viewModel;
        Title = "Cart";

        Content = new CollectionView()
            .ItemTemplate(() => new ProductRow())
            .Bind(ItemsView.ItemsSourceProperty, static (CartViewModel vm) => vm.Products);
    }
}

class ProductRow : HorizontalStackLayout
{
    public ProductRow()
    {
        this.Spacing(12)
            .Padding(16, 8)
            .Children(
                new Label()
                    .CenterVertical()
                    .Bind(Label.TextProperty, static (Product product) => product.Name),

                new Button()
                    .Text("Remove")
                    .BindCommand(
                        static (CartViewModel vm) => vm.RemoveCommand,
                        source: Relative.AncestorBindingContext<CartViewModel>(),
                        parameterGetter: static (Product product) => product));
    }
}

record Product(string Name);

class CartViewModel
{
    public ObservableCollection<Product> Products { get; } =
        [new("Blue teapot"), new("Linen napkins")];

    public Command<Product> RemoveCommand =>
        field ??= new(product => Products.Remove(product));
}
```

`Relative.AncestorBindingContext<CartViewModel>()` finds the nearest parent of the button whose binding context is a `CartViewModel`, which here is the view model of the page.

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

## Choose a source

| The lambda reads | `source` |
| ---------------- | -------- |
| The view model of the page or of another parent | [`Relative.AncestorBindingContext<MyViewModel>()`](#the-view-model-of-a-parent) |
| A parent itself, such as the page | [`Relative.Ancestor<ContentPage>()`](#a-parent) |
| The control that you bind | [`Relative.Self`](#the-control-itself) |
| The control that uses the `ControlTemplate` | [`Relative.TemplatedParent`](#the-templated-parent) |
| Another control, such as a slider next to it | [The control in a variable](bindings.md#bind-to-another-object) |

Every typed `Bind`, `BindTwoWay`, `BindCommand`, `BindTapGesture` and `BindSwipeGesture` takes these as `source`. `BindCommand` and the gesture methods also take them as `parameterSource`. Always write the type of the lambda's parameter. It's the type of what the source finds, such as `static (ContentPage page) => page.Title`.

When your code holds the object, you can pass it instead, as in `source: viewModel`. That's the simplest way. Use a relative source when your code doesn't hold it, as in a row class, or when the page can get another view model.

## The view model of a parent

The sample at the top shows this case. Write the type of the view model, not of the page: `Relative.AncestorBindingContext<CartPage>()` finds nothing. In XAML, the same source is `{RelativeSource AncestorType={x:Type local:CartViewModel}}`.

## A parent

`Relative.Ancestor<T>()` finds the nearest parent that is a `T`, such as the page, a `Grid` or your own row class. This label shows the title of its page:

```csharp
new Label()
    .Bind(
        Label.TextProperty,
        static (ContentPage page) => page.Title,
        source: Relative.Ancestor<ContentPage>());
```

In XAML, the same source is `{RelativeSource AncestorType={x:Type ContentPage}}`.

## The control itself

`Relative.Self` reads another property of the control that you bind. This image stays square, because its height follows its width:

```csharp
new Image()
    .Source("photo.png")
    .Bind(
        VisualElement.HeightRequestProperty,
        static (Image image) => image.Width,
        source: Relative.Self);
```

In XAML, the same source is `{RelativeSource Self}`.

This search bar passes its own text to the command:

```csharp
new SearchBar()
    .BindCommand(
        static (CatalogViewModel vm) => vm.SearchCommand,
        parameterGetter: static (SearchBar searchBar) => searchBar.Text,
        parameterSource: Relative.Self);
```

The methods of C# Markup take `Relative.Self` on every bindable object, including a [`SearchHandler`](controls/searchhandler.md) and a behavior. The `SetBinding` method of .NET MAUI throws an `InvalidOperationException` there.

In `BindTapGesture` and `BindSwipeGesture`, the bound object is the gesture recognizer. To read the view that has the gesture, use [`Relative.Ancestor`](gestures.md#read-from-another-object).

## The templated parent

In a [`ControlTemplate`](data-templates.md#control-templates), `Relative.TemplatedParent` is the control that uses the template. In the following sample, `CardView` stands for your control with a `Title` property:

```csharp
new Label()
    .Bind(
        Label.TextProperty,
        static (CardView card) => card.Title,
        source: Relative.TemplatedParent);
```

In XAML, this is `{TemplateBinding Title}`.

## A parent further up

Pass `level` to skip parents: `level: 2` takes the second one that fits. `Relative.Ancestor` counts parents of the type. `Relative.AncestorBindingContext` counts different binding contexts, so parents that share one count once.

In the following view, the binding context is a `Comment`, and each row shows one of its replies. Level 1 is the reply, and level 2 is the comment:

```csharp
new VerticalStackLayout()
    .ItemTemplate(() => new HorizontalStackLayout()
        .Spacing(8)
        .Children(
            new Label()
                .Bind(Label.TextProperty, static (Comment reply) => reply.Author),

            new Label()
                .Bind(
                    Label.TextProperty,
                    static (Comment comment) => comment.Author,
                    stringFormat: "replying to {0}",
                    source: Relative.AncestorBindingContext<Comment>(level: 2))))
    .Bind(BindableLayout.ItemsSourceProperty, static (Comment comment) => comment.Replies);
```

## Read and write

`BindTwoWay`, and `Bind` with a second lambda, also write to what the source finds. In the following page, the binding context of the page is an `OrderViewModel`, and the binding context of the layout is the order's address. The switch reads and writes a property of the order through a relative source:

```csharp
new ContentPage()
    .Content(new VerticalStackLayout()
        .Children(
            new Entry()
                .Placeholder("City")
                .BindTwoWay(Entry.TextProperty, static (Address address) => address.City),

            new Label().Text("Save this address"),

            new Switch()
                .BindTwoWay(
                    Switch.IsToggledProperty,
                    static (OrderViewModel vm) => vm.SaveAddress,
                    source: Relative.AncestorBindingContext<OrderViewModel>()))
        .Bind(
            BindableObject.BindingContextProperty,
            static (OrderViewModel vm) => vm.ShippingAddress));
```

When the source is a parent, set a starting value on the view model, not on the control. A value that your code sets on the control before it finds that parent doesn't reach the view model.

A list row can take the limit of a `Slider`, `Stepper` or `DatePicker`, or the list of a `Picker`, from the page through a relative source, and the value from its item. Without the limit or list, these controls can reset their value. C# Markup doesn't write that value to the item while the row is off the page, such as when the list recycles it. The control shows the item's value again when the row is back.

On a form page, the `BindingContext` of a layout can be, for example, the selected item. A `Slider`, `Stepper` or `DatePicker` in that layout can take its limit from the page in the same way. An item value within that limit stays as it is, also when you select another item. While the limit can't be read, such as the `Max()` of a list that is still empty, the item keeps its value and the user's edits. If `convert` calculates the limit, return `double?` from it, because with `double` the limit is 0 until it can be read. A `fallbackValue` that you pass counts as the limit in that time. Your own control with a limit can change the item's value before the limit arrives, so pass the page's view model as `source` for its limit.

When you give an open form page another view model, the controls read the new item while they still have the old limit. A value outside the old limit then changes, also in the item: with an old maximum of 50, 150 becomes 50, even if the new maximum is 200. To keep the value, give the page the new view model while its selected item is `null`, and then set the selected item.

If both limits of a `DatePicker` on a form page need `convert`, return `DateTime?` from it, such as `convert: static DateTime? (DateOnly day) => day.ToDateTime(TimeOnly.MinValue)`, or pass a `fallbackValue`. If it returns `DateTime`, the item's date can change to the earliest date that the page allows.

A [`BindableLayout`](layouts/bindablelayout.md) reuses its rows when you replace the view model above it, such as the selected order of a detail page. If the rows take a limit or a list from that view model, a new item's value that is outside the old limit or list changes. To keep it, set the selected order to `null` first, which removes the rows, and then set the new order.

Currently, a `Picker` also clears the choice while its list is empty ([dotnet/maui#42472](https://github.com/dotnet/maui/issues/42472)), so leave the list `null` until it's loaded.

Currently, a `Slider`, a `Stepper` or the selection of a `CollectionView` that is bound two-way through `Relative.AncestorBindingContext` can stop following the view model ([dotnet/maui#42458](https://github.com/dotnet/maui/issues/42458)). It happens after the user's first edit, and when a `Maximum` or `Minimum` changes the value. A `Slider` that takes both `Maximum` and `Value` this way can show 0 from the start. It also happens to other controls, such as an `Entry`, when your code sets the bound property.

Instead, pass the view model as `source`, or read it through the page with `static (ContentPage page) => ((PlayerViewModel)page.BindingContext).Volume` and `source: Relative.Ancestor<ContentPage>()`. If you bind `Maximum` or `Minimum` too, bind it before the value. Otherwise the control can change the value to fit its default limit and write that to the view model.

## What goes wrong

These throw an exception:

| Mistake | Exception |
| ------- | --------- |
| `Relative.Self`, but the lambda takes another type than the control | `ArgumentException` |
| The lambda takes a type that isn't `T` or a base type of `T`, such as `ContentPage` with `Relative.Ancestor<Page>()` | `ArgumentException` |
| A source other than `Relative.Self` on an object that isn't an `Element`, such as a `SearchHandler` | `ArgumentException` |
| A `level` less than 1 | `ArgumentOutOfRangeException` |

These don't compile:

| Code | Error and fix |
| ---- | ------------- |
| `source: new()` or `parameterSource: new()` | CS0619. Write the type: `source: new MyViewModel()`. |
| `source: new("Ana")`, with arguments | CS1503 or CS1729. Write the type. |
| A lambda without a parameter type, such as `static page => page.Title`, with a relative source | CS1061 or CS0411. Write the type. |

These show no error. The control gets the `fallbackValue`, or the default value of the property:

| Cause | Fix |
| ----- | --- |
| No parent fits yet | None needed. The control shows the value when a parent fits. |
| `Relative.AncestorBindingContext<T>()` where `T` is a page or a view | Use `Relative.Ancestor<T>()` |
| The lambda takes another type than the templated parent | Write the type of the control that uses the template |

## Examples

[StoryDataTemplate.cs](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Views/News/StoryDataTemplate.cs) in the sample app hides a story from its row with `Relative.AncestorBindingContext<NewsViewModel>()`.

## API

You can find the source code for `Relative` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/Relative.cs).

## See also

- [Relative bindings in .NET MAUI](/dotnet/maui/fundamentals/data-binding/relative-bindings)
- [Bindings](bindings.md)
- [Commands](commands.md)
- [Data templates](data-templates.md)
- [Gestures](gestures.md)
