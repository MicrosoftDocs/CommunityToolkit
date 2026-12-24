---
title: Markup diagnostics - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: "The build-time diagnostics of the C# Markup package, MCTM001 to MCTM004, MCTM006 to MCTM008, MCTM010, MCTM012 and MCTM013, with the fix for each case."
ms.date: 12/24/2026
---

# Markup diagnostics

The `CommunityToolkit.Maui.Markup` package checks your code while it builds. It reports typed bindings that cannot work or can't do what they say, calls that set the wrong property, and controls that [`[GenerateMarkupExtensions]`](generate-markup-extensions.md) can't fully cover. It also suggests Markup methods in place of object initializers. Each message says what to change, and its help link opens the matching section on this page.

## All diagnostics

| ID | Severity | What it reports | How to fix | Code fix |
| -- | -------- | ------------ | ---------- | -------- |
| [`MCTM001`](#mctm001) | Error | A typed binding's `getter` takes a type that the `BindingContext` can never be. | Make the `getter` take the `BindingContext`'s type, pass the object to bind to as `source`, or set the `BindingContext` you meant. | Yes, two |
| [`MCTM002`](#mctm002) | Error | A typed binding in a `DataTemplate` subclass takes a type that the template's items can never be. | Make the `getter` take the item type, or use a template and an `ItemsSource` that match. | Yes, two, when the error is on the binding |
| [`MCTM003`](#mctm003) | Warning | A C# Markup method sets a property that your control replaces. | Use `Set`. For a property of a base class outside .NET MAUI, you can also opt the control in. | No |
| [`MCTM004`](#mctm004) | Warning | A C# Markup method applies to your control but doesn't set its property. | Set the property directly, or use the call in the message. | No |
| [`MCTM006`](#mctm006) | Warning | `[GenerateMarkupExtensions]` generated nothing. | Depends on the reason in the message. | No |
| [`MCTM007`](#mctm007) | Info | An object initializer sets properties that Markup methods can set. | Run the code fix. | Yes |
| [`MCTM008`](#mctm008) | Error | A typed binding call always throws at run time. | Name the property to bind, name a property in the `BindTwoWay` lambda, or remove the `setter`. | For most cases |
| [`MCTM010`](#mctm010) | Warning | `Bind` never writes back, although the binding says or implies that it does. | Use `BindTwoWay`, pass a `setter`, or use `mode: BindingMode.OneWay`. | Yes |
| [`MCTM012`](#mctm012) | Warning | `BindTwoWay` can't write to the source's property. | Make the setter accessible, or use `Bind`. | Yes |
| [`MCTM013`](#mctm013) | Warning | The control's property can't be bound two-way. | Use `Bind`, or `Bind` with a `setter`. | Yes |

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

A typed `Bind`, `BindTwoWay`, `BindCommand`, `BindTapGesture` or `BindSwipeGesture` reads the `BindingContext` of the view it binds, unless you pass a `source`. At run time it throws an `InvalidOperationException` when that `BindingContext` is not `null` and is not the type the `getter` takes. The analyzer reports the same mistake at build time, when the code proves the type of the `BindingContext`. The error is on the type you wrote, and its message says where the `BindingContext` comes from.

The analyzer proves the type in these cases:

- The `BindingContext` is set in the object initializer of the view, or on a new local variable before `Bind` is called.
- A page or view sets its `BindingContext` in its constructor, or in the constructor of a base class in your project, and builds its `Content` there, with `Content = ...` or `this.Content(...)`.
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
            .BindTwoWay(Entry.TextProperty, static (NewsDetailViewModel detail) => detail.Title);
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
            .BindTwoWay(Entry.TextProperty, static (SettingsViewModel settings) => settings.Title);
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
- Markup creates no binding, such as a `OneWayToSource` `Bind` without a `setter`;
- the type may match, such as a `getter` that takes a class derived from the `BindingContext`'s declared type, or an interface that the `BindingContext`'s type may implement, or the `BindingContext` may be `null`;
- the view is built in a helper method or in a compiled control from another library, or the `BindingContext` is set later, for example in `OnAppearing`;
- you bind your own control, or a view you put in it, without setting the control's `BindingContext`, and the control sets its own in C# or XAML. It also stays silent when the control's XAML uses the deprecated `XamlC` or `Runtime` inflator, because it can't read that XAML;
- your code calls something that could change the `BindingContext` first, such as a view model locator (`ViewModelLocator.Attach(this)`);
- the template comes from a `DataTemplateSelector`, from `new DataTemplate(typeof(...))` or from a variable, or its lambda has a `{ }` body, such as `() => { return new Label(); }`;
- the `CollectionView` or other items view is kept in a field, a property or a variable, because later code can give it other items;
- your own control declares the `ItemsSource` or `ItemTemplate` property itself, because the control can change the items before the template gets them;
- the page inherits the view model of its `Shell`, `NavigationPage`, `TabbedPage`, `FlyoutPage` or `Window`, because the binding is not checked until the page has its own.

When the code hides a real mistake, the `InvalidOperationException` reports it at run time, when the `BindingContext` is set or the view is added to its parent, except in [the cases the run-time check skips](extensions/bindable-object-extensions.md#a-bindingcontext-of-the-wrong-type).

#### Code fixes

The light bulb offers these fixes only when the changed call compiles and is no longer reported:

- **`Change the binding's type to 'PersonViewModel'`** changes the type in the type argument, the lambda parameters of the `getter`, `setter` and `sourceProperty`, and `nameof` in `handlers`. It is not offered when the `getter` reads a member that the new type lacks.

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

**Typed binding call throws at run time** (Error, category `Usage`)

The call always throws. It asks to write back and there is nothing to write to, or it names no control property and no default property takes the value.

#### Bind with a setter

A `getter` that returns the item itself, such as `static (string tag) => tag`, only reads, like `{Binding .}` in XAML. A `setter` can't work with it. This also applies to `parameterSetter` on commands and gestures.

Message: `The {getter} returns the item itself, which nothing can write back, so this call throws at run time. Remove the {setter}.`

```csharp
// Bad
new Entry()
    .Bind(Entry.TextProperty,
            getter: static (string tag) => tag,
            setter: static (string tag, string? text) => { });

// Good
new Entry()
    .Bind(Entry.TextProperty, static (string tag) => tag, mode: BindingMode.OneWay);
```

**Code fix:** `Remove the setter`. When the binding would still write back, as in this example, it's `Remove the setter and use mode: BindingMode.OneWay`.

#### BindTwoWay

`BindTwoWay` needs a lambda that names one property or field.

Message: `BindTwoWay needs a lambda that names one property or field, such as vm => vm.Name, but this one {reason}, so the call throws at run time. {advice}`

| Reason in the message | What to do | Code fix |
| -- | -- | -- |
| returns the item itself | Use `Bind` to only read it. | `Use Bind to only read` |
| reads an object from outside the lambda | Pass that object as `source`, or use `Bind` to only read it. | `Use Bind to only read` |
| converts the member to another type, such as `int` to `double` | Name the property without the conversion. An enum, a conversion that your own type defines, or a call that already converts needs `convert` and `convertBack` with its own type. | `Remove the cast`, when the property needs no converters, and `Use Bind to only read` |
| calculates a value | Name the property, and calculate in `convert` and `convertBack`. Pass the control's property too, if the call names none. | None |
| reads through an indexer, such as `vm.Names[0]` | Give the view model a property for it, or pass that object as `source`. | None |

The conversion can be one that C# adds itself, such as `convert: static (double value) => value` on an `int` property.

```csharp
// Bad
new Entry()
    .BindTwoWay(Entry.TextProperty, static (string tag) => tag);

// Good: bind a property of the item
new Entry()
    .BindTwoWay(Entry.TextProperty, static (TagViewModel tag) => tag.Name);
```

#### A default property that can't be bound

The default property of some controls is a command, as on `Button`, `SearchBar`, `RefreshView` and `SearchHandler`, and a layout has none. `Bind` or `BindTwoWay` without a property then always throws, unless the value is a command and the default property takes one. With `convert`, the value is what `convert` returns.

For example:

- `SearchBar's default property is SearchCommand, which BindTwoWay can't bind to 'Email', so the call throws at run time. Name the property, such as SearchBar.TextProperty.`
- `Grid has no default property, so this Bind call throws at run time. Name the property to bind.`

```csharp
// Bad
new SearchBar()
    .BindTwoWay(static (RegistrationViewModel vm) => vm.RegistrationCode);

// Good
new SearchBar()
    .BindTwoWay(SearchBar.TextProperty, static (RegistrationViewModel vm) => vm.RegistrationCode);

// Bad
new RefreshView()
    .Bind(static (FeedViewModel vm) => vm.IsRefreshing);

// Good
new RefreshView()
    .Bind(RefreshView.IsRefreshingProperty, static (FeedViewModel vm) => vm.IsRefreshing, mode: BindingMode.OneWay);
```

A type that your app [registers a default property](extensions/bindable-object-extensions.md#register-a-default-property) for isn't reported. Nothing is reported here when a referenced project or package uses the Markup package, because it could register one.

#### When to suppress MCTM008

Don't suppress it, because the call throws.

### MCTM010

**Bind never writes back** (Warning, category `Usage`)

`Bind` writes to the source only through a `setter`. `MCTM010` reports a `Bind` that should write back and never does. It isn't reported for commands and gestures.

| When | Message |
| -- | -- |
| No `setter`, and the .NET MAUI property is two-way by default | `Entry.Text is two-way by default, but this Bind has no setter, so a change in the control never reaches 'Email'. Use BindTwoWay, pass a setter, or only read with mode: BindingMode.OneWay.` |
| No `setter`, and `mode: BindingMode.TwoWay` | `This Bind asks for BindingMode.TwoWay, but has no setter, so a change in the control never reaches 'Email'. ...` |
| No `setter`, and `mode: BindingMode.OneWayToSource` | `This Bind asks for BindingMode.OneWayToSource, but has no setter, so it does nothing. Pass a setter.` |
| No `setter`, and the property is one-way to source by default | `VisualElement.Width only writes to the source by default, but this Bind has no setter, so it does nothing. Pass a setter.` |
| Two-way, with a `setter` and a `convert` but no `convertBack` | `This Bind has a convert but no convertBack, so its setter never runs. Pass a convertBack, or only read with mode: BindingMode.OneWay.` |

The message leaves out `Use BindTwoWay` when `BindTwoWay` couldn't write the property either, or when the call passes an option that `BindTwoWay` lacks, such as `stringFormat`. With a `convert` and no `convertBack`, it asks for both a `setter` and a `convertBack`. When the control gives back a number, date or time that the source can't take, a `setter` alone isn't enough, so it asks for `convert` and `convertBack` too. For a string or an object on `Picker.SelectedIndex`, it also names `Picker.SelectedItemProperty`. When the `getter` returns the item itself, the message names no property. It tells you to pass a source object with a property, or to only read.

```csharp
// Bad: what the user types is lost
new Entry()
    .Bind(Entry.TextProperty, static (PersonViewModel vm) => vm.FirstName);

// Good: read and write
new Entry()
    .BindTwoWay(Entry.TextProperty, static (PersonViewModel vm) => vm.FirstName);

// Good: only read
new Entry()
    .Bind(Entry.TextProperty, static (PersonViewModel vm) => vm.FirstName, mode: BindingMode.OneWay);
```

#### What MCTM010 does not report

A property of your app or of another library that is two-way only by default, because the build can't know its default. Markup writes a `Trace.TraceWarning` at run time instead, once for each control property and source property. The overloads that take `handlers` write none, and neither does a `getter` that returns the item itself.

#### MCTM010 code fixes

- **`Use BindTwoWay`**, when the call has nothing that `BindTwoWay` lacks. It adds the type to the lambda's parameter if it has none.
- **`Pass a setter that writes back`**.
- **`Only read with mode: BindingMode.OneWay`**. For a two-way binding it changes nothing at run time. A one-way-to-source binding then shows the source's value.

#### When to suppress MCTM010

You rarely need to. To only read, pass `mode: BindingMode.OneWay`.

### MCTM012

**BindTwoWay can't write to the source's property** (Warning, category `Usage`)

Message: `BindTwoWay can't write to '{property}': {reason}. {advice}`

The advice is `Give it a setter that this code can use, or use Bind to only read it.` When the code with the call can use the setter itself, as a class can use its own private setter, it's `Use Bind with a setter, or make the setter public or internal.`

The reason is one of these:

- it has no setter;
- its setter is `init`-only;
- its setter is `private`, `protected` or `private protected`;
- the field is `readonly`;
- the build sees no setter that this code can use, such as an `internal` setter in another project.

At run time nothing throws, and the control only shows the value.

```csharp
class PersonViewModel
{
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public string FullName => $"{FirstName} {LastName}";
}
```

```csharp
// Bad: FullName has no setter
new Entry()
    .BindTwoWay(Entry.TextProperty, static (PersonViewModel vm) => vm.FullName);

// Good
new Entry()
    .Bind(Entry.TextProperty, static (PersonViewModel vm) => vm.FullName, mode: BindingMode.OneWay);
```

A property isn't reported when [`BindTwoWay` can write it](extensions/bindable-object-extensions.md#what-bindtwoway-cant-write), such as a private property bound in its own class. An `override` with only a getter isn't reported when the base property has a setter.

#### A number, date or time that the source can't take

A control property that is a number gives back a number. An enum can't take it, and neither can an object. A string or an `object` can't take the position of an item, such as `Picker.SelectedIndex`.

`DatePicker.Date` gives back a `DateTime`, and `TimePicker.Time` a `TimeSpan`. A `DateOnly`, `TimeOnly` or `DateTimeOffset` can't take either one, and a `DateTime` can't take a time, nor a `TimeSpan` a date. A string or an `object` isn't reported for a date or a time.

Pass `convert` and `convertBack`, with the control's property if the call names none. For a string or an object on `Picker.SelectedIndex`, you can name `Picker.SelectedItemProperty` instead.

For example: `BindTwoWay can't write to 'City': Picker.SelectedIndex is a number. Name another property, such as Picker.SelectedItemProperty, or pass the control's property with convert and convertBack.`

```csharp
// Bad
new Picker()
    .BindTwoWay(static (ViewModel vm) => vm.City);

// Good
new Picker()
    .BindTwoWay(Picker.SelectedItemProperty, static (ViewModel vm) => vm.City);
```

For a `DateOnly Birthday` property, the message is `BindTwoWay can't write to 'Birthday': DatePicker.Date is a date. Pass the control's property, convert and convertBack.`

```csharp
// Bad
new DatePicker()
    .BindTwoWay(static (PersonViewModel vm) => vm.Birthday);

// Good
new DatePicker()
    .BindTwoWay(DatePicker.DateProperty,
            static (PersonViewModel vm) => vm.Birthday,
            convert: static date => (DateTime?)date.ToDateTime(TimeOnly.MinValue),
            convertBack: static date => DateOnly.FromDateTime(date ?? DateTime.Today));
```

#### MCTM012 code fixes

- **`Use Bind to only read`**. For a number, date or time, only when the control can show the value: an enum on a number, a `DateOnly` on a `DatePicker`, or a `TimeOnly` on a `TimePicker`.
- **`Use Bind with a setter`**, when the code with the call can use the setter.
- **`Bind Picker.SelectedItemProperty`**, for a string or an object on `Picker.SelectedIndex`.
- **`Make the setter of '{property}' accessible`**, when the setter is `private` or `protected` and is in your solution. It edits the class that declares the property, so it has no **Fix All**.

#### When to suppress MCTM012

Suppress it for an `internal` setter in another project. The binding does write it.

### MCTM013

**The control's property can't be bound two-way** (Warning, category `Usage`)

`BindTwoWay` is used on a property that the user can't change, or that is read-only. A call without a property is checked against the control's default property. For example, `Label`'s is `Text`, and `CollectionView`'s is `ItemsSource`, not `SelectedItem`.

#### The user can't change the property

Message: `The user can't change Label.Text, so BindTwoWay has nothing to write back to 'Email'. Use Bind. If your own code changes Label.Text, use Bind with a setter and mode: BindingMode.TwoWay.`

```csharp
// Bad
new Label()
    .BindTwoWay(Label.TextProperty, static (PersonViewModel vm) => vm.FirstName);

// Good
new Label()
    .Bind(Label.TextProperty, static (PersonViewModel vm) => vm.FirstName);
```

It's reported only when all of these are true:

- .NET MAUI declares the property, and it is one-way or one-time by default.
- The control is .NET MAUI's own type, not a subclass from your app or a library.
- The user and the platform don't change the property. These are the ones they do change, and they aren't reported: `CursorPosition` and `SelectionLength` of text inputs, `FlyoutPage.IsPresented`, `Window.X`, `Y`, `Width` and `Height`, `SelectableItemsView.SelectedItems`, `WebView.UserAgent` and `IndicatorView.Count`.
- The class that has the call doesn't set the property itself, for example with `label.Text = ...`, `SetValue` or a Markup method.

A two-way binding here can break an app. For example, with `IsEnabled` bound two-way, a disabled parent writes `false` to the view model, and the control stays disabled.

The analyzer stays silent when your app uses a newer major version of .NET MAUI than the one it knows.

**Code fix:** `Use Bind`. For a property that is one-time by default, it adds `mode: BindingMode.OneWay`, so the control keeps following the source.

When the call names no property, the message starts with the default property instead, such as `CollectionView's default property is ItemsSource, which the user can't change, ...`. For a `CollectionView`, a value that `ItemsSource` takes, such as a list, gets `Use Bind`. Any other value gets the fix `Bind CollectionView.SelectedItemProperty`, which binds the selected item.

#### The property is read-only

Message: `VisualElement.IsFocused is read-only, so BindTwoWay never shows 'IsEmailFocused' and overwrites it with the control's value. Use Bind with a setter, which only writes to 'IsEmailFocused'.`

```csharp
// Bad
new Entry()
    .BindTwoWay(VisualElement.IsFocusedProperty, static (ViewModel vm) => vm.IsEmailFocused);

// Good
new Entry()
    .Bind(VisualElement.IsFocusedProperty,
            getter: static (ViewModel vm) => vm.IsEmailFocused,
            setter: static (ViewModel vm, bool isFocused) => vm.IsEmailFocused = isFocused);
```

**Code fix:** `Use Bind with a setter`.

#### When to suppress MCTM013

Suppress it when something the analyzer can't see changes the property, such as a behavior or a custom handler.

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
- [What BindTwoWay can't write](extensions/bindable-object-extensions.md#what-bindtwoway-cant-write): the members that `BindTwoWay` writes.
