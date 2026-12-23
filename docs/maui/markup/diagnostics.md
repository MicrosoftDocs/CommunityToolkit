---
title: Markup diagnostics - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: "The build-time diagnostics of the C# Markup package, MCTM001 to MCTM004, MCTM006 to MCTM008 and MCTM010, with the fix for each case."
ms.date: 12/23/2026
---

# Markup diagnostics

The `CommunityToolkit.Maui.Markup` package checks your code while it builds. It reports typed bindings that cannot work or cannot write back, calls that set the wrong property, and controls that [`[GenerateMarkupExtensions]`](generate-markup-extensions.md) can't fully cover. It also suggests Markup methods in place of object initializers. Each message says what to change, and its help link opens the matching section on this page.

## All diagnostics

| ID | Severity | What it reports | How to fix | Code fix |
| -- | -------- | ------------ | ---------- | -------- |
| [`MCTM001`](#mctm001) | Error | A typed binding's `getter` takes a type that the `BindingContext` can never be. | Make the `getter` take the `BindingContext`'s type, pass the object to bind to as `source`, or set the `BindingContext` you meant. | Yes, two |
| [`MCTM002`](#mctm002) | Error | A typed binding in a `DataTemplate` subclass takes a type that the template's items can never be. | Make the `getter` take the item type, or use a template and an `ItemsSource` that match. | Yes, two, when the error is on the binding |
| [`MCTM003`](#mctm003) | Warning | A C# Markup method sets a property that your control replaces. | Use `Set`. For a property of a base class outside .NET MAUI, you can also opt the control in. | No |
| [`MCTM004`](#mctm004) | Warning | A C# Markup method applies to your control but doesn't set its property. | Set the property directly, or use the call in the message. | No |
| [`MCTM006`](#mctm006) | Warning | `[GenerateMarkupExtensions]` generated nothing. | Depends on the reason in the message. | No |
| [`MCTM007`](#mctm007) | Info | An object initializer sets properties that Markup methods can set. | Run the code fix. | Yes |
| [`MCTM008`](#mctm008) | Error | A typed binding's `getter` returns the item itself, and the binding is asked to write back. | Remove the `setter`, or use `mode: BindingMode.OneWay`. | Yes |
| [`MCTM010`](#mctm010) | Warning | A typed binding should write back to its source, but can't. | Pass a `setter` or `convertBack`, or use `mode: BindingMode.OneWay`. | Yes |

## Typed bindings

### MCTM001

**Typed binding's BindingContext can never be the getter's type** (Error, category `Usage`)

Message: `The {0} takes '{1}', but the BindingContext here is '{2}' ({3}), which can never be '{1}', so the binding throws InvalidOperationException; take '{2}' instead, or pass the '{1}' to bind to as {4}`

- `{0}`: the method and its getter parameter, such as `Bind getter` or `BindCommand parameterGetter`.
- `{1}`: the type the `getter` takes.
- `{2}`: the type of the `BindingContext`.
- `{3}`: where the `BindingContext` comes from.
- `{4}`: `source` or `parameterSource`.

For example:

`The Bind getter takes 'NewsDetailViewModel', but the BindingContext here is 'SettingsViewModel' (set by the BaseContentPage<SettingsViewModel> constructor), which can never be 'NewsDetailViewModel', so the binding throws InvalidOperationException; take 'SettingsViewModel' instead, or pass the 'NewsDetailViewModel' to bind to as source`

A typed `Bind`, `BindCommand`, `BindTapGesture` or `BindSwipeGesture` reads the `BindingContext` of the view it binds, unless you pass a `source`. At run time it throws an `InvalidOperationException` when that `BindingContext` is not `null` and is not the type the `getter` takes. The analyzer reports the same mistake at build time, when the code proves the type of the `BindingContext`. The error is on the type you wrote, and its message says where the `BindingContext` comes from.

The analyzer proves the type in these cases:

- The `BindingContext` is set in the object initializer of the view, or on a new local variable before `Bind` is called.
- A page or view sets its `BindingContext` in its constructor, or in the constructor of a base class in your project, and builds its `Content` there.
- The view is a child of a parent built in the same expression, and the parent has the `BindingContext`. The parent can take the view in its initializer, or with `.Content(...)` or `.Children(...)`.
- The view is in an inline `ItemTemplate` of a `CollectionView`, `CarouselView`, `ListView` or `BindableLayout`, and the item type of its `ItemsSource` can never be the type the `getter` takes.

For a class that derives from `DataTemplate`, see [`MCTM002`](#mctm002).

#### Set on the view

Example that triggers it:

```csharp
new Label { BindingContext = person }
    .Bind(Label.TextProperty, static (CompanyViewModel company) => company.Name);
```

How to fix it:

```csharp
new Label { BindingContext = person }
    .Bind(Label.TextProperty, static (PersonViewModel person) => person.Name);
```

#### Set in the constructor or the base constructor

Example that triggers it:

```csharp
public class SettingsPage : ContentPage
{
    public SettingsPage(SettingsViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new Entry()
            .Bind(Entry.TextProperty, static (NewsDetailViewModel detail) => detail.Title);
    }
}
```

How to fix it:

```csharp
public class SettingsPage : ContentPage
{
    public SettingsPage(SettingsViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new Entry()
            .Bind(Entry.TextProperty, static (SettingsViewModel settings) => settings.Title);
    }
}
```

The same applies when a base page, such as `BaseContentPage<TViewModel>`, sets the `BindingContext` from its constructor parameter, and the base page is in your project.

#### Inherited from a parent

Example that triggers it:

```csharp
new ContentPage
{
    BindingContext = person,
    Content = new VerticalStackLayout
    {
        new Label().Bind(Label.TextProperty, static (CompanyViewModel company) => company.Name)
    }
};
```

How to fix it:

```csharp
new ContentPage
{
    BindingContext = person,
    Content = new VerticalStackLayout
    {
        new Label().Bind(Label.TextProperty, static (PersonViewModel person) => person.Name)
    }
};
```

#### An item of the ItemsSource

Example that triggers it, where `Stories` is an `ObservableCollection<StoryModel>`:

```csharp
Content = new CollectionView
{
    ItemTemplate = new DataTemplate(() => new Label()
        .Bind(Label.TextProperty, static (CommentModel comment) => comment.Text))
}.Bind(ItemsView.ItemsSourceProperty, static (NewsViewModel viewModel) => viewModel.Stories);
```

How to fix it:

```csharp
Content = new CollectionView
{
    ItemTemplate = new DataTemplate(() => new Label()
        .Bind(Label.TextProperty, static (StoryModel story) => story.Title))
}.Bind(ItemsView.ItemsSourceProperty, static (NewsViewModel viewModel) => viewModel.Stories);
```

#### What the analyzer does not report

The analyzer reports only what your code shows. It stays silent when:

- you pass a `source` or a `parameterSource`, or the binding is on `BindableObject.BindingContextProperty`;
- you bind `OneWayToSource` without a `setter`, or with a converter, because Markup may create no binding then;
- the type may match, such as a `getter` that takes a class derived from the `BindingContext`'s declared type, or an interface that the `BindingContext`'s type may implement, or the `BindingContext` may be `null`;
- the view is built in a helper method or in a compiled control from another library, or the `BindingContext` is set later, for example in `OnAppearing`;
- you bind your own control, or a view you put in it, without setting the control's `BindingContext`, and the control sets its own in C# or XAML. It also stays silent when the control's XAML uses the deprecated `XamlC` or `Runtime` inflator, because it can't read that XAML;
- a page, view or layout sets its own `BindingContext` and adds its views with a `this.Content(...)` or `this.Children(...)` statement instead of `Content = ...`;
- the template comes from a `DataTemplateSelector`, from `new DataTemplate(typeof(...))` or from a variable, or its lambda has a `{ }` body, such as `() => { return new Label(); }`;
- the `CollectionView` or other items view is kept in a field, a property or a variable, because later code can give it other items;
- your own control declares the `ItemsSource` or `ItemTemplate` property itself, because the control can change the items before the template gets them;
- the page inherits the view model of its `Shell`, `NavigationPage`, `TabbedPage`, `FlyoutPage` or `Window`, because the binding is not checked until the page has its own.

It can still report a binding that works when a helper sets your own control's `BindingContext`, such as a view model locator that the control calls (`ViewModelLocator.Attach(this)`) or turns on in its XAML (`local:ViewModelLocator.AutoWireViewModel="True"`). Set the `BindingContext` in the control itself, or use `#pragma warning disable` around the reported call.

When the code hides a real mistake, the `InvalidOperationException` reports it at run time, when the `BindingContext` is set or the view is added to its parent, except in [the cases the run-time check skips](extensions/bindable-object-extensions.md#a-bindingcontext-of-the-wrong-type).

#### Code fixes

The light bulb offers these fixes only when the changed call compiles and is no longer reported:

- **`Change the binding's type to 'PersonViewModel'`** changes the type in the type argument, the lambda parameters of the `getter` and `setter`, and `nameof` in `handlers`. It is not offered when the `getter` reads a member that the new type lacks.

    ```csharp
    // Before
    new Label { BindingContext = person }
        .Bind(Label.TextProperty, static (CompanyViewModel company) => company.Name);

    // After
    new Label { BindingContext = person }
        .Bind(Label.TextProperty, static (PersonViewModel company) => company.Name);
    ```

- **`Pass 'this' as source`** adds `source:` (or `parameterSource:` for a `parameterGetter`) with an object that is in scope and has the type the `getter` takes. It offers up to three objects.

    ```csharp
    // Before, in a page whose BindingContext is a PersonViewModel
    Content = new Label().Bind(Label.TextProperty, static (SettingsPage page) => page.Greeting);

    // After
    Content = new Label().Bind(Label.TextProperty, static (SettingsPage page) => page.Greeting, source: this);
    ```

No code fix sets the `BindingContext`, because that changes every other binding on the view and its children.

#### Change the severity

`MCTM001` is an error by default. Change it in an `.editorconfig` file:

```ini
[*.cs]
dotnet_diagnostic.MCTM001.severity = warning
```

You can also add `MCTM001` to `<NoWarn>` in the project file, or use `#pragma warning disable MCTM001` around one call.

### MCTM002

**DataTemplate subclass's typed binding can never take the items it's given** (Error, category `Usage`)

This is [`MCTM001`](#mctm001)'s mistake in a view that a class derived from `DataTemplate` creates: a typed binding's `getter` takes a type that the template's items can never be, so the binding throws an `InvalidOperationException` at run time.

The analyzer knows the items where a new object of the class is the `ItemTemplate` of a `CollectionView`, `CarouselView`, `ListView` or `BindableLayout` with a typed `ItemsSource`, as for an inline template.

#### Where the error is

On the type in the binding, when the binding fits none of the places that use the template. The message is `MCTM001`'s:

`The Bind getter takes 'CommentModel', but the BindingContext here is 'StoryModel' (an item of the ItemsSource of the CollectionView that uses StoryDataTemplate in NewsPage), which can never be 'CommentModel', so the binding throws InvalidOperationException; take 'StoryModel' instead, or pass the 'CommentModel' to bind to as source`

On the `new` in the wrong place, when the binding fits another place, or the template is used where the analyzer can't tell the items, because changing the binding could break the other place. This error has its own message:

`StoryDataTemplate's Bind getter takes 'StoryModel', but each item of this CollectionView's ItemsSource is 'CommentModel', which can never be 'StoryModel', so the binding throws InvalidOperationException; use a DataTemplate whose bindings take 'CommentModel', or an ItemsSource of 'StoryModel' items`

The analyzer doesn't see a use in a `DataTemplateSelector` or a variable, so such a use doesn't move the error to the `new`.

#### When it appears

This error comes from building the project: the template and the page are usually in different files, so the analyzer checks them together at the end of the build. Your editor shows the error after a build. After a fix, build again to clear it.

In Visual Studio, **Start Debugging** (F5) and **Run Tests** skip analyzers by default. Choose **Build** > **Build Solution** to see the error, or set `<OptimizeImplicitlyTriggeredBuild>false</OptimizeImplicitlyTriggeredBuild>` in the project file.

To see the error without a build, turn on full-solution analysis:

- Visual Studio: **Tools** > **Options** > **Text Editor** > **C#** > **Advanced** > **Run background code analysis for** > **Entire solution**.
- Visual Studio Code: set `dotnet.backgroundAnalysis.analyzerDiagnosticsScope` to `fullSolution`.

#### The binding takes the wrong type

Example that triggers it, where `Stories` is an `ObservableCollection<StoryModel>`:

```csharp
class StoryDataTemplate() : DataTemplate(CreateLabel)
{
    static Label CreateLabel() => new Label()
        .Bind(Label.TextProperty, static (CommentModel comment) => comment.Text);
}

// In a page
Content = new CollectionView()
    .ItemTemplate(new StoryDataTemplate())
    .Bind(ItemsView.ItemsSourceProperty, static (NewsViewModel viewModel) => viewModel.Stories);
```

How to fix it:

```csharp
class StoryDataTemplate() : DataTemplate(CreateLabel)
{
    static Label CreateLabel() => new Label()
        .Bind(Label.TextProperty, static (StoryModel story) => story.Title);
}
```

#### The template is used with the wrong items

Example that triggers it, where `Stories` is an `ObservableCollection<StoryModel>` and `Comments` is an `ObservableCollection<CommentModel>`:

```csharp
class StoryDataTemplate() : DataTemplate(CreateLabel)
{
    static Label CreateLabel() => new Label()
        .Bind(Label.TextProperty, static (StoryModel story) => story.Title);
}

// In a page
Content = new VerticalStackLayout
{
    new CollectionView()
        .ItemTemplate(new StoryDataTemplate())
        .Bind(ItemsView.ItemsSourceProperty, static (NewsViewModel viewModel) => viewModel.Stories),

    new CollectionView()
        .ItemTemplate(new StoryDataTemplate()) // The error is here: these items are comments
        .Bind(ItemsView.ItemsSourceProperty, static (NewsViewModel viewModel) => viewModel.Comments)
};
```

How to fix it, with a template for the comments:

```csharp
class CommentDataTemplate() : DataTemplate(CreateLabel)
{
    static Label CreateLabel() => new Label()
        .Bind(Label.TextProperty, static (CommentModel comment) => comment.Text);
}

// In the second CollectionView
.ItemTemplate(new CommentDataTemplate())
```

#### What MCTM002 does not report

The analyzer follows the method that the class passes to `DataTemplate`, or a lambda without a `{ }` body. In addition to [what the analyzer does not report](#what-the-analyzer-does-not-report) for any binding, it stays silent when the template's class:

- derives from your own base template, or runs code in its constructor;
- creates the view in a method that has more than one `return`, or that keeps the view in a variable.

#### Code fixes

An error on the binding has the same two [code fixes](#code-fixes) as `MCTM001`. Neither is offered when the places that use the template give different item types. Even with one item type, an editor may not offer them, because the error comes from the build; the message says which type to use.

An error on a `new` has no code fix.

#### Change the severity

`MCTM002` is an error by default. Its severity is its own: changing `MCTM001`'s doesn't change it.

```ini
[*.cs]
dotnet_diagnostic.MCTM002.severity = warning
```

You can also add `MCTM002` to `<NoWarn>` in the project file, or use `#pragma warning disable MCTM002` around the line with the error.

### MCTM008

**Typed binding can't write back the item itself** (Error, category `Usage`)

A `getter` that returns the item itself, such as `static (string tag) => tag`, only reads, like `{Binding .}` in XAML. There is no property to write to. `MCTM008` reports a call that asks this binding to write back.

It has one of these messages:

- `The {0} returns the item itself, which nothing can write back, so this call throws at run time. Remove the {1}.` The call passes a `setter` or `parameterSetter`.
- `The {0} returns the item itself, which nothing can write back, so {1}. Use {2}: BindingMode.OneWay.` The call passes `BindingMode.TwoWay` or `BindingMode.OneWayToSource`. `{1}` is `the control only shows the value` or `the binding does nothing`.

Examples that trigger it, in a template whose items are strings:

```csharp
new Entry()
    .Bind(Entry.TextProperty, static (string tag) => tag, mode: BindingMode.TwoWay);

new Entry()
    .Bind(Entry.TextProperty,
            getter: static (string tag) => tag,
            setter: static (string tag, string? text) => { });
```

How to fix them, when the control only needs to show the item:

```csharp
new Entry()
    .Bind(Entry.TextProperty, static (string tag) => tag, mode: BindingMode.OneWay);
```

To let the user edit the value, make the items a class with a property, and bind that property:

```csharp
new Entry()
    .Bind(Entry.TextProperty, static (TagViewModel tag) => tag.Name);
```

#### MCTM008 code fixes

- **`Remove the setter`**, or **`Remove the setter and use mode: BindingMode.OneWay`** when the property writes back.
- **`Only read with mode: BindingMode.OneWay`**.

A `parameterSetter` or `parameterBindingMode` gets the same fixes under its own name.

#### When to suppress MCTM008

Don't suppress it for a `setter`, because the call throws. With an explicit mode the binding only reads, or does nothing for `OneWayToSource`, so passing `BindingMode.OneWay` is clearer than suppressing.

### MCTM010

**Typed binding can't write back** (Warning, category `Usage`)

Message: `This binding should write back, but {0}, so {1}. {2}`

- `{0}`: why it can't write back.
- `{1}`: `the control only shows the value` or `the binding does nothing`. For a view model of another project: `the control may only show the value` or `the binding may do nothing`.
- `{2}`: what to change.

It appears when a binding should write back and has no way to: the property is .NET MAUI's own and two-way or one-way-to-source by default, or you pass `BindingMode.TwoWay` or `BindingMode.OneWayToSource`. At run time nothing throws, as described in [When Markup can't write](extensions/bindable-object-extensions.md#when-markup-cant-write).

#### A getter Markup can't write

`Markup can't write to PersonViewModel.FullName`, where `FullName` is get-only:

```csharp
new Entry()
    .Bind(Entry.TextProperty, static (PersonViewModel vm) => vm.FullName);
```

How to fix it: pass a `setter` with your own write logic, or only read:

```csharp
new Entry()
    .Bind(Entry.TextProperty, static (PersonViewModel vm) => vm.FullName, mode: BindingMode.OneWay);
```

For what counts as writable, see [What Markup can write](extensions/bindable-object-extensions.md#what-markup-can-write).

When the `getter` reads something other than its parameter, such as a captured variable, the message says to read the value from the parameter.

#### A setter the build doesn't see

`the build sees no setter of LibraryViewModel.Name that your code can use`, where `LibraryViewModel` belongs to another project or library.

The message says that the control *may* only show the value, because Markup also writes another project's `internal` setter, which the build can't see.

How to fix it: give the property a public setter, pass a `setter`, or pass `mode: BindingMode.OneWay`. If the property has an `internal` setter, the binding already writes back: make that setter public, or suppress the warning.

#### A getter that converts the member

`the getter converts PersonViewModel.Kind to another type, which Markup can't undo`:

```csharp
new Picker()
    .Bind(Picker.SelectedIndexProperty, static (PersonViewModel vm) => (int)vm.Kind);
```

How to fix it: pass a `setter` that converts the value back, or pass `mode: BindingMode.OneWay`.

#### A convert without a convertBack

`there is a convert and no convertBack`, or `there is a convert, and neither a setter nor a convertBack`:

```csharp
new Entry()
    .Bind(Entry.TextProperty,
            getter: static (PersonViewModel vm) => vm.FirstName,
            convert: static (string? name) => name?.ToUpperInvariant());
```

How to fix it: add a `convertBack`, or pass `mode: BindingMode.OneWay`.

#### Handlers without a setter

`there is no setter, which the overloads with handlers need`:

```csharp
new Entry()
    .Bind(Entry.TextProperty,
            getter: static (PersonViewModel vm) => vm.FirstName,
            handlers: [(static vm => vm, nameof(PersonViewModel.FirstName))]);
```

How to fix it: pass a `setter`, or pass `mode: BindingMode.OneWay`.

#### The item itself on a two-way property

`the getter returns the item itself, which nothing can write back`:

```csharp
new Entry()
    .Bind(Entry.TextProperty, static (string tag) => tag);
```

How to fix it: pass `mode: BindingMode.OneWay`, or bind a property of the item.

#### What MCTM010 does not report

- A property of your app or of another library that is two-way only by default. Markup writes a `Trace.TraceWarning` at run time instead, except in the overloads that take `handlers`, and for a `getter` that returns the item itself.
- A `converter` whose `ConvertBack` doesn't write. The build can't see inside it.
- A `getter` or `convert` that isn't written in the call, or a mode that isn't a constant.
- A control property that only .NET MAUI can set, such as `VisualElement.Width`, when no `setter` can be passed either.

#### MCTM010 code fixes

The light bulb offers a fix only when the changed call compiles without new warnings and is no longer reported:

- **`Pass a setter that writes back`**, when your code at the call can write what the `getter` reads. For example:

    ```csharp
    // Before
    new Entry()
        .Bind(Entry.TextProperty,
                static (PersonViewModel vm) => vm.FirstName,
                [(static vm => vm, nameof(PersonViewModel.FirstName))]);

    // After
    new Entry()
        .Bind(Entry.TextProperty,
                static (PersonViewModel vm) => vm.FirstName,
                [(static vm => vm, nameof(PersonViewModel.FirstName))],
                setter: static (vm, value) => { if (value is not null) vm.FirstName = value; });
    ```

- **`Only read with mode: BindingMode.OneWay`**, when the property can be bound `OneWay`.

With `OneWay`, a value that your code sets on the control stays, and the control no longer shows the source's next value. The same happens when the user changes a `Slider`, a `Stepper`, the selection of a `CollectionView` or a `RadioButtonGroup`, `SearchHandler.Query`, or `IsOpen` of a `DatePicker`, `TimePicker` or `Picker`. The fix's title says so for these controls. A `OneWayToSource` binding showed nothing, and starts to show the source's value.

#### When to suppress MCTM010

Suppress it when the `TwoWay` binding is what you want although it can't write back. For example, `IsLoading` is get-only here, and your page starts the spinner with `refreshView.IsRefreshing = true`. A `TwoWay` binding stops the spinner when `IsLoading` changes to `false`. A `OneWay` one never does.

```csharp
#pragma warning disable MCTM010
var refreshView = new RefreshView()
    .Bind(RefreshView.IsRefreshingProperty, static (FeedViewModel vm) => vm.IsLoading);
#pragma warning restore MCTM010
```

## Replaced properties

### MCTM003

`Markup's Margin() sets 'View.Margin', not 'Popup.Margin'. Use .Set(Popup.MarginProperty, value).`

The control replaces a property of its base class with `new`. C# Markup's method for the base class still compiles on the control, and sets the property that the control replaced. The control's own property doesn't change.

**Fix:** set the control's own property, the way the message says:

```csharp
// Bad: sets View.Margin
new Popup().Margin(5);

// Good: sets Popup.Margin
new Popup().Set(Popup.MarginProperty, new Thickness(5));
```

If the replaced property belongs to a base class outside .NET MAUI, you can opt the control in instead. The same call then sets the control's own property:

```csharp
[assembly: GenerateMarkupExtensions(typeof(SfButton))]

new SfButton().CornerRadius(8); // Sets SfButton.CornerRadius, not ButtonBase.CornerRadius
```

If a UI library grants `InternalsVisibleTo` to your app, opt the control in [in the library's project too](generate-markup-extensions.md#ui-libraries).

If you want to set the base class's property, say so with a cast:

```csharp
((View)popup).Margin(5);
```

A control that declares its own `BindableProperty` field and assigns the base class's `BindableProperty` to it is reported too, although the call works. Use the same cast there.

## GenerateMarkupExtensions

These are reported at the [`[GenerateMarkupExtensions]`](generate-markup-extensions.md) attribute.

### MCTM004

`Markup's Size() doesn't set 'Badge.Size'. Set the property directly or use .Set(Badge.SizeProperty, value).`

A C# Markup method with the property's name already applies to the control, so none was generated. The call compiles, but it sets something else or throws.

```csharp
using CommunityToolkit.Maui.Markup;

namespace MyApp;

[GenerateMarkupExtensions] // MCTM004
public class Badge : Label
{
    public static readonly BindableProperty SizeProperty =
        BindableProperty.Create(nameof(Size), typeof(double), typeof(Badge), 12.0);

    public double Size
    {
        get => (double)GetValue(SizeProperty);
        set => SetValue(SizeProperty, value);
    }
}
```

**Fix:** set the property the way the message says:

```csharp
// Bad: sets the width and height to 24
new Badge().Size(24);

// Good: sets Badge.Size
new Badge().Set(Badge.SizeProperty, 24.0);
```

The message names `.Invoke(...)` instead of `Set` when the property has no public `BindableProperty` field.

It's also reported for `Text`, `FontSize` and the other names that C# Markup looks up, when the control's property has no public `BindableProperty` field. C# Markup's method then throws.

### MCTM006

`No methods were generated for 'Label': Markup itself provides the methods for MAUI's controls`

| Reason in the message | What to do |
|---|---|
| name the control, as in [assembly: GenerateMarkupExtensions(typeof(MyControl))] | Pass the control's type to the assembly attribute |
| it isn't a class | Name a control |
| Markup itself provides the methods for MAUI's controls | Remove the attribute |
| it has type parameters, so opt in a class that derives from it or a closed type such as typeof(MyControl\<string\>) | Name a closed type |
| generated code can't access it, so make it public or internal | Change the class's accessibility |
| its source declares no settable property that needs a method | Remove the attribute. If its properties come from another source generator, use `Set`, or opt the control in from another project that references it |
| its properties hide those of MAUI, so use .Set(property, value) | Remove the attribute, and use `Set` |

```csharp
using CommunityToolkit.Maui.Markup;

[assembly: GenerateMarkupExtensions(typeof(Label))] // MCTM006
```

## Object initializers

### MCTM007

**Use Markup methods instead of an object initializer** (Info, category `Usage`)

`MCTM007` suggests Markup's fluent methods where an object initializer sets properties that they can set. It's a suggestion, not an error. Object initializers are standard C# and keep working.

It appears on the `new` of the object, with one of these messages:

- `Set the properties of '{0}' with Markup methods instead of an object initializer`
- `Set '{1}' of '{0}' with Markup methods`, when some properties stay in the initializer

`{0}` is the type of the object, and `{1}` lists the properties that move.

The editor shows it, but `dotnet build` doesn't list it unless you [raise its severity](#turn-mctm007-off-or-raise-it).

#### An object that converts completely

Before:

```csharp
Content = new VerticalStackLayout
{
    Spacing = 12,
    Padding = 16,
    Children =
    {
        new Label { Text = "Name", FontSize = 18 },
        new Entry { Placeholder = "Your name", HeightRequest = 40 }
    }
};
```

After:

```csharp
Content = new VerticalStackLayout()
    .Spacing(12)
    .Padding(16)
    .Children(
        new Label().Text("Name").FontSize(18),
        new Entry().Placeholder("Your name").Height(40));
```

The fix keeps the order of the properties, and converts the objects inside too. Views that are listed directly in a layout also move: `new Grid { first, second }` becomes `new Grid().Children(first, second)`.

Some methods have another name than the property: `HeightRequest = 40` becomes `.Height(40)`, and `HorizontalOptions = LayoutOptions.Center` becomes `.CenterHorizontal()`.

A new `FormattedString` that holds only spans passes them to the method: `FormattedText = new FormattedString { Spans = { first, second } }` becomes `.FormattedText(first, second)`.

On a control that you [opted in](generate-markup-extensions.md), [the methods that C# Markup already has](generate-markup-extensions.md#names-that-c-markup-already-has), such as `Text` and `TextColor`, set the bindable property. Code that you added to the property's setter doesn't run, as with a XAML binding or style. Put such code in the `propertyChanged` of the `BindableProperty`.

#### Rows and columns of a Grid

The fix also moves a `Grid`'s rows and columns to [`RowDefinitions` and `ColumnDefinitions`](extensions/grid-extensions.md#rows-and-columns).

Before:

```csharp
Content = new Grid
{
    RowDefinitions = { new RowDefinition { Height = GridLength.Auto }, new RowDefinition() },
    ColumnDefinitions = Columns.Define(80, Star),
    RowSpacing = 8,
    ColumnSpacing = 8
};
```

After:

```csharp
Content = new Grid()
    .RowDefinitions(Auto, Star)
    .ColumnDefinitions(80, Star)
    .RowSpacing(8)
    .ColumnSpacing(8);
```

- `RowDefinitions = { ... }` adds rows, so it converts on .NET MAUI's own `Grid` only. A class that derives from `Grid` may add rows in its constructor, and the method would replace them.
- `= Rows.Define(...)`, `= new RowDefinitionCollection { ... }`, `= new() { ... }` and `= [...]` replace the rows, so they convert on derived classes too.
- The fix writes lengths when each element is only a length: `new RowDefinition()`, `new RowDefinition(x)` or `new RowDefinition { Height = x }`. With a variable, a name or a binding among them, `= { ... }` stays as it is, and a new collection moves as it is: `.RowDefinitions(new RowDefinitionCollection { named })`.
- It writes `Auto`, `Star` and `Stars(2)` where `using static CommunityToolkit.Maui.Markup.GridRowsColumns;` makes them available, and otherwise `GridLength.Auto` and so on. It never adds a `using`.
- Columns work the same way. Comments between the definitions stay.

#### An object that converts partly

In this example, `SectionLayout` is your own layout, and its `Title` property has no Markup method:

```csharp
class SectionLayout : VerticalStackLayout
{
    public string? Title { get; set; }
}
```

Before:

```csharp
Content = new SectionLayout
{
    Title = "Profile",
    Padding = 16,
    Children = { new Label { Text = "Name" } }
};
```

After:

```csharp
Content = new SectionLayout
{
    Title = "Profile"
}
.Padding(16)
.Children(new Label().Text("Name"));
```

`Title` stays in the initializer. The properties after it move, because `Children` moves with them. When neither `Children` nor `Content` would move, an object that can only convert partly gets no suggestion.

#### How to run the MCTM007 fix

- **One object:** choose **Use Markup methods** from the light bulb. It converts the object, and every object inside it that has a suggestion too.
- **Many objects:** use Fix All on a file, a project or the solution.
- **Command line:** run `dotnet format` on your app's project:

    ```console
    dotnet format analyzers <your app's project> --diagnostics MCTM007 --severity info
    ```

#### When MCTM007 stays silent

You get no suggestion when:

- **A property has no Markup method**, unless the object can [convert partly](#an-object-that-converts-partly). So one control gets a suggestion and the next one doesn't. Here, `PriceLabel` is your own control, and its `Currency` property has no Markup method:

    ```csharp
    var total = new Label { Text = "Total" }; // Suggestion
    var price = new PriceLabel { Text = "9.99", Currency = "EUR" }; // No suggestion
    ```

    Some .NET MAUI properties have no Markup method either, and behave the same way.
- **A property without a method comes after one that has a method.** Moving the first one would change the order in which the properties are set.
- **The initializer, or a call after it, contains `#if`, `#pragma` or `#region`.**
- **A list belongs to a property that has a setter**, such as `Points = { ... }` on a `Polygon`, unless the object can [convert partly](#an-object-that-converts-partly). A method could replace the list instead of adding to it. [Rows and columns of a `Grid`](#rows-and-columns-of-a-grid) are the exception.
- **C# Markup's method isn't the right one for the property**, unless the object can [convert partly](#an-object-that-converts-partly):
    - Your code has its own extension method with that name, or the control has its own method, event or delegate with it. The new call could use yours.
    - The control replaces a .NET MAUI property with `new`. The method would set the .NET MAUI property.
    - The method does something else, such as `Scale`, which sets `ScaleX` and `ScaleY`.
    - The method is obsolete, such as the text alignment methods of an `EntryCell`.
- **A view in a list reads `BindingContext`, `IsEnabled`, `InputTransparent` or `Parent` of another view in that list.** Inside `Children(...)`, the other view has no parent yet.
- **The code isn't an object initializer**, such as `label.Text = "Name";`, `grid.Add(view);` or `Grid.SetRow(view, 1);`.
- **The file doesn't import `CommunityToolkit.Maui.Markup`** with a `using` or `global using` directive.

#### Reading Content back can warn

After the conversion, the compiler no longer knows that `Content` has a value. Code that reads it back can get warning CS8602:

```csharp
var label = new Label();
var border = new Border().Content(label);

border.Content.IsVisible = false; // Warning CS8602
label.IsVisible = false; // No warning
```

Use the variable that holds the view.

#### Turn MCTM007 off or raise it

Set its severity in an `.editorconfig` file. Use `none` to turn it off, or `warning` to see it in every build:

```ini
[*.cs]
dotnet_diagnostic.MCTM007.severity = none
```

## Suppress a diagnostic

In code, around the line that is reported:

```csharp
using CommunityToolkit.Maui.Markup;

#pragma warning disable MCTM006
[assembly: GenerateMarkupExtensions(typeof(Label))]
#pragma warning restore MCTM006
```

In `.editorconfig`:

```ini
[*.cs]
dotnet_diagnostic.MCTM006.severity = none
```

In the project file:

```xml
<PropertyGroup>
  <NoWarn>$(NoWarn);MCTM006</NoWarn>
</PropertyGroup>
```

## Related

- [A `BindingContext` of the wrong type](extensions/bindable-object-extensions.md#a-bindingcontext-of-the-wrong-type): the cases the run-time check skips.
- [`RemoveTypedBinding`](extensions/bindable-object-extensions.md#removetypedbinding): removes a typed binding and its check.
- [What Markup can write](extensions/bindable-object-extensions.md#what-markup-can-write): the members a typed binding writes back to.
