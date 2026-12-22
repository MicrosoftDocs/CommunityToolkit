---
title: Markup analyzer diagnostics - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: "The diagnostic MCTM001 that the C# Markup analyzer reports for a typed binding whose BindingContext can never match, with the fix for each case."
ms.date: 12/22/2026
---

# Markup analyzer diagnostics

The `CommunityToolkit.Maui.Markup` package includes an analyzer that reports typed bindings that cannot work. Each message says what is wrong and how to fix it, and its help link opens the matching section on this page.

## All diagnostics

| ID | Severity | What's wrong | How to fix | Code fix |
| -- | -------- | ------------ | ---------- | -------- |
| [`MCTM001`](#mctm001) | Error | A typed binding's `getter` takes a type that the `BindingContext` can never be. | Make the `getter` take the `BindingContext`'s type, pass the object to bind to as `source`, or set the `BindingContext` you meant. | Yes, two |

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

When a `DataTemplate` subclass is the `ItemTemplate` of one items view that it can't fit and of another that it fits, or may fit, the error is on the `new` in the wrong place, with the message below. A use in a `DataTemplateSelector` or a variable isn't seen, so the error is then on the binding.

`StoryDataTemplate's Bind getter takes 'StoryModel', but each item of this CollectionView's ItemsSource is 'SettingsViewModel', which can never be 'StoryModel', so the binding throws InvalidOperationException; use a DataTemplate whose bindings take 'SettingsViewModel', or an ItemsSource of 'StoryModel' items`

A typed `Bind`, `BindCommand`, `BindTapGesture` or `BindSwipeGesture` reads the `BindingContext` of the view it binds, unless you pass a `source`. At run time it throws an `InvalidOperationException` when that `BindingContext` is not `null` and is not the type the `getter` takes. The analyzer reports the same mistake at build time, when the code proves the type of the `BindingContext`. The error is on the type you wrote, except for a `DataTemplate` subclass that is used in the wrong place, and its message says where the `BindingContext` comes from.

The analyzer proves the type in these cases:

- The `BindingContext` is set in the object initializer of the view, or on a new local variable before `Bind` is called.
- A page or view sets its `BindingContext` in its constructor, or in the constructor of a base class in your project, and builds its `Content` there.
- The view is a child of a parent built in the same expression, and the parent has the `BindingContext`.
- The view is in the `ItemTemplate` of a `CollectionView`, `CarouselView`, `ListView` or `BindableLayout`, and the item type of its `ItemsSource` can never be the type the `getter` takes. The template is written inline, or it is a new object of a class that derives from `DataTemplate`.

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

#### A DataTemplate subclass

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

The template and the page are usually in different files, so the analyzer checks them when the project builds. After a fix, build again to clear the error.

In Visual Studio, **Start Debugging** (F5) and **Run Tests** skip analyzers by default. Choose **Build** > **Build Solution** to see the error, or set `<OptimizeImplicitlyTriggeredBuild>false</OptimizeImplicitlyTriggeredBuild>` in the project file.

To see the error without a build, turn on full-solution analysis:

- Visual Studio: **Tools** > **Options** > **Text Editor** > **C#** > **Advanced** > **Run background code analysis for** > **Entire solution**.
- Visual Studio Code: set `dotnet.backgroundAnalysis.analyzerDiagnosticsScope` to `fullSolution`.

#### What the analyzer does not report

The analyzer reports only what it can prove, and never reports a binding that works. It stays silent when:

- you pass a `source` or a `parameterSource`, or the binding is on `BindableObject.BindingContextProperty`;
- Markup creates no binding, such as a `OneWayToSource` binding without a `setter`;
- the type may match, such as a `getter` that takes a class derived from the `BindingContext`'s declared type, or an interface that the `BindingContext`'s type may implement, or the `BindingContext` may be `null`;
- the view is built in a helper method or in a compiled control from another library, or the `BindingContext` is set later, for example in `OnAppearing`;
- the template comes from a `DataTemplateSelector`, from `new DataTemplate(typeof(...))` or from a variable, or its class derives from your own base template, runs code in its constructor, or creates the view in a method that has more than one `return` or keeps the view in a variable;
- the `CollectionView` or other items view is kept in a field, a property or a variable, because later code can give it other items;
- the `ItemsSource` or `ItemTemplate` is a property of your own control, because the control can change the items before the template gets them;
- the page inherits the view model of its `Shell`, `NavigationPage`, `TabbedPage`, `FlyoutPage` or `Window`, because the binding is not checked until the page has its own.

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

For a `DataTemplate` subclass, an editor may not offer these fixes, because that error comes from the build, and the error on a `new` in the wrong place has none. Its message says which type to use.

No code fix sets the `BindingContext`, because that changes every other binding on the view and its children.

#### Change the severity

`MCTM001` is an error by default. Change it in an `.editorconfig` file:

```ini
[*.cs]
dotnet_diagnostic.MCTM001.severity = warning
```

You can also add `MCTM001` to `<NoWarn>` in the project file, or use `#pragma warning disable MCTM001` around one call.

## Related

- [A `BindingContext` of the wrong type](extensions/bindable-object-extensions.md#a-bindingcontext-of-the-wrong-type): the cases the run-time check skips.
- [`RemoveTypedBinding`](extensions/bindable-object-extensions.md#removetypedbinding): removes a typed binding and its check.
