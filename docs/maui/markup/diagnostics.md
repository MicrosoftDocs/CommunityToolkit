---
title: C# Markup diagnostics - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: "What each C# Markup build message (MCTM...) means, why it appears, and how to fix or suppress it."
ms.date: 01/02/2027
---

# C# Markup diagnostics

The `CommunityToolkit.Maui.Markup` package checks your code while you build it, and reports code that can't work, code that doesn't do what it says, and code that could use C# Markup methods. Each message says what is wrong and how to fix it, and its help link opens the matching section on this page. There's nothing to install or turn on.

On this page, a *typed binding* is a `Bind`, `BindTwoWay`, `BindCommand`, `BindTapGesture` or `BindSwipeGesture` call that takes a lambda, and `getter` is that lambda. `BindTwoWay` calls it `sourceProperty`. The `setter` is the second lambda of `Bind`, which writes the user's change to the view model. See [Bindings](bindings.md).

## All diagnostics

| ID | Severity | What's wrong | How to fix | Code fix |
| -- | -------- | ------------ | ---------- | -------- |
| [`MCTM001`](#mctm001) | Error | A typed binding's `getter` takes a type that the `BindingContext` can never be. | Make the `getter` take the `BindingContext`'s type, pass the object to bind to as `source`, such as a [relative source](relative-bindings.md), or set the `BindingContext` you meant. | Yes, two |
| [`MCTM002`](#mctm002) | Error | A typed binding in a `DataTemplate` subclass takes a type that the template's items can never be. | Make the `getter` take the item type, pass the object to bind to as `source`, or use a template and an `ItemsSource` that match. | Yes, two, when the error is on the binding |
| [`MCTM003`](#mctm003) | Warning | A C# Markup method sets a property that your control replaces. | Use `Set`. For a property of a base class outside .NET MAUI, you can also opt the control in. | No |
| [`MCTM004`](#mctm004) | Warning | A C# Markup method applies to your control but doesn't set its property. | Set the property directly, or use the call in the message. | No |
| [`MCTM006`](#mctm006) | Warning | `[GenerateMarkupExtensions]` generated nothing. | Depends on the reason in the message. | No |
| [`MCTM007`](#mctm007) | Info | An object initializer sets properties that C# Markup methods can set. | Run the code fix. | Yes |
| [`MCTM008`](#mctm008) | Error | A typed binding that always throws an exception. | Name the property to bind, name a property in the lambda of `BindTwoWay`, or remove the `setter`. | In most cases |
| [`MCTM010`](#mctm010) | Warning | A `Bind` that looks two-way but never writes to the view model. | Use `BindTwoWay`, pass a `setter`, or add `mode: BindingMode.OneWay`. | Yes |
| [`MCTM011`](#mctm011) | Error | An async handler for an event that .NET MAUI doesn't wait for. | Set the value in a handler that isn't async. | Yes, when the code sets nothing below the first `await` |
| [`MCTM012`](#mctm012) | Warning | A `BindTwoWay` that can't write to the property of the view model. | Give the property a `set` that your code can use, pass `convert` and `convertBack`, or use `Bind`. | In most cases |
| [`MCTM013`](#mctm013) | Warning | A `BindTwoWay` on a property of the control that the user can't change. | Use `Bind`. | Yes |
| [`MCTM014`](#mctm014) | Error | A template creates something that its control can't show, or `Header`, `Footer` or `EmptyView` gets a template or a lambda. | Create a view, or use `HeaderTemplate`, `FooterTemplate` or `EmptyViewTemplate`. | Yes, for some cases |
| [`MCTM016`](#mctm016) | Warning | A lambda that chooses the template of each item creates a new template each time. | Keep the templates in fields, or use `TemplateSelector<TItem>`. | Yes, for some cases |
| [`MCTM017`](#mctm017) | Error | A style is for another control, such as a `Style<Label>` on a `Span`. | Use a style for this control. | Yes, for most styles |
| [`MCTM018`](#mctm018) | Error | A C# Markup method gets `null` where it doesn't allow it, such as `ItemTemplate(null)` on a `TabbedPage`. | Pass a value, or remove the call. | Yes, for some cases |
| [`MCTM019`](#mctm019) | Error | A call for `Shell` that makes .NET MAUI crash. | Set it where it works, or show a `ContentPage`. | Yes, for some cases |
| [`MCTM020`](#mctm020) | Warning | A `Shell` setting that .NET MAUI ignores on that object, on some or all platforms. | Set it where it works, or limit the call to those platforms. | Yes, for some cases |
| [`MCTM021`](#mctm021) | Error | `StaticResource` reads a resource of a type that doesn't fit. | Use a resource of the right type, or read this one as its own type. | Yes, for some cases |
| [`MCTM022`](#mctm022) | Warning | An `IsOpen` call that does nothing on Mac Catalyst. | Limit the call to the other platforms. | Yes, for some cases |
| [`MCTM023`](#mctm023) | Error | A menu gets an item that .NET MAUI can't show. | Use a `MenuFlyoutItem`. | Yes, for most code |

## MCTM001

**Typed binding's BindingContext can never be the getter's type** (Error, category `Usage`)

Message: `The {0} takes '{1}', but the BindingContext here is '{2}' ({3}), which can never be '{1}', so the binding throws InvalidOperationException; take '{2}' instead, or pass the '{1}' to bind to as {4}, such as {5} in an item template`

- `{0}`: the method and its lambda, such as `Bind getter`, `BindTwoWay sourceProperty` or `BindCommand parameterGetter`.
- `{1}`: the type the `getter` takes.
- `{2}`: the type of the `BindingContext`.
- `{3}`: where the `BindingContext` comes from.
- `{4}`: `source` or `parameterSource`.
- `{5}`: a source that can find the type, such as `Relative.AncestorBindingContext<NewsViewModel>()` for a view model, `Relative.Ancestor<ContentPage>()` for a page or view, or `Relative.Self` for the control itself.

For example:

`The Bind getter takes 'NewsDetailViewModel', but the BindingContext here is 'SettingsViewModel' (set by the BaseContentPage<SettingsViewModel> constructor), which can never be 'NewsDetailViewModel', so the binding throws InvalidOperationException; take 'SettingsViewModel' instead, or pass the 'NewsDetailViewModel' to bind to as source, such as Relative.AncestorBindingContext<NewsDetailViewModel>() in an item template`

A `Bind`, `BindTwoWay`, `BindCommand`, `BindTapGesture` or `BindSwipeGesture` with lambdas reads the `BindingContext` of the view it binds, unless you pass a `source`. At run time it throws an `InvalidOperationException` when that `BindingContext` is not `null` and is not the type the `getter` takes. The analyzer reports the same mistake at build time, when the code proves the type of the `BindingContext`. The error is on the type you wrote, and its message says where the `BindingContext` comes from.

The analyzer proves the type in these cases:

- The `BindingContext` is set on a new view with the `BindingContext` method or in its object initializer, or it's set on a new local variable, with the method or by assignment, before `Bind` is called.
- A page or view sets its `BindingContext` in its constructor, or passes it to the constructor of a base class in the same project, and builds its `Content` there. `this.Content(...)`, and `this.Children(...)` in a layout, work too.
- The view is a child of a parent built in the same expression, and the parent has the `BindingContext`.
- The view is in an inline `ItemTemplate` of a `CollectionView`, `CarouselView`, `ListView` or `BindableLayout`, and the item type of its `ItemsSource` can never be the type the `getter` takes.
- The view is in another inline [template](data-templates.md) whose binding context the code shows: a group header or footer, a `HeaderTemplate`, `FooterTemplate` or `EmptyViewTemplate`, or the `ControlTemplate` of a `ContentView`.
- The view is in a `Case` or `When` template of a `TemplateSelector<TItem>`, or in a template that the lambda of `ItemTemplateSelector` creates.

For a class that derives from `DataTemplate`, see [`MCTM002`](#mctm002).

### Set on the view

Example that triggers it:

```csharp
using CommunityToolkit.Maui.Markup;

new Label().BindingContext(person)
    .Bind(Label.TextProperty, static (CompanyViewModel company) => company.Name);
```

How to fix it:

```csharp
new Label().BindingContext(person)
    .Bind(Label.TextProperty, static (PersonViewModel person) => person.Name);
```

### Set in the constructor or the base constructor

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

The same applies when a base page sets the `BindingContext` from its constructor parameter, also when one base page passes it on to another:

```csharp
public abstract class BasePage : ContentPage
{
    protected BasePage(object viewModel)
    {
        BindingContext = viewModel;
    }
}

public abstract class BasePage<TViewModel>(TViewModel viewModel) : BasePage(viewModel)
    where TViewModel : class;

public class SettingsPage : BasePage<SettingsViewModel>
{
    public SettingsPage(SettingsViewModel viewModel) : base(viewModel)
    {
        Shell.SetNavBarIsVisible(this, false);

        // The error is here: the BindingContext is a SettingsViewModel
        Content = new Entry()
            .BindTwoWay(Entry.TextProperty, static (NewsDetailViewModel detail) => detail.Title);
    }
}
```

Other statements can come before the `Content`, such as `Shell.SetNavBarIsVisible(this, false)`, or a call to your own method that only sets the `Title`. The analyzer reads your methods, property setters and event handlers to see whether they could replace the `BindingContext`.

### Inherited from a parent

Example that triggers it:

```csharp
new ContentPage()
    .BindingContext(person)
    .Content(new VerticalStackLayout()
        .Children(
            new Label().Bind(Label.TextProperty, static (CompanyViewModel company) => company.Name)));
```

How to fix it:

```csharp
new ContentPage()
    .BindingContext(person)
    .Content(new VerticalStackLayout()
        .Children(
            new Label().Bind(Label.TextProperty, static (PersonViewModel person) => person.Name)));
```

### An item of the ItemsSource

Example that triggers it, where `Stories` is an `ObservableCollection<StoryModel>`:

```csharp
class NewsPage : ContentPage
{
    public NewsPage()
    {
        Content = new CollectionView()
            .ItemTemplate(() => new Label()
                .Bind(Label.TextProperty, static (CommentModel comment) => comment.Text))
            .Bind(
                CollectionView.ItemsSourceProperty,
                static (NewsViewModel viewModel) => viewModel.Stories);
    }
}
```

How to fix it:

```csharp
class NewsPage : ContentPage
{
    public NewsPage()
    {
        Content = new CollectionView()
            .ItemTemplate(() => new Label()
                .Bind(Label.TextProperty, static (StoryModel story) => story.Title))
            .Bind(
                CollectionView.ItemsSourceProperty,
                static (NewsViewModel viewModel) => viewModel.Stories);
    }
}
```

When the item should run a command of the page's view model, or read from it, pass a [relative source](relative-bindings.md). This also works in a template of a template selector:

```csharp
new CollectionView()
    .ItemTemplate(() => new Button()
        .Text("Share")
        .BindCommand(
            static (NewsViewModel viewModel) => viewModel.ShareCommand,
            source: Relative.AncestorBindingContext<NewsViewModel>(),
            parameterGetter: static (StoryModel story) => story))
    .Bind(CollectionView.ItemsSourceProperty, static (NewsViewModel viewModel) => viewModel.Stories);
```

### A case of a template selector

Example that triggers it, where `UserMessage` derives from `ChatMessage`:

```csharp
new CollectionView()
    .ItemTemplate(new TemplateSelector<ChatMessage>()
        .Case<UserMessage>(() => new Label()
            .Bind(Label.TextProperty, static (ChatViewModel viewModel) => viewModel.Title)));
```

How to fix it:

```csharp
new CollectionView()
    .ItemTemplate(new TemplateSelector<ChatMessage>()
        .Case<UserMessage>(() => new Label()
            .Bind(Label.TextProperty, static (UserMessage message) => message.Text)));
```

### What the analyzer does not report

The analyzer reports only what your code shows. It reports nothing in these cases:

- You pass a `source` or a `parameterSource`, or the binding is on `BindableObject.BindingContextProperty`.
- C# Markup creates no binding, such as with `BindingMode.OneWayToSource` and no `setter`.
- The type can match. For example, the `getter` takes a class that derives from the declared type of the `BindingContext`, or an interface that this type can implement.
- The `BindingContext` can be `null`, or it's set later, for example in `OnAppearing`.
- `this.BindingContext(viewModel).Content(...)` is one chain. Write `this.BindingContext(viewModel);` as its own statement.
- A helper method or a compiled control of another library builds the view.
- Code that runs while the page is built can replace the `BindingContext`. Examples are a view model locator (`ViewModelLocator.Attach(this)`), an attached property or a behavior that sets it, an override of `OnBindingContextChanged`, and a method, a control or an event handler that gives a view its own `BindingContext`.
- The analyzer can't read that code, because it's in a `virtual` method, or in another project or library that gets the page.
- The base page is in another project or library.
- You bind your own control, or a view that you put in it, without setting the control's `BindingContext`, and the control sets its own in C# or XAML. The same applies when the control's XAML uses the deprecated `XamlC` or `Runtime` inflator, because the analyzer can't read that XAML.
- The template comes from your own `DataTemplateSelector`, a `FuncDataTemplateSelector<TItem>`, a `DataTemplate<T>`, `new DataTemplate(typeof(...))` or a variable, or its lambda has a `{ }` body, such as `() => { return new Label(); }`.
- The view is in the `Default` template of a `TemplateSelector<TItem>`, in an `IndicatorTemplate`, in the `ItemTemplate` of a `TabbedPage`, or in the `ControlTemplate` of a page or a `RadioButton`.
- `Header`, `Footer` or `EmptyView` is a view, not data for its template.
- The `CollectionView` or other items view is in a field, a property or a variable, or a method returns it. Later code can then give it other items.
- Your own control declares the `ItemsSource` or `ItemTemplate` property itself. It can then change the items before the template gets them.
- The page inherits the view model of its `Shell`, `NavigationPage`, `TabbedPage`, `FlyoutPage` or `Window`, such as a page that you add with `Children`, `Flyout` or `Detail`. The binding isn't checked until the page has its own.

When the code hides a real mistake, the `InvalidOperationException` reports it at run time, when the `BindingContext` is set or the view is added to its parent, except in [the cases that the run-time check skips](bindings.md#a-binding-context-of-the-wrong-type).

### Code fixes

The light bulb offers these fixes only when the changed call compiles and is no longer reported:

- **`Change the binding's type to 'PersonViewModel'`** changes the type in the type argument, the lambda parameters of the `getter`, `setter` and `sourceProperty`, and `nameof` in `handlers`. It is not offered when the `getter` reads a member that the new type lacks, or when a template shows items of several types.

    ```csharp
    // Before
    new Label().BindingContext(person)
        .Bind(Label.TextProperty, static (CompanyViewModel company) => company.Name);

    // After
    new Label().BindingContext(person)
        .Bind(Label.TextProperty, static (PersonViewModel company) => company.Name);
    ```

- **`Pass 'this' as source`** adds `source:` (or `parameterSource:` for a `parameterGetter`) with something of the type that the `getter` takes: a [relative source](relative-bindings.md), as in **`Pass 'Relative.Self' as source`**, or an object that is in scope. It offers up to three, the relative source first. It offers `Relative.Self` when the `getter` takes the control's type, a base class of it or an interface that the control implements, such as `static (ITextInput input) => input.Text` on an `Entry`. In an item template, also of a template selector or for items of several types, and in a header, footer or group template, it offers `Relative.Ancestor` or `Relative.AncestorBindingContext` when you bind a control or another `Element`. It offers neither in an `EmptyViewTemplate`.

    ```csharp
    class SettingsPage : ContentPage
    {
        public SettingsPage()
        {
            BindingContext = new PersonViewModel();

            // Before
            Content = new Label()
                .Bind(Label.TextProperty, static (SettingsPage page) => page.Greeting);
        }

        public string Greeting => "Hello";
    }
    ```

    After the fix:

    ```csharp
    class SettingsPage : ContentPage
    {
        public SettingsPage()
        {
            BindingContext = new PersonViewModel();

            // After
            Content = new Label()
                .Bind(Label.TextProperty, static (SettingsPage page) => page.Greeting, source: this);
        }

        public string Greeting => "Hello";
    }
    ```

No code fix sets the `BindingContext`, because that changes every other binding on the view and its children.

### Change the severity

`MCTM001` is an error by default. Change it in an `.editorconfig` file:

```text
[*.cs]
dotnet_diagnostic.MCTM001.severity = warning
```

You can also add `MCTM001` to `<NoWarn>` in the project file, or use `#pragma warning disable MCTM001` around one call.

## MCTM002

**DataTemplate subclass's typed binding can never take the items it's given** (Error, category `Usage`)

This is [`MCTM001`](#mctm001)'s mistake in a view that a class derived from `DataTemplate` creates: a typed binding's `getter` takes a type that the template's items can never be, so the binding throws an `InvalidOperationException` at run time.

The analyzer knows the items where a new object of the class is the `ItemTemplate` of a `CollectionView`, `CarouselView`, `ListView` or `BindableLayout` with a typed `ItemsSource`, as for an inline template.

### Where the error is

On the type in the binding, when the binding fits none of the places that use the template. The message is `MCTM001`'s:

`The Bind getter takes 'CommentModel', but the BindingContext here is 'StoryModel' (an item of the ItemsSource of the CollectionView that uses StoryDataTemplate in NewsPage), which can never be 'CommentModel', so the binding throws InvalidOperationException; take 'StoryModel' instead, or pass the 'CommentModel' to bind to as source, such as Relative.AncestorBindingContext<CommentModel>() in an item template`

On the `new` in the wrong place, when the binding fits another place, or the template is used where the analyzer can't tell the items, because changing the binding could break the other place. This error has its own message:

`StoryDataTemplate's Bind getter takes 'StoryModel', but each item of this CollectionView's ItemsSource is 'CommentModel', which can never be 'StoryModel', so the binding throws InvalidOperationException; use a DataTemplate whose bindings take 'CommentModel', or an ItemsSource of 'StoryModel' items`

A use in a `Case`, `When` or `Default` of a `TemplateSelector<TItem>`, or in the lambda of `ItemTemplateSelector` or `FuncDataTemplateSelector<TItem>`, is a use where the analyzer can't tell the items. The analyzer doesn't see a use in your own `DataTemplateSelector` or through a variable, so such a use doesn't move the error to the `new`.

### When it appears

This error comes from building the project: the template and the page are usually in different files, so the analyzer checks them together at the end of the build. Your editor shows the error after a build. After a fix, build again to clear it.

In Visual Studio, **Start Debugging** (F5) and **Run Tests** skip analyzers by default. Choose **Build** > **Build Solution** to see the error, or set `<OptimizeImplicitlyTriggeredBuild>false</OptimizeImplicitlyTriggeredBuild>` in the project file.

To see the error without a build, turn on full-solution analysis:

- Visual Studio: **Tools** > **Options** > **Text Editor** > **C#** > **Advanced** > **Run background code analysis for** > **Entire solution**.
- Visual Studio Code: set `dotnet.backgroundAnalysis.analyzerDiagnosticsScope` to `fullSolution`.

### The binding takes the wrong type

Example that triggers it, where `Stories` is an `ObservableCollection<StoryModel>`:

```csharp
class StoryDataTemplate() : DataTemplate(CreateLabel)
{
    static Label CreateLabel() => new Label()
        .Bind(Label.TextProperty, static (CommentModel comment) => comment.Text);
}

class NewsPage : ContentPage
{
    public NewsPage()
    {
        Content = new CollectionView()
            .ItemTemplate(new StoryDataTemplate())
            .Bind(
                CollectionView.ItemsSourceProperty,
                static (NewsViewModel viewModel) => viewModel.Stories);
    }
}
```

How to fix it:

```csharp
class StoryDataTemplate() : DataTemplate(CreateLabel)
{
    static Label CreateLabel() => new Label()
        .Bind(Label.TextProperty, static (StoryModel story) => story.Title);
}
```

### The template is used with the wrong items

Example that triggers it, where `Stories` is an `ObservableCollection<StoryModel>` and `Comments` is an `ObservableCollection<CommentModel>`:

```csharp
class StoryDataTemplate() : DataTemplate(CreateLabel)
{
    static Label CreateLabel() => new Label()
        .Bind(Label.TextProperty, static (StoryModel story) => story.Title);
}

class NewsPage : ContentPage
{
    public NewsPage()
    {
        Content = new VerticalStackLayout()
            .Children(
                new CollectionView()
                    .ItemTemplate(new StoryDataTemplate())
                    .Bind(
                        CollectionView.ItemsSourceProperty,
                        static (NewsViewModel viewModel) => viewModel.Stories),

                new CollectionView()
                    .ItemTemplate(new StoryDataTemplate()) // The error: these items are comments
                    .Bind(
                        CollectionView.ItemsSourceProperty,
                        static (NewsViewModel viewModel) => viewModel.Comments));
    }
}
```

How to fix it, with a template for the comments:

```csharp
class CommentDataTemplate() : DataTemplate(CreateLabel)
{
    static Label CreateLabel() => new Label()
        .Bind(Label.TextProperty, static (CommentModel comment) => comment.Text);
}
```

In the second `CollectionView`, write `.ItemTemplate(new CommentDataTemplate())`.

### What MCTM002 does not report

The analyzer follows the method that the class passes to `DataTemplate`, or a lambda without a `{ }` body. In addition to [what the analyzer does not report](#what-the-analyzer-does-not-report) for any binding, it reports nothing in these cases:

- The class derives from your own base template, or runs code in its constructor.
- The class creates the view in a method that has more than one `return`, or that keeps the view in a variable.

### Code fixes

An error on the binding has the same two [code fixes](#code-fixes) as `MCTM001`. Neither is offered when the places that use the template give different item types. Even with one item type, an editor may not offer them, because the error comes from the build; the message says which type to use.

An error on a `new` has no code fix.

### Change the severity

`MCTM002` is an error by default. Its severity is its own: changing `MCTM001`'s doesn't change it.

```text
[*.cs]
dotnet_diagnostic.MCTM002.severity = warning
```

You can also add `MCTM002` to `<NoWarn>` in the project file, or use `#pragma warning disable MCTM002` around the line with the error.

## MCTM003

`Markup's Margin() sets 'View.Margin', not 'Popup.Margin'. Use .Set(Popup.MarginProperty, value).`

The control replaces a property of its base class with `new`. The C# Markup method for the base class still compiles on the control, but it sets the property that the control replaced. The control's own property doesn't change. When that property has no public `BindableProperty` field, the message says to set it directly. This example uses the `Popup` of the .NET MAUI Community Toolkit:

```csharp
using CommunityToolkit.Maui.Markup;
using CommunityToolkit.Maui.Views;

// Wrong: sets View.Margin
new Popup().Margin(5);

// Right: sets Popup.Margin
new Popup().Set(Popup.MarginProperty, new Thickness(5));
```

For a call with a `light` and a `dark` value, the message names `AppThemeBinding`, such as `Markup's TextColor() sets 'Label.TextColor', not 'Heading.TextColor'. Use .AppThemeBinding(Heading.TextColorProperty, light, dark).`

If the replaced property belongs to a base class outside .NET MAUI, you can also [opt the control in](generate-markup-extensions.md). The same call then sets the control's own property. If a UI library grants `InternalsVisibleTo` to your app, opt the control in [in the library's project too](generate-markup-extensions.md#ui-libraries).

A page that replaces a property such as `Title` is reported in the same way.

If you want to set the property of the base class, say so with a cast: `((View)popup).Margin(5);`. A control that declares its own `BindableProperty` field and assigns the `BindableProperty` of the base class to it is reported too, although the call works. Use the same cast there.

To suppress the warning, use `#pragma warning disable MCTM003`, or set `dotnet_diagnostic.MCTM003.severity = none` in `.editorconfig`.

## MCTM004

`Markup's Size() doesn't set 'Badge.Size'. Set the property directly or use .Set(Badge.SizeProperty, value).`

Your control has a property whose name a C# Markup method already has, so no method is generated for it. The call compiles, but it sets something else or throws an exception.

```csharp
[GenerateMarkupExtensions] // MCTM004
class Badge : Label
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

```csharp
// Wrong: sets the width and height to 24
new Badge().Size(24);

// Right: sets Badge.Size
new Badge().Set(Badge.SizeProperty, 24.0);
```

The message names `.Invoke(...)` instead of `Set` when the property has no public `BindableProperty` field. The warning is also reported for `Text`, `FontSize` and the other [names that C# Markup looks up](generate-markup-extensions.md#names-that-c-markup-already-has), when your property has no public `BindableProperty` field. The C# Markup method then throws a `NotSupportedException`.

To suppress the warning, when you never call the method that the message names, use `#pragma warning disable MCTM004` around the attribute, or set `dotnet_diagnostic.MCTM004.severity = none` in `.editorconfig`.

## MCTM006

`No methods were generated for 'Label': Markup itself provides the methods for MAUI's controls`

`[GenerateMarkupExtensions]` found nothing that it can generate.

| Reason in the message | What to do |
| --------------------- | ---------- |
| `name the control, as in [assembly: GenerateMarkupExtensions(typeof(MyControl))]` | Pass the type of the control to the assembly attribute. |
| `it isn't a class` | Name a control. |
| `Markup itself provides the methods for MAUI's controls` | Remove the attribute. |
| `it has type parameters, so opt in a class that derives from it or a closed type such as typeof(MyControl<string>)` | Name a closed type. |
| `generated code can't access it, so make it public or internal` | Change the accessibility of the class. |
| `its source declares no settable property that needs a method` | Remove the attribute. If its properties come from another source generator, use `Set`, or opt the control in from another project that references it. |
| `its properties hide those of MAUI, so use .Set(property, value)` | Remove the attribute, and use `Set`. |

```csharp
// Wrong: C# Markup already has the methods for Label
[assembly: GenerateMarkupExtensions(typeof(Label))]
```

To suppress the warning, use `#pragma warning disable MCTM006` around the attribute, or set `dotnet_diagnostic.MCTM006.severity = none` in `.editorconfig`.

## MCTM007

**Use Markup methods instead of an object initializer** (Info, category `Usage`)

`MCTM007` suggests C# Markup methods where an object initializer sets properties that they can set. It's a suggestion, not an error. Object initializers are standard C# and keep working.

It appears on the `new` of the object, with one of these messages:

- `Set the properties of '{0}' with Markup methods instead of an object initializer`
- `Set '{1}' of '{0}' with Markup methods`, when some properties stay in the initializer

`{0}` is the type of the object, and `{1}` lists the properties that move.

The editor shows it, but `dotnet build` doesn't list it unless you [raise its severity](#turn-mctm007-off-or-raise-it).

### An object that converts completely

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

The fix keeps the order of the properties, and converts the objects inside too. Views that are listed directly in a layout also move: `new Grid { first, second }` becomes `new Grid().Children(first, second)`. So do the pages of a `TabbedPage`: `new TabbedPage { Children = { inbox, settings } }` becomes `new TabbedPage().Children(inbox, settings)`.

Some methods have another name than the property: `HeightRequest = 40` becomes `.Height(40)`, and `HorizontalOptions = LayoutOptions.Center` becomes `.CenterHorizontal()`.

A new `FormattedString` that holds only spans passes them to the method: `FormattedText = new FormattedString { Spans = { first, second } }` becomes `.FormattedText(first, second)`. Where the `FormattedString` stays an object of its own, `new FormattedString { Spans = { first, second } }` becomes `new FormattedString().Spans(first, second)`. The analyzer doesn't report an initializer with an item that can be `null`, because `Spans` doesn't take one.

`TextTransform = TextTransform.Uppercase` becomes `.Uppercase()`, and `TextTransform.Lowercase` becomes `.Lowercase()`. Another value becomes `.TextTransform(value)` on a `Label`, `Span`, `Button`, `RadioButton`, `Entry`, `Editor` or `SearchBar`, and stays in the initializer on other controls. A [style for another control](#mctm017) stays in the initializer too.

On a control that you [opted in](generate-markup-extensions.md), [the methods that C# Markup already has](generate-markup-extensions.md#names-that-c-markup-already-has), such as `Text` and `TextColor`, set the bindable property. Code that you added to the property's setter doesn't run, as with a XAML binding or style. Put such code in the `propertyChanged` of the `BindableProperty`.

### Rows and columns of a Grid

The fix also moves a `Grid`'s rows and columns to [`RowDefinitions` and `ColumnDefinitions`](layouts/grid.md#defining-rows--columns).

Before:

```csharp
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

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
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

Content = new Grid()
    .RowDefinitions(Auto, Star)
    .ColumnDefinitions(80, Star)
    .RowSpacing(8)
    .ColumnSpacing(8);
```

- `RowDefinitions = { ... }` adds rows, so it converts on .NET MAUI's own `Grid` only. A class that derives from `Grid` may add rows in its constructor, and the method would replace them.
- `= Rows.Define(...)`, `= new RowDefinitionCollection { ... }`, `= new() { ... }` and `= [...]` replace the rows, so they convert on derived classes too.
- The fix writes sizes when each element is only a size: `new RowDefinition()`, `new RowDefinition(x)` or `new RowDefinition { Height = x }`. With anything else among them, such as a variable or a definition with a binding, `= { ... }` and `= new() { ... }` stay as they are. `= [...]` and `= new RowDefinitionCollection { ... }` then move as a whole: `.RowDefinitions([detailsRow, new RowDefinition()])`.
- It writes `Auto`, `Star` and `Stars(2)` where `using static CommunityToolkit.Maui.Markup.GridRowsColumns;` makes them available, and otherwise `GridLength.Auto` and so on. It never adds a `using`.
- When a `Style` of the same `Grid` sets `RowDefinitions` or `ColumnDefinitions`, the fix changes which rows or columns the `Grid` has: the methods replace the ones of the style, and `= { ... }` doesn't.
- Columns work the same way. Comments between the definitions stay.

### Templates

The fix also converts template properties. A new `DataTemplate` or `ControlTemplate` around a lambda becomes the lambda.

Before:

```csharp
var list = new CollectionView
{
    ItemTemplate = new DataTemplate(() => new Label())
};
```

After:

```csharp
var list = new CollectionView()
    .ItemTemplate(() => new Label());
```

A template that isn't made from a lambda stays as it is, such as `new DataTemplate(CreateHeader)` or `new DataTemplate(typeof(Label))`.

### An object that converts partly

In this example, `SectionLayout` is your own layout, and its `Title` property has no C# Markup method:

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

`Title` stays in the initializer. The properties after it move, because `Children` moves with them. When neither `Children` nor a view in `Content` would move, an object that can only convert partly gets no suggestion.

### How to run the MCTM007 fix

- **One object:** choose **Use Markup methods** from the light bulb. It converts the object, and every object inside it that has a suggestion too.
- **Many objects:** use Fix All on a file, a project or the solution.
- **Command line:** run `dotnet format` on your app's project:

    ```dotnetcli
    dotnet format analyzers <your app's project> --diagnostics MCTM007 --severity info
    ```

### When MCTM007 stays silent

You get no suggestion when:

- **A property has no C# Markup method**, unless the object can [convert partly](#an-object-that-converts-partly). So one control gets a suggestion and the next one doesn't. Here, `PriceLabel` is your own control, and its `Currency` property has no C# Markup method:

    ```csharp
    var total = new Label { Text = "Total" }; // Suggestion
    var price = new PriceLabel { Text = "9.99", Currency = "EUR" }; // No suggestion
    ```

    Some .NET MAUI properties have no C# Markup method either, and behave the same way.
- **A property without a method comes after one that has a method.** Moving the first one would change the order in which the properties are set.
- **The initializer, or a call after it, contains `#if`, `#pragma` or `#region`.**
- **The method wouldn't take a value that is or can be `null`**, such as in `new FlyoutPage { Detail = null }`, unless the object can [convert partly](#an-object-that-converts-partly). The new call would get a compiler warning or the error [`MCTM018`](#mctm018).
- **A list belongs to a property that has a setter**, such as `Points = { ... }` on a `Polygon`, unless the object can [convert partly](#an-object-that-converts-partly). A method could replace the list instead of adding to it. [Rows and columns of a `Grid`](#rows-and-columns-of-a-grid) are the exception.
- **C# Markup's method isn't the right one for the property**, unless the object can [convert partly](#an-object-that-converts-partly):
    - Your code has its own extension method with that name, or the control has its own method, event or delegate with it. The new call could use yours.
    - The control replaces a .NET MAUI property with `new`. The method would set the .NET MAUI property.
    - The method does something else, such as `Scale`, which sets `ScaleX` and `ScaleY`.
    - The method is obsolete, such as the text alignment methods of an `EntryCell`.
- **A view in a list reads `BindingContext`, `IsEnabled`, `InputTransparent` or `Parent` of another view in that list.** Inside `Children(...)`, the other view has no parent yet.
- **The code isn't an object initializer**, such as `label.Text = "Name";`, `grid.Add(view);` or `Grid.SetRow(view, 1);`.
- **The file doesn't import `CommunityToolkit.Maui.Markup`** with a `using` or `global using` directive.

### Reading Content back can warn

After the conversion, the compiler no longer knows that `Content` has a value. Code that reads it back can get warning CS8602:

```csharp
var label = new Label();
var border = new Border().Content(label);

border.Content.IsVisible = false; // Warning CS8602
label.IsVisible = false; // No warning
```

Use the variable that holds the view.

### Turn MCTM007 off or raise it

Set its severity in an `.editorconfig` file. Use `none` to turn it off, or `warning` to see it in every build:

```ini
[*.cs]
dotnet_diagnostic.MCTM007.severity = none
```

## MCTM008

**Typed binding call throws at run time** (Error, category `Usage`)

The call is valid C#, but it throws an exception each time it runs. There are three causes.

### BindTwoWay without a property to write to

`BindTwoWay` writes to the property or field that its lambda names. With any other lambda, it throws an `InvalidOperationException`.

Message: `BindTwoWay needs a lambda that names one property or field, such as vm => vm.Name, but this one {0}, so the call throws at run time. {1}`

- `{0}`: what the lambda does instead, such as `calculates a value`.
- `{1}`: what to do.

Example that triggers it:

```csharp
new Switch()
    .BindTwoWay(
        Switch.IsToggledProperty,
        static (SettingsViewModel settings) => !settings.IsMuted);
```

How to fix it: name the property, and calculate in `convert` and `convertBack`.

```csharp
new Switch()
    .BindTwoWay(
        Switch.IsToggledProperty,
        static (SettingsViewModel settings) => settings.IsMuted,
        convert: static (bool isMuted) => !isMuted,
        convertBack: static (bool isSoundOn) => !isSoundOn);
```

| `{0}` in the message | What to do | Code fix |
| -------------------- | ---------- | -------- |
| `calculates a value` | Name the property, and calculate in `convert` and `convertBack`. | No |
| `converts 'Quantity' to double` | Name the property without the conversion. An enum, or a type with its own conversion, needs `convert` and `convertBack`. | `Remove the cast`, when the property needs no converters, or `Use Bind to only read` |
| `returns the item itself`, for `static (string tag) => tag` | Bind a property of the item, or use `Bind` to only show the item. | `Use Bind to only read` |
| `reads an object from outside the lambda` | Pass that object as `source`, or use `Bind` to only show its value. | `Use Bind to only read` |
| `reads through an indexer`, for `vm => vm.Names[0]` | Give the view model a property for it, or pass that object as `source`. | No |

C# adds some conversions itself. For example, `convert: static (double value) => value` for an `int` property converts the property in the first lambda. Write `static (int value) => value` instead.

### A setter for the item itself

A `getter` that returns the item itself, such as `static (string tag) => tag`, can only show it. With a `setter`, the call throws an `InvalidOperationException`. The same applies to the `parameterSetter` of a command or a gesture.

Message: `The {0} returns the item itself, which nothing can write back, so this call throws at run time. Remove the {1}.`

- `{0}`: the method and its first lambda, such as `Bind getter`.
- `{1}`: the second lambda, such as `setter`.

Example that triggers it:

```csharp
new Entry()
    .Bind(Entry.TextProperty, static (string tag) => tag, static (string tag, string? text) => { });
```

How to fix it: remove the `setter`. Write `mode: BindingMode.OneWay` too, because `Text` of an `Entry` is two-way by default.

```csharp
new Entry()
    .Bind(Entry.TextProperty, static (string tag) => tag, mode: BindingMode.OneWay);
```

**Code fix:** `Remove the setter`. When the binding would still be two-way, as in this example, it's `Remove the setter and use mode: BindingMode.OneWay`.

### No default property for the value

A `Bind` or `BindTwoWay` that doesn't name the property of the control binds its [default property](default-bindings.md). It throws an `ArgumentException` when the control has none, such as a layout, or when the default property takes a command and the value isn't one, such as on a `Button`, `SearchBar` or `RefreshView`.

Two examples of the message:

- `SearchBar's default property is SearchCommand, which BindTwoWay can't bind to 'Query', so the call throws at run time. Name the property, such as SearchBar.TextProperty.`
- `Grid has no default property, so this Bind call throws at run time. Name the property to bind.`

Example that triggers it:

```csharp
new SearchBar()
    .BindTwoWay(static (CatalogViewModel catalog) => catalog.Query);
```

How to fix it:

```csharp
new SearchBar()
    .BindTwoWay(SearchBar.TextProperty, static (CatalogViewModel catalog) => catalog.Query);
```

The analyzer reports nothing when your app [registers a default property](default-bindings.md#register-a-default-property) for the control, or when a project or package that you reference uses C# Markup, because it can register one.

In a class library, this case is a warning, and the message says `unless the app registers one`. The Android build of an app is a library for the compiler too, so it also shows the warning.

### Suppress MCTM008

Don't suppress the error, because the call throws. In a class library, suppress the warning only when the app registers the default property.

## MCTM010

**Bind never writes back** (Warning, category `Usage`)

`Bind` writes to the view model only through its `setter`. This warning means that a binding should write back but never does, so the user's change is lost.

Example that triggers it:

```csharp
new Entry()
    .Bind(Entry.TextProperty, static (PersonViewModel person) => person.Name);
```

How to fix it: use [`BindTwoWay`](bindings.md#two-way-binding), or [a second lambda](bindings.md#bind-with-a-second-lambda) when you need your own code.

```csharp
new Entry()
    .BindTwoWay(Entry.TextProperty, static (PersonViewModel person) => person.Name);
```

To only show the value, say so with `mode`:

```csharp
new Entry()
    .Bind(
        Entry.TextProperty,
        static (PersonViewModel person) => person.Name,
        mode: BindingMode.OneWay);
```

### Messages of MCTM010

| The message starts with | The binding |
| ----------------------- | ----------- |
| `Entry.Text is two-way by default, but this Bind has no setter` | binds a property that the user changes |
| `This Bind asks for BindingMode.TwoWay, but has no setter` | has `mode: BindingMode.TwoWay` |
| `This Bind asks for BindingMode.OneWayToSource, but has no setter, so it does nothing` | has `mode: BindingMode.OneWayToSource` |
| `VisualElement.Width only writes to the source by default, but this Bind has no setter, so it does nothing` | binds a read-only property of the control |
| `This Bind has a convert but no convertBack, so its setter never runs` | is two-way and has a `setter` and a `convert` |
| `This Bind has a setter, but convertBack takes decimal, while Entry.Text gives back string` | has a `convertBack` for [another type](#a-convertback-for-another-type) than the control's |

The end of the message names the fixes that work for your call.

### A convertBack for another type

`convertBack` runs only when it takes the type of the control's property, or a base type or interface of it. `Entry.Text` is a `string`, so this `convertBack` never runs:

```csharp
new Entry()
    .Bind(
        Entry.TextProperty,
        static (InvoiceViewModel invoice) => invoice.Cents,
        static (InvoiceViewModel invoice, int cents) => invoice.Cents = cents,
        convert: static (int cents) => cents / 100m,
        convertBack: static (decimal amount) => (int)(amount * 100));
```

How to fix it: convert to and from the type of the control's property.

```csharp
new Entry()
    .Bind(
        Entry.TextProperty,
        static (InvoiceViewModel invoice) => invoice.Cents,
        static (InvoiceViewModel invoice, int cents) => invoice.Cents = cents,
        convert: static (int cents) => $"{cents / 100m}",
        convertBack: static (string? text) =>
            decimal.TryParse(text, out var amount) ? (int)(amount * 100) : 0);
```

`BindTwoWay` reports the same mistake as [`MCTM012`](#mctm012). It converts numbers, so on a `Slider` or a `Stepper` its `convertBack` can take any number type. With `Bind`, it must take a `double`.

### What MCTM010 does not report

- **Commands and gestures.**
- **A property of your own control, or of a control of another library, that is two-way only by default.** The build can't know its default. C# Markup writes the warning with `Trace.TraceWarning` when the app runs instead, once for each property. A `Bind` with `handlers` writes none.

### Code fixes for MCTM010

- **`Use BindTwoWay`**, when the call has nothing that `BindTwoWay` lacks, such as `stringFormat`.
- **`Pass a setter that writes back`**.
- **`Only read with mode: BindingMode.OneWay`**. It changes nothing at run time for a two-way binding. A binding that went only to the view model then shows the value of the view model.

You don't need to suppress this warning: `mode: BindingMode.OneWay` removes it.

## MCTM011

**Async handler for an event that doesn't wait for it** (Error, category `Usage`)

Message: `Pass {0} a handler that isn't async. .NET MAUI uses what a '{1}' handler sets as soon as the handler returns, and an async handler returns at its first await. If yours sets nothing after that, use '.Invoke({2} => {2}.{3} += ...)' instead.`

- `{0}`: the C# Markup method, such as `OnNavigating`.
- `{1}`: the event, such as `WebView.Navigating`.
- `{2}`: the control, such as `webView`.
- `{3}`: the event's name, such as `Navigating`.

It reports an async handler for these events: `WebView.Navigating`, `Window.ModalPopping`, `Application.ModalPopping`, `Window.Backgrounding`, `HybridWebView.WebViewInitializing` and `HybridWebView.WebResourceRequested`. An async handler is an `async` lambda, a lambda that only returns a `Task` or `ValueTask`, or a method that is `async` or returns one of them. For more about these events, see [Events that need an answer right away](events.md#events-that-need-an-answer-right-away).

Example that triggers it:

```csharp
new WebView()
    .OnNavigating(async e => e.Cancel = !await viewModel.CanOpenAsync(e.Url));
```

.NET MAUI reads `Cancel` while `CanOpenAsync` is still running, so the page opens anyway.

How to fix it: decide without waiting.

```csharp
new WebView()
    .OnNavigating(e => e.Cancel = !viewModel.IsAllowed(e.Url));
```

For `HybridWebView.WebResourceRequested`, `SetResponse` takes a `Task` for content that is still loading:

```csharp
new HybridWebView()
    .OnWebResourceRequested(e =>
    {
        if (e.Uri.AbsolutePath is "/data.json")
        {
            e.Handled = true;
            e.SetResponse(200, "OK", "application/json", viewModel.OpenDataAsync());
        }
    });
```

When you must wait for the answer, cancel first, then ask, and open the page yourself. An async handler that sets nothing after its first `await` works, but you add it to the event itself. In this example, `AskToAllowAsync` also makes `IsAllowed` accept the address, so the second navigation goes through:

```csharp
new WebView()
    .Invoke(webView => webView.Navigating += async (_, e) =>
    {
        if (viewModel.IsAllowed(e.Url))
        {
            return;
        }

        e.Cancel = true;

        if (await viewModel.AskToAllowAsync(e.Url))
        {
            webView.Source = e.Url;
        }
    });
```

### Code fixes for MCTM011

The light bulb offers one of these fixes:

- **`Remove 'async'`**, when the `async` lambda has nothing to await.
- **`Add the async handler with Invoke and +=`** changes `.OnNavigating(async e => ...)` to `.Invoke(webView => webView.Navigating += async (_, e) => ...)`. It also adds the `await` that a lambda such as `e => SaveAsync(e.Url)` lacks.

Neither fix is offered when the handler has `#if` code for another platform, because that can hide an `await` or a value. The first fix is also not offered when a function inside the lambda, such as the one in `Dispatcher.Dispatch(async () => ...)`, could set the value. The second fix is also not offered when:

- the code could set a value below the first `await`, even in another `if` branch, or in the same loop as an `await`;
- the handler is a method that needs more than the control and the event args;
- the lambda is only a call with `?.`, such as `() => viewModel?.SaveAsync()`;
- the handler is a method whose code is in an interface or another project, and that method takes the event args;
- you wrote the call as `WebViewExtensions.OnNavigating(webView, ...)`.

### Change the severity of MCTM011

`MCTM011` is an error by default. Change it in an `.editorconfig` file:

```ini
[*.cs]
dotnet_diagnostic.MCTM011.severity = warning
```

## MCTM012

**BindTwoWay can't write to the source's property** (Warning, category `Usage`)

The control shows the value, but the user's change doesn't reach the view model. Nothing throws. There are three causes.

### A property that your code can't set

Message: `BindTwoWay can't write to '{0}': {1}. {2}`

- `{0}`: the property of the view model.
- `{1}`: the reason. The property has no `set`, its `set` is `init`, `private`, `protected` or `private protected`, or the field is `readonly`.
- `{2}`: what to do.

Example that triggers it, where `FullName` has no `set`:

```csharp
new Entry()
    .BindTwoWay(Entry.TextProperty, static (PersonViewModel person) => person.FullName);
```

How to fix it: give the property a `set` that your code can use, or only show the value:

```csharp
new Entry()
    .Bind(
        Entry.TextProperty,
        static (PersonViewModel person) => person.FullName,
        mode: BindingMode.OneWay);
```

A class can use its own `private set`, but `BindTwoWay` can't. There, the message says `Use Bind with a setter, or make the setter public or internal.` A property that is `private` itself works in its own class.

For a property of another project, the build can't see an `internal` or `private` `set`. The message then starts with `BindTwoWay may not write to '{0}': the build sees no setter that this code can use.` When the `set` is `internal`, the binding does write, so you can suppress the warning. Otherwise, it only shows the value.

### A type that the text, number or date can't become

.NET MAUI converts the value of the control to the type of your property. That works for text and numbers, such as an `Entry` and an `int?`. It doesn't work for these:

| The control's value | Your property can't be |
| ------------------- | ---------------------- |
| Text, such as `Entry.Text` | `DateOnly`, `TimeOnly`, `TimeSpan`, `DateTimeOffset`, `Guid`, `Uri`, an enum or a type of your own |
| A `bool`, such as `Switch.IsToggled` | `char`, `DateTime`, or a type of the first row |
| A number, such as `Slider.Value` | `DateTime`, or a type of the first row. A `double` or `float` also can't become a `char`. |
| A date, `DatePicker.Date` | Anything except `DateTime`, `string` and `object` |
| A time, `TimePicker.Time` | Anything except `TimeSpan` and `object` |

Example that triggers it, where `Birthday` is a `DateOnly?`:

```csharp
new DatePicker()
    .BindTwoWay(DatePicker.DateProperty, static (PersonViewModel person) => person.Birthday);
```

The message is `BindTwoWay can't write to 'Birthday': DatePicker.Date is a date. Pass convert and convertBack.`

How to fix it:

```csharp
new DatePicker()
    .BindTwoWay(
        DatePicker.DateProperty,
        static (PersonViewModel person) => person.Birthday,
        convert: static (DateOnly? day) => day?.ToDateTime(TimeOnly.MinValue),
        convertBack: static (DateTime? date) =>
            date is DateTime value ? DateOnly.FromDateTime(value) : null);
```

A text on `Picker.SelectedIndex` is reported too, because the index is a number. Bind `Picker.SelectedItemProperty` instead.

### A convertBack in BindTwoWay for another type

`convertBack` takes another type than the control's property has. For the rule and the fix, see [A convertBack for another type](#a-convertback-for-another-type).

Message: `BindTwoWay can't write to 'Cents': convertBack takes decimal, but Entry.Text gives back string. Give convert and convertBack the type string.`

### Code fixes for MCTM012

- **`Use Bind to only read`**, when the control can show the value.
- **`Use Bind with a setter`**, when your code can use the `set`.
- **`Bind Picker.SelectedItemProperty`**, for a text or an object on `Picker.SelectedIndex`.
- **`Make the setter of '{0}' accessible`**, when the `set` is `private` or `protected` and is in your solution. It changes the class of the property, so it has no **Fix All**.

## MCTM013

**The control's property can't be bound two-way** (Warning, category `Usage`)

`BindTwoWay` is for a property that the user changes. This warning means that the property of the control never has a change to write back.

### The user can't change the property

Message: `The user can't change {0}, so BindTwoWay has nothing to write back to '{1}'. Use Bind. If your own code changes {0}, use Bind with a setter and mode: BindingMode.TwoWay.`

- `{0}`: the property of the control, such as `Label.Text`.
- `{1}`: the property of the view model.

Example that triggers it:

```csharp
new Label()
    .BindTwoWay(Label.TextProperty, static (PersonViewModel person) => person.Name);
```

How to fix it:

```csharp
new Label()
    .Bind(Label.TextProperty, static (PersonViewModel person) => person.Name);
```

Such a binding can also break an app. For example, when `IsEnabled` is bound two-way, a disabled parent writes `false` to the view model, and the control stays disabled.

When the call doesn't name the property of the control, the message starts with the [default property](default-bindings.md), such as `CollectionView's default property is ItemsSource, which the user can't change`. For the selected item, name `CollectionView.SelectedItemProperty`.

The analyzer reports only controls and properties of .NET MAUI itself. It reports nothing for a control that derives from them, and nothing when the class with the call sets the property in its own code.

**Code fix:** `Use Bind`, or `Bind CollectionView.SelectedItemProperty` for a value that isn't a list.

### The property is read-only

Message: `{0} is read-only, so BindTwoWay never shows '{1}' and overwrites it with the control's value. Use Bind with a setter, which only writes to '{1}'.`

Example that triggers it:

```csharp
new Entry()
    .BindTwoWay(
        Entry.IsFocusedProperty,
        static (SettingsViewModel settings) => settings.IsTitleFocused);
```

How to fix it:

```csharp
new Entry()
    .Bind(
        Entry.IsFocusedProperty,
        static (SettingsViewModel settings) => settings.IsTitleFocused,
        static (SettingsViewModel settings, bool isFocused) => settings.IsTitleFocused = isFocused);
```

**Code fix:** `Use Bind with a setter`.

### Suppress MCTM013

Suppress the warning when code that the analyzer can't see changes the property, such as a behavior or a custom handler. Use `#pragma warning disable MCTM013` around the call.

## MCTM014

**Template creates a type that its control can't show** (Error, category `Usage`)

The template methods, `DataTemplate` and `ControlTemplate` take a `Func<object>`, so the compiler accepts a lambda that creates anything. .NET MAUI then throws an exception or shows nothing. `MCTM014` reports what the code shows is wrong, at build time. It has three messages:

- `'{0}' needs a template that creates a '{1}'. This one creates '{2}', so .NET MAUI throws an exception or doesn't show it.`
- `A layout's 'ItemTemplate' throws NotSupportedException for a DataTemplateSelector. Use 'ItemTemplateSelector' instead.`
- `'{0}' takes what it shows, so with a function or a template .NET MAUI shows its type name or nothing. Pass what to show, or use '{0}Template'.`

`{0}` is the property, such as `ItemTemplate` or `Header`. `{1}` is the type that the property needs, and `{2}` is the type that the template creates.

Most templates need a view. `ShellContent.ContentTemplate` and `TabbedPage.ItemTemplate` need a page, and `ListView.ItemTemplate` needs a cell.

### A wrong type

Example that triggers it:

```csharp
new CollectionView()
    .ItemTemplate(() => new ContentPage { Content = new Label().Text("Story") });
```

How to fix it:

```csharp
new CollectionView()
    .ItemTemplate(() => new Label().Text("Story"));
```

### A selector for a layout

Example that triggers it:

```csharp
new VerticalStackLayout()
    .ItemTemplate(new TemplateSelector<ChatMessage>().Default(() => new Label()));
```

How to fix it:

```csharp
new VerticalStackLayout()
    .ItemTemplateSelector(new TemplateSelector<ChatMessage>().Default(() => new Label()));
```

### A lambda or a template for Header, Footer or EmptyView

Example that triggers it:

```csharp
new CollectionView()
    .Header(() => new Label().Text("Today"));
```

How to fix it, with the view itself:

```csharp
new CollectionView()
    .Header(new Label().Text("Today"));
```

A template for one of these goes to `HeaderTemplate`, `FooterTemplate` or `EmptyViewTemplate`.

### What MCTM014 does not report

The analyzer reports only what your code shows. It reports nothing in these cases:

- The template comes from a field, a variable or a method call, or from your own class that derives from `DataTemplate`. For `Header`, `Footer` and `EmptyView`, every template is reported.
- The lambda or method returns `object`, an interface or a type parameter.
- The template comes from a `FuncDataTemplateSelector<TItem>` or your own selector class.
- The property belongs to your own control.
- A selector is given to `IndicatorTemplate`. It throws a `NotSupportedException` when the app runs.
- Your code calls `SetValue`, or your own method on a template, which can return another template.

### Code fixes for MCTM014

The light bulb offers one fix, when what the template creates shows what you meant:

- **`Leave out the ViewCell`** or **`Leave out the ContentPage`**: creates the view inside the cell or page.
- **`Put the view in a ContentPage`**: for a lambda that creates a view where the property needs a page.
- **`Use the template itself`**: for a lambda or method that returns a `DataTemplate`.
- **`Use ItemTemplateSelector`**: for a selector on a layout.
- **`Pass what the function creates`**: for a lambda or method that you gave to `Header`, `Footer` or `EmptyView`.
- **`Use HeaderTemplate`**, **`Use FooterTemplate`** or **`Use EmptyViewTemplate`**: for a template that you gave to `Header`, `Footer` or `EmptyView`.

There's no fix when nothing says what you meant. For example, your own page class around a view can do more in its constructor, and a `ContentPage` or cell that sets more than its content can't be left out. There's also no fix when it would lose a comment or code in `#if`.

### Change the severity of MCTM014

`MCTM014` is an error by default. Change it in an `.editorconfig` file:

```ini
[*.cs]
dotnet_diagnostic.MCTM014.severity = warning
```

## MCTM016

**Selector lambda creates a new template each time** (Warning, category `Usage`)

Message: `This lambda creates a new DataTemplate each time the list asks for one, so the list can't reuse its rows. Keep the templates in fields, or use TemplateSelector<{0}>.`

`{0}` is the item type.

A list reuses a row only for an item with the same template object. A new template for each item means a new row every time, and on Android the old templates stay in memory.

The analyzer checks the lambda of `ItemTemplateSelector` on a `CollectionView` or `CarouselView`, and of `FuncDataTemplateSelector<TItem>`.

Example that triggers it:

```csharp
new CollectionView()
    .ItemTemplateSelector((ChatMessage message) => message.IsSystem
        ? new DataTemplate(() => new SystemBubble())
        : new DataTemplate(() => new UserBubble()));
```

How to fix it:

```csharp
new CollectionView()
    .ItemTemplate(new TemplateSelector<ChatMessage>()
        .When(message => message.IsSystem, () => new SystemBubble())
        .Default(() => new UserBubble()));
```

With the fix, an item that isn't a `ChatMessage` gets the `Default` template. The first code throws an `InvalidOperationException` for it. You can also keep the templates in fields and return those, see [ItemTemplateSelector with a lambda](data-templates.md#itemtemplateselector-with-a-lambda).

A template that reads the item, such as `new DataTemplate(() => new Label().Text(person.Name))`, needs a binding instead:

```csharp
new CollectionView()
    .ItemTemplate(() => new Label()
        .Bind(Label.TextProperty, static (Person person) => person.Name));
```

### Code fix for MCTM016

The light bulb offers **`Use TemplateSelector<ChatMessage>`**, with your item type, when the lambda is one `?:` expression or returns one. The templates can't use the item or a variable from the condition, and can't have `Set`, `Bind` or an initializer. A stored template in the expression must keep its value: a `readonly` field, a property without a setter, or a variable that is not assigned again. In other cases, such as a `switch` expression, change the code yourself.

### Change the severity of MCTM016

`MCTM016` is a warning by default. Change it in an `.editorconfig` file:

```ini
[*.cs]
dotnet_diagnostic.MCTM016.severity = error
```

## MCTM017

**Style for another control** (Error, category `Usage`)

It appears on the style that you pass to `Style`, with one of these messages:

- `This style is for '{0}', not for '{1}'. .NET MAUI applies it anyway, but a setter for a property that '{1}' doesn't share with '{0}' is ignored or throws an exception. Use a 'Style<{1}>'.`
- `This style is for '{0}' and sets '{2}', which '{1}' doesn't have. .NET MAUI ignores that setter or throws an exception. Use a 'Style<{1}>'.`

`{0}` is the type that the style is for, `{1}` the type of the control, and `{2}` the property.

C# accepts a `Style<Label>` on a `Span` or a `Button`. .NET MAUI logs a warning and applies it. A property that both have, such as `TextColor`, usually changes. A setter for a property that the control doesn't have is ignored or throws an `InvalidCastException`, which leaves the control with half the style.

Example that triggers it:

```csharp
new Span()
    .Text("$9.99")
    .Style(new Style<Label>((Label.TextColorProperty, Colors.Red)));

new Button()
    .Text("Delete")
    .Style(new Style<Label>(
        (Label.TextColorProperty, Colors.Red),
        (Label.TextDecorationsProperty, TextDecorations.Underline)));
```

How to fix it: use a style for the control.

```csharp
new Span()
    .Text("$9.99")
    .Style(new Style<Span>((Span.TextColorProperty, Colors.Red)));

new Button()
    .Text("Delete")
    .Style(new Style<Button>((Button.TextColorProperty, Colors.Red)));
```

To share one style on purpose, declare it as a `Style` for a type that the controls derive from, and set only properties that all of them have:

```csharp
static class AppStyle
{
    public static Style Alert { get; } = new Style<Element>((Label.TextColorProperty, Colors.Red));
}
```

### When the build reports it

The build reports only what your code proves. It reads the type from a `Style<T>`, from `new Style(typeof(Label))`, or from the value of a `readonly` field or a property without a setter in your project.

- **On a `Span`:** every style for a type that isn't the span's type, a base type of it or a type that derives from it.
- **On a control:** such a style, when your code also shows that it sets a property that the control doesn't have. So an `Entry` style with only a text color is fine on an `Editor`.

It doesn't report:

- a style from a resource
- a parameter or a local variable declared as `Style`
- a field or property declared as `Style` that can change, or that another project declares
- the object initializer `new Span { Style = labelStyle }`
- the `Style` property of a class of your own, such as a behavior
- on a control, a `Style<Label>` whose setters it can't see, such as a local variable or a field that can change

### Code fixes for MCTM017

The fix changes a style that you write in the call into a style for the control. A shared style never changes: the fix adds a copy below it, such as `SpanStyle` below `LabelStyle`, or uses the `SpanStyle` that is there already. When the fix leaves out setters, its title names them. Fix All changes every call that uses the same shared style on the same type of control.

There's no fix for a style with a base style, a behavior, a trigger, visual states or an attached property, for `new Style(typeof(Label))`, for a style with `#if` in it, for a shared style inside an `#if` block, for a shared style that your code changes after its declaration, such as with `Add`, or when no setter is left. Write a style for the control yourself.

### Change the severity of MCTM017

To report it as a warning, add this to an `.editorconfig` file:

```ini
[*.cs]
dotnet_diagnostic.MCTM017.severity = warning
```

## MCTM018

**Null for a Markup method that doesn't allow it** (Error, category `Usage`)

Messages:

- `'{0}' doesn't allow null for '{1}'. Pass a value, or remove the call.`
- `'{0}' doesn't allow a null item in '{1}'. To add an item only sometimes, choose between two whole lists: isNew ? [first, second] : [first]. With no other item: isNew ? [item] : [].`

`{0}` is the method, or the class for a constructor, and `{1}` is the parameter.

A C# Markup parameter accepts `null` when `null` does something useful: `Text(null)`, for example, clears the text. For every other parameter, `null` throws an exception, crashes the app later or does nothing. The compiler only warns about it, and only with [nullable reference types](/dotnet/csharp/nullable-references) turned on. `MCTM018` reports a `null` that's written in the call, also with the null-forgiving operator, as `default`, as a constant, or as one result of `?:` or `switch`.

Example that triggers it:

```csharp
var homePage = new ContentPage().Title("Home");
var searchPage = new ContentPage().Title("Search");
var opensSearch = false;

new TabbedPage()
    .Children(homePage, searchPage)
    .CurrentPage(opensSearch ? searchPage : null);
```

How to fix it, by making the call only when there's a value:

```csharp
var homePage = new ContentPage().Title("Home");
var searchPage = new ContentPage().Title("Search");
var opensSearch = false;

new TabbedPage()
    .Children(homePage, searchPage)
    .Invoke(tabs =>
    {
        if (opensSearch)
        {
            tabs.CurrentPage(searchPage);
        }
    });
```

A method that takes several items, such as `Children` of a `TabbedPage` or `Behaviors`, doesn't allow a `null` item:

```csharp
var isAdmin = true;

new TabbedPage().Children(
    new ContentPage().Title("Home"),
    isAdmin ? new ContentPage().Title("Admin") : null);
```

How to fix it, with two whole lists:

```csharp
var isAdmin = true;
var homePage = new ContentPage().Title("Home");
var adminPage = new ContentPage().Title("Admin");

new TabbedPage().Children(isAdmin ? [homePage, adminPage] : [homePage]);
```

### What MCTM018 does not report

- A variable, a property or the result of a method, and `x ?? null`.
- A lone `null` for a method that takes several items, such as `FormattedText(null)`: it's an empty list.
- A `null` view in the `Children` of a layout, or a `null` effect in `Effects`. Both methods skip it.
- A `null` inside a tuple or a spread, or in an array that's in a variable.
- A `Color` that is `null` where the method takes a brush, such as `.Fill(isSelected ? Colors.Red : null)`. See [Paint only under a condition](brushes.md#paint-only-under-a-condition).
- Your own methods, and the methods that the build generates for your controls.

### Code fixes for MCTM018

The light bulb offers a fix only when the changed code compiles:

- **`Remove the 'ItemTemplate' call`**: for a call such as `.ItemTemplate(null)`.
- **`Call 'CurrentPage' only when there is a value`**: for `?:` with `null` on one side, as in the first fix above.
- **`Use an empty list when there is no value`**: for a method that takes several items and gets one conditional item. `.Behaviors(isNumeric ? new DigitsOnlyBehavior() : null)` becomes `.Behaviors(isNumeric ? [new DigitsOnlyBehavior()] : [])`.

The method's name is part of the first two titles. There's no fix when the method gets other arguments or other items too, for an array such as `new[] { homePage, null }`, for `switch` and nested `?:`, for a constructor, or when a comment or `#if` would be lost.

### Change the severity of MCTM018

`MCTM018` is an error by default. Change it in an `.editorconfig` file:

```ini
[*.cs]
dotnet_diagnostic.MCTM018.severity = warning
```

## MCTM019

**Shell call that makes .NET MAUI crash** (Error, category `Usage`)

Messages:

- `'{0}' on '{1}' throws an InvalidCastException. Set it on {2}.`
- `Shell can't show a '{0}': it throws a NotSupportedException when the page opens. Use a ContentPage, because Shell has its own navigation, tabs and flyout.`

In the first message, `{0}` is the method, `{1}` is the type of the object, and `{2}` is where the method works. In the second one, `{0}` is the type of the page.

The compiler accepts these calls, but .NET MAUI throws an exception on every platform. `MCTM019` reports two mistakes, for [Shell](pages/shell.md) apps.

### A setting on an object that can't hold it

Some `Shell...` methods throw on an object that isn't an `Element`, such as a `SearchHandler` or a `BackButtonBehavior`: `ShellBackground`, `ShellBackgroundColor`, `ShellForegroundColor`, `ShellTitleColor`, `ShellUnselectedColor`, `ShellDisabledColor`, `ShellFlyoutBehavior`, `ShellFlyoutBackdrop`, `ShellFlyoutWidth`, `ShellFlyoutHeight` and the `ShellTabBar...Color` methods.

Example that triggers it:

```csharp
using CommunityToolkit.Maui.Markup;

new SearchHandler()
    .Placeholder("Search")
    .ShellBackgroundColor(Colors.Navy);
```

How to fix it, by setting it on the page. To color the [search box](controls/searchhandler.md) itself, call `BackgroundColor`:

```csharp
new ContentPage()
    .ShellBackgroundColor(Colors.Navy)
    .ShellSearchHandler(new SearchHandler().Placeholder("Search"));
```

### A page that Shell can't show

A `ShellContent` can't show a `NavigationPage`, a `TabbedPage`, a `FlyoutPage` or a class that derives from one of them. `MCTM019` reports it in `Content` and `ContentTemplate`, also when only one branch of a `? :` or of a `switch` expression creates such a page. It also reports a cast to such a type, such as `Content((NavigationPage)page)` or `Content(page as NavigationPage)`.

Example that triggers it:

```csharp
new ShellContent().Content(new NavigationPage(new HomePage()));
```

How to fix it:

```csharp
new ShellContent().Content(new HomePage());
```

### What MCTM019 does not report

- .NET MAUI's own methods, such as `Shell.SetBackgroundColor`, and values from a `Style`, a binding or XAML.
- A page whose type the code doesn't show, such as a variable declared as `Page`, or a template from a field or a method.
- A value that is `null` or `-1`, such as `ShellTitleColor(null)` or `ShellFlyoutWidth(-1)`. `default` counts only where it's `null`, such as for a color or a template. `default` of a `bool` or a number is a value: `ShellFlyoutWidth(default)` is 0.

### Code fixes for MCTM019

- **`Remove the 'ShellBackgroundColor' call`**: for a call on an object that isn't an `Element`.
- **`Show the page without the NavigationPage`**: turns `new NavigationPage(new HomePage())` into `new HomePage()`.

The method's name is part of the first title. There's no fix for a `TabbedPage`, a `FlyoutPage`, a cast, `ContentTemplate<NavigationPage>()` or your own class that derives from `NavigationPage`, or when a comment would be lost. **`Fix all Shell calls`** fixes all of them in a document, a project or the solution.

### Change the severity of MCTM019

`MCTM019` is an error by default. Change it in an `.editorconfig` file:

```ini
[*.cs]
dotnet_diagnostic.MCTM019.severity = warning
```

## MCTM020

**Shell setting that .NET MAUI ignores** (Warning, category `Usage`)

Message: `'{0}' on '{1}' is ignored on {2}. Set it on {3}{4}.`

`{0}` is the method, `{1}` is the type of the object, `{2}` the platforms that ignore it, and `{3}` where it works. `{4}` is empty, or names the check that limits the call, as here:

`'ShellFlyoutWidth' on 'FlyoutItem' is ignored on Android and Windows. Set it on the Shell, or limit the call with OperatingSystem.IsIOS().`

.NET MAUI reads each setting of a [Shell](pages/shell.md) app only from some objects, and some of them only on some platforms. A build reports what its own platform ignores. The build of a `net11.0` library reports what any platform ignores.

Example that triggers it:

```csharp
new Shell().Items(new FlyoutItem().Title("Home").ShellFlyoutWidth(300));
```

How to fix it, by setting the width on the `Shell`, for every item:

```csharp
new Shell()
    .FlyoutWidth(300)
    .Items(new FlyoutItem().Title("Home"));
```

A page's tab bar colors do nothing either:

```csharp
new ShellContent().Content(new HomePage().ShellTabBarTitleColor(Colors.Red));
```

How to fix it, by setting the color on the page's `ShellContent`:

```csharp
new ShellContent()
    .ShellTabBarTitleColor(Colors.Red)
    .Content(new HomePage());
```

### Where to set each one

| Methods | .NET MAUI reads them from |
| ------- | ------------------------- |
| `ShellBackground`, `ShellBackgroundColor`, `ShellForegroundColor`, `ShellTitleColor`, `ShellUnselectedColor`, `ShellFlyoutBehavior`, `ShellTitleView`, `ShellTabBarIsVisible`, `ShellNavBarIsVisible`, `ShellNavBarHasShadow`, `ShellNavBarVisibilityAnimationEnabled` | A page, `ShellContent`, `Tab`, `FlyoutItem`, `TabBar` or `Shell` |
| `ShellTabBarBackgroundColor`, `ShellTabBarForegroundColor`, `ShellTabBarTitleColor`, `ShellTabBarUnselectedColor`, `ShellTabBarDisabledColor`, `ShellDisabledColor` | `ShellContent`, `Tab`, `FlyoutItem`, `TabBar` or `Shell`, not a page |
| `ShellFlyoutBackdrop` | `Shell`. Also `FlyoutItem` and `TabBar` on Android, iOS and Mac Catalyst. |
| `ShellFlyoutWidth` | `Shell`. Also `FlyoutItem` and `TabBar` on iOS and Mac Catalyst. |
| `ShellFlyoutHeight` | `Shell`. Also `FlyoutItem` and `TabBar` on iOS, Mac Catalyst and Windows. |
| `ShellSearchHandler` | A page. Also `ShellContent`, `Tab`, `FlyoutItem` and `TabBar` on Windows. |
| `ShellBackButtonBehavior` | A page or `Shell` |
| `ShellPresentationMode` | A page that `Shell` opens |
| `ShellFlyoutItemIsVisible` | `ShellContent`, `Tab`, `FlyoutItem`, `TabBar` or `MenuItem` |
| `ShellItemTemplate` | `Shell`, `ShellContent`, `Tab` or `FlyoutItem` |
| `ShellMenuItemTemplate` | `Shell`, `ShellContent` or `MenuItem` |

A view, such as a `Grid` or a `Label`, has none of these settings.

### Limit a call to some platforms

`MCTM020` and [`MCTM022`](#mctm022) accept a call that only runs where it works:

```csharp
var item = new FlyoutItem();

if (OperatingSystem.IsIOS())
{
    item.ShellFlyoutWidth(300);
}
```

Of the checks that run in the app, only `OperatingSystem.IsAndroid()`, `IsIOS()`, `IsMacCatalyst()`, `IsWindows()` and their `...VersionAtLeast` forms count, in `if`, `else`, an early `return`, `? :`, `&&`, `||`, `!` and a comparison of one check with `true` or `false`, such as `OperatingSystem.IsIOS() == false`. A comparison of several checks doesn't count, such as `(OperatingSystem.IsAndroid() || OperatingSystem.IsWindows()) is false`. Write `!(OperatingSystem.IsAndroid() || OperatingSystem.IsWindows())` instead. `IsIOS()` is also true on Mac Catalyst. For iOS alone, write `OperatingSystem.IsIOS() && !OperatingSystem.IsMacCatalyst()`.

In an app, `#if` works too, such as `#if IOS || MACCATALYST`, because each build checks only the code for its own platform.

`DeviceInfo.Platform`, a `bool` field, a method of your own, `[SupportedOSPlatform]` and C# Markup's `OnPlatform` don't count.

### What MCTM020 does not report

- A value that is `null` or `-1`. The value of the next object then counts, as without the call. `default` counts only where it's `null`, such as for a color or a template. `default` of a `bool` or a number is a value: `ShellNavBarIsVisible(default)` is `false`.
- An object whose type can be one that works, such as a variable declared as `Page`, which can hold a `Shell`.
- A setting that a platform never has, such as `ShellNavBarHasShadow` on Windows.
- .NET MAUI's own methods, such as `Shell.SetTitleColor`, and values from a `Style`, a binding or XAML.

### Code fixes for MCTM020

The method's name is part of each title:

- **`Set 'FlyoutWidth' on the Shell, for every item`**: for the flyout's backdrop, width or height, when the `Shell` is in the same code.
- **`Set 'ShellTabBarTitleColor' on the page's ShellContent`**: for a setting on a `ContentPage`, also in its constructor when one `ContentTemplate<TPage>()` shows the page.
- **`Call 'ShellFlyoutHeight' only when !OperatingSystem.IsAndroid()`**: wraps the call in an `if`, or in [`Invoke`](assign-and-invoke.md#invoke) when it's part of a chain.
- **`Remove the 'ShellNavBarIsVisible' call`**: when no platform check can help. It isn't offered for a color, or for the flyout's behavior, backdrop or size, on a page or a `Shell` item, because on iOS even an ignored one can change a bar.

A fix isn't offered when it could change something else, such as when two items set different widths, when no `Shell` is in sight, when a comment or `#if` would be lost, or when the value in the call also fills a field, or a variable declared before the call, as in `ShellTitleView(new Label().Assign(out titleLabel))`. **`Fix all Shell calls`** fixes them in a document, a project or the solution.

### Change the severity of MCTM020

`MCTM020` is a warning by default. Change it in an `.editorconfig` file:

```ini
[*.cs]
dotnet_diagnostic.MCTM020.severity = none
```

## MCTM021

**StaticResource with a resource of the wrong type** (Error, category `Usage`)

`StaticResource` takes the name of a resource, so the compiler can't check the resource's type. When the type is wrong, .NET MAUI ignores the value, or `StaticResource<T>` throws an exception. `MCTM021` reports it at build time, for the resources that your project defines in C# or XAML. It has two messages:

- `The resource '{0}' is '{1}', not '{2}': .NET MAUI ignores it and doesn't set '{3}'`
- `The resource '{0}' is '{1}', not '{2}': StaticResource<{2}> throws an InvalidCastException`

`{0}` is the name of the resource, `{1}` its type, `{2}` the type that the call needs, and `{3}` the property.

Example that triggers it. In the .NET MAUI app template, `PrimaryBrush` is a `SolidColorBrush` and `Headline` is a `Style`:

```csharp
using static CommunityToolkit.Maui.Markup.MarkupValues;

new Label()
    .Text("Today")
    .StaticResource(Label.TextColorProperty, "PrimaryBrush");

new Label()
    .Text("Tomorrow")
    .TextColor(StaticResource<Color>("Headline"));
```

How to fix it, with the color `Primary` and with the property that takes a style:

```csharp
new Label()
    .Text("Today")
    .StaticResource(Label.TextColorProperty, "Primary");

new Label()
    .Text("Tomorrow")
    .StaticResource(VisualElement.StyleProperty, "Headline");
```

### Which types fit

- `StaticResource(property, name)` takes the type of the property, and types that .NET MAUI converts to it. Examples are an `int` for a `double`, a `Color` for a `Brush`, and a `string` for an `ImageSource`. A `double` doesn't fit an `int` or a `float` property, such as `Shadow.Opacity`.
- `StaticResource<T>` takes `T` and types that derive from it. It doesn't convert, so an `int` isn't a `double`, and a `Color` isn't a `Brush`.

### What MCTM021 does not report

The analyzer reports a resource only when it's sure that the type is wrong. It reports nothing in these cases:

- The name isn't a constant, such as a name in a variable.
- The resource comes from a library or another project.
- Your project defines the name more than once, and one of the resources fits or has a type that the analyzer can't tell.
- The resource is only in the `Resources` of a page or another element, not in the app.
- The project has no class that derives from `Application`, such as a class library.
- You call `DynamicResource`.
- The resource is a `string` for a `Thickness`, `CornerRadius` or `Brush` property. .NET MAUI converts it only in an app published with `PublishAot` or `TrimMode=full`, and otherwise ignores it.

### Code fixes for MCTM021

The light bulb offers the fixes that fit your resources:

- **`Use the resource 'Primary'`**: takes a resource with a similar name and the right type. It offers up to three.
- **`Set the style`**: when the resource is a style, sets the `Style` of the control instead of the property.
- **`Read the resource as 'Color'`**: changes the type in `StaticResource<T>` to the type of the resource. Where the code needs the first type, such as in `OnPlatform`, it also adds a cast.
- **`Cast the 'int' resource to 'double'`**: changes `StaticResource<double>("Columns")` to `(double)StaticResource<int>("Columns")`.

Some reports have no fix, such as a `string` for a `double`. Change the resource then.

### Change the severity of MCTM021

`MCTM021` is an error by default. Change it in an `.editorconfig` file:

```ini
[*.cs]
dotnet_diagnostic.MCTM021.severity = warning
```

## MCTM022

**Call that does nothing on a platform** (Warning, category `Usage`)

Message: `'{0}({1})' on '{2}' does nothing on {3}.{4}`

`{0}` is the method, `{1}` is the value, `{2}` is the control and `{3}` the platform. `{4}` names the check that limits the call, as here:

`'IsOpen(true)' on 'TimePicker' does nothing on Mac Catalyst. Limit the call with !OperatingSystem.IsMacCatalyst().`

On Mac Catalyst, these calls currently do nothing ([dotnet/maui#42462](https://github.com/dotnet/maui/issues/42462)):

| Call | When it's reported |
| ---- | ------------------ |
| `IsOpen` on a `DatePicker` or a `TimePicker` | With every value |
| `IsOpen` on a `Picker` | Only with the constant `false`. `true` opens the list. |

A click still opens the calendar of a `DatePicker` and the list of a `Picker`. A `TimePicker` has no clock there. On Mac Catalyst, hide a button that would only open a `DatePicker` or a `TimePicker`.

Example that triggers it:

```csharp
new TimePicker()
    .IsOpen(true)
    .Format("HH:mm");
```

How to fix it, by making the call only on the other platforms:

```csharp
new TimePicker()
    .Invoke(timePicker =>
    {
        if (!OperatingSystem.IsMacCatalyst())
        {
            timePicker.IsOpen(true);
        }
    })
    .Format("HH:mm");
```

[Limit a call to some platforms](#limit-a-call-to-some-platforms) lists the checks that count. `IsIOS()` is also true on Mac Catalyst, so it doesn't turn the warning off. In code that only runs on Mac Catalyst, such as inside `#if MACCATALYST`, the message ends after the first sentence.

### What MCTM022 does not report

- A class of your own that derives from `DatePicker`, `TimePicker` or `Picker`, because its handler can make the call work.
- A binding, such as `Bind(DatePicker.IsOpenProperty, ...)`. It opens nothing on Mac Catalyst either, but the view model still learns when the user opens or closes the calendar.
- A value that a check makes `false` on Mac Catalyst, such as `IsOpen(!OperatingSystem.IsMacCatalyst())`.
- The build of an Android, iOS or Windows app. The build for Mac Catalyst and the build of a `net11.0` library report it.

### Code fix for MCTM022

**`Call 'IsOpen' only when !OperatingSystem.IsMacCatalyst()`** writes an `if` around a statement, or [`Invoke`](assign-and-invoke.md#invoke) in a chain, as above. **`Fix all calls that do nothing on a platform`** fixes them in a document, a project or the solution. There's no fix in code that only runs on Mac Catalyst.

### Change the severity of MCTM022

`MCTM022` is a warning by default. When your app changes the handler so that `IsOpen` works for every control, turn it off in an `.editorconfig` file:

```ini
[*.cs]
dotnet_diagnostic.MCTM022.severity = none
```

## MCTM023

**Item that .NET MAUI can't show in a menu** (Error, category `Usage`)

Message: `'{0}' can't be shown in a menu: .NET MAUI throws an exception when it builds the menu. Use a 'MenuFlyoutItem'.`

`{0}` is the type of the item: `MenuItem`, `ToolbarItem` or `SwipeItem`.

The `Items` method of a `MenuBarItem`, `MenuFlyoutSubItem` or `MenuFlyout` takes every menu element, as the `Add` method of .NET MAUI does. Of .NET MAUI's own classes, a menu can only show a `MenuFlyoutItem`, `MenuFlyoutSubItem` or `MenuFlyoutSeparator`. With one of the three types above, the app throws an exception when it builds the menu. The error also shows when you build for Android or iOS.

Example that triggers it:

```csharp
using CommunityToolkit.Maui.Markup;

new MenuBarItem()
    .Text("File")
    .Items(new ToolbarItem().Text("New"));
```

How to fix it:

```csharp
new MenuBarItem()
    .Text("File")
    .Items(new MenuFlyoutItem().Text("New"));
```

For an item class of your own, derive from `MenuFlyoutItem`.

### What MCTM023 does not report

An item without an error can still throw. The analyzer doesn't report:

- An item class of your own, also one that derives from `MenuItem`, `ToolbarItem` or `SwipeItem`, and items in a menu class of your own that doesn't derive from a .NET MAUI menu.
- An item whose type the code doesn't show, such as a parameter, field, property, method result or `foreach` variable, or a variable that is changed later.
- Items in an array or list that a variable holds, from `Select(CreateItem)` with a method name, from a `from ... select` query, or from a `Select` followed by a `Where`.
- Items that you add with .NET MAUI's own `Add` or in braces, such as `new MenuBarItem { ... }`.

### Code fix for MCTM023

**`Use MenuFlyoutItem`** creates a `MenuFlyoutItem` and keeps the initializer, the methods and the comments. Fix All works for a document, a project and the solution.

It isn't offered in these cases. Change the code by hand:

- The code needs something that a `MenuFlyoutItem` doesn't have, such as `Order`, `Priority` or a badge of a `ToolbarItem`, or `BackgroundColor` or `Invoked` of a `SwipeItem`.
- The same item is also used as its own type, such as in `this.ToolbarItems(shareItem)`. Create two items.
- The code would compile but do something else: a `Bind` that doesn't name the property on a `ToolbarItem` or `SwipeItem`, a cast such as `(ToolbarItem)sender`, or `SwipeItem.IsVisibleProperty`.
- `#if` code for another platform is in the same statement, or uses the item's variable.
- Several `ToolbarItem` or `SwipeItem` objects need the same type, as in `new[] { new ToolbarItem(), new ToolbarItem() }`.

The fix looks for casts only in the method that creates the item. When a handler in another method casts `sender` to `ToolbarItem`, change that cast too, or it throws an `InvalidCastException` when the user clicks the item.

### Change the severity of MCTM023

`MCTM023` is an error by default. Change it in an `.editorconfig` file:

```ini
[*.cs]
dotnet_diagnostic.MCTM023.severity = warning
```

## See also

- [Data templates](data-templates.md)
- [A binding context of the wrong type](bindings.md#a-binding-context-of-the-wrong-type)
- [Bindings](bindings.md)
- [Commands](commands.md)
- [Events](events.md)
- [Gestures](gestures.md)
- [Menus](pages/menus.md)
- [Resources](resources.md)
- [Shell](pages/shell.md)
