---
title: Data templates in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Create .NET MAUI data templates and control templates in C# Markup. Show list items with a lambda, choose a template for each item, and bind inside a template.
ms.date: 01/01/2027
---

# Data templates in C# Markup

A data template creates the view for each item of a list. In C# Markup, you pass a lambda that returns the view. In the following page, each row of a shopping cart shows the product of that row, and its button runs a command of the page's view model:

```csharp
using System.Collections.ObjectModel;
using CommunityToolkit.Maui.Markup;
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

class CartPage : ContentPage
{
    public CartPage(CartViewModel viewModel)
    {
        BindingContext = viewModel;
        Title = "Cart";

        Content = new CollectionView()
            .Margin(16)
            .VerticalList(itemSpacing: 8)
            .ItemsSource(viewModel.Products)
            .ItemTemplate(() => new Grid()
                .ColumnDefinitions(Star, Auto)
                .Children(
                    new Label()
                        .Row(0).Column(0)
                        .CenterVertical()
                        .Bind(Label.TextProperty, static (Product product) => product.Name),

                    new Button()
                        .Text("Remove")
                        .Row(0).Column(1)
                        .BindCommand(
                            static (CartViewModel vm) => vm.RemoveCommand,
                            source: viewModel,
                            parameterGetter: static (Product product) => product)));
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

The template methods return the control, so you can chain them. .NET MAUI runs the lambda each time it needs a new view, so return a new object each time.

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

## Template from a lambda

`ItemTemplate(() => ...)` creates a [`DataTemplate`](xref:Microsoft.Maui.Controls.DataTemplate) from the lambda. When you have a template already, such as one in a field, pass the template:

```csharp
DataTemplate rowTemplate = new(() => new Label()
    .Bind(Label.TextProperty, static (Product product) => product.Name));

new CollectionView().ItemTemplate(rowTemplate);
```

`null` removes the template, for example `.ItemTemplate(null)`. On a [`TabbedPage`](pages/tabbedpage.md#tabs-from-a-list), `null` is the build error [`MCTM018`](diagnostics.md#mctm018). A variable of type `Func<object>` that is `null` throws an `ArgumentNullException`.

| Method | Controls | Binding context of what it creates |
| ------ | -------- | ---------------------------------- |
| `ItemTemplate` | [CollectionView](controls/collectionview.md), [CarouselView](controls/carouselview.md), [layouts](layouts/bindablelayout.md), [TabbedPage](pages/tabbedpage.md#tabs-from-a-list), [SearchHandler](controls/searchhandler.md#search-results) | The item |
| `EmptyViewTemplate` | `CollectionView`, `CarouselView` | The `EmptyView` |
| `EmptyViewTemplate` | Layouts | The binding context of the layout |
| `HeaderTemplate`, `FooterTemplate` | `CollectionView` | The `Header` or the `Footer` |
| `GroupHeaderTemplate`, `GroupFooterTemplate` | `CollectionView` | The group |
| `IndicatorTemplate` | [IndicatorView](controls/indicatorview.md) | The item of the indicator |
| `ControlTemplate` | [ContentPage](pages/contentpage.md), [ContentView](controls/contentview.md) and other templated views, such as `RadioButton` | See [Control templates](#control-templates) |
| `ContentTemplate` | `ShellContent`, see [Shell](pages/shell.md#tabs) | The binding context of the `ShellContent` |
| `FlyoutHeaderTemplate`, `FlyoutFooterTemplate`, `FlyoutContentTemplate` | [Shell](pages/shell.md#flyout-menu) | The binding context of the `Shell` |
| `ItemTemplate`, `MenuItemTemplate`, `ShellItemTemplate`, `ShellMenuItemTemplate` | [Shell](pages/shell.md#look-of-the-rows) and its items | The Shell item, or the `MenuItem` of `ShellContent.MenuItems` |

For example, a header template reads from the object that you pass to `Header`:

```csharp
new CollectionView()
    .Header(new ListTitle("Today's orders"))
    .HeaderTemplate(() => new Label()
        .FontSize(20)
        .Bind(Label.TextProperty, static (ListTitle title) => title.Text));
```

`Header`, `Footer` and `EmptyView` take what the list shows, such as a text or a view. A lambda or a template for one of them is the build error [`MCTM014`](diagnostics.md#mctm014). Use `HeaderTemplate`, `FooterTemplate` or `EmptyViewTemplate` for those.

A template for a list, a layout or the flyout of a `Shell` creates a view, such as a `Label` or a `Grid`. A page or a `ViewCell` is the build error `MCTM014`. A template of a `TabbedPage` and `ShellContent.ContentTemplate` create a page, such as a `ContentPage`, and anything else is the same error.

Controls that you [opt in](generate-markup-extensions.md) get a lambda method for each of their template properties too.

## Template for a type

`DataTemplate<T>` creates a new `T` each time, so you don't write a lambda. Here, `StoryCard` is your own view:

```csharp
new CollectionView().ItemTemplate(new DataTemplate<StoryCard>());
```

`T` needs a public constructor without parameters. Without one, .NET MAUI throws a `MissingMethodException` when it creates the view. Use a lambda then.

For a `ShellContent`, `ContentTemplate<TPage>()` creates the page without a `DataTemplate`. There, the constructor of the page can have parameters, which come from the services of your app:

```csharp
new ShellContent().ContentTemplate<StoriesPage>();
```

## Set values on a template

`Set` gives a value, and `Bind` gives a binding, to each view or page that the template creates. Both return the same template, so the calls chain. Here, `PersonRow` is your own view with a `Name` property:

```csharp
new CollectionView()
    .ItemTemplate(new DataTemplate<PersonRow>()
        .Set(VisualElement.HeightRequestProperty, 40d)
        .Bind(PersonRow.NameProperty, BindingBase.Create(static (Person person) => person.Name)));
```

- Use a property of the view that the template creates, not of a view inside it. `Label.TextProperty` on a row that is a `Grid` can throw an `InvalidCastException`.
- .NET MAUI applies them after it creates the view, so they replace a value that the constructor or lambda set.
- Give `Set` a value of the property's type, such as `40d` for a `double`. .NET MAUI can ignore a value that it can't convert, without an exception.
- On one property, the later of `Set` and `Bind` wins.
- .NET MAUI ignores both on a template selector. Call them on the templates that the selector returns.

Inside a lambda, you don't need them. Chain the usual methods, such as `.Height(40)` and `.Bind(...)`.

## Choose a template for each item

A list can use different views for different items, such as your own messages and the messages of others. The list chooses a template when it creates or reuses a row, not when a property of the item changes. For a value that changes, bind inside one template.

| You want | Use |
| -------- | --- |
| To choose between templates that you keep, with one lambda | [`ItemTemplateSelector`](#itemtemplateselector-with-a-lambda) |
| To choose by the type of the item or by a condition | [`TemplateSelector<TItem>`](#templateselector) |
| To choose with one function that also gets the list | [`FuncDataTemplateSelector<TItem>`](#funcdatatemplateselector) |
| Your own selector class | `.ItemTemplate(selector)` |

### ItemTemplateSelector with a lambda

On a `CollectionView` or `CarouselView`, pass a lambda that returns a template. Keep the templates in fields and return the same ones each time:

```csharp
class ChatPage : ContentPage
{
    static readonly DataTemplate systemTemplate = new(() => new Label()
        .TextCenterHorizontal()
        .Bind(Label.TextProperty, static (ChatMessage message) => message.Text));

    static readonly DataTemplate userTemplate = new(() => new Label()
        .Bind(Label.TextProperty, static (ChatMessage message) => message.Text));

    public ChatPage(ChatViewModel viewModel)
    {
        Content = new CollectionView()
            .ItemsSource(viewModel.Messages)
            .ItemTemplateSelector(
                (ChatMessage message) => message.IsSystem ? systemTemplate : userTemplate);
    }
}
```

- Write the type of the parameter, as in `(ChatMessage message) => ...`. Without it, the call doesn't compile.
- A method name alone doesn't compile either. Call the method in the lambda: `(ChatMessage message) => ChooseTemplate(message)`.
- A lambda that creates a new `DataTemplate` each time keeps the list from reusing its rows. The build warns with [`MCTM016`](diagnostics.md#mctm016).
- When the list shows an item that isn't a `ChatMessage` or is `null`, the selector throws an `InvalidOperationException`. For a list with `null` items, write your own selector class.
- Layouts have no such method. Their `ItemTemplateSelector` takes a selector object, such as a `TemplateSelector<TItem>`.

### TemplateSelector

`TemplateSelector<TItem>` keeps one template for each case. Each `Case`, `When` and `Default` takes a lambda or a `DataTemplate`. Here, `UserMessage` derives from `ChatMessage`, and the bubbles are your own views:

```csharp
new CollectionView()
    .ItemTemplate(new TemplateSelector<ChatMessage>()
        .Case<UserMessage>(() => new UserBubble())
        .When(static message => message.IsSystem, () => new SystemBubble())
        .Default(() => new AssistantBubble()));
```

- The cases are tried in the order that you add them. The first match wins.
- `Default` is used last, wherever it is in the chain. It also gets items that aren't a `ChatMessage`. A second `Default` replaces the first.
- When no case matches and there is no `Default`, the selector throws an `InvalidOperationException`.
- An item that is `null` gets the template of `Default`.
- Add all cases before you give the selector to a list.

On a layout, pass the selector to `ItemTemplateSelector`. `ItemTemplate` of a layout throws a `NotSupportedException` for a selector, and the build reports it as error [`MCTM014`](diagnostics.md#mctm014):

```csharp
new VerticalStackLayout()
    .ItemTemplateSelector(new TemplateSelector<ChatMessage>()
        .When(static message => message.IsSystem, () => new SystemBubble())
        .Default(() => new UserBubble()));
```

### FuncDataTemplateSelector

`FuncDataTemplateSelector<TItem>` is a selector that runs a function. The function gets the item, and can also get the control that shows it:

```csharp
class InboxPage : ContentPage
{
    static readonly DataTemplate checkableTemplate = new(() => new Label()
        .Bind(
            Label.TextProperty,
            static (ChatMessage message) => message.Text,
            stringFormat: "☐ {0}"));

    static readonly DataTemplate plainTemplate = new(() => new Label()
        .Bind(Label.TextProperty, static (ChatMessage message) => message.Text));

    public InboxPage()
    {
        Content = new CollectionView()
            .ItemTemplate(new FuncDataTemplateSelector<ChatMessage>(
                static (message, list) =>
                    list is CollectionView { SelectionMode: SelectionMode.Multiple }
                        ? checkableTemplate
                        : plainTemplate));
    }
}
```

With one parameter, the call is `new FuncDataTemplateSelector<ChatMessage>(static message => ...)`. An item that isn't a `ChatMessage` or is `null` throws an `InvalidOperationException`.

## Bindings in a template

Inside a template for an item, a binding reads from that item. So the getter takes the type of the item, such as `static (Product product) => product.Name`. The [table](#template-from-a-lambda) lists the binding context of the other templates.

When the build can tell the type of the binding context and your lambda takes another type, it reports error [`MCTM001`](diagnostics.md#mctm001).

### Reach the page's view model from a row

A binding in a row reads from the item. To read from the view model of the page, pass it as `source`. It works with `Bind` and with `BindCommand`:

```csharp
class OrdersPage : ContentPage
{
    public OrdersPage(OrdersViewModel viewModel)
    {
        Content = new CollectionView()
            .ItemsSource(viewModel.Orders)
            .ItemTemplate(() => new VerticalStackLayout()
                .Children(
                    new Label().Bind(Label.TextProperty, static (Order order) => order.Number),
                    new Label().Bind(
                        Label.TextProperty,
                        static (OrdersViewModel vm) => vm.CustomerName,
                        source: viewModel),
                    new Button()
                        .Text("Cancel order")
                        .BindCommand(
                            static (OrdersViewModel vm) => vm.CancelCommand,
                            source: viewModel,
                            parameterGetter: static (Order order) => order.Number)));
    }
}
```

`parameterGetter` reads from the item of the row. For more, see [Run a command from a list](commands.md#run-a-command-from-a-list).

When the code of a row doesn't hold the view model, such as in a row class of its own, pass `source: Relative.AncestorBindingContext<OrdersViewModel>()` instead. For more, see [Relative bindings](relative-bindings.md).

## Control templates

A control template draws a control, and a `ContentPresenter` marks where the content goes. `ControlTemplate` takes a lambda or a `ControlTemplate`. It's on `ContentPage`, on `ContentView`, and on the other templated views, such as `RadioButton`:

```csharp
new ContentView()
    .ControlTemplate(() => new Border()
        .Padding(16)
        .Content(new ContentPresenter()))
    .Content(new Label().Text("Order 1042"));
```

`.ControlTemplate(null)` removes the template.

What a binding in the template reads depends on the control:

| Control | Binding context of what the template creates |
| ------- | -------------------------------------------- |
| `ContentView`, and classes that derive from it | The binding context of the view |
| `RadioButton`, `TitleBar`, `ContentPage` | None |

To bind to a property of the control itself, use [`Relative.TemplatedParent`](relative-bindings.md#the-templated-parent). In the following view, `Title` is a bindable property of the view:

```csharp
class CardView : ContentView
{
    public static readonly BindableProperty TitleProperty =
        BindableProperty.Create(nameof(Title), typeof(string), typeof(CardView));

    public CardView()
    {
        this.ControlTemplate(() => new VerticalStackLayout()
            .Spacing(8)
            .Children(
                new Label()
                    .Bold()
                    .Bind(
                        Label.TextProperty,
                        static (CardView card) => card.Title,
                        source: Relative.TemplatedParent),
                new ContentPresenter()));
    }

    public string? Title
    {
        get => (string?)GetValue(TitleProperty);
        set => SetValue(TitleProperty, value);
    }
}
```

In a class that derives from one of these controls, write `this.ControlTemplate(...)`. Without `this`, the name means the property. For more about control templates, see [Control templates in .NET MAUI](/dotnet/maui/fundamentals/controltemplate).

## Examples

You can find the templates in action in the [chat page](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/Lists/ChatPage.cs) and the [story feed page](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/Lists/StoryFeedPage.cs) of the sample app.

## API

You can find the source code over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup): [`DataTemplate<T>`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/DataTemplate%7BT%7D.cs), [`Set` and `Bind`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/DataTemplateExtensions.cs), [`TemplateSelector<TItem>`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/TemplateSelector.cs), [`FuncDataTemplateSelector<TItem>`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/FuncDataTemplateSelector.cs) and [`ItemTemplateSelector`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/ItemsViewExtensions.cs).

## See also

- [Data templates in .NET MAUI](/dotnet/maui/fundamentals/datatemplate)
- [CollectionView](controls/collectionview.md)
- [BindableLayout](layouts/bindablelayout.md)
- [Bindings](bindings.md)
