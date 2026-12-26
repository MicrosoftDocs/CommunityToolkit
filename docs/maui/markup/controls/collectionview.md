---
title: CollectionView in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Show a list or grid with a .NET MAUI CollectionView in C# Markup, with an item template, selection, grouping, an empty view and load more.
ms.date: 12/25/2026
---

# CollectionView in C# Markup

The following page shows a list of recipes that the user can select:

```csharp
using System.Collections.ObjectModel;
using CommunityToolkit.Maui.Markup;

class RecipesPage : ContentPage
{
    public RecipesPage(RecipesViewModel viewModel)
    {
        BindingContext = viewModel;
        Title = "Recipes";

        Content = new CollectionView { SelectionMode = SelectionMode.Single }
            .ItemsSource(viewModel.Recipes)
            .EmptyView("No recipes yet")
            .ItemTemplate(new DataTemplate(() => new VerticalStackLayout
            {
                new Label()
                    .Bind(Label.TextProperty, static (Recipe recipe) => recipe.Name)
                    .FontSize(18)
                    .Bold(),
                new Label().Bind(Label.TextProperty, static (Recipe recipe) => recipe.Time)
            }.Padding(16, 10)))
            .Bind(
                CollectionView.SelectedItemProperty,
                static (RecipesViewModel vm) => vm.SelectedRecipe,
                static (RecipesViewModel vm, Recipe? recipe) => vm.SelectedRecipe = recipe);
    }
}

record Recipe(string Name, string Time);

class RecipesViewModel
{
    public ObservableCollection<Recipe> Recipes { get; } =
        [new("Tomato soup", "30 minutes"), new("Pancakes", "20 minutes")];

    public Recipe? SelectedRecipe { get; set; }
}
```

![A page with the title Recipes and a list with Tomato soup and Pancakes, each with its time below the name](../../images/markup/collectionview-recipes.png)

Each method returns the [`CollectionView`](xref:Microsoft.Maui.Controls.CollectionView), so you can chain them. Properties without a method, such as `SelectionMode`, go in the braces after `new CollectionView`. [Properties](#properties) lists both kinds.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Items

`ItemsSource` takes any collection:

```csharp
new CollectionView()
    .ItemsSource(new[] { "Breakfast", "Lunch", "Dinner" });
```

Without an item template, each row shows the text of its item.

Use an `ObservableCollection<T>` when items are added or removed while the page is open. The list then updates itself. Change the collection only on the UI thread.

## Item template

`ItemTemplate` describes one row. It takes a `DataTemplate` that creates the views of a row. Inside it, a binding reads from the item of that row. In this sample, `Recipe` also has a `Photo` property:

```csharp
new CollectionView()
    .ItemTemplate(new DataTemplate(() => new HorizontalStackLayout
    {
        new Image()
            .Bind(Image.SourceProperty, static (Recipe recipe) => recipe.Photo)
            .Size(56),
        new Label()
            .Bind(Label.TextProperty, static (Recipe recipe) => recipe.Name)
            .CenterVertical()
            .Margins(left: 12)
    }.Padding(12)));
```

To use a different template for different items, set `ItemTemplate` to a [`DataTemplateSelector`](/dotnet/maui/fundamentals/datatemplate#create-a-datatemplateselector).

When all rows have the same height, `ItemSizingStrategy = ItemSizingStrategy.MeasureFirstItem` in the braces makes a long list faster.

To reload a list when the user pulls it down, put it in a [`RefreshView`](refreshview.md). To add swipe actions to a row, such as Delete, use a [`SwipeView`](swipeview.md) in the item template.

### Header and footer

`Header` and `Footer` scroll with the list. Set a text or a view in the braces:

```csharp
new CollectionView
{
    Header = new Label().Text("My recipes").FontSize(24).Padding(16),
    Footer = "End of the list"
};
```

`HeaderTemplate` and `FooterTemplate` take a `DataTemplate`.

## Empty view

`EmptyView` shows while the collection is empty or `ItemsSource` is `null`. Pass a text, or any view:

```csharp
new CollectionView()
    .EmptyView(new Label()
        .Text("No recipes yet")
        .Center());
```

`EmptyViewTemplate` describes how to show the object that you pass to `EmptyView`:

```csharp
class SearchPage : ContentPage
{
    public SearchPage(RecipesViewModel viewModel)
    {
        Content = new CollectionView()
            .ItemsSource(viewModel.SearchResults)
            .EmptyView(viewModel)
            .EmptyViewTemplate(new DataTemplate(() => new Label()
                .Bind(Label.TextProperty, static (RecipesViewModel vm) => vm.EmptyMessage)
                .TextCenter()));
    }
}
```

## Layout

A `CollectionView` is a vertical list unless you set `ItemsLayout` in the braces. This grid has two columns:

```csharp
new CollectionView
{
    ItemsLayout = new GridItemsLayout(2, ItemsLayoutOrientation.Vertical)
    {
        HorizontalItemSpacing = 8,
        VerticalItemSpacing = 8
    }
};
```

`LinearItemsLayout` sets the direction of a list and the space between its items. This list scrolls sideways:

```csharp
new CollectionView
{
    ItemsLayout = new LinearItemsLayout(ItemsLayoutOrientation.Horizontal) { ItemSpacing = 8 }
}
.Height(120);
```

A `CollectionView` scrolls by itself. Don't put it in a `ScrollView` or a `VerticalStackLayout`, because it then has no fixed height to scroll in. Make it the content of the page, or give it a `Star` row of a [`Grid`](../layouts/grid.md).

## Selection

Users can't select items until you set `SelectionMode` in the braces to `Single` or `Multiple`.

With `Single`, bind `SelectedItem` and pass a second lambda, the setter. Without it, the user's selection doesn't reach the view model:

```csharp
new CollectionView { SelectionMode = SelectionMode.Single }
    .Bind(
        CollectionView.SelectedItemProperty,
        static (RecipesViewModel vm) => vm.SelectedRecipe,
        static (RecipesViewModel vm, Recipe? recipe) => vm.SelectedRecipe = recipe);
```

To clear the selection from the view model, set `SelectedRecipe` to `null` and raise `PropertyChanged`.

With `Multiple`, bind `SelectedItems` to an `ObservableCollection<object>`. The `CollectionView` adds and removes the selected items in that collection:

```csharp
new CollectionView { SelectionMode = SelectionMode.Multiple }
    .Bind(CollectionView.SelectedItemsProperty, static (RecipesViewModel vm) => vm.SelectedRecipes);
```

To run a command when the selection changes, see [Commands](#commands).

## Grouping

For groups, the source is a collection of groups, and each group is a collection of items:

```csharp
class RecipeGroup(string name, IEnumerable<Recipe> recipes)
    : ObservableCollection<Recipe>(recipes)
{
    public string Name { get; } = name;
}
```

Set `IsGrouped` to `true`, and describe the header of a group with `GroupHeaderTemplate`:

```csharp
new CollectionView
{
    IsGrouped = true,
    GroupHeaderTemplate = new DataTemplate(() => new Label()
        .Bind(Label.TextProperty, static (RecipeGroup group) => group.Name)
        .FontSize(20)
        .Bold()
        .Padding(16, 8))
}
.Bind(CollectionView.ItemsSourceProperty, static (RecipesViewModel vm) => vm.Categories)
.ItemTemplate(new DataTemplate(() => new Label()
    .Bind(Label.TextProperty, static (Recipe recipe) => recipe.Name)
    .Padding(16, 8)));
```

`GroupFooterTemplate` does the same for the end of a group.

## Load more

To load items while the user scrolls, set `RemainingItemsThreshold` and a command. The command runs when the number of items below the visible ones reaches the threshold:

```csharp
new CollectionView()
    .RemainingItemsThreshold(5)
    .Bind(
        CollectionView.RemainingItemsThresholdReachedCommandProperty,
        static (RecipesViewModel vm) => vm.LoadMoreCommand);
```

| In C# Markup | Sets |
| ------------ | ---- |
| `RemainingItemsThreshold(5)` | When to load more. The default, `-1`, never does. `0` waits for the last item. |
| `RemainingItemsThresholdReachedCommand(command)` | The command to run |
| `RemainingItemsThresholdReachedCommand(command, "older")` | The command and its parameter |
| `RemainingItemsThresholdReachedCommandParameter("older")` | The parameter of the command |

## Scrolling

```csharp
new CollectionView()
    .VerticalScrollBarVisibility(ScrollBarVisibility.Never)
    .ItemsUpdatingScrollMode(ItemsUpdatingScrollMode.KeepLastItemInView);
```

| In C# Markup | Sets |
| ------------ | ---- |
| `HorizontalScrollBarVisibility(ScrollBarVisibility.Never)` | The horizontal scroll bar |
| `VerticalScrollBarVisibility(ScrollBarVisibility.Never)` | The vertical scroll bar |
| `ScrollBarVisibility(ScrollBarVisibility.Never)` | Both scroll bars |
| `ItemsUpdatingScrollMode(ItemsUpdatingScrollMode.KeepScrollOffset)` | What stays in view when items are added: `KeepItemsInView` (the default), `KeepScrollOffset` or `KeepLastItemInView` |

To scroll from code, keep the list in a field with `Assign`, and call `ScrollTo` in an event handler:

```csharp
class CookbookPage : ContentPage
{
    readonly CollectionView recipeList;

    public CookbookPage()
    {
        Title = "Cookbook";

        Content = new CollectionView
        {
            Header = new Button()
                .Text("Go to recipe 50")
                .Invoke(button => button.Clicked += HandleGoToRecipeClicked)
        }
        .ItemsSource(Enumerable.Range(1, 100).Select(number => $"Recipe {number}").ToList())
        .Assign(out recipeList);
    }

    void HandleGoToRecipeClicked(object? sender, EventArgs e)
    {
        recipeList.ScrollTo(49, position: ScrollToPosition.Start);
    }
}
```

Before the list is on the screen, `ScrollTo` does nothing.

To let users drag items into a new order, set `CanReorderItems = true`.

## Bindings

`Bind` connects a property of the list to a property of the view model. The list changes when the view model raises `PropertyChanged`:

```csharp
new CollectionView()
    .Bind(CollectionView.ItemsSourceProperty, static (RecipesViewModel vm) => vm.Recipes);
```

In this sample and the next ones, `RecipesViewModel` stands for your own view model. It must be the list's binding context: set it as the `BindingContext` of the page, as in the first sample.

The lambda must name a public property, such as `vm.Recipes` or `vm.Menu.Recipes`. Logic, such as `vm.Recipes.Take(3)`, compiles but throws an `InvalidOperationException`. To change the value, add `convert`. When the binding also writes to the view model, add `convertBack` too: without it, the user's change doesn't reach the view model.

For more, see [Bindings](../bindings.md).

## Commands

Bind `SelectionChangedCommand` to run a command when the user selects an item. `SelectedItem` tells the command which one:

```csharp
new CollectionView { SelectionMode = SelectionMode.Single }
    .Bind(
        CollectionView.SelectedItemProperty,
        static (RecipesViewModel vm) => vm.SelectedRecipe,
        static (RecipesViewModel vm, Recipe? recipe) => vm.SelectedRecipe = recipe)
    .Bind(
        CollectionView.SelectionChangedCommandProperty,
        static (RecipesViewModel vm) => vm.OpenRecipeCommand);
```

The command also runs when the selection is cleared. `SelectedRecipe` is then `null`.

`BindCommand` doesn't work on a `CollectionView`: it throws an `ArgumentException`.

### Run a command from a row

In a row, the binding context is the item. To run a command of the page's view model, pass the view model as `source`:

```csharp
class RecipeAdminPage : ContentPage
{
    public RecipeAdminPage(RecipesViewModel viewModel)
    {
        Content = new CollectionView()
            .ItemsSource(viewModel.Recipes)
            .ItemTemplate(new DataTemplate(() => new Button()
                .Bind(
                    Button.TextProperty,
                    static (Recipe recipe) => recipe.Name,
                    stringFormat: "Delete {0}")
                .BindCommand(
                    static (RecipesViewModel vm) => vm.DeleteCommand,
                    source: viewModel,
                    parameterGetter: static (Recipe recipe) => recipe.Name)));
    }
}
```

`parameterGetter` must name a property of the item. A lambda that returns the item itself throws an `InvalidOperationException` when the row is created. To pass the item, see [Pass the whole item](../commands.md#pass-the-whole-item).

For more, see [Commands](../commands.md).

## Events

`CollectionView` has the events `SelectionChanged`, `RemainingItemsThresholdReached`, `Scrolled`, `ScrollToRequested` and `ReorderCompleted`. `Invoke` gives you the list, so you can subscribe in the same chain:

```csharp
class MealsPage : ContentPage
{
    public MealsPage()
    {
        Content = new CollectionView { SelectionMode = SelectionMode.Single }
            .ItemsSource(new[] { "Breakfast", "Lunch", "Dinner" })
            .Invoke(list => list.SelectionChanged += HandleSelectionChanged);
    }

    async void HandleSelectionChanged(object? sender, SelectionChangedEventArgs e)
    {
        if (sender is CollectionView list && e.CurrentSelection.FirstOrDefault() is string meal)
        {
            list.SelectedItem = null;
            await Navigation.PushAsync(new ContentPage { Title = meal });
        }
    }
}
```

Setting `SelectedItem` to `null` lets the user select the same item again.

For more, see [Events](../events.md).

## Colors

`BackgroundColor` colors the whole list. Set the colors of a row in its item template:

```csharp
new CollectionView()
    .BackgroundColor(Colors.DarkSlateGray)
    .ItemTemplate(new DataTemplate(() => new Label()
        .Bind(Label.TextProperty, static (Recipe recipe) => recipe.Name)
        .TextColor(Colors.White)
        .Padding(16, 10)));
```

The platform colors the selected row. To choose your own colors, give the root view of the item template a style with the visual state `Selected`:

```csharp
static class RecipeRowStyles
{
    public static Style<Label> Row { get; } = new(
        VisualStateManager.VisualStateGroupsProperty,
        new VisualStateGroupList
        {
            new VisualStateGroup
            {
                Name = "CommonStates",
                States =
                {
                    new VisualState { Name = "Normal" },
                    new VisualState
                    {
                        Name = "Selected",
                        Setters =
                        {
                            new Setter
                            {
                                Property = Label.BackgroundColorProperty,
                                Value = Colors.DarkGreen
                            },
                            new Setter { Property = Label.TextColorProperty, Value = Colors.White }
                        }
                    }
                }
            }
        });
}
```

```csharp
new CollectionView { SelectionMode = SelectionMode.Single }
    .ItemTemplate(new DataTemplate(() => new Label()
        .Bind(Label.TextProperty, static (Recipe recipe) => recipe.Name)
        .Padding(16, 10)
        .Style(RecipeRowStyles.Row)));
```

For more, see [Visual states](/dotnet/maui/user-interface/visual-states).

## Size and margin

```csharp
new CollectionView()
    .Height(300)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

A `CollectionView` has no `Padding`. Use `Margin` around the list, or `Padding` in the item template.

## Position

A list fills the space that its layout gives it, unless you position it:

```csharp
new CollectionView()
    .Height(200)
    .Bottom();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new CollectionView()
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. The list changes when the theme changes:

```csharp
new CollectionView()
    .AppThemeBinding(CollectionView.BackgroundColorProperty, Colors.White, Colors.Black);
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<CollectionView>` holds property values that several lists share:

```csharp
static class RecipeListStyles
{
    public static Style<CollectionView> Primary { get; } = new Style<CollectionView>(
            (CollectionView.SelectionModeProperty, SelectionMode.Single))
        .AddAppThemeBinding(CollectionView.BackgroundColorProperty, Colors.White, Colors.Black);
}
```

```csharp
new CollectionView()
    .Style(RecipeListStyles.Primary);
```

For more, see [Styles](../styles.md).

## Disable or hide

To stop users from selecting items, set `SelectionMode` to `None`. `IsVisible(false)` hides the list.

## Accessibility and UI tests

Screen readers read the views in each row. Describe the views that have no text, such as images:

```csharp
new CollectionView()
    .AutomationId("RecipeList")
    .ItemTemplate(new DataTemplate(() => new Image()
        .Bind(Image.SourceProperty, static (Recipe recipe) => recipe.Photo)
        .Bind(SemanticProperties.DescriptionProperty, static (Recipe recipe) => recipe.Name)));
```

`AutomationId` is the name that UI tests use to find the list. For more, see [Accessibility](../accessibility.md).

## Properties

`CollectionView` gets these properties from the list types that it's built on. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `CollectionView` property | Type | In C# Markup |
| ------------------------- | ---- | ------------ |
| `CanMixGroups` | `bool` | `new CollectionView { CanMixGroups = true }` |
| `CanReorderItems` | `bool` | `new CollectionView { CanReorderItems = true }` |
| `EmptyView` | `object` | `EmptyView("No recipes yet")` |
| `EmptyViewTemplate` | `DataTemplate` | `EmptyViewTemplate(...)` |
| `Footer` | `object` | `new CollectionView { Footer = "End of the list" }` |
| `FooterTemplate` | `DataTemplate` | `new CollectionView { FooterTemplate = ... }` |
| `GroupFooterTemplate` | `DataTemplate` | `new CollectionView { GroupFooterTemplate = ... }` |
| `GroupHeaderTemplate` | `DataTemplate` | `new CollectionView { GroupHeaderTemplate = ... }` |
| `Header` | `object` | `new CollectionView { Header = "My recipes" }` |
| `HeaderTemplate` | `DataTemplate` | `new CollectionView { HeaderTemplate = ... }` |
| `HorizontalScrollBarVisibility` | `ScrollBarVisibility` | `HorizontalScrollBarVisibility(ScrollBarVisibility.Never)` |
| `IsGrouped` | `bool` | `new CollectionView { IsGrouped = true }` |
| `ItemSizingStrategy` | `ItemSizingStrategy` | `new CollectionView { ItemSizingStrategy = ItemSizingStrategy.MeasureFirstItem }` |
| `ItemsLayout` | `IItemsLayout` | `new CollectionView { ItemsLayout = ... }`, see [Layout](#layout) |
| `ItemsSource` | `IEnumerable` | `ItemsSource(...)` |
| `ItemsUpdatingScrollMode` | `ItemsUpdatingScrollMode` | `ItemsUpdatingScrollMode(ItemsUpdatingScrollMode.KeepScrollOffset)` |
| `ItemTemplate` | `DataTemplate` | `ItemTemplate(...)` |
| `RemainingItemsThreshold` | `int` | `RemainingItemsThreshold(5)` |
| `RemainingItemsThresholdReachedCommand` | `ICommand` | `RemainingItemsThresholdReachedCommand(command)` |
| `RemainingItemsThresholdReachedCommandParameter` | `object` | `RemainingItemsThresholdReachedCommandParameter("older")` |
| `SelectedItem` | `object` | `Bind(CollectionView.SelectedItemProperty, ...)` |
| `SelectedItems` | `IList<object>` | `Bind(CollectionView.SelectedItemsProperty, ...)` |
| `SelectionChangedCommand` | `ICommand` | `Bind(CollectionView.SelectionChangedCommandProperty, ...)` |
| `SelectionChangedCommandParameter` | `object` | `new CollectionView { SelectionChangedCommandParameter = "recipes" }` |
| `SelectionMode` | `SelectionMode` | `new CollectionView { SelectionMode = SelectionMode.Single }` |
| `VerticalScrollBarVisibility` | `ScrollBarVisibility` | `VerticalScrollBarVisibility(ScrollBarVisibility.Never)` |

## Examples

You can find a `CollectionView` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/NewsPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [CollectionView in .NET MAUI](/dotnet/maui/user-interface/controls/collectionview/)
- [CarouselView in C# Markup](carouselview.md)
- [RefreshView in C# Markup](refreshview.md)
- [SwipeView in C# Markup](swipeview.md)
- [BindableLayout in C# Markup](../layouts/bindablelayout.md)

## Moved from this page

The `ItemsView` extensions page is now part of this page and the [CarouselView](carouselview.md) page.

<a id="itemssource"></a>
<a id="itemtemplate"></a>
<a id="emptyview"></a>
<a id="emptyviewtemplate"></a>

- `ItemsSource`: [Items](#items)
- `ItemTemplate`: [Item template](#item-template)
- `EmptyView` and `EmptyViewTemplate`: [Empty view](#empty-view)

<a id="remainingitemsthreshold"></a>
<a id="remainingitemsthresholdreachedcommand"></a>
<a id="remainingitemsthresholdreachedcommandparameter"></a>

- `RemainingItemsThreshold` and its command: [Load more](#load-more)

<a id="horizontalscrollbarvisibility"></a>
<a id="verticalscrollbarvisibility"></a>
<a id="scrollbarvisibility"></a>
<a id="itemsupdatingscrollmode"></a>

- Scroll bars and `ItemsUpdatingScrollMode`: [Scrolling](#scrolling)
