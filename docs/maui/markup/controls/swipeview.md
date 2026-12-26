---
title: SwipeView in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Add swipe actions such as Delete to a row with a .NET MAUI SwipeView in C# Markup, run commands of your view model, and set swipe mode, icons and colors.
ms.date: 12/25/2026
---

# SwipeView in C# Markup

The following page shows a task list. The user swipes a row to the left and taps **Delete**:

```csharp
using System.Collections.ObjectModel;
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

class TodoPage : ContentPage
{
    public TodoPage(TodoViewModel viewModel)
    {
        Title = "Tasks";

        Content = new CollectionView()
            .ItemsSource(viewModel.Items)
            .ItemTemplate(new DataTemplate(() => new SwipeView
            {
                RightItems = new SwipeItems
                {
                    new SwipeItem { BackgroundColor = Colors.Firebrick, TextColor = Colors.White }
                        .Text("Delete")
                        .BindCommand(
                            static (TodoViewModel vm) => vm.DeleteCommand,
                            source: viewModel,
                            parameterGetter: static (TodoItem item) => item.Name)
                },
                Content = new Label()
                    .Bind(Label.TextProperty, static (TodoItem item) => item.Name)
                    .Padding(16, 20)
            }));
    }
}

record TodoItem(string Name);

class TodoViewModel
{
    public TodoViewModel() => DeleteCommand = new Command<string>(
        name => Items.Remove(new TodoItem(name)));

    public ObservableCollection<TodoItem> Items { get; } =
        [new("Buy milk and bread for the weekend"), new("Call Sam")];
    public ICommand DeleteCommand { get; }
}
```

![A page with the title Tasks, where the first row is moved to the left and shows a red Delete button at its right end, above the row Call Sam](../../images/markup/swipeview-tasks.png)

Each method returns the [`SwipeView`](xref:Microsoft.Maui.Controls.SwipeView), so you can chain them. Properties without a method, such as `Content` and `RightItems`, go in the braces after `new SwipeView`. [Properties](#properties) lists both kinds.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

> [!NOTE]
> A `SwipeView` needs touch. On Windows, it can't be swiped with a mouse.

## Swipe items

`Content` is the view that the user swipes. The items that appear go in one of four collections, named after the side where they appear:

| In C# Markup | The user swipes |
| ------------ | --------------- |
| `new SwipeView { LeftItems = [new SwipeItem().Text("Done")] }` | To the right |
| `new SwipeView { RightItems = [new SwipeItem().Text("Delete")] }` | To the left |
| `new SwipeView { TopItems = [new SwipeItem().Text("Pin")] }` | Down |
| `new SwipeView { BottomItems = [new SwipeItem().Text("Share")] }` | Up |

A [`SwipeItem`](xref:Microsoft.Maui.Controls.SwipeItem) is a button with a text and an icon. Put an image in the *Resources/Images* folder of your project, and set it as `IconImageSource`:

```csharp
new SwipeItem
{
    IconImageSource = "delete.png",
    IconColor = Colors.White,
    BackgroundColor = Colors.Firebrick,
    TextColor = Colors.White
}
.Text("Delete");
```

Of the text and image methods, only `Text("Delete")` works on a `SwipeItem`. `TextColor`, `Text` with a color, `FontSize`, `Font`, `Bold`, `Italic` and `Source` compile, but throw a `NotSupportedException`. Set `TextColor` and `IconImageSource` in the braces. Set `BackgroundColor` and `TextColor` on each swipe item: without both, its text is white on iOS and Mac Catalyst and can't be read on a light page.

### Swipe mode

To run an item as soon as the user swipes far enough, set the `Mode` of the collection to `Execute`:

```csharp
new SwipeView
{
    Threshold = 100,
    RightItems = new SwipeItems(
    [
        new SwipeItem { BackgroundColor = Colors.SteelBlue, TextColor = Colors.White }
            .Text("Archive")
    ])
    {
        Mode = SwipeMode.Execute
    }
};
```

| In C# Markup | Sets |
| ------------ | ---- |
| `new SwipeItems { Mode = SwipeMode.Execute }` | The swipe runs the first item. The default, `Reveal`, shows the items and waits for a tap. |
| `new SwipeItems { SwipeBehaviorOnInvoked = SwipeBehaviorOnInvoked.RemainOpen }` | The items stay open after one runs |
| `new SwipeView { Threshold = 100 }` | How far the user swipes to open the items |

### Your own swipe items

A `SwipeItemView` shows any view as a swipe item:

```csharp
new SwipeView
{
    RightItems =
    [
        new SwipeItemView
        {
            Content = new Label()
                .Text("Archive", Colors.White)
                .Center()
        }
        .BackgroundColor(Colors.SteelBlue)
        .Width(96)
    ]
};
```

## Open and close

`Open` and `Close` show and hide the items from code. Keep the swipe view in a field with `Assign`:

```csharp
class TaskPage : ContentPage
{
    readonly SwipeView taskRow;

    public TaskPage()
    {
        Content = new VerticalStackLayout
        {
            new SwipeView
            {
                RightItems =
                [
                    new SwipeItem { BackgroundColor = Colors.Firebrick, TextColor = Colors.White }
                        .Text("Delete")
                ],
                Content = new Label().Text("Buy milk and bread for the weekend").Padding(16, 20)
            }
            .Assign(out taskRow),

            new Button()
                .Text("Show actions")
                .Invoke(button => button.Clicked += HandleShowActionsClicked)
        };
    }

    void HandleShowActionsClicked(object? sender, EventArgs e)
    {
        taskRow.Open(OpenSwipeItem.RightItems);
    }
}
```

`taskRow.Close()` hides the items again. Both methods do nothing before the swipe view is on the screen.

## Bindings

`Bind` connects a property of the swipe view or of a swipe item to a property of the view model. It changes when the view model raises `PropertyChanged`:

```csharp
new SwipeItem()
    .Text("Delete")
    .Bind(SwipeItem.IsVisibleProperty, static (TodoViewModel vm) => vm.CanDelete);
```

In this sample and the next ones, `TodoViewModel` stands for your own view model. It must be the binding context: set it as the `BindingContext` of the page. In a row of a list, the binding context is the item of the row.

The lambda must name a public property, such as `vm.CanDelete`. Logic, such as `!vm.CanDelete`, compiles but throws an `InvalidOperationException`. To change the value, add `convert`.

For more, see [Bindings](../bindings.md).

## Commands

`BindCommand` works on `SwipeItem` and `SwipeItemView`, not on the `SwipeView` itself:

```csharp
new SwipeItem()
    .Text("Archive")
    .BindCommand(static (TodoViewModel vm) => vm.ArchiveCommand);
```

In a row of a list, pass the view model of the page as `source`, and get the parameter from the item with `parameterGetter`, as in the first sample. `parameterGetter` must name a property of the item. A lambda that returns the item itself throws an `InvalidOperationException`. To pass the item, see [Pass the whole item](../commands.md#pass-the-whole-item).

For more, see [Commands](../commands.md).

## Events

`SwipeView` has the events `SwipeStarted`, `SwipeChanging` and `SwipeEnded`. A `SwipeItem` has the event `Invoked`. `Invoke` gives you the object, so you can subscribe in the same chain:

```csharp
class MailPage : ContentPage
{
    public MailPage()
    {
        Content = new SwipeView
        {
            RightItems =
            [
                new SwipeItem { BackgroundColor = Colors.SteelBlue, TextColor = Colors.White }
                    .Text("Archive")
                    .Invoke(item => item.Invoked += HandleArchiveInvoked)
            ],
            Content = new Label().Text("Lunch on Friday?").Padding(16, 20)
        }
        .CenterVertical()
        .Invoke(row => row.SwipeEnded += HandleSwipeEnded);
    }

    void HandleArchiveInvoked(object? sender, EventArgs e)
    {
        Title = "Archived";
    }

    void HandleSwipeEnded(object? sender, SwipeEndedEventArgs e)
    {
        Title = e.IsOpen ? "Open" : "Closed";
    }
}
```

For more, see [Events](../events.md).

## Colors

`BackgroundColor` of the swipe view colors the area behind its content. Each swipe item has its own `BackgroundColor`, `TextColor` and `IconColor`, which you set in its braces:

```csharp
new SwipeView
{
    RightItems =
    [
        new SwipeItem { BackgroundColor = Colors.Firebrick, TextColor = Colors.White }
            .Text("Delete")
    ],
    Content = new Label().Text("Buy milk").Padding(16, 20)
}
.BackgroundColor(Colors.Transparent);
```

## Size and margin

```csharp
new SwipeView()
    .Height(64)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin-padding.md)]

## Position

A swipe view fills the space that its layout gives it, unless you position it:

```csharp
new SwipeView()
    .Height(64)
    .Top();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new SwipeView()
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. It also works on a swipe item:

```csharp
new SwipeItem { TextColor = Colors.White }
    .Text("Delete")
    .AppThemeBinding(SwipeItem.BackgroundColorProperty, Colors.Firebrick, Colors.DarkRed);
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<SwipeView>` holds property values that several swipe views share:

```csharp
static class SwipeStyles
{
    public static Style<SwipeView> Row { get; } = new(
        (SwipeView.ThresholdProperty, 100.0),
        (SwipeView.HeightRequestProperty, 64.0));
}
```

```csharp
new SwipeView()
    .Style(SwipeStyles.Row);
```

The `Style` method doesn't work on a `SwipeItem`, because it isn't a view. Set the property in the braces:

```csharp
static class SwipeItemStyles
{
    public static Style<SwipeItem> Delete { get; } = new(
        (SwipeItem.BackgroundColorProperty, Colors.Firebrick),
        (SwipeItem.TextColorProperty, Colors.White));
}
```

```csharp
new SwipeItem { Style = SwipeItemStyles.Delete }
    .Text("Delete");
```

For more, see [Styles](../styles.md).

## Disable or hide

`IsEnabled(false)` stops the swipe. `IsVisible(false)` hides the swipe view and its content.

A swipe item with a command is disabled when the `CanExecute` of the command returns `false`. To hide an item, bind its `IsVisible` property, as in [Bindings](#bindings).

## Accessibility and UI tests

Swipe items are hidden until the user swipes, so offer another way to reach each action, such as a button on a details page.

```csharp
new SwipeView
{
    Content = new Label().Text("Buy milk")
}
.AutomationId("TaskRow");
```

`AutomationId` is the name that UI tests use to find the swipe view. For more, see [Accessibility](../accessibility.md).

## Properties

`SwipeView` declares these properties or gets them from a base type. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `SwipeView` property | Type | In C# Markup |
| -------------------- | ---- | ------------ |
| `BottomItems` | `SwipeItems` | `new SwipeView { BottomItems = [new SwipeItem().Text("Share")] }` |
| `CascadeInputTransparent` | `bool` | `new SwipeView { CascadeInputTransparent = false }` |
| `Content` | `View` | `new SwipeView { Content = new Label() }` |
| `ControlTemplate` | `ControlTemplate` | `new SwipeView { ControlTemplate = ... }` |
| `IsClippedToBounds` | `bool` | `new SwipeView { IsClippedToBounds = true }` |
| `LeftItems` | `SwipeItems` | `new SwipeView { LeftItems = [new SwipeItem().Text("Done")] }` |
| `Padding` | `Thickness` | `Padding(16, 8)`, `Paddings(left: 16)` |
| `RightItems` | `SwipeItems` | `new SwipeView { RightItems = [new SwipeItem().Text("Delete")] }` |
| `SafeAreaEdges` | `SafeAreaEdges` | `new SwipeView { SafeAreaEdges = SafeAreaEdges.None }` |
| `Threshold` | `double` | `new SwipeView { Threshold = 100 }` |
| `TopItems` | `SwipeItems` | `new SwipeView { TopItems = [new SwipeItem().Text("Pin")] }` |

## Examples

The sample app has no `SwipeView` page. For more C# Markup, see the pages of the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/tree/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [SwipeView in .NET MAUI](/dotnet/maui/user-interface/controls/swipeview)
- [CollectionView in C# Markup](collectionview.md)
