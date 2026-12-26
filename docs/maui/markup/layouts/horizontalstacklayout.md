---
title: HorizontalStackLayout in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Place views side by side with a .NET MAUI HorizontalStackLayout in C# Markup, set spacing and padding, show a list of items, and make it scroll sideways.
ms.date: 12/25/2026
---

# HorizontalStackLayout in C# Markup

The following page shows a quantity picker for a shopping cart, with its views side by side:

```csharp
using System.ComponentModel;
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

class QuantityPage : ContentPage
{
    public QuantityPage(QuantityViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new HorizontalStackLayout()
            .Spacing(16)
            .Center()
            .Children(
                new Button { CornerRadius = 8 }
                    .Text("-", Colors.White)
                    .FontSize(20)
                    .BackgroundColor(Colors.DarkGreen)
                    .Size(48)
                    .BindCommand(static (QuantityViewModel vm) => vm.RemoveCommand),
                new Label()
                    .FontSize(20)
                    .CenterVertical()
                    .Bind(Label.TextProperty, static (QuantityViewModel vm) => vm.Quantity),
                new Button { CornerRadius = 8 }
                    .Text("+", Colors.White)
                    .FontSize(20)
                    .BackgroundColor(Colors.DarkGreen)
                    .Size(48)
                    .BindCommand(static (QuantityViewModel vm) => vm.AddCommand));
    }
}

class QuantityViewModel : INotifyPropertyChanged
{
    public QuantityViewModel()
    {
        AddCommand = new Command(() => Quantity++);
        RemoveCommand = new Command(() => Quantity = Math.Max(0, Quantity - 1));
    }

    public event PropertyChangedEventHandler? PropertyChanged;
    public ICommand AddCommand { get; }
    public ICommand RemoveCommand { get; }

    public int Quantity
    {
        get;
        set
        {
            field = value;
            PropertyChanged?.Invoke(this, new(nameof(Quantity)));
        }
    } = 2;
}
```

![A dark green minus button, the number 2 and a dark green plus button side by side](../../images/markup/horizontalstacklayout-quantity.png)

Each method returns the [`HorizontalStackLayout`](xref:Microsoft.Maui.Controls.HorizontalStackLayout), so you can chain them. Properties without a method, such as `Shadow`, go in the braces after `new HorizontalStackLayout`. [Properties](#properties) lists the layout's own properties.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Child views

`Children` adds views to the layout. The layout shows them side by side, in the order you write them. `Spacing` is the space between two views, and it's 0 when you don't set it:

```csharp
new HorizontalStackLayout()
    .Spacing(8)
    .Children(
        new Image().Source("heart.png").Size(24),
        new Label().Text("128 likes").CenterVertical());
```

`Children` skips `null`, so you can write a condition such as `isNew ? newLabel : null` in the call. To add the views of an array or a list, spread it into the call: `Children([.. views])`.

The layout has no text or font properties. Set them on each view, or use a [style](../styles.md).

A `HorizontalStackLayout` doesn't wrap its views to a second line. To wrap them, use a [`FlexLayout`](flexlayout.md).

The text of a long label doesn't wrap either, because the layout gives each view the width that it asks for. To give one view the width that's left, so that its text wraps, use a [`Grid`](grid.md).

## Items from a list

To create one view for each item of a list, give the layout an `ItemsSource` and an `ItemTemplate`. In the template, a binding uses the item:

```csharp
new HorizontalStackLayout()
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

A `HorizontalStackLayout` doesn't scroll. When its views can be wider than the screen, put it in a [`ScrollView`](../controls/scrollview.md) that scrolls sideways:

```csharp
new ScrollView()
    .Orientation(ScrollOrientation.Horizontal)
    .Content(new HorizontalStackLayout()
        .Spacing(8)
        .Children(new Button().Text("Today"), new Button().Text("This week")));
```

## Bindings

`Bind` connects a property of the layout to a property of the view model. This layout is visible only when the order can be changed:

```csharp
new HorizontalStackLayout()
    .Children(new Button().Text("Edit order"))
    .Bind(VisualElement.IsVisibleProperty, static (OrderViewModel vm) => vm.CanEdit);
```

`OrderViewModel` stands for your own view model. The views in a layout have the same binding context as the layout, unless you set another one.

For more, see [Bindings](../bindings.md).

## Commands

A layout has no `Command` property. To run a command when the user taps anywhere in the layout, use `BindTapGesture`:

```csharp
new HorizontalStackLayout()
    .Spacing(8)
    .Children(
        new Image().Source("share.png").Size(24),
        new Label().Text("Share").CenterVertical())
    .BindTapGesture(static (PhotoViewModel vm) => vm.ShareCommand);
```

For more, see [Commands](../commands.md) and [Gestures](../gestures.md).

## Events

`HorizontalStackLayout` has no events of its own. It has the events that every view has, such as `Loaded` and `SizeChanged`. `Invoke` gives you the layout, so you can subscribe in the same chain:

```csharp
class ToolbarPage : ContentPage
{
    public ToolbarPage()
    {
        Content = new HorizontalStackLayout()
            .Invoke(layout => layout.SizeChanged += HandleSizeChanged);
    }

    void HandleSizeChanged(object? sender, EventArgs e)
    {
        if (sender is HorizontalStackLayout layout)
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
new HorizontalStackLayout()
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
new HorizontalStackLayout()
    .Height(56)
    .Margin(16, 8)
    .Padding(12, 0);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin-padding.md)]

## Position

This layout is as wide as its views need and sits at the bottom right of a left-to-right screen:

```csharp
new HorizontalStackLayout()
    .Children(new Button().Text("Cancel"), new Button().Text("Save"))
    .End()
    .Bottom();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

The same methods place the views inside your `HorizontalStackLayout`, such as `CenterVertical` for the label in the first sample.

In a [`Grid`](grid.md), choose the cell of the layout with `Row` and `Column`:

```csharp
new HorizontalStackLayout()
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. The layout changes when the theme changes:

```csharp
new HorizontalStackLayout()
    .AppThemeBinding(VisualElement.BackgroundColorProperty, Colors.LightGray, Colors.DimGray);
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<HorizontalStackLayout>` holds property values that several layouts share:

```csharp
static class RowStyles
{
    public static Style<HorizontalStackLayout> Actions { get; } = new Style<HorizontalStackLayout>(
        (StackBase.SpacingProperty, 12.0),
        (Layout.PaddingProperty, new Thickness(16, 8)));
}
```

```csharp
new HorizontalStackLayout()
    .Style(RowStyles.Actions);
```

Give each value the type of its property.

To use the style for every `HorizontalStackLayout` of the app, call `Resources.Add(RowStyles.Actions)` in the constructor of your `App` class, after `InitializeComponent()`. For more, see [Styles](../styles.md).

## Disable or hide

`IsEnabled(false)` disables the layout and every view in it:

```csharp
new HorizontalStackLayout()
    .Children(new Button().Text("Cancel"), new Button().Text("Save"))
    .IsEnabled(false);
```

`IsVisible(false)` hides the layout with its views. A hidden layout takes no space in a stack layout.

## Accessibility and UI tests

`AutomationId` is the name that UI tests use to find the layout:

```csharp
new HorizontalStackLayout()
    .AutomationId("QuantityPicker");
```

Don't set `SemanticDescription` on a layout that has views in it. On iOS, the screen reader then can't reach those views. Describe the views instead. For more, see [Accessibility](../accessibility.md).

## Properties

`HorizontalStackLayout` gets these properties from its base types `StackBase` and `Layout`. Properties that every view has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `HorizontalStackLayout` property | Type | In C# Markup |
| -------------------------------- | ---- | ------------ |
| `CascadeInputTransparent` | `bool` | `CascadeInputTransparent(false)` |
| `IsClippedToBounds` | `bool` | `IsClippedToBounds(true)` |
| `Padding` | `Thickness` | `Padding(24, 12)`, `Paddings(left: 24)` |
| `SafeAreaEdges` | `SafeAreaEdges` | `SafeAreaEdges(SafeAreaEdges.All)` |
| `Spacing` | `double` | `Spacing(12)` |

## Examples

You can find C# Markup pages in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/tree/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [HorizontalStackLayout in .NET MAUI](/dotnet/maui/user-interface/layouts/horizontalstacklayout)
- [VerticalStackLayout in C# Markup](verticalstacklayout.md)
- [FlexLayout in C# Markup](flexlayout.md)
