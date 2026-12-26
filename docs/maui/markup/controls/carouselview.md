---
title: CarouselView in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Let users swipe through items with a .NET MAUI CarouselView in C# Markup, with an item template, page indicators, current item binding and commands.
ms.date: 12/25/2026
---

# CarouselView in C# Markup

The following page shows places that the user swipes through, with a dot for each place:

```csharp
using System.Collections.ObjectModel;
using CommunityToolkit.Maui.Markup;

class TravelPage : ContentPage
{
    public TravelPage(TravelViewModel viewModel)
    {
        IndicatorView dots = new IndicatorView()
            .IndicatorColor(Colors.Gray)
            .AppThemeBinding(IndicatorView.SelectedIndicatorColorProperty, Colors.Black, Colors.White)
            .CenterHorizontal();

        CarouselView carousel = new CarouselView()
            .IndicatorView(dots)
            .Loop(false)
            .ItemsSource(viewModel.Places)
            .ItemTemplate(() => new VerticalStackLayout()
                .Padding(16, 0)
                .Children(
                    new Image()
                        .Bind(Image.SourceProperty, static (Place place) => place.Photo)
                        .Height(200),
                    new Label()
                        .Bind(Label.TextProperty, static (Place place) => place.Name)
                        .FontSize(22)
                        .CenterHorizontal()))
            .Height(250);

        Content = new VerticalStackLayout()
            .Spacing(12)
            .Children(carousel, dots)
            .CenterVertical();
    }
}

record Place(string Name, string Photo);

class TravelViewModel
{
    public ObservableCollection<Place> Places { get; } =
        [new("Dolomites", "photo.png"), new("Mount Fuji", "photo.png")];
}
```

![A photo of mountains with the name Dolomites below it, and two dots with the first one selected](../../images/markup/carouselview-places.png)

Each method returns the [`CarouselView`](xref:Microsoft.Maui.Controls.CarouselView), so you can chain them. [Properties](#properties) lists each property and its method.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Items

`ItemsSource` takes any collection:

```csharp
new CarouselView()
    .ItemsSource(new[] { "Welcome", "Choose a plan", "Get started" });
```

Use an `ObservableCollection<T>` when items are added or removed while the page is open. The carousel then updates itself. Change the collection only on the UI thread.

## Item template

`ItemTemplate` describes one item. Pass a lambda that creates the views of an item. .NET MAUI calls it each time it needs new views, so create them inside it. A binding in the template reads from the item:

```csharp
new CarouselView()
    .ItemTemplate(() => new Label()
        .Bind(Label.TextProperty, static (Place place) => place.Name)
        .FontSize(32)
        .Center())
    .Height(200);
```

`ItemTemplate` also takes a `DataTemplate`. The template must create a view. A `ViewCell` or a page is the build error [`MCTM014`](../diagnostics.md#mctm014).

To use a different template for different items, use a `TemplateSelector<TItem>`:

```csharp
new CarouselView()
    .ItemTemplate(new TemplateSelector<Place>()
        .When(static place => place.Name is "Dolomites", () => new Label()
            .Bold()
            .Bind(Label.TextProperty, static (Place place) => place.Name))
        .Default(() => new Label()
            .Bind(Label.TextProperty, static (Place place) => place.Name)))
    .Height(200);
```

To choose between templates that you keep in fields, use `ItemTemplateSelector` with a lambda. For more, see [Data templates](../data-templates.md#choose-a-template-for-each-item).

Give a `CarouselView` a height, or a `Star` row of a [`Grid`](../layouts/grid.md). In a `VerticalStackLayout` it has no fixed height of its own.

## Empty view

`EmptyView` shows while the collection is empty or `ItemsSource` is `null`. Pass a text, or any view. `EmptyViewTemplate` describes how to show the object that you pass to `EmptyView`, and that object is its binding context:

```csharp
new CarouselView()
    .EmptyView(new Label()
        .Text("No places yet")
        .Center());
```

## Layout

A `CarouselView` moves sideways. To move up and down, use `VerticalList`:

```csharp
new CarouselView()
    .VerticalList(itemSpacing: 8)
    .Height(300);
```

`HorizontalList(itemSpacing: 8)` adds space between the items and keeps the direction. The space is 0 when you leave it out. Both methods stop at one item at a time, as a carousel does by default.

`ItemsLayout` takes a `LinearItemsLayout` that you create. With a new `LinearItemsLayout`, a swipe can end between two items, so set the snap points too:

```csharp
new CarouselView()
    .ItemsLayout(new LinearItemsLayout(ItemsLayoutOrientation.Horizontal)
        .ItemSpacing(8)
        .SnapPointsType(SnapPointsType.MandatorySingle)
        .SnapPointsAlignment(SnapPointsAlignment.Center))
    .Height(300);
```

`PeekAreaInsets` shows a part of the previous and the next item, so users see that they can swipe:

```csharp
new CarouselView()
    .PeekAreaInsets(new Thickness(40, 0));
```

## Current item

`CurrentItem` is the item on screen, and `Position` is its index. To know which one the user swiped to, bind one of them and pass a second lambda, the setter. Without it, the user's swipe doesn't reach the view model:

```csharp
new CarouselView()
    .Bind(
        CarouselView.CurrentItemProperty,
        static (TravelViewModel vm) => vm.CurrentPlace,
        static (TravelViewModel vm, Place? place) => vm.CurrentPlace = place);
```

```csharp
new CarouselView()
    .Bind(
        CarouselView.PositionProperty,
        static (TravelViewModel vm) => vm.PlaceIndex,
        static (TravelViewModel vm, int index) => vm.PlaceIndex = index);
```

The carousel moves when the view model changes the value and raises `PropertyChanged`. To set the item or the index once, without a binding, use `CurrentItem` or `Position`.

## Indicators

To show a dot for each item, create an [`IndicatorView`](indicatorview.md) and pass it to `IndicatorView`, as in the first sample. It then gets its items and its position from the carousel. The carousel doesn't show the dots itself, so add the indicator view to your layout too.

When your code creates the carousel first, link the other way with `LinkTo`:

```csharp
new VerticalStackLayout()
    .Children(
        new CarouselView()
            .Assign(out CarouselView steps)
            .ItemsSource(new[] { "Welcome", "Choose a plan", "Get started" })
            .Height(200),
        new IndicatorView()
            .LinkTo(steps)
            .SelectedIndicatorColor(Colors.DodgerBlue)
            .CenterHorizontal());
```

## Swiping and scrolling

| In C# Markup | Sets |
| ------------ | ---- |
| `Loop(false)` | Stops at the first and last item. By default the carousel goes around. |
| `IsSwipeEnabled(false)` | The user can't swipe. Change `Position` from code. |
| `IsBounceEnabled(false)` | No bounce at the ends |
| `IsScrollAnimated(false)` | No scroll animation when the item changes |
| `HorizontalScrollBarVisibility(ScrollBarVisibility.Never)` | The horizontal scroll bar |
| `VerticalScrollBarVisibility(ScrollBarVisibility.Never)` | The vertical scroll bar |
| `ScrollBarVisibility(ScrollBarVisibility.Never)` | Both scroll bars |
| `ItemsUpdatingScrollMode(ItemsUpdatingScrollMode.KeepScrollOffset)` | What stays in view when items are added |

## Load more

To load items while the user swipes, set `RemainingItemsThreshold` and a command. The command runs when the number of items after the visible one reaches the threshold:

```csharp
new CarouselView()
    .Loop(false)
    .RemainingItemsThreshold(2)
    .Bind(
        CarouselView.RemainingItemsThresholdReachedCommandProperty,
        static (TravelViewModel vm) => vm.LoadMoreCommand);
```

On iOS and Mac Catalyst, the command currently doesn't run when the user swipes sideways, so no more items are loaded there. Keep `Loop` set to `false`: with `true`, the default, the command still doesn't run on a swipe, and on iOS it currently runs while the page opens, which can crash the app ([dotnet/maui#41536](https://github.com/dotnet/maui/issues/41536)).

`RemainingItemsThresholdReachedCommand(command)` sets a command that you already have, and `RemainingItemsThresholdReachedCommandParameter` sets its parameter.

## Bindings

`Bind` connects a property of the carousel to a property of the view model. The carousel changes when the view model raises `PropertyChanged`:

```csharp
new CarouselView()
    .Bind(CarouselView.ItemsSourceProperty, static (TravelViewModel vm) => vm.Places);
```

In this sample and the next ones, `TravelViewModel` stands for your own view model. It must be the carousel's binding context: set it as the `BindingContext` of the page.

The lambda must name a property, such as `vm.Places` or `vm.Trip.Places`. Logic, such as `vm.Places.Take(3)`, compiles but throws an `InvalidOperationException`. To change the value, add `convert`. When the binding also writes to the view model, add `convertBack` too: without it, the user's change doesn't reach the view model.

For more, see [Bindings](../bindings.md).

## Commands

Bind `CurrentItemChangedCommand` to run a command when the user swipes to another item. `CurrentItem` tells the command which one:

```csharp
new CarouselView()
    .Bind(
        CarouselView.CurrentItemProperty,
        static (TravelViewModel vm) => vm.CurrentPlace,
        static (TravelViewModel vm, Place? place) => vm.CurrentPlace = place)
    .Bind(
        CarouselView.CurrentItemChangedCommandProperty,
        static (TravelViewModel vm) => vm.ShowPlaceCommand);
```

If you bind `Position` instead of `CurrentItem`, use `PositionChangedCommand`.

When you already have the command object, the methods `CurrentItemChangedCommand` and `PositionChangedCommand` set it, and take an optional parameter.

`BindCommand` doesn't work on a `CarouselView`: it throws an `ArgumentException`.

### Run a command from an item

In an item, the binding context is that item. To run a command of the page's view model, pass the view model as `source`:

```csharp
class PlacesPage : ContentPage
{
    public PlacesPage(TravelViewModel viewModel)
    {
        Content = new CarouselView()
            .ItemsSource(viewModel.Places)
            .ItemTemplate(() => new Button()
                .Bind(
                    Button.TextProperty,
                    static (Place place) => place.Name,
                    stringFormat: "Open {0}")
                .BindCommand(
                    static (TravelViewModel vm) => vm.OpenPlaceCommand,
                    source: viewModel,
                    parameterGetter: static (Place place) => place.Name)
                .Center());
    }
}
```

To pass the item itself as the parameter, see [Pass the whole item](../commands.md#pass-the-whole-item).

For more, see [Commands](../commands.md).

## Events

`CarouselView` has the events `CurrentItemChanged`, `PositionChanged`, `Scrolled`, `ScrollToRequested` and `RemainingItemsThresholdReached`. Each has a method with `On` in front of its name, which adds a handler and returns the carousel:

```csharp
class TourPage : ContentPage
{
    public TourPage()
    {
        Content = new CarouselView()
            .ItemsSource(new[] { "Welcome", "Choose a plan", "Get started" })
            .OnPositionChanged(e => Title = $"Step {e.CurrentPosition + 1}");
    }
}
```

For more, see [Events](../events.md).

## Colors

`BackgroundColor` colors the area behind the items. Set the colors of an item in its item template:

```csharp
new CarouselView()
    .BackgroundColor(Colors.DarkSlateBlue)
    .ItemTemplate(() => new Label()
        .Bind(Label.TextProperty, static (Place place) => place.Name)
        .TextColor(Colors.White)
        .Center());
```

## Size and margin

```csharp
new CarouselView()
    .Height(300)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

A `CarouselView` has no `Padding`. Use `Margin` around the carousel, or `Padding` in the item template.

## Position

A carousel fills the space that its layout gives it, unless you position it:

```csharp
new CarouselView()
    .Height(200)
    .Bottom();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new CarouselView()
    .Row(0)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. The carousel changes when the theme changes:

```csharp
new CarouselView()
    .AppThemeBinding(CarouselView.BackgroundColorProperty, Colors.WhiteSmoke, Colors.Black);
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<CarouselView>` holds property values that several carousels share:

```csharp
static class CarouselStyles
{
    public static Style<CarouselView> Gallery { get; } = new Style<CarouselView>(
            (CarouselView.LoopProperty, false))
        .AddAppThemeBinding(CarouselView.BackgroundColorProperty, Colors.WhiteSmoke, Colors.Black);
}
```

```csharp
new CarouselView()
    .Style(CarouselStyles.Gallery);
```

For more, see [Styles](../styles.md).

## Disable or hide

To keep the user on the current item, use `IsSwipeEnabled(false)`. `IsVisible(false)` hides the carousel.

## Accessibility and UI tests

Screen readers read the views in each item. Describe the views that have no text, such as images:

```csharp
new CarouselView()
    .AutomationId("PlacesCarousel")
    .ItemTemplate(() => new Image()
        .Bind(Image.SourceProperty, static (Place place) => place.Photo)
        .Bind(SemanticProperties.DescriptionProperty, static (Place place) => place.Name));
```

`AutomationId` is the name that UI tests use to find the carousel. For more, see [Accessibility](../accessibility.md).

## Properties

`CarouselView` declares these properties or gets them from `ItemsView`. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `CarouselView` property | Type | In C# Markup |
| ----------------------- | ---- | ------------ |
| `CurrentItem` | `object` | `CurrentItem(...)`, or `Bind(CarouselView.CurrentItemProperty, ...)` |
| `CurrentItemChangedCommand` | `ICommand` | `CurrentItemChangedCommand(...)`, or `Bind(CarouselView.CurrentItemChangedCommandProperty, ...)` |
| `CurrentItemChangedCommandParameter` | `object` | `CurrentItemChangedCommandParameter("places")` |
| `EmptyView` | `object` | `EmptyView("No places yet")` |
| `EmptyViewTemplate` | `DataTemplate` | `EmptyViewTemplate(...)` |
| `HorizontalScrollBarVisibility` | `ScrollBarVisibility` | `HorizontalScrollBarVisibility(ScrollBarVisibility.Never)` |
| `IndicatorView` | `IndicatorView` | `IndicatorView(...)`, see [Indicators](#indicators) |
| `IsBounceEnabled` | `bool` | `IsBounceEnabled(false)` |
| `IsDragging` | `bool` | Read-only: `true` while the user scrolls through the items |
| `IsScrollAnimated` | `bool` | `IsScrollAnimated(false)` |
| `IsScrolling` | `bool` | Set by .NET MAUI while the carousel scrolls |
| `IsSwipeEnabled` | `bool` | `IsSwipeEnabled(false)` |
| `ItemsLayout` | `LinearItemsLayout` | `VerticalList()`, `HorizontalList()` or `ItemsLayout(...)`, see [Layout](#layout) |
| `ItemsSource` | `IEnumerable` | `ItemsSource(...)` |
| `ItemsUpdatingScrollMode` | `ItemsUpdatingScrollMode` | `ItemsUpdatingScrollMode(ItemsUpdatingScrollMode.KeepScrollOffset)` |
| `ItemTemplate` | `DataTemplate` | `ItemTemplate(...)`, `ItemTemplateSelector(...)` |
| `Loop` | `bool` | `Loop(false)` |
| `PeekAreaInsets` | `Thickness` | `PeekAreaInsets(new Thickness(40, 0))` |
| `Position` | `int` | `Position(2)`, or `Bind(CarouselView.PositionProperty, ...)` |
| `PositionChangedCommand` | `ICommand` | `PositionChangedCommand(...)`, or `Bind(CarouselView.PositionChangedCommandProperty, ...)` |
| `PositionChangedCommandParameter` | `object` | `PositionChangedCommandParameter("places")` |
| `RemainingItemsThreshold` | `int` | `RemainingItemsThreshold(2)` |
| `RemainingItemsThresholdReachedCommand` | `ICommand` | `RemainingItemsThresholdReachedCommand(command)` |
| `RemainingItemsThresholdReachedCommandParameter` | `object` | `RemainingItemsThresholdReachedCommandParameter("older")` |
| `VerticalScrollBarVisibility` | `ScrollBarVisibility` | `VerticalScrollBarVisibility(ScrollBarVisibility.Never)` |
| `VisibleViews` | `ObservableCollection<View>` | Read-only: the views on screen |

## Examples

You can find a `CarouselView` with an `IndicatorView` in [OnboardingPage.cs](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/Lists/OnboardingPage.cs) of the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [CarouselView in .NET MAUI](/dotnet/maui/user-interface/controls/carouselview/)
- [IndicatorView in C# Markup](indicatorview.md)
- [CollectionView in C# Markup](collectionview.md)
