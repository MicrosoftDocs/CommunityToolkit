---
title: Bindings in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Bind any property of a .NET MAUI control to your view model with Bind and BindTwoWay in C# Markup. Covers one-way and two-way bindings, conversion, fallback values and multiple bindings.
ms.date: 01/01/2027
---

# Bindings in C# Markup

`Bind` connects a property of a control to a property of your view model. `BindTwoWay` does the same, and also writes the user's change to the view model. In the following page, the greeting changes while the user types a name:

```csharp
using System.ComponentModel;
using CommunityToolkit.Maui.Markup;

class ProfilePage : ContentPage
{
    public ProfilePage(ProfileViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout()
            .Spacing(16)
            .Padding(24)
            .Children(
                new Label()
                    .FontSize(24)
                    .Bind(
                        Label.TextProperty,
                        static (ProfileViewModel vm) => vm.Name,
                        stringFormat: "Hello, {0}!"),

                new Entry()
                    .Placeholder("Your name")
                    .BindTwoWay(Entry.TextProperty, static (ProfileViewModel vm) => vm.Name));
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
- **A lambda that names a property of the view model**, such as `static (ProfileViewModel vm) => vm.Name`. `static` is optional. It stops the lambda from using variables around it by mistake.
- **A view model that raises `PropertyChanged`** when a value changes. The [MVVM Toolkit](/dotnet/communitytoolkit/mvvm/) can write this code for you.

The bindings that these lambdas create work in apps that use trimming or NativeAOT. The overloads that take the name of a property as a `string` aren't safe there, because trimming can remove the property.

`Bind` and `BindTwoWay` return the control, so you can chain them with other methods. They work on every control, layout and page. For a property of the page itself, write `this.Bind(TitleProperty, ...)` in its constructor. To bind each view that a template creates, you can also call [`Bind` on a `DataTemplate`](data-templates.md#set-values-on-a-template).

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

## The binding context

A binding reads from the `BindingContext` of its control. A control without its own binding context uses the one of its parent. So you set it once, on the page, as in the first sample. In a list, the binding context of each row is its item. For a sample, see [Item template](controls/collectionview.md#item-template). Other [templates](data-templates.md#bindings-in-a-template), such as a header or a group header, have other binding contexts.

When the binding context isn't set, the control shows no value. There's no exception. When it has another type than the one in the lambda, the binding [throws an exception](#a-binding-context-of-the-wrong-type).

In the samples below, `OrderViewModel` stands for your own view model.

### Set the binding context

`BindingContext` sets the binding context of a view in the chain:

```csharp
new VerticalStackLayout()
    .BindingContext(new OrderViewModel())
    .Children(
        new Label().Bind(Label.TextProperty, static (OrderViewModel vm) => vm.OrderNumber));
```

In the constructor of your own page or view, write `this.BindingContext(viewModel)`. Without `this.`, C# finds the property and reports error CS1955.

A view inherits the binding context of its parent. To keep it from doing that, call `BindingContext(null)` before you add the view to its parent. A view that already inherited a binding context keeps it.

## Bind

### One-way binding

`Bind` shows the value in the control and follows its changes:

```csharp
new Label()
    .Bind(Label.TextProperty, static (OrderViewModel vm) => vm.OrderNumber);
```

The lambda names a property or a field that your code can read. The lambdas with "No" in this table compile too, but throw an `InvalidOperationException` when the page is created:

| Lambda | Works? |
| ------ | ------ |
| `vm => vm.OrderNumber` | Yes |
| `vm => vm.ShippingAddress.City` | Yes, see [Nested objects](#nested-objects) |
| `vm => vm.Products.Count` | Yes |
| `product => product` | Yes, to show the item itself. Such a binding can't write back. |
| `vm => !vm.IsBusy`, `vm => $"Order {vm.OrderNumber}"` | No. Change the value with [`convert`](#inline-conversion), or [name the properties yourself](#name-the-properties-yourself). |
| `vm => vm.Products[0]` | No. Use a [compiled binding](#compiled-bindings). |

### Two-way binding

For a control that the user can change, use `BindTwoWay`. It shows the value, and writes the user's change to the view model:

```csharp
new Entry()
    .BindTwoWay(Entry.TextProperty, static (OrderViewModel vm) => vm.CustomerName);
```

It writes only when the new value differs from the value in the view model.

These properties are two-way by default, because the user changes them:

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

`BindTwoWay` also works for other properties that the user changes, such as `IsPresented` of a [`FlyoutPage`](pages/flyoutpage.md), and for those of [your own control](custom-controls.md#bind-the-properties-of-your-control).

#### What BindTwoWay can write

`BindTwoWay` writes to a property or a field that your code can set:

| Lambda | What happens |
| ------ | ------------ |
| `vm => vm.CustomerName` | The binding shows and writes the value |
| `vm => vm.ShippingAddress.City` | The binding shows and writes the value, see [Nested objects](#nested-objects) |
| `vm => vm.OrderNumber`, when `OrderNumber` has no `set`, or a `private set` or `init` | The binding only shows the value, and the build warns with [`MCTM012`](diagnostics.md#mctm012) |
| Logic, such as `vm => !vm.IsPickup` | Build error [`MCTM008`](diagnostics.md#mctm008). Change the value with [`convert` and `convertBack`](#inline-conversion). |
| `vm => vm.Products[0]` | Build error `MCTM008` too. Use a [compiled binding](#compiled-bindings). |

#### Bind with a second lambda

`BindTwoWay` saves the user's change and does nothing else. To do more, use `Bind` with a second lambda. It gets the view model and the new value:

```csharp
new Entry()
    .Bind(
        Entry.TextProperty,
        static (OrderViewModel vm) => vm.CustomerName,
        static (OrderViewModel vm, string? name) =>
        {
            vm.CustomerName = name ?? "";
            vm.HasUnsavedChanges = true;
        });
```

- The second lambda runs only when the new value differs from the value in the view model.
- The text of a control can be `null`, so the type of the parameter is `string?`.
- For the [properties that the user changes](#two-way-binding), the second lambda is all you need. For most others, also pass `mode: BindingMode.TwoWay`. Otherwise the second lambda never runs. For more, see [Binding mode](#binding-mode).
- With a second lambda, you can also use the [parameters](#parameters) that `BindTwoWay` doesn't have, such as `stringFormat` and `fallbackValue`.

Without the second lambda, the user's change doesn't reach the view model. For a property that the user changes, the build then warns with [`MCTM010`](diagnostics.md#mctm010). To only show the value, pass `mode: BindingMode.OneWay`.

#### Numbers in an Entry

The text and the number are converted for you:

```csharp
new Entry()
    .Keyboard(Keyboard.Numeric)
    .BindTwoWay(Entry.TextProperty, static (OrderViewModel vm) => vm.Tip);
```

`Tip` is a `decimal?`, so an empty entry gives `null`. Text that isn't a number doesn't reach the view model, which keeps its last value.

A `double` or `float` has the format of `CultureInfo.CurrentCulture`, the regional format. A `decimal` or `DateTime` has the format of `CultureInfo.CurrentUICulture`, the display language. When the two use different decimal separators, such as on an English Windows with German formats, the user can type either one in a `decimal`: `2,75` and `2.75` are the same number. Group separators aren't read then, so `1,000` is 1.

To always use the regional format, use `Bind` with a second lambda and `stringFormat`:

```csharp
new Entry()
    .Keyboard(Keyboard.Numeric)
    .Bind(
        Entry.TextProperty,
        static (OrderViewModel vm) => vm.Tip,
        static (OrderViewModel vm, decimal? tip) => vm.Tip = tip,
        stringFormat: "{0}");
```

#### When the view model changes the value

A view model can limit or refuse the user's change, for example a quantity of at most 10. The control shows the value of the view model again only when the view model raises `PropertyChanged`. Raise it also when the value stays the same. Otherwise a `Stepper` shows 11 while the view model keeps 10:

```csharp
using System.ComponentModel;

class TicketViewModel : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler? PropertyChanged;

    public int Quantity
    {
        get;
        set
        {
            field = Math.Min(value, 10);
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Quantity)));
        }
    }
}
```

For a number or a date, also set the limit on the control, such as `Maximum`.

For text that the user types, raise `PropertyChanged` only when the value changes. Otherwise a view model that trims the text removes each space that the user types.

#### A value outside the limits of the control

`Slider`, `Stepper` and `DatePicker` change a value that is outside their limits to the nearest limit. With a two-way binding, they can then write the changed value to your view model. For example, the `Maximum` of a `Slider` is 1 until you set it, so a volume of 50 can currently become 1 when you bind `Value` first ([dotnet/maui#42334](https://github.com/dotnet/maui/issues/42334)). Set the range of a `Slider` or `Stepper` with `Range`, or bind `Minimum` and `Maximum`, before you bind the value:

```csharp
new Slider()
    .Range(0, 100)
    .BindTwoWay(Slider.ValueProperty, static (OrderViewModel vm) => vm.Volume);
```

When `BindTwoWay`, or `Bind` with a second lambda, gets such a value, C# Markup writes a warning with `Trace.TraceWarning`.

On a `Slider` or `Stepper`, a binding of `Value` without a second lambda currently stops when you set the range after it, when `Minimum` or `Maximum` is bound, or when the user changes the value. There's no error ([dotnet/maui#42442](https://github.com/dotnet/maui/issues/42442)).

### Nested objects

The lambda can name a property of another object:

```csharp
new Entry()
    .BindTwoWay(Entry.TextProperty, static (OrderViewModel vm) => vm.ShippingAddress.City);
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

`BindTwoWay` also takes `convertBack`, for the way back to the view model. This switch is on when the order is not a pickup:

```csharp
new Switch()
    .BindTwoWay(
        Switch.IsToggledProperty,
        static (OrderViewModel vm) => vm.IsPickup,
        convert: static (bool isPickup) => !isPickup,
        convertBack: static (bool isDelivery) => !isDelivery);
```

`convertBack` takes a value of the type that the control has, such as a `string` for the text of an `Entry`. When you use `Bind` with a second lambda and `convert`, add `convertBack` too. Without it, the user's change doesn't reach the view model.

To pass a value to both functions of `Bind`, add `converterParameter`. They get it as their second parameter:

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

Some properties are two-way by default, such as `Entry.Text` and `Switch.IsToggled`. On them, a `FuncConverter` without `convertBack` sets the property of your view model to `null`, 0 or `false` as soon as the page opens. To only show the value, pass `BindingMode.OneWay`.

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

`mode` says in which direction the values of a `Bind` go. `BindTwoWay` has no `mode`: it always goes in both directions. The default depends on the property of the control: `TwoWay` for the [properties that the user changes](#two-way-binding), and `OneWay` for almost all others. Many properties of [`Shell`](pages/shell.md#bindings), `BackButtonBehavior` and `SearchHandler` are `OneTime` by default.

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
        Content = new VerticalStackLayout()
            .Padding(24)
            .Children(
                new Slider()
                    .Range(0, 100)
                    .Value(30)
                    .Assign(out Slider slider),

                new Label()
                    .Bind(
                        Label.TextProperty,
                        static (Slider slider) => slider.Value,
                        source: slider,
                        stringFormat: "Volume: {0:F0} %"));
    }
}
```

[`Assign`](assign-and-invoke.md) puts the control in a variable. In a list, `source` gives a row access to the view model of the page. For a sample, see [Reach the page's view model from a row](data-templates.md#reach-the-pages-view-model-from-a-row).

To read from a parent, from the control itself or from the templated parent, you don't need a variable. Pass a [relative source](relative-bindings.md), such as `Relative.AncestorBindingContext<SettingsViewModel>()`.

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

When you only want to put the values into a text, pass `null` instead of the converter, and a format, such as `stringFormat: "{0} {1}"`.

For more, see [FuncMultiConverter](converters/func-multi-converter.md).

### Compiled bindings

`BindingBase.Create` is a method of .NET MAUI that creates a [compiled binding](/dotnet/maui/fundamentals/data-binding/compiled-bindings). Pass its result to `Bind`:

```csharp
new Entry()
    .Bind(
        Entry.TextProperty,
        BindingBase.Create(static (OrderViewModel vm) => vm.CustomerName, BindingMode.TwoWay));
```

It differs from `Bind` with lambdas in these points:

- With `BindingMode.TwoWay`, it writes back without a second lambda.
- The lambda must be `static`. It can use `?.` and an index such as `vm.Products[0]`.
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

`Bind` reads the names of the properties from the lambda. With the `handlers` parameter, you name them instead. The lambda can then use any C#, and the control shows its result. Each entry names one property to watch, and returns the object that has it. The control changes when one of these properties changes:

```csharp
new Label()
    .Bind(
        Label.TextProperty,
        static (OrderViewModel vm) => $"{vm.FirstName} {vm.LastName}",
        handlers:
        [
            (static vm => vm, nameof(OrderViewModel.FirstName)),
            (static vm => vm, nameof(OrderViewModel.LastName))
        ]);
```

For a nested property, add one entry for each level of the path. With `?.`, the lambda can read an object that can be `null`:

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

Each name is one property, such as `City`, not a path such as `BillingAddress.City`. A property that isn't in the list doesn't update the control.

### Default property

We recommend that you always name the property of the control, as in all samples on this page. The reader then sees what the binding sets.

`Bind` and `BindTwoWay` also work without it, such as `.Bind(static (OrderViewModel vm) => vm.OrderNumber)`. They then bind the default property of the control. For the default property of each control, see [Default bindings](default-bindings.md).

In older code, you can also find `Bind` and `BindCommand` with the name of a property as text, such as `.Bind(nameof(OrderViewModel.OrderNumber))`. Don't use them in new code. The compiler doesn't check the name, and the overloads aren't trim-safe.

## Replace or remove a binding

A second `Bind` for the same property replaces the first one.

A value that you set after `Bind` removes a one-way binding. For example, `.Bind(Label.TextProperty, ...).Text("Loading")` always shows **Loading**. To show a text until the value is there, use [`fallbackValue`](#null-and-missing-values).

### RemoveTypedBinding

`RemoveTypedBinding` removes a binding with lambdas, together with its [check of the binding context](#a-binding-context-of-the-wrong-type). The control keeps its last value:

```csharp
Entry entry = new Entry()
    .BindTwoWay(Entry.TextProperty, static (OrderViewModel vm) => vm.CustomerName);

entry.RemoveTypedBinding(Entry.TextProperty);
```

The `RemoveBinding` method of .NET MAUI removes the binding too, but keeps the check. The check also stays when you replace the binding with `SetBinding`, or with a `Bind` that takes the result of `BindingBase.Create`. A binding can even come back after `RemoveBinding` or `SetBinding`, if it was waiting for a [source from a parent](relative-bindings.md), or for the control's minimum or maximum from a parent. Call `RemoveTypedBinding` first.

## Parameters

`Bind` has all of these parameters. `BindTwoWay` has `targetProperty`, `sourceProperty`, `convert`, `convertBack` and `source`.

| Parameter | Use it to |
| --------- | --------- |
| `targetProperty` | Name the property of the control, such as `Label.TextProperty` |
| `getter` | Name the property of the view model. This is the first lambda. In `BindTwoWay`, it's called `sourceProperty`. |
| `setter` | [Write the user's change with your own code](#bind-with-a-second-lambda). This is the second lambda. |
| `mode` | [Choose the direction](#binding-mode) |
| `convert`, `convertBack` | [Change the value](#inline-conversion) on its way to the control, and back |
| `converterParameter` | [Pass a value to `convert` and `convertBack`](#inline-conversion) |
| `stringFormat` | [Put the value into a text](#format-text). When there's also a `convert`, it runs first. |
| `source` | [Read from this object](#bind-to-another-object) or [relative source](relative-bindings.md) instead of the binding context |
| `targetNullValue` | [Replace `null`](#null-and-missing-values) |
| `fallbackValue` | [Replace a missing value](#null-and-missing-values) |
| `handlers` | [Name the properties yourself](#name-the-properties-yourself), and use logic in the first lambda |

## When a binding doesn't work

| You see | Check |
| ------- | ----- |
| The control stays empty | Is the `BindingContext` set? Does the first lambda or `convert` throw an exception? .NET MAUI catches it, so the app keeps running. Set a breakpoint in the lambda. |
| The control doesn't follow changes | Does the view model raise `PropertyChanged` with the name of the property? Did you set the same property after `Bind`? |
| The user's change doesn't reach the view model | Is it `BindTwoWay`, or `Bind` with a second lambda? Can your code set the property of the view model? With `convert`, is there also a `convertBack`? |
| `InvalidOperationException`: "Invalid getter" | Is there logic in the lambda? See [One-way binding](#one-way-binding). |
| `InvalidOperationException`: "has a typed binding for a BindingContext of type" | See [A binding context of the wrong type](#a-binding-context-of-the-wrong-type). |
| A build message with a number such as `MCTM001` or `MCTM010` | See [Diagnostics](diagnostics.md). |
| Compiler error CS0411 with `BindTwoWay` | Write the type of the lambda's parameter, such as `static (OrderViewModel vm) => vm.CustomerName`. |
| Compiler error CS0121 with `fallbackValue` or `targetNullValue` | Add `convert`. |
| Compiler error CS1660 or CS0411 with `converter` | Use a [compiled binding](#converter). |

### A binding context of the wrong type

`Bind`, `BindTwoWay`, `BindCommand`, `BindTapGesture` and `BindSwipeGesture` with lambdas throw an `InvalidOperationException` when the `BindingContext` isn't `null` and doesn't have the type that the lambda takes. They throw when you call them, or later, when the `BindingContext` changes. For example, a label that is bound with `static (OrderViewModel vm) => vm.OrderNumber` throws when its `BindingContext` becomes a `Product`.

When your code shows the type of the binding context, the build reports this mistake as error [`MCTM001`](diagnostics.md#mctm001) or [`MCTM002`](diagnostics.md#mctm002).

To fix it:

- Give the control, or one of its parents, a binding context of the type that the lambda takes, or pass the object as [`source`](#bind-to-another-object). When your code doesn't hold the object, use a [relative source](relative-bindings.md).
- When a view has another view model than its parent, set the view's `BindingContext` before you add it to the parent. When its view model comes later, call `BindingContext(null)` before you add it.
- When you replace a view and its view model, set the `BindingContext` of the new view, not of the parent, such as `host.Content = new ShippingView().BindingContext(shippingViewModel)`.

Don't catch the exception. The view ignores all later changes to the property that you set, such as `BindingContext` or `Content`.

The type isn't checked in these cases:

- The binding has a `source`.
- The binding is on `BindableObject.BindingContextProperty`.
- A page has no view model of its own yet, and gets the one of its `Shell`, `NavigationPage`, `TabbedPage`, `FlyoutPage` or `Window`.
- The object gets the binding context of its owner but has no parent element, such as the [`SearchHandler`](controls/searchhandler.md#bindings) of a page, the row definitions of a `Grid`, or a `Brush`.
- On Windows, a new `ListView` cell before it gets its item, and the header or footer template of a `CollectionView` before `Header` or `Footer` is set.

## Examples

You can find `Bind` and `BindTwoWay` in action throughout the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/NewsPage.cs).

## API

You can find the source code for `Bind` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/TypedBindingExtensions.cs). The code of `BindTwoWay` is in [TypedBindingExtensions.TwoWay.cs](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/TypedBindingExtensions.TwoWay.cs).

## See also

- [Data binding in .NET MAUI](/dotnet/maui/fundamentals/data-binding/)
- [Commands](commands.md)
- [Data templates](data-templates.md)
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
