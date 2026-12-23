---
title: BindableObject extensions - .NET MAUI Community Toolkit
author: bijington
description: The BindableObject extensions provide a series of extension methods that support configuring Bindings on a BindableObject.
ms.date: 12/23/2026
---

# BindableObject extensions

The `BindableObject` extensions provide a series of extension methods that support configuring `Binding`s on a `BindableObject`.

> [!NOTE]
> The typed `Bind`, `BindCommand` and gesture methods that take a `getter` are trim-safe and NativeAOT-safe. They build the .NET MAUI compiled binding (`TypedBinding<TSource, TProperty>`), instead of a string-path `Binding`, so the trimmer keeps everything they use. Bindings that take a `string` path are not trim-safe.

The extensions offer the following methods:

## Bind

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

A two-way binding also writes what the user enters back to the view model. You don't need a `setter`:

```csharp
new Entry()
    .Bind(Entry.TextProperty,
            getter: static (RegistrationViewModel vm) => vm.RegistrationCode)
```

Markup writes back when both of these are true:

- The binding writes to its source: the property is two-way by default, such as `Entry.Text`, or you pass `mode: BindingMode.TwoWay` or `mode: BindingMode.OneWayToSource`.
- [Markup can write](#what-markup-can-write) the property or field that the `getter` reads.

Pass a `setter` when you want your own write logic, for example to trim the text:

```csharp
new Entry()
    .Bind(Entry.TextProperty,
            getter: static (RegistrationViewModel vm) => vm.RegistrationCode,
            setter: static (RegistrationViewModel vm, string? code) => vm.RegistrationCode = code?.Trim() ?? string.Empty)
```

The overloads that take [`handlers`](#computed-values-and-the-handlers-parameter) need a `setter` to write back.

##### What Markup can write

The `getter` has to read a property or a field, such as `vm.RegistrationCode` or `vm.NestedObject.Text`:

- A property needs a setter that is `public`, `internal` or `protected internal`, or at least as accessible as its getter. For example, a `private` property bound in its own class writes back. An `internal` setter also counts when it belongs to another project.
- The setter can't be `init`-only, and a field can't be `readonly`.
- When the member belongs to a `struct`, the property or field that holds the `struct` has to be writable too.

A public property with a private setter, `{ get; private set; }`, only shows the value, also when you bind it inside its own class. Pass a `setter` there.

A number is rounded to the member's type, such as an `int` bound to a `Stepper`:

```csharp
new Stepper()
    .Bind(Stepper.ValueProperty,
            getter: static (ViewModel vm) => vm.Quantity)
```

Markup doesn't write a value that the member can't hold.

Markup can't undo every conversion in a `getter`, for example an enum read as a number. Pass a `setter` that converts the value back:

```csharp
new Picker()
    .Bind(Picker.SelectedIndexProperty,
            getter: static (ViewModel vm) => (int)vm.Kind,
            setter: static (ViewModel vm, int index) => vm.Kind = (Kind)index)
```

A `getter` that returns the item itself, such as `static (Story story) => story`, only reads, like `{Binding .}` in XAML. Passing a `setter` with it throws an `InvalidOperationException`.

##### When Markup can't write

Some two-way bindings have nothing that Markup can write to, for example a get-only property, a `readonly` field or a captured variable. Then:

- Nothing throws. The control only shows the value. What the user enters stays in the control until the source's next change.
- A `OneWayToSource` binding does nothing.
- [`MCTM010`](../diagnostics.md#mctm010) warns at build time when the property is .NET MAUI's own, or when you pass the mode. With an explicit mode, a `getter` that returns the item itself is the error [`MCTM008`](../diagnostics.md#mctm008).
- The build can't know the default mode of other properties, such as your own control's. For a two-way one, Markup writes a message with `Trace.TraceWarning` at run time, once for each property and member. The overloads that take `handlers` write none, and neither does a `getter` that returns the item itself.

To only read, pass `mode: BindingMode.OneWay`.

#### Complex (Nested) Bindings Example

Using the below `ViewModel` class, we can create a nested two-way binding directly to `ViewModel.NestedObject.Text`:

```csharp
new Entry().Bind(
    Entry.TextProperty,
    getter: static (ViewModel vm) => vm.NestedObject.Text);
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
    .Bind(Slider.ValueProperty,
            getter: static (ViewModel vm) => vm.Volume);
```

When a limit is bound too, bind it first, then set the other limit, and bind the value last. An object initializer runs before `Bind`, so use `Invoke` to set the other limit:

```csharp
new Slider()
    .Bind(Slider.MaximumProperty,
            getter: static (ViewModel vm) => vm.MaximumVolume)
    .Invoke(static slider => slider.Minimum = -10)
    .Bind(Slider.ValueProperty,
            getter: static (ViewModel vm) => vm.Volume);
```

A `DatePicker` writes the date back without its time of day, even when nobody edits it. To only show the date, pass `mode: BindingMode.OneWay`.

#### A BindingContext of the wrong type

A typed binding reads the `BindingContext` of the view, or of a parent. It throws an `InvalidOperationException` when that `BindingContext` is not `null` and is not the type the `getter` takes. It throws when `Bind` is called, and again if the `BindingContext` changes later.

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

The default property to bind for an `Entry` is the text property. So the [two-way example](#two-way-binding) could be written as:

```csharp
new Entry()
    .Bind(static (RegistrationViewModel vm) => vm.RegistrationCode)
```

This overload also takes `convert` and `convertBack`:

```csharp
new Label()
    .Bind(static (RegistrationViewModel vm) => vm.RegistrationCode,
            convert: static (string? code) => $"Code: {code}")
```

The default property of some types is a command, for example `Button`, `ImageButton`, `RefreshView`, `SearchBar` and the gesture recognizers. Binding any other value to it throws an `ArgumentException`, so pass the property, such as `RefreshView.IsRefreshingProperty`.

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

A two-way binding writes back through the converter's `ConvertBack`. `TextCaseConverter` doesn't support it, so this sample only reads. The build can't see that a converter has no `ConvertBack`, so no diagnostic warns about it.

##### Inline conversion

```csharp
new Entry()
    .Bind(Entry.TextProperty,
            getter: static (RegistrationViewModel vm) => vm.RegistrationCode,
            convert: static (string? text) => text?.ToUpperInvariant() ?? string.Empty,
            convertBack: static (string? text) => text?.ToLowerInvariant() ?? string.Empty);
```

With `convert`, a two-way binding needs `convertBack` to write back. Without it, the binding acts as [when Markup can't write](#when-markup-cant-write).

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

## RemoveTypedBinding

The `RemoveTypedBinding` method removes a typed binding from a `BindableObject`, together with the write-back to the binding source and the `BindingContext` type check.

```csharp
var entry = new Entry()
    .Bind(Entry.TextProperty,
            getter: static (RegistrationViewModel vm) => vm.RegistrationCode);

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
