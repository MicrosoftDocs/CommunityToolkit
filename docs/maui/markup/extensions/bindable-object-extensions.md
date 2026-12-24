---
title: BindableObject extensions - .NET MAUI Community Toolkit
author: bijington
description: The BindableObject extensions provide a series of extension methods that support configuring Bindings on a BindableObject.
ms.date: 12/24/2026
---

# BindableObject extensions

The `BindableObject` extensions provide a series of extension methods that support configuring `Binding`s on a `BindableObject`.

> [!NOTE]
> The typed `Bind`, `BindCommand` and gesture methods that take a `getter` are trim-safe and NativeAOT-safe. They build the .NET MAUI compiled binding (`TypedBinding<TSource, TProperty>`), instead of a string-path `Binding`, so the trimmer keeps everything they use. Bindings that take a `string` path are not trim-safe.

The extensions offer the following methods:

## Bind

`Bind` reads the source, and writes back only through a `setter` that you pass. [`BindTwoWay`](#bindtwoway) reads and writes the property that its lambda names.

The `Bind` method offers a number of overloads providing different convenience around the setup of a `Binding`. For further information of the possibilities of `Binding` data in a .NET MAUI application refer to the [Microsoft documentation](/dotnet/maui/fundamentals/data-binding/).

### Example

There are a number of overloads for the `Bind` method.

#### One way binding

A one way binding from a view model (`RegistrationViewModel`) property called `RegistrationCode` to the `Text` property of an `Label` can be created as follows:

```csharp
new Label()
    .Bind(Label.TextProperty,
            getter: static (RegistrationViewModel vm) => vm.RegistrationCode)
```

#### Two way binding

To write the user's edits back with your own logic, pass a `setter`. This one trims the text:

```csharp
new Entry()
    .Bind(Entry.TextProperty,
            getter: static (RegistrationViewModel vm) => vm.RegistrationCode,
            setter: static (RegistrationViewModel vm, string? code) => vm.RegistrationCode = code?.Trim() ?? string.Empty);
```

When the `setter` would only store the value in the property that the `getter` reads, use [`BindTwoWay`](#bindtwoway) instead.

Without a `setter`, `Bind` only reads, also on a property that is two-way by default, such as `Entry.Text`. [`MCTM010`](../diagnostics.md#mctm010) warns about that at build time. To only read, pass `mode: BindingMode.OneWay`.

A `getter` that returns the item itself, such as `static (Story story) => story`, only reads, like `{Binding .}` in XAML. Passing a `setter` with it throws an `InvalidOperationException`.

#### Complex (Nested) Bindings Example

Using the below `ViewModel` class, we can create a nested two-way binding directly to `ViewModel.NestedObject.Text`:

```csharp
new Entry().BindTwoWay(
    Entry.TextProperty,
    static (ViewModel vm) => vm.NestedObject.Text);
```

When `NestedObject` is `null`, nothing is written.

```cs
class ViewModel
{
    public NestedObject NestedObject { get; set; } = new();

    public string Text { get; set; } = string.Empty;
}

class NestedObject
{
    public string Text { get; set; } = string.Empty;
}
```

#### Compiled Bindings

BindingBase bindings support compiled bindings created with the [BindingBase.Create](/dotnet/api/microsoft.maui.controls.bindingbase.create) method. This approach supports nested, one-way, and two-way bindings. For example, the following code creates a nested two-way binding to `ViewModel.NestedObject.Text`:

```csharp
new Entry().Bind(
    Entry.TextProperty,
    BindingBase.Create(static (ViewModel vm) => vm.NestedObject.Text, BindingMode.TwoWay));
```

#### Computed values and the `handlers` parameter

Use the overload that takes a `Func` getter and `handlers` when the value is computed. The getter calculates the value that is shown. Each `handlers` entry names one property to watch, and returns the object that owns that property. The binding updates when a watched property changes.

```csharp
new Label()
    .Bind(Label.TextProperty,
            getter: static (SettingsViewModel vm) => string.Format(CultureInfo.CurrentCulture, "{0} top stories will be fetched", vm.NumberOfTopStoriesToFetch),
            handlers: [(static vm => vm, nameof(SettingsViewModel.NumberOfTopStoriesToFetch))]);
```

For a nested value, list one entry for each level of the path. The first entry returns the view model and names its property. The next entry returns the nested object and names the property on it:

```csharp
new Label()
    .Bind(Label.TextProperty,
            getter: static (ViewModel vm) => vm.NestedObject.Text.ToUpperInvariant(),
            handlers:
            [
                (static vm => vm, nameof(ViewModel.NestedObject)),
                (static vm => vm.NestedObject, nameof(NestedObject.Text))
            ]);
```

> [!NOTE]
> Each entry names a single property, such as `"NestedObject"`, not a dotted path such as `"NestedObject.Text"`. An entry whose getter does not return the object that owns the property does not see that object's changes.

#### Numbers and dates in two-way bindings

The next three sections apply to every two-way binding: `BindTwoWay`, and `Bind` with a `setter`.

A two-way binding between a text property such as `Entry.Text` and a number or a date parses the typed text in the culture it shows the value in. .NET MAUI shows most numbers, and any `stringFormat`, in `CultureInfo.CurrentCulture`, and `decimal` and `DateTime` values in `CultureInfo.CurrentUICulture`. For example, in a German region a `double` value of `2.5` shows as `2,5`, and typing `3,25` stores `3.25`.

When `CultureInfo.CurrentCulture` and `CultureInfo.CurrentUICulture` use different decimal separators, for example on Windows in English with German regional settings, or when an app sets its own UI language, a `decimal` also accepts the region's separator, which is the one a numeric keyboard types on Android. With a German region and an English UI, a value of `2.5` shows as `2.5`, and typing `2,75` or `2.75` stores `2.75`. Group separators are not read in that case: typing `1,000` stores `1`. The `Entry` keeps the text as it was typed.

To show and parse a `decimal` or a `DateTime` in the region's format, set a `stringFormat`: it formats with `CultureInfo.CurrentCulture`, and the typed text is parsed in the same culture.

#### When the view model limits an edit

A view model can store another value than the one the user entered, for example because it caps a quantity, or ignore the edit. A typed two-way binding shows the stored value when the view model raises `PropertyChanged`, as every .NET MAUI binding does. Most view models raise nothing when the stored value stays the same. The control then keeps showing what the user entered: with `Quantity` capped at 10 and already 10, a tap on **+** leaves the `Stepper` at 11.

To show the stored value, raise `PropertyChanged` in that case too. With `ObservableObject` from the MVVM Toolkit:

```csharp
public int Quantity
{
    get => quantity;
    set
    {
        if (!SetProperty(ref quantity, Math.Min(value, 10)))
        {
            // The stored value stayed the same, so ask the control to show it again
            OnPropertyChanged();
        }
    }
}
```

When the control has the same limit, set it there too, for example `Maximum = 10` on the `Stepper`. The user then cannot go past it.

In a property that is bound to an `Entry`, `Editor` or `SearchBar`, raising `PropertyChanged` every time replaces the text at every key. A view model that trims would then remove each space the user types.

#### When the view model's value is outside the control's limits

`Slider`, `Stepper` and `DatePicker` show the nearest value that their minimum and maximum allow. With a two-way binding, .NET MAUI can then write that value to the view model. For example, the `Maximum` of a `Slider` is 1 until you set it, so binding a view model value of 50 before that can change it to 1.

Markup writes a warning with `Trace.TraceWarning` when a two-way binding that writes back applies a value outside the limits the control has at that moment. It writes none when a limit changes after the value.

To avoid this, set the minimum and maximum before you bind the value:

```csharp
new Slider { Maximum = 100 }
    .BindTwoWay(Slider.ValueProperty,
            static (ViewModel vm) => vm.Volume);
```

When a limit is bound too, bind it first, then set the other limit, and bind the value last. An object initializer runs before `Bind`, so use `Invoke` to set the other limit:

```csharp
new Slider()
    .Bind(Slider.MaximumProperty,
            getter: static (ViewModel vm) => vm.MaximumVolume)
    .Invoke(static slider => slider.Minimum = -10)
    .BindTwoWay(Slider.ValueProperty,
            static (ViewModel vm) => vm.Volume);
```

A two-way binding on `DatePicker.Date` writes the date back without its time of day, even when nobody edits it. To only show the date, use `Bind` with `mode: BindingMode.OneWay`.

#### A BindingContext of the wrong type

A typed binding reads the `BindingContext` of the view, or of a parent. It throws an `InvalidOperationException` when that `BindingContext` is not `null` and is not the type that the `getter` or the `sourceProperty` lambda takes. It throws when `Bind` or `BindTwoWay` is called, and again if the `BindingContext` changes later.

```csharp
var label = new Label().Bind(Label.TextProperty, static (NewsViewModel vm) => vm.Title);

// Throws: the BindingContext is a SettingsViewModel, but the getter takes a NewsViewModel
label.BindingContext = new SettingsViewModel();
```

The binding does not check the `BindingContext` in these cases:

- The binding has a `source`, because it then uses that object instead.
- The binding is on `BindableObject.BindingContextProperty`.
- A page has no view model of its own yet and inherits the one from its `Shell`, `NavigationPage`, `TabbedPage`, `FlyoutPage` or `Window`.
- An object that .NET MAUI gives its owner's `BindingContext` without making the owner its parent, because .NET MAUI offers no public way back to the owner. Examples are a page's `SearchHandler` and `BackButtonBehavior`, a `Grid`'s `RowDefinitions` and `ColumnDefinitions`, `StateTrigger`s, and `Background`, `Fill` and `Stroke` brushes with their gradient stops; the check skips every object that inherits a `BindingContext` and has no parent element. They are checked only when their `BindingContext` is set on them directly. Image sources and `Shadow` get a parent, so they are still checked.
- On Windows, a new `ListView` cell before it receives its item, and a `CollectionView` header or footer template before `Header` or `Footer` is set.

To fix the exception:

- Give the view, or one of its parents, a `BindingContext` of the type the `getter` takes, or pass the object to bind to as `source`.
- When a container gets its `BindingContext` from a binding, set that binding before you add the container to its parent.
- When a child view gets its own view model in code later, set its `BindingContext` to `null` before you add it to its parent, so that it does not inherit its parent's view model first.
- When you swap a view together with its view model, set the new view's own `BindingContext` before you add it. See [Swap a view and its view model](#swap-a-view-and-its-view-model).
- To remove a typed binding together with its check, call [`RemoveTypedBinding`](#removetypedbinding).

Fix the mistake instead of catching the exception. After the exception the view ignores later changes to the property you set, such as `BindingContext` or `Content`, and in an item template the app crashes the first time the item shows.

> [!TIP]
> When the analyzer can prove that the `BindingContext` has another type, such as `new Label { BindingContext = new SettingsViewModel() }.Bind(Label.TextProperty, static (NewsViewModel vm) => vm.Title)`, it reports the mistake as a build error instead: [`MCTM001`](../diagnostics.md#mctm001), or [`MCTM002`](../diagnostics.md#mctm002) in a `DataTemplate` subclass.

##### Swap a view and its view model

A wizard often shows each step in one host view, and each step has its own view and view model. When the host holds the view model, both orders throw: setting the host's `BindingContext` first throws from the old view, and setting its `Content` first throws from the new view.

Give the new view its own `BindingContext` instead:

```csharp
stepHost.Content = new ShippingView { BindingContext = shippingViewModel };
```

When the host has to hold the view model, remove the old view first:

```csharp
stepHost.Content = null;
stepHost.BindingContext = shippingViewModel;
stepHost.Content = new ShippingView();
```

A control that creates its `Content` in `OnBindingContextChanged` has to replace the old content before it calls `base.OnBindingContextChanged()`, because the base method passes the new view model to the content.

When a `BindableLayout` changes both its `ItemTemplate` and its `ItemsSource`, set `ItemsSource` to `null` first, then the new template, then the new items.

#### Default property

The `Bind` method can be called without specifying the property to set the binding up for, this will use the control's [default bindable property](#default-bindable-properties).

The default property to bind for an `Entry` is the text property. So a one-way binding to it can be written as:

```csharp
new Entry()
    .Bind(static (RegistrationViewModel vm) => vm.RegistrationCode, mode: BindingMode.OneWay);
```

Without a `setter`, this overload only reads too. To read and write the default property, use [`BindTwoWay`](#default-property-with-bindtwoway).

This overload also takes `convert`:

```csharp
new Label()
    .Bind(static (RegistrationViewModel vm) => vm.RegistrationCode,
            convert: static (string? code) => $"Code: {code}");
```

The default property of some types is a command, for example `Button`, `ImageButton`, `RefreshView`, `SearchBar` and the gesture recognizers. Binding any other value to it throws an `ArgumentException`, and [`MCTM008`](../diagnostics.md#mctm008) reports it at build time, so pass the property, such as `RefreshView.IsRefreshingProperty`.

You can also pass a string path:

```csharp
new Entry().Bind(nameof(RegistrationViewModel.RegistrationCode))
```

> [!WARNING]
> This approach will result in some level of Reflection being used and will not perform as well as the [Explicit property](#inline-conversion) approach.

> [!Warning]
> Bindings like this that use a `string` for the `path:` parameter are not trim-safe

#### Value conversion

The `Bind` method allows for a developer to supply the `Converter` that they wish to use in the binding or simply provide a mechanism to use an inline conversion.

##### Converter

```csharp
new Entry()
    .Bind(Entry.TextProperty,
            getter: static (RegistrationViewModel vm) => vm.RegistrationCode,
            converter: new TextCaseConverter { Type = TextCaseType.Upper },
            targetNullValue: string.Empty,
            mode: BindingMode.OneWay);
```


See [`TextCaseConverter`](../../converters/text-case-converter.md) for the documentation on it's full usage.

A `Bind` with a `setter` writes back through the converter's `ConvertBack`. `TextCaseConverter` doesn't support it, so this sample only reads.

##### Inline conversion

```csharp
new Label()
    .Bind(Label.TextProperty,
            getter: static (RegistrationViewModel vm) => vm.RegistrationCode,
            convert: static (string? text) => text?.ToUpperInvariant() ?? string.Empty);
```

To convert in both directions, use [`BindTwoWay` with `convert` and `convertBack`](#convert-and-convertback).

#### Multiple Bindings

Multiple Bindings can be aggregated together leveraging the `IMultiValueConverter`.

The `convert` parameter is a `Func` that is required to convert the multiple bindings to the required result.

```csharp
new Label()
    .Bind(Label.TextProperty,
            binding1: BindingBase.Create(static (ViewModel vm) => vm.IsBusy),
            binding2: BindingBase.Create(static (ViewModel vm) => vm.LabelText),
            convert: ((bool IsBusy, string? LabelText) values) => values.IsBusy ? string.Empty : values.LabelText)
```

## BindTwoWay

`BindTwoWay` binds a property of the control and a property of the source both ways. A change of either one updates the other. It is trim-safe and NativeAOT-safe.

```csharp
new Entry()
    .BindTwoWay(Entry.TextProperty,
            static (RegistrationViewModel vm) => vm.RegistrationCode);
```

`BindTwoWay` takes the lambda as `sourceProperty`. It names the property or field to read and write, so you don't write a `setter`.

`BindTwoWay` is always two-way, also for a property of the control that is one-way by default. It has no `mode`.

Write the type of the lambda's parameter, such as `(RegistrationViewModel vm) =>`. Without it, the call usually doesn't compile (CS0411).

### When to use Bind or BindTwoWay

| You want to | Use |
| -- | -- |
| Only show a value | `Bind` |
| Read and write one property or field | `BindTwoWay` |
| Read and write, and convert the value both ways | `BindTwoWay` with `convert` and `convertBack` |
| Run your own write logic, such as trimming the text | `Bind` with a `setter` |
| Use an `IValueConverter`, a `stringFormat`, `targetNullValue` or `fallbackValue` in a two-way binding | `Bind` with a `setter` |
| Only write to the source | `Bind` with a `setter` and `mode: BindingMode.OneWayToSource` |

### convert and convertBack

`convert` turns the source's value into the control's value. `convertBack` does the reverse. `BindTwoWay` needs both or neither.

```csharp
new Picker()
    .BindTwoWay(Picker.SelectedIndexProperty,
            static (ViewModel vm) => vm.Kind,
            convert: static (Kind kind) => (int)kind,
            convertBack: static (int index) => (Kind)index);
```

### Default property with BindTwoWay

Leave out the control's property to bind its [default property](#default-bindable-properties), such as `Entry.Text` or `Picker.SelectedIndex`:

```csharp
new Entry()
    .BindTwoWay(static (RegistrationViewModel vm) => vm.RegistrationCode);
```

This overload has no `convert`. To convert, pass the property. For a `Picker`'s selected item, pass `Picker.SelectedItemProperty`.

A default property that is a command, as on `SearchBar` or `RefreshView`, throws an `ArgumentException` for any other value. So does a type without a default property, such as a layout. [`MCTM008`](../diagnostics.md#mctm008) reports both at build time. Name the property, such as `SearchBar.TextProperty`.

### Another source

By default, `BindTwoWay` reads the control's `BindingContext`. Pass `source` to bind to another object:

```csharp
var viewModel = new RegistrationViewModel();

var entry = new Entry()
    .BindTwoWay(Entry.TextProperty,
            static (RegistrationViewModel vm) => vm.RegistrationCode,
            source: viewModel);
```

### What the lambda can name

The lambda has to read one property or field of its parameter, such as `vm.RegistrationCode` or `vm.NestedObject.Text`. These throw an `InvalidOperationException`, and [`MCTM008`](../diagnostics.md#mctm008) reports them at build time:

- the item itself, such as `static (string tag) => tag`;
- a calculated value, such as `vm.FirstName + vm.LastName`;
- a cast, such as `(double)vm.Quantity`;
- an indexer, such as `vm.Names[0]`;
- an object from outside the lambda, such as a captured variable. Pass that object as `source`.

To read one of these, use `Bind`. A calculated value and an indexer need the [`handlers`](#computed-values-and-the-handlers-parameter) overload.

A number is converted to the member's type, so an `int` works on a `Stepper`:

```csharp
new Stepper()
    .BindTwoWay(Stepper.ValueProperty,
            static (ViewModel vm) => vm.Quantity);
```

A number is converted the same way when `convertBack` takes another number type than the control's, such as an `int` from a `Slider`.

A value that the member can't hold isn't written. An enum on a number needs `convert` and `convertBack`, and so does a `DateOnly`, `TimeOnly` or `DateTimeOffset` on a `DatePicker` or `TimePicker`. [`MCTM012`](../diagnostics.md#mctm012) warns without them.

### What BindTwoWay can't write

`BindTwoWay` writes the property or field when:

- the property's setter is `public`, `internal` or `protected internal`, or at least as accessible as its getter. For example, a `private` property bound in its own class is written;
- the setter isn't `init`-only, and the field isn't `readonly`;
- for a member of a `struct`, the property or field that holds the `struct` can be written too.

A public property with a private setter, `{ get; private set; }`, isn't written, also when you bind it inside its own class. Use `Bind` with a `setter` there.

When the source can't be written, nothing throws. The control only shows the value, and [`MCTM012`](../diagnostics.md#mctm012) warns at build time.

Some control properties never get an edit from the user, such as `Label.Text`. [`MCTM013`](../diagnostics.md#mctm013) warns when you bind one of them two-way.

## RemoveTypedBinding

The `RemoveTypedBinding` method removes a typed binding from a `BindableObject`, together with the write-back to the binding source and the `BindingContext` type check.

```csharp
var entry = new Entry()
    .BindTwoWay(Entry.TextProperty,
            static (RegistrationViewModel vm) => vm.RegistrationCode);

entry.RemoveTypedBinding(Entry.TextProperty);
```

`RemoveBinding` also removes a typed binding and its write-back, but keeps the `BindingContext` type check, so the view still throws if its `BindingContext` later changes to another type.

## BindCommand

The `BindCommand` method provides a helpful way of configuring a binding to the control's [default command and command parameter properties](#default-bindable-properties).

The default command to bind for an `Button` is the `Command` property. So the following example sets up a binding to that property.

```csharp
new Button().BindCommand(static (ViewModel vm) => vm.SubmitCommand);
```

The above could also be written as:

> [!NOTE]
> If the default command does not result in binding to your desired command then you can use the `Bind` method.

```csharp
new Button()
    .Bind(Button.CommandProperty,
            getter: static (RegistrationViewModel vm) => vm.SubmitCommand,
            mode: BindingMode.OneTime);
```

The typed `BindCommand`, `BindTapGesture` and `BindSwipeGesture` also throw `InvalidOperationException` for a `BindingContext` of the wrong type ([details](#a-bindingcontext-of-the-wrong-type)).

A `CommandParameter` binding can also be configured by supplying the `parameterGetter` argument:

```csharp
new Button().BindCommand(
    static (ViewModel vm) => vm.SubmitCommand,
    parameterGetter: static (ViewModel vm) => vm.RegistrationCode);
```

> [!NOTE]
> When a `parameterGetter` is supplied without also supplying `parameterHandlers`, a `parameterSetter` or an explicit `parameterBindingMode`, the `CommandParameter` binding defaults to `BindingMode.OneTime`.

## Default bindable properties

`DefaultBindableProperties` holds the property that `Bind` uses when you don't name one, and the command and command parameter properties that `BindCommand` and the gesture bindings use. The full list of built-in defaults is in the [GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/DefaultBindableProperties.cs).

A type without its own default uses the default of its closest base type. For example, `Ellipse` uses the `Fill` property of `Shape`. So a default that you register for a base type, such as `View`, doesn't change a type that has its own, such as `Label` or `Polygon`.

### Built-in defaults

Some examples:

| Type | Default property |
| --- | --- |
| `Label`, `Entry`, `Editor`, `Span` | `Text` |
| `Image` | `Source` |
| `CollectionView` | `ItemsSource` |
| `CheckBox`, `RadioButton` | `IsChecked` |
| `Switch` | `IsToggled` |
| `Slider`, `Stepper` | `Value` |
| `Picker` | `SelectedIndex` |
| `Button`, `ImageButton`, `RefreshView`, `SwipeItem`, `ToolbarItem` | `Command` |
| `MenuItem` | `Text` |
| `SearchBar` | `SearchCommand` |
| `Shape`, such as `Ellipse`, `Rectangle` and `RoundRectangle` | `Fill` |
| `Path` | `Data` |
| `Polygon`, `Polyline` | `Points` |
| `Line` | `Stroke` |
| `BaseShellItem`, such as `ShellContent` and `Tab` | `Title` |
| `ShellContentQueryParameter` | `Value` |
| `LongPressGestureRecognizer` | `Command` |

`BindCommand` works with types such as `Button`, `CheckBox`, `SearchBar`, `SearchHandler`, `BackButtonBehavior` and `LongPressGestureRecognizer`.

> [!NOTE]
> In .NET MAUI, the command of `SearchHandler`, and the command and command parameter of `BackButtonBehavior`, bind once per `BindingContext`. To follow later changes, pass `BindingMode.OneWay` as the `mode`, or as the `commandBindingMode` and `parameterBindingMode` when you also bind a parameter.

The following example runs a command on a long press:

```csharp
var label = new Label().Text("Long press to reset");

label.GestureRecognizers.Add(new LongPressGestureRecognizer()
    .BindCommand(static (ViewModel vm) => vm.ResetCommand, mode: BindingMode.OneTime));
```

### Register a default property

Register a default for your own control, or replace a built-in one. Do it before the first `Bind` call that relies on it. Registering a type again replaces its default.

`Register<TBindable>` names the type, so the property can be one that another type declares, or an attached property:

```csharp
DefaultBindableProperties.Register<RatingView>(RatingView.RatingProperty);
DefaultBindableProperties.Register<Polygon>(VisualElement.BackgroundProperty);
```

`Register` without a type argument registers each property for the type that declares it:

```csharp
DefaultBindableProperties.Register(RatingView.RatingProperty, StepperView.StepProperty);
```

> [!NOTE]
> `Entry.PlaceholderProperty` and `SearchBar.TextProperty` are declared by other types, so passing them to `Register` doesn't change `Entry` or `SearchBar`. Use `Register<TBindable>` for them. The same goes for `Button.CommandProperty` and `ImageButton.CommandProperty`: use `RegisterForCommand<TBindable>`.

### Register default command properties

`RegisterForCommand<TBindable>` names the type that gets the command property and its command parameter property:

```csharp
DefaultBindableProperties.RegisterForCommand<CardView>(CardView.CommandProperty, CardView.CommandParameterProperty);
```

`RegisterForCommand` without a type argument takes `(commandProperty, parameterProperty)` pairs and registers each one for the type that declares the command property:

```csharp
DefaultBindableProperties.RegisterForCommand((CardView.CommandProperty, CardView.CommandParameterProperty));
```

## Gesture Binding

Gesture bindings allow us to create a `SwipeGestureRecognizer` or `TapGestureRecognizer`, attach it to any element that implements `IGestureRecognizers` and bind it to an `ICommand` in our ViewModel.

### BindSwipeGesture

The following example demonstrates how to create a `SwipeGestureRecognizer` that requires `SwipeDirection.Up` for its `SwipeDirection` and a minimum 200-point distance for its `Threshold`, then attach it to a `Label` and bind it to an `ICommand` property called _SwipeCommand_ in our ViewModel:

```cs
new Label()
    .BindSwipeGesture(
        static (ViewModel vm) => vm.SwipeCommand,
        mode: BindingMode.OneTime,
        direction: SwipeDirection.Up,
        threshold: 200);
```

### BindTapGesture

The following example demonstrates how to create a `TapGestureRecognizer` that requires `2` taps to activate, attach it to a `Label` and bind it to an `ICommand` property called _TapCommand_ in our ViewModel:

```cs
new Label()
    .BindTapGesture(
        static (ViewModel vm) => vm.TapCommand,
        mode: BindingMode.OneTime,
        numberOfTapsRequired: 2);
```

## AppThemeBinding

The `AppThemeBinding` method allows for a light and dark value to assigned to a `BindableProperty` so that when the applications `AppTheme` is modified the appropriate value will be used for that theme.

The following example will assign the color black to the `Text` property of the `Label` control if the application is running in light theme and white in dark theme.

```csharp
new Label().AppThemeBinding(Label.TextColorProperty, Colors.Black, Colors.White);
```

> [!NOTE]
> There is a more specific method when dealing with `Color` properties. `AppThemeColorBinding` will perform the same underlying behavior as `AppThemeBinding` but it requires a set of `Color` parameters.

For more information refer to the [Theming](../theming.md) documentation.

## Examples

You can find an example of these extension methods in action throughout the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/).

## API

You can find the source code for the `BindableObject` extension methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/BindableObjectExtensions.cs).
