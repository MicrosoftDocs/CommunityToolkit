---
title: StackLayout in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Use a .NET MAUI StackLayout in C# Markup to stack views vertically or horizontally, change its orientation while the app runs, and show a list of items.
ms.date: 12/25/2026
---

# StackLayout in C# Markup

The following page shows two buttons that are stacked in a tall window and side by side in a wide one:

```csharp
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

class PhotoActionsPage : ContentPage
{
    readonly StackLayout actions;

    public PhotoActionsPage(PhotoActionsViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new StackLayout()
            .Spacing(12)
            .Padding(24)
            .Center()
            .Children(
                new Button { CornerRadius = 8 }
                    .Text("Share photo", Colors.White)
                    .BackgroundColor(Colors.DarkGreen)
                    .BindCommand(static (PhotoActionsViewModel vm) => vm.ShareCommand),
                new Button { CornerRadius = 8 }
                    .Text("Delete photo", Colors.White)
                    .BackgroundColor(Colors.DarkRed)
                    .BindCommand(static (PhotoActionsViewModel vm) => vm.DeleteCommand))
            .Assign(out actions);

        SizeChanged += HandleSizeChanged;
    }

    void HandleSizeChanged(object? sender, EventArgs e) =>
        actions.Orientation = Width > Height
            ? StackOrientation.Horizontal
            : StackOrientation.Vertical;
}

class PhotoActionsViewModel
{
    public ICommand ShareCommand { get; } = new Command(static () => Console.WriteLine("Shared"));
    public ICommand DeleteCommand { get; } = new Command(static () => Console.WriteLine("Deleted"));
}
```

![A green Share photo button above a red Delete photo button](../../images/markup/stacklayout-actions.png)

Each method returns the [`StackLayout`](xref:Microsoft.Maui.Controls.StackLayout), so you can chain them. Properties without a method, such as `Shadow`, go in the braces after `new StackLayout`. [Properties](#properties) lists the layout's own properties.

When the direction never changes, use a [`VerticalStackLayout`](verticalstacklayout.md) or a [`HorizontalStackLayout`](horizontalstacklayout.md). They're faster.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Orientation

`Orientation` is `Vertical` when you don't set it. For views side by side, set `Horizontal`:

```csharp
new StackLayout()
    .Orientation(StackOrientation.Horizontal)
    .Spacing(8)
    .Children(
        new Image().Source("heart.png").Size(24),
        new Label().Text("128 likes").CenterVertical());
```

## Child views

`Children` adds views to the layout. The layout shows them in the order you write them. `Spacing` is the space between two views, and it's 0 when you don't set it:

```csharp
new StackLayout()
    .Spacing(8)
    .Children(
        new Label().Text("Shipping address").Bold(),
        new Entry().Placeholder("Street"),
        new Entry().Placeholder("City"));
```

`Children` skips `null`, so you can write a condition such as `isAdmin ? editButton : null` in the call. To add the views of an array or a list, spread it into the call: `Children([.. views])`.

The layout has no text or font properties. Set them on each view, or use a [style](../styles.md).

A `StackLayout` doesn't wrap its views to a second row or column. To wrap them, use a [`FlexLayout`](flexlayout.md). To give one view the space that's left, use a [`Grid`](grid.md).

## Items from a list

To create one view for each item of a list, give the layout an `ItemsSource` and an `ItemTemplate`. In the template, a binding uses the item:

```csharp
new StackLayout()
    .Spacing(8)
    .Bind(BindableLayout.ItemsSourceProperty, static (RecipeViewModel vm) => vm.Tags)
    .ItemTemplate(() => new Label()
        .Padding(12, 4)
        .AppThemeBinding(Label.BackgroundColorProperty, Colors.LightGray, Colors.DimGray)
        .Bind(Label.TextProperty, static (Tag tag) => tag.Name))
    .EmptyView("No tags");
```

`RecipeViewModel` and `Tag` stand for your own types. Set the view model as the `BindingContext` of the page, as in the first sample.

| In C# Markup | Does |
| ------------ | ---- |
| `ItemsSource(tags)` | Sets the list |
| `ItemTemplate(() => new Label())` | Creates the view of each item. Also takes a `DataTemplate`. |
| `ItemTemplateSelector(selector)` | Chooses a template for each item |
| `EmptyView("No tags")` | Shows a text or a view while the list is empty |
| `EmptyViewTemplate(() => new Label())` | Creates the empty view from a template |

- With a list, the layout replaces the views that you put in `Children`.
- With an `ObservableCollection`, the layout changes when you add or remove an item.
- The layout creates a view for every item. For a long list, use a [`CollectionView`](../controls/collectionview.md), which creates views as they're needed.

For more, see [BindableLayout](bindablelayout.md).

## Scrolling

A `StackLayout` doesn't scroll. When its views can be larger than the screen, put it in a [`ScrollView`](../controls/scrollview.md). For a horizontal stack, set the orientation of the `ScrollView` too:

```csharp
new ScrollView()
    .Orientation(ScrollOrientation.Horizontal)
    .Content(new StackLayout()
        .Orientation(StackOrientation.Horizontal)
        .Spacing(8)
        .Children(new Button().Text("Today"), new Button().Text("This week")));
```

Don't put a `CollectionView` or a `ScrollView` in a vertical `StackLayout`, because it then has no fixed height to scroll in. Put it in a `Star` row of a [`Grid`](grid.md).

## Bindings

`Bind` connects a property of the layout to a property of the view model. This layout changes its direction when `IsCompact` changes:

```csharp
new StackLayout()
    .Children(new Button().Text("Cancel"), new Button().Text("Save"))
    .Bind(
        StackLayout.OrientationProperty,
        static (EditorViewModel vm) => vm.IsCompact,
        convert: static (bool isCompact) =>
            isCompact ? StackOrientation.Vertical : StackOrientation.Horizontal);
```

`EditorViewModel` stands for your own view model. It must raise `PropertyChanged` when `IsCompact` changes. The views in a layout have the same binding context as the layout, unless you set another one.

For more, see [Bindings](../bindings.md).

## Commands

A layout has no `Command` property. To run a command when the user taps anywhere in the layout, use `BindTapGesture`:

```csharp
new StackLayout()
    .Orientation(StackOrientation.Horizontal)
    .Spacing(8)
    .Children(
        new Image().Source("share.png").Size(24),
        new Label().Text("Share").CenterVertical())
    .BindTapGesture(static (PhotoViewModel vm) => vm.ShareCommand);
```

For more, see [Commands](../commands.md) and [Gestures](../gestures.md).

## Events

`StackLayout` has no events of its own. It has the events that every view has, such as `Loaded` and `SizeChanged`. `Invoke` gives you the layout, so you can subscribe in the same chain:

```csharp
class ToolbarPage : ContentPage
{
    public ToolbarPage()
    {
        Content = new StackLayout()
            .Invoke(layout => layout.SizeChanged += HandleSizeChanged);
    }

    void HandleSizeChanged(object? sender, EventArgs e)
    {
        if (sender is StackLayout layout)
        {
            Title = $"Width: {layout.Width:F0}";
        }
    }
}
```

For more, see [Events](../events.md).

## Colors

`BackgroundColor` sets one color. `Background` takes a brush, for example a gradient:

```csharp
new StackLayout()
    .Children(new Label().Text("Premium", Colors.White))
    .Padding(16)
    .Background(new LinearGradientBrush(
        [new GradientStop(Colors.Purple, 0), new GradientStop(Colors.DarkBlue, 1)],
        new Point(0, 0),
        new Point(1, 0)));
```

For a border or rounded corners, put the layout in a [`Border`](../controls/border.md).

For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new StackLayout()
    .Height(56)
    .Margin(16, 8)
    .Padding(12, 0);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin-padding.md)]

## Position

This layout is as large as its views need and sits in the middle of the screen:

```csharp
new StackLayout()
    .Children(new Label().Text("No messages"))
    .Center();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a `StackLayout`, the methods for its direction do nothing on its views: `Top`, `CenterVertical` and `Bottom` in a vertical one, `Start`, `CenterHorizontal` and `End` in a horizontal one.

In a [`Grid`](grid.md), choose the cell of the layout with `Row` and `Column`:

```csharp
new StackLayout()
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. The layout changes when the theme changes:

```csharp
new StackLayout()
    .AppThemeBinding(VisualElement.BackgroundColorProperty, Colors.LightGray, Colors.DimGray);
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<StackLayout>` holds property values that several layouts share:

```csharp
static class RowStyles
{
    public static Style<StackLayout> Toolbar { get; } = new Style<StackLayout>(
        (StackLayout.OrientationProperty, StackOrientation.Horizontal),
        (StackBase.SpacingProperty, 12.0),
        (Layout.PaddingProperty, new Thickness(16, 8)));
}
```

```csharp
new StackLayout()
    .Style(RowStyles.Toolbar);
```

Give each value the type of its property.

To use the style for every `StackLayout` of the app, call `Resources.Add(RowStyles.Toolbar)` in the constructor of your `App` class, after `InitializeComponent()`. For more, see [Styles](../styles.md).

## Disable or hide

`IsEnabled(false)` disables the layout and every view in it:

```csharp
new StackLayout()
    .Children(new Button().Text("Cancel"), new Button().Text("Save"))
    .IsEnabled(false);
```

`IsVisible(false)` hides the layout with its views. A hidden layout takes no space in a stack layout.

## Accessibility and UI tests

`AutomationId` is the name that UI tests use to find the layout:

```csharp
new StackLayout()
    .AutomationId("PhotoActions");
```

Don't set `SemanticDescription` on a layout that has views in it. On iOS, the screen reader then can't reach those views. Describe the views instead. For more, see [Accessibility](../accessibility.md).

## Properties

`StackLayout` declares `Orientation` and gets the other properties from its base types `StackBase` and `Layout`. Properties that every view has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `StackLayout` property | Type | In C# Markup |
| -------------------------------- | ---- | ------------ |
| `CascadeInputTransparent` | `bool` | `CascadeInputTransparent(false)` |
| `IsClippedToBounds` | `bool` | `IsClippedToBounds(true)` |
| `Orientation` | `StackOrientation` | `Orientation(StackOrientation.Horizontal)` |
| `Padding` | `Thickness` | `Padding(24, 12)`, `Paddings(left: 24)` |
| `SafeAreaEdges` | `SafeAreaEdges` | `SafeAreaEdges(SafeAreaEdges.All)` |
| `Spacing` | `double` | `Spacing(12)` |

## Examples

You can find a `StackLayout` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/LayoutsPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [StackLayout in .NET MAUI](/dotnet/maui/user-interface/layouts/stacklayout)
- [VerticalStackLayout in C# Markup](verticalstacklayout.md)
- [HorizontalStackLayout in C# Markup](horizontalstacklayout.md)
