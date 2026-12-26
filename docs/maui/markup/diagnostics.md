---
title: C# Markup diagnostics - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: "What each C# Markup build message (MCTM...) means, why it appears, and how to fix or suppress it."
ms.date: 12/25/2026
---

# C# Markup diagnostics

The `CommunityToolkit.Maui.Markup` package checks your code while you build it, and reports code that can't work, code that doesn't do what it says, and code that could use C# Markup methods. Each message says what is wrong and how to fix it, and its help link opens the matching section on this page. There's nothing to install or turn on.

On this page, a *typed binding* is a `Bind`, `BindCommand`, `BindTapGesture` or `BindSwipeGesture` call that takes a lambda, and `getter` is that lambda. See [Bindings](bindings.md).

## All diagnostics

| ID | Severity | What's wrong | How to fix | Code fix |
| -- | -------- | ------------ | ---------- | -------- |
| [`MCTM001`](#mctm001) | Error | A typed binding's `getter` takes a type that the `BindingContext` can never be. | Make the `getter` take the `BindingContext`'s type, pass the object to bind to as `source`, or set the `BindingContext` you meant. | Yes, two |
| [`MCTM002`](#mctm002) | Error | A typed binding in a `DataTemplate` subclass takes a type that the template's items can never be. | Make the `getter` take the item type, or use a template and an `ItemsSource` that match. | Yes, two, when the error is on the binding |
| [`MCTM003`](#mctm003) | Warning | A C# Markup method sets a property that your control replaces. | Use `Set`. For a property of a base class outside .NET MAUI, you can also opt the control in. | No |
| [`MCTM004`](#mctm004) | Warning | A C# Markup method applies to your control but doesn't set its property. | Set the property directly, or use the call in the message. | No |
| [`MCTM006`](#mctm006) | Warning | `[GenerateMarkupExtensions]` generated nothing. | Depends on the reason in the message. | No |
| [`MCTM007`](#mctm007) | Info | An object initializer sets properties that C# Markup methods can set. | Run the code fix. | Yes |
| [`MCTM011`](#mctm011) | Error | An async handler for an event that .NET MAUI doesn't wait for. | Set the value in a handler that isn't async. | Yes, when the code sets nothing below the first `await` |
| [`MCTM014`](#mctm014) | Error | A template creates something that its control can't show, or `Header`, `Footer` or `EmptyView` gets a template or a lambda. | Create a view, or use `HeaderTemplate`, `FooterTemplate` or `EmptyViewTemplate`. | Yes, for some cases |
| [`MCTM016`](#mctm016) | Warning | A lambda that chooses the template of each item creates a new template each time. | Keep the templates in fields, or use `TemplateSelector<TItem>`. | Yes, for some cases |

## MCTM001

**Typed binding's BindingContext can never be the getter's type** (Error, category `Usage`)

Message: `The {0} takes '{1}', but the BindingContext here is '{2}' ({3}), which can never be '{1}', so the binding throws InvalidOperationException; take '{2}' instead, or pass the '{1}' to bind to as {4}`

- `{0}`: the method and its getter parameter, such as `Bind getter` or `BindCommand parameterGetter`.
- `{1}`: the type the `getter` takes.
- `{2}`: the type of the `BindingContext`.
- `{3}`: where the `BindingContext` comes from.
- `{4}`: `source` or `parameterSource`.

For example:

`The Bind getter takes 'NewsDetailViewModel', but the BindingContext here is 'SettingsViewModel' (set by the BaseContentPage<SettingsViewModel> constructor), which can never be 'NewsDetailViewModel', so the binding throws InvalidOperationException; take 'SettingsViewModel' instead, or pass the 'NewsDetailViewModel' to bind to as source`

A `Bind`, `BindCommand`, `BindTapGesture` or `BindSwipeGesture` with lambdas reads the `BindingContext` of the view it binds, unless you pass a `source`. At run time it throws an `InvalidOperationException` when that `BindingContext` is not `null` and is not the type the `getter` takes. The analyzer reports the same mistake at build time, when the code proves the type of the `BindingContext`. The error is on the type you wrote, and its message says where the `BindingContext` comes from.

The analyzer proves the type in these cases:

- The `BindingContext` is set in the object initializer of the view, or on a new local variable before `Bind` is called.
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

new Label { BindingContext = person }
    .Bind(Label.TextProperty, static (CompanyViewModel company) => company.Name);
```

How to fix it:

```csharp
new Label { BindingContext = person }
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
            .Bind(Entry.TextProperty, static (NewsDetailViewModel detail) => detail.Title);
    }
}
```

Other statements can come before the `Content`, such as `Shell.SetNavBarIsVisible(this, false)`, or a call to your own method that only sets the `Title`. The analyzer reads your methods, property setters and event handlers to see whether they could replace the `BindingContext`.

### Inherited from a parent

Example that triggers it:

```csharp
new ContentPage { BindingContext = person }
    .Content(new VerticalStackLayout()
        .Children(
            new Label().Bind(Label.TextProperty, static (CompanyViewModel company) => company.Name)));
```

How to fix it:

```csharp
new ContentPage { BindingContext = person }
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
- A helper method or a compiled control of another library builds the view.
- Code that runs while the page is built can replace the `BindingContext`. Examples are a view model locator (`ViewModelLocator.Attach(this)`), an attached property or a behavior that sets it, an override of `OnBindingContextChanged`, and a method, a control or an event handler that gives a view its own `BindingContext`.
- The analyzer can't read that code, because it's in a `virtual` method, or in another project or library that gets the page.
- The base page is in another project or library.
- You bind your own control, or a view that you put in it, without setting the control's `BindingContext`, and the control sets its own in C# or XAML. The same applies when the control's XAML uses the deprecated `XamlC` or `Runtime` inflator, because the analyzer can't read that XAML.
- The template comes from your own `DataTemplateSelector`, a `FuncDataTemplateSelector<TItem>`, a `DataTemplate<T>`, `new DataTemplate(typeof(...))` or a variable, or its lambda has a `{ }` body, such as `() => { return new Label(); }`.
- The view is in the `Default` template of a `TemplateSelector<TItem>`, in an `IndicatorTemplate`, or in the `ControlTemplate` of a page or a `RadioButton`.
- `Header`, `Footer` or `EmptyView` is a view, not data for its template.
- The `CollectionView` or other items view is in a field, a property or a variable, or a method returns it. Later code can then give it other items.
- Your own control declares the `ItemsSource` or `ItemTemplate` property itself. It can then change the items before the template gets them.
- The page inherits the view model of its `Shell`, `NavigationPage`, `TabbedPage`, `FlyoutPage` or `Window`. The binding isn't checked until the page has its own.

When the code hides a real mistake, the `InvalidOperationException` reports it at run time, when the `BindingContext` is set or the view is added to its parent, except in [the cases that the run-time check skips](bindings.md#a-binding-context-of-the-wrong-type).

### Code fixes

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

`The Bind getter takes 'CommentModel', but the BindingContext here is 'StoryModel' (an item of the ItemsSource of the CollectionView that uses StoryDataTemplate in NewsPage), which can never be 'CommentModel', so the binding throws InvalidOperationException; take 'StoryModel' instead, or pass the 'CommentModel' to bind to as source`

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

If the replaced property belongs to a base class outside .NET MAUI, you can also [opt the control in](generate-markup-extensions.md). The same call then sets the control's own property. If a UI library grants `InternalsVisibleTo` to your app, opt the control in [in the library's project too](generate-markup-extensions.md#ui-libraries).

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

The fix keeps the order of the properties, and converts the objects inside too. Views that are listed directly in a layout also move: `new Grid { first, second }` becomes `new Grid().Children(first, second)`.

Some methods have another name than the property: `HeightRequest = 40` becomes `.Height(40)`, and `HorizontalOptions = LayoutOptions.Center` becomes `.CenterHorizontal()`.

A new `FormattedString` that holds only spans passes them to the method: `FormattedText = new FormattedString { Spans = { first, second } }` becomes `.FormattedText(first, second)`.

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

`Title` stays in the initializer. The properties after it move, because `Children` moves with them. When neither `Children` nor `Content` would move, an object that can only convert partly gets no suggestion.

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

## See also

- [Data templates](data-templates.md)
- [A binding context of the wrong type](bindings.md#a-binding-context-of-the-wrong-type)
- [Bindings](bindings.md)
- [Commands](commands.md)
- [Events](events.md)
- [Gestures](gestures.md)
