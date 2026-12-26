---
title: Bindings in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Bind any property of a .NET MAUI control to your view model with Bind in C# Markup. Covers one-way and two-way bindings, conversion, fallback values and multiple bindings.
ms.date: 12/25/2026
---

# Bindings in C# Markup

`Bind` connects a property of a control to a property of your view model. In the following page, the greeting changes while the user types a name:

```csharp
using System.ComponentModel;
using CommunityToolkit.Maui.Markup;

class ProfilePage : ContentPage
{
    public ProfilePage(ProfileViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout
        {
            Spacing = 16,
            Children =
            {
                new Label()
                    .FontSize(24)
                    .Bind(
                        Label.TextProperty,
                        static (ProfileViewModel vm) => vm.Name,
                        stringFormat: "Hello, {0}!"),

                new Entry()
                    .Placeholder("Your name")
                    .Bind(
                        Entry.TextProperty,
                        static (ProfileViewModel vm) => vm.Name,
                        static (ProfileViewModel vm, string? name) => vm.Name = name ?? "")
            }
        }.Padding(24);
    }
}

class ProfileViewModel : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler? PropertyChanged;

    public string Name
    {
        get;
        set
        {
            field = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Name)));
        }
    } = "Ana";
}
```

![The large text Hello, Ana! above a text field that contains the name Ana](../images/markup/bindings-greeting.png)

A binding needs three things:

- **The property of the control**, such as `Label.TextProperty`. It's the name of the property plus `Property`.
- **A lambda that names a public property of the view model**, such as `static (ProfileViewModel vm) => vm.Name`. `static` is optional. It stops the lambda from using variables around it by mistake.
- **A view model that raises `PropertyChanged`** when a value changes. The [MVVM Toolkit](/dotnet/communitytoolkit/mvvm/) can write this code for you.

`Bind` returns the control, so you can chain it with other methods. It works on every control, layout and page. For a property of the page itself, write `this.Bind(TitleProperty, ...)` in its constructor.

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

## The binding context

A binding reads from the `BindingContext` of its control. A control without its own binding context uses the one of its parent. So you set it once, on the page, as in the first sample. In a list, the binding context of each row is its item. For a sample, see [Item template](controls/collectionview.md#item-template).

When the binding context isn't set, or doesn't have the property, the control shows no value. There's no exception.

In the samples below, `OrderViewModel` stands for your own view model.

## Bind

### One-way binding

With one lambda, the control shows the value and follows its changes:

```csharp
new Label()
    .Bind(Label.TextProperty, static (OrderViewModel vm) => vm.OrderNumber);
```

The lambda must name a public property. A field or an `internal` property compiles, but shows no value. The lambdas with "No" in this table compile too, but throw an `InvalidOperationException` when the page is created:

| Lambda | Works? |
| ------ | ------ |
| `vm => vm.OrderNumber` | Yes |
| `vm => vm.ShippingAddress.City` | Yes, see [Nested objects](#nested-objects) |
| `vm => vm.Products.Count` | Yes |
| `vm => !vm.IsBusy`, `vm => $"Order {vm.OrderNumber}"` | No. Change the value with [`convert`](#inline-conversion). |
| `vm => vm.Products[0]` | No. Use a [compiled binding](#compiled-bindings). |
| `product => product` | No. Name a property of the item, such as `product.Name`, or use a [compiled binding](#compiled-bindings). |

### Two-way binding

For a control that the user can change, add a second lambda. It writes the new value to the view model:

```csharp
new Entry()
    .Bind(
        Entry.TextProperty,
        static (OrderViewModel vm) => vm.CustomerName,
        static (OrderViewModel vm, string? name) => vm.CustomerName = name ?? "");
```

Without the second lambda, the user's change doesn't reach the view model. The text of a control can be `null`, so the type of the parameter is `string?`.

The second lambda runs only when the new value differs from the value in the view model.

For these properties, the second lambda is all you need:

| Control | Properties |
| ------- | ---------- |
| [`Entry`](controls/entry.md), [`Editor`](controls/editor.md), [`SearchBar`](controls/searchbar.md) | `Text` |
| [`CheckBox`](controls/checkbox.md), [`RadioButton`](controls/radiobutton.md) | `IsChecked` |
| [`Switch`](controls/switch.md) | `IsToggled` |
| [`Slider`](controls/slider.md), [`Stepper`](controls/stepper.md) | `Value` |
| [`DatePicker`](controls/datepicker.md) | `Date`, `IsOpen` |
| [`TimePicker`](controls/timepicker.md) | `Time`, `IsOpen` |
| [`Picker`](controls/picker.md) | `SelectedItem`, `SelectedIndex`, `IsOpen` |
| [`CollectionView`](controls/collectionview.md) | `SelectedItem` |
| [`CarouselView`](controls/carouselview.md) | `CurrentItem`, `Position` |
| [`IndicatorView`](controls/indicatorview.md) | `Position` |
| [`RefreshView`](controls/refreshview.md) | `IsRefreshing` |
| `RadioButtonGroup`, see [RadioButton](controls/radiobutton.md) | `SelectedValue` |

For most other properties, also pass `mode: BindingMode.TwoWay`. Otherwise the second lambda never runs. For more, see [Binding mode](#binding-mode).

#### Numbers in an Entry

The text and the number are converted for you:

```csharp
new Entry { Keyboard = Keyboard.Numeric }
    .Bind(
        Entry.TextProperty,
        static (OrderViewModel vm) => vm.Tip,
        static (OrderViewModel vm, decimal? tip) => vm.Tip = tip);
```

`Tip` is a `decimal?`, so an empty entry gives `null`. Text that isn't a number doesn't reach the view model, which keeps its last value.

The number has the format of `CultureInfo.CurrentUICulture`. On Windows, that's the display language, not the regional format: on an English Windows with German formats, `7,5` becomes 75. To use the regional format, convert the value yourself:

```csharp
new Entry { Keyboard = Keyboard.Numeric }
    .Bind(
        Entry.TextProperty,
        static (OrderViewModel vm) => vm.Tip,
        static (OrderViewModel vm, decimal? tip) => vm.Tip = tip,
        convert: static (decimal? tip) => tip?.ToString() ?? "",
        convertBack: static (string? text) => decimal.TryParse(text, out decimal tip) ? tip : null);
```

Here, text that isn't a number gives `null`.

### Nested objects

The lambda can name a property of another object:

```csharp
new Entry()
    .Bind(
        Entry.TextProperty,
        static (OrderViewModel vm) => vm.ShippingAddress.City,
        static (OrderViewModel vm, string? city) => vm.ShippingAddress.City = city ?? "");
```

The binding follows changes of `City` and of `ShippingAddress`, when the classes of both raise `PropertyChanged`.

While `ShippingAddress` is `null`, the entry is empty, and what the user types isn't written. Nothing throws. To show a text instead, see [Null and missing values](#null-and-missing-values).

For a property that can be `null`, such as `Address? BillingAddress`, the compiler warns about `vm.BillingAddress.City`, and `?.` isn't allowed in these lambdas. Use a [compiled binding](#compiled-bindings), which allows `?.`.

### Format text

`stringFormat` puts the value into a text. `{0}` stands for the value, and a [format](/dotnet/standard/base-types/formatting-types) can follow it:

```csharp
new Label()
    .Bind(
        Label.TextProperty,
        static (OrderViewModel vm) => vm.DeliveryDate,
        stringFormat: "Arrives on {0:D}");
```

### Value conversion

#### Inline conversion

`convert` changes the value before the control gets it. This button is disabled while the view model is busy:

```csharp
new Button()
    .Text("Pay")
    .Bind(
        Button.IsEnabledProperty,
        static (OrderViewModel vm) => vm.IsBusy,
        convert: static (bool isBusy) => !isBusy);
```

The result can have another type than the value in the view model. This label has a green background when the order is paid, and a red one when it isn't:

```csharp
new Label()
    .Text("Payment", Colors.White)
    .Bind(
        Label.BackgroundColorProperty,
        static (OrderViewModel vm) => vm.IsPaid,
        convert: static (bool isPaid) => isPaid ? Colors.DarkGreen : Colors.DarkRed);
```

In a two-way binding, add `convertBack` for the way back to the view model. Without it, the user's change doesn't reach the view model. This switch is on when the order is not a pickup:

```csharp
new Switch()
    .Bind(
        Switch.IsToggledProperty,
        static (OrderViewModel vm) => vm.IsPickup,
        static (OrderViewModel vm, bool isPickup) => vm.IsPickup = isPickup,
        convert: static (bool isPickup) => !isPickup,
        convertBack: static (bool isDelivery) => !isDelivery);
```

To pass a value to both functions, add `converterParameter`. They get it as their second parameter:

```csharp
new Label()
    .Bind(
        Label.TextProperty,
        static (OrderViewModel vm) => vm.Total,
        convert: static (decimal total, string? currency) => $"{total:F2} {currency}",
        converterParameter: "EUR");
```

#### Converter

To use a class that implements `IValueConverter`, such as the [converters of the .NET MAUI Community Toolkit](../converters/index.md), pass it to a [compiled binding](#compiled-bindings). In this sample, `UpperCaseConverter` stands for your own converter:

```csharp
new Label()
    .Bind(
        Label.TextProperty,
        BindingBase.Create(
            static (OrderViewModel vm) => vm.DiscountCode,
            converter: new UpperCaseConverter()));
```

To use the same function in several bindings, see [FuncConverter](converters/func-converter.md).

Some properties are two-way by default, such as `Entry.Text` and `Slider.Value`. On them, a `FuncConverter` without `convertBack` sets the property of your view model to `null` or 0 as soon as the page opens. To only show the value, pass `BindingMode.OneWay`.

### Null and missing values

`targetNullValue` is shown when the value is `null`. `fallbackValue` is shown when there's no value, because a nested object is `null` or the binding context isn't set. Both need `convert`:

```csharp
new Label()
    .Bind(
        Label.TextProperty,
        static (OrderViewModel vm) => vm.ShippingAddress.City,
        convert: static (string? city) => city,
        targetNullValue: "No city",
        fallbackValue: "No address");
```

Always set `fallbackValue` when `convert` returns a number or a `bool`, and the binding context or a nested object can be missing. Otherwise the control gets 0 or `false`. For example, this image would be invisible until the page has its binding context:

```csharp
new Image()
    .Source("photo.png")
    .Bind(
        Image.OpacityProperty,
        static (OrderViewModel vm) => vm.IsPaid,
        convert: static (bool isPaid) => isPaid ? 0.5 : 1.0,
        fallbackValue: 1.0);
```

### Binding mode

`mode` says in which direction values go. The default depends on the property of the control: `TwoWay` for the properties in the table above, and `OneWay` for almost all others.

| `mode` | The value goes |
| ------ | -------------- |
| `BindingMode.OneWay` | From the view model to the control |
| `BindingMode.TwoWay` | In both directions. Needs the second lambda. |
| `BindingMode.OneTime` | From the view model to the control, only when the binding context changes |
| `BindingMode.OneWayToSource` | From the control to the view model. Needs the second lambda. |

`OneTime` is enough for a value that never changes:

```csharp
new Label()
    .Bind(
        Label.TextProperty,
        static (OrderViewModel vm) => vm.OrderNumber,
        mode: BindingMode.OneTime);
```

Read-only properties of a control, such as `Width`, can only go to the view model. Their default is `OneWayToSource`:

```csharp
new Grid()
    .Bind(
        Grid.WidthProperty,
        static (OrderViewModel vm) => vm.PageWidth,
        static (OrderViewModel vm, double width) => vm.PageWidth = width);
```

### Bind to another object

`source` replaces the binding context for one binding. It can be another control. This label shows the value of a slider:

```csharp
class VolumePage : ContentPage
{
    public VolumePage()
    {
        Content = new VerticalStackLayout
        {
            new Slider(0, 100, 30)
                .Assign(out Slider slider),

            new Label()
                .Bind(
                    Label.TextProperty,
                    static (Slider slider) => slider.Value,
                    source: slider,
                    stringFormat: "Volume: {0:F0} %")
        }.Padding(24);
    }
}
```

[`Assign`](assign-and-invoke.md) puts the control in a variable. In a list, `source` gives a row access to the view model of the page. For a sample, see [Commands](commands.md#run-a-command-from-a-list).

Use the parameter of the lambda. A lambda that uses a variable instead, such as `_ => slider.Value`, reads the value once and doesn't follow its changes. With `static`, such a lambda doesn't compile.

### Multiple bindings

A property can use two, three or four values of the view model. Create each binding with `BindingBase.Create`, and combine the values with `convert`:

```csharp
new Label()
    .Bind(
        Label.TextProperty,
        BindingBase.Create(static (OrderViewModel vm) => vm.FirstName),
        BindingBase.Create(static (OrderViewModel vm) => vm.LastName),
        convert: static ((string? First, string? Last) name) => $"{name.First} {name.Last}");
```

The label changes when one of the values changes. `convert` gets all values in one tuple, in the order of the bindings:

```csharp
new Button()
    .Text("Pay")
    .Bind(
        Button.IsEnabledProperty,
        BindingBase.Create(static (OrderViewModel vm) => vm.HasAcceptedTerms),
        BindingBase.Create(static (OrderViewModel vm) => vm.IsBusy),
        BindingBase.Create(static (OrderViewModel vm) => vm.Products.Count),
        convert: static ((bool HasAcceptedTerms, bool IsBusy, int Products) order) =>
            order.HasAcceptedTerms && !order.IsBusy && order.Products > 0);
```

Before the page has its binding context, the values are `null`, 0 or `false`, so `convert` must accept them.

#### Write back to several properties

`convertBack` returns one value for each binding. This check box accepts all messages at once:

```csharp
new CheckBox()
    .Bind(
        CheckBox.IsCheckedProperty,
        BindingBase.Create(static (OrderViewModel vm) => vm.WantsNewsletter),
        BindingBase.Create(static (OrderViewModel vm) => vm.WantsOffers),
        convert: static ((bool Newsletter, bool Offers) wants) => wants.Newsletter && wants.Offers,
        convertBack: static (bool wantsAll) => (wantsAll, wantsAll));
```

#### More than four bindings

Pass a list of bindings and a converter that implements `IMultiValueConverter`, such as `FuncMultiConverter`:

```csharp
new Label()
    .Bind(
        Label.TextProperty,
        [
            BindingBase.Create(static (OrderViewModel vm) => vm.FirstName),
            BindingBase.Create(static (OrderViewModel vm) => vm.LastName),
            BindingBase.Create(static (OrderViewModel vm) => vm.ShippingAddress.Street),
            BindingBase.Create(static (OrderViewModel vm) => vm.ShippingAddress.City),
            BindingBase.Create(static (OrderViewModel vm) => vm.OrderNumber)
        ],
        new FuncMultiConverter<string, object>(
            static (object?[] values) => string.Join(", ", values)));
```

For more, see [FuncMultiConverter](converters/func-multi-converter.md).

### Compiled bindings

`BindingBase.Create` is a method of .NET MAUI that creates a [compiled binding](/dotnet/maui/fundamentals/data-binding/compiled-bindings). Pass its result to `Bind`:

```csharp
new Entry()
    .Bind(
        Entry.TextProperty,
        BindingBase.Create(static (OrderViewModel vm) => vm.CustomerName, BindingMode.TwoWay));
```

It differs from a binding with lambdas in these points:

- A two-way binding needs no second lambda.
- The lambda must be `static`. It can use `?.`, an index such as `vm.Products[0]`, a cast, and the item itself (`product => product`).
- Other logic is a build error, not an exception.
- It takes an `IValueConverter`, not a `convert` function.

This label shows a property of an object that can be `null`. With `?.`, the value is then `null`, so the text goes in `targetNullValue`, not in `fallbackValue`:

```csharp
new Label()
    .Bind(
        Label.TextProperty,
        BindingBase.Create(
            static (OrderViewModel vm) => vm.BillingAddress?.City,
            targetNullValue: "Same as the shipping address"));
```

### Name the properties yourself

The `handlers` parameter lists the names of the properties in the lambda. You rarely need it, because `Bind` reads the names from the lambda. With `handlers`, the lambda can use `?.`:

```csharp
new Entry()
    .Bind(
        Entry.TextProperty,
        static (OrderViewModel vm) => vm.BillingAddress?.City,
        handlers:
        [
            (static vm => vm, nameof(OrderViewModel.BillingAddress)),
            (static vm => vm.BillingAddress, nameof(Address.City))
        ],
        setter: static (OrderViewModel vm, string? city) => vm.BillingAddress?.City = city ?? "");
```

The names are the levels of one path: together, this sample binds to `BillingAddress.City`. They aren't a list of properties to watch. The control shows the property at the end of the path, so the first lambda must return that property. Logic in it, such as `!vm.IsBusy`, is ignored without an error. To change the value, add `convert`. When the binding also writes to the view model, add `convertBack` too: without it, the user's change doesn't reach the view model.

### Default property

In older code, you can find `Bind` and `BindCommand` with the name of a property as text, such as `.Bind(nameof(OrderViewModel.OrderNumber))`. Some of these overloads need no `BindableProperty` and choose one for the control, such as `Text` for a `Label` or `Command` for a `Button`. The full list is in [DefaultBindableProperties.cs](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/DefaultBindableProperties.cs).

Don't use them in new code. The compiler doesn't check the name, and the overloads aren't trim-safe. With a lambda, always name the property of the control.

## Replace or remove a binding

A second `Bind` for the same property replaces the first one.

A value that you set after `Bind` removes a one-way binding. For example, `.Bind(Label.TextProperty, ...).Text("Loading")` always shows **Loading**. To show a text until the value is there, use [`fallbackValue`](#null-and-missing-values).

When your code sets a property of the control to the value that it already has, a binding with two lambdas currently stops following the view model until the user or your code changes the value. Compare the values first: `if (entry.Text != text) { entry.Text = text; }`.

### RemoveTypedBinding

`RemoveTypedBinding` removes a binding. The control keeps its last value:

```csharp
Entry entry = new Entry()
    .Bind(
        Entry.TextProperty,
        static (OrderViewModel vm) => vm.CustomerName,
        static (OrderViewModel vm, string? name) => vm.CustomerName = name ?? "");

entry.RemoveTypedBinding(Entry.TextProperty);
```

Don't use the `RemoveBinding` method of .NET MAUI for a binding with a second lambda. The user's changes would still reach the view model.

## Parameters

| Parameter | Use it to |
| --------- | --------- |
| `targetProperty` | Name the property of the control, such as `Label.TextProperty` |
| `getter` | Name the property of the view model. This is the first lambda. |
| `setter` | [Write the user's change to the view model](#two-way-binding). This is the second lambda. |
| `mode` | [Choose the direction](#binding-mode) |
| `convert`, `convertBack` | [Change the value](#inline-conversion) on its way to the control, and back |
| `converterParameter` | [Pass a value to `convert` and `convertBack`](#inline-conversion) |
| `stringFormat` | [Put the value into a text](#format-text). When there's also a `convert`, it runs first. |
| `source` | [Read from this object](#bind-to-another-object) instead of the binding context |
| `targetNullValue` | [Replace `null`](#null-and-missing-values) |
| `fallbackValue` | [Replace a missing value](#null-and-missing-values) |
| `handlers` | [Name the properties yourself](#name-the-properties-yourself) |

## When a binding doesn't work

| You see | Check |
| ------- | ----- |
| The control stays empty | Is the `BindingContext` set, and does it have the type in the lambda? Does the lambda name a public property? A field or an `internal` property compiles, but shows no value. |
| The control doesn't follow changes | Does the view model raise `PropertyChanged` with the name of the property? Did you set the same property after `Bind`? |
| The user's change doesn't reach the view model | Is there a second lambda? With `convert`, is there also a `convertBack`? |
| `InvalidOperationException`: "Invalid getter" | Is there logic in the lambda? See [One-way binding](#one-way-binding). |
| Compiler error CS0121 with `fallbackValue` or `targetNullValue` | Add `convert`. |
| Compiler error CS1660 or CS0411 with `converter` | Use a [compiled binding](#converter). |

## Examples

You can find `Bind` in action throughout the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/NewsPage.cs).

## API

You can find the source code for `Bind` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/TypedBindingExtensions.cs).

## See also

- [Data binding in .NET MAUI](/dotnet/maui/fundamentals/data-binding/)
- [Commands](commands.md)
- [FuncConverter](converters/func-converter.md)
- [FuncMultiConverter](converters/func-multi-converter.md)
- [Assign, Invoke and Behaviors](assign-and-invoke.md)

## Moved from this page

- <a id="example"></a>Samples of `Bind`: [Bind](#bind)
- <a id="complex-nested-bindings-example"></a>Complex (nested) bindings: [Nested objects](#nested-objects)
- <a id="bindcommand"></a>`BindCommand`: [Commands](commands.md#bindcommand)
- <a id="gesture-binding"></a>Gesture binding: [Gestures](gestures.md)
- <a id="bindclickgesture"></a>`BindClickGesture`: use [`BindTapGesture`](gestures.md#bindtapgesture)
- <a id="bindswipegesture"></a>`BindSwipeGesture`: [Gestures](gestures.md#bindswipegesture)
- <a id="bindtapgesture"></a>`BindTapGesture`: [Gestures](gestures.md#bindtapgesture)
- <a id="appthemebinding"></a>`AppThemeBinding`: [Light and dark theme](theming.md)
