---
title: ScrollView in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Make content scroll with a .NET MAUI ScrollView in C# Markup, scroll sideways, scroll from code, react to scrolling and set scroll bars and padding.
ms.date: 12/25/2026
---

# ScrollView in C# Markup

The following page shows terms of use that are longer than the screen, with an **Accept** button at the end:

```csharp
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

class TermsPage : ContentPage
{
    public TermsPage(TermsViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new ScrollView()
            .Content(new VerticalStackLayout()
                .Padding(24)
                .Children(
                    new Label().Text("Terms of use").FontSize(24).Bold(),
                    new Label().Bind(Label.TextProperty, static (TermsViewModel vm) => vm.Terms),
                    new Button()
                        .Text("Accept", Colors.White)
                        .BackgroundColor(Colors.DarkGreen)
                        .Margins(top: 16)
                        .BindCommand(static (TermsViewModel vm) => vm.AcceptCommand)));
    }
}

class TermsViewModel
{
    public string Terms { get; } = string.Join("\n\n", Enumerable.Range(1, 40)
        .Select(number => $"{number}. You keep the rights to everything that you post."));

    public ICommand AcceptCommand { get; } = new Command(static () => Console.WriteLine("Accepted"));
}
```

![The heading Terms of use above a long numbered list that continues below the screen](../../images/markup/scrollview-terms.png)

Each method returns the [`ScrollView`](xref:Microsoft.Maui.Controls.ScrollView), so you can chain them. Properties without a method, such as `Shadow`, go in the braces after `new ScrollView`. [Properties](#properties) lists the scroll view's own properties.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Content

A `ScrollView` shows one view, which the `Content` method sets. For several views, use a layout, such as a `VerticalStackLayout`:

```csharp
new ScrollView()
    .Content(new VerticalStackLayout()
        .Children(
            new Label().Text("Chapter 1"),
            new Label().Text("Chapter 2")));
```

To keep a button on the screen below the scrolling part, use a [`Grid`](../layouts/grid.md). Give the scroll view a `Star` row, so that it has a fixed height to scroll in:

```csharp
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

new Grid { RowDefinitions = Rows.Define(Star, Auto) }
    .Children(
        new ScrollView()
            .Content(new Label().Text("A long text").Padding(24))
            .Row(0)
            .Column(0),

        new Button()
            .Text("Accept")
            .Row(1)
            .Column(0));
```

A [`CollectionView`](collectionview.md) scrolls by itself, so don't put it in a `ScrollView`.

## Orientation

A `ScrollView` scrolls up and down. To scroll sideways, use `Orientation`:

```csharp
new ScrollView()
    .Orientation(ScrollOrientation.Horizontal)
    .Content(new HorizontalStackLayout()
        .Children(
            new Image().Source("dotnet_bot.png").Width(240),
            new Image().Source("photo.png").Width(240)));
```

`Both` scrolls in both directions, and `Neither` turns scrolling off.

## Scroll from code

`ScrollToAsync` scrolls to a position, or to a view inside the scroll view. Keep the scroll view in a variable with `Assign`:

```csharp
class ArticlePage : ContentPage
{
    readonly ScrollView scrollView;

    public ArticlePage()
    {
        Content = new ScrollView()
            .Content(new VerticalStackLayout()
                .Padding(24)
                .Children(
                    new Label()
                        .Text(string.Join("\n\n", Enumerable.Repeat("A long article.", 60))),
                    new Button()
                        .Text("Back to top")
                        .Invoke(button => button.Clicked += HandleBackToTopClicked)))
            .Assign(out scrollView);
    }

    async void HandleBackToTopClicked(object? sender, EventArgs e)
    {
        await scrollView.ScrollToAsync(0, 0, animated: true);
    }
}
```

To bring a view on screen, use `await scrollView.ScrollToAsync(view, ScrollToPosition.MakeVisible, true)`.

## Scroll bars

`ScrollBarVisibility` sets both scroll bars:

```csharp
new ScrollView()
    .ScrollBarVisibility(ScrollBarVisibility.Never);
```

To set one of them, use `VerticalScrollBarVisibility` or `HorizontalScrollBarVisibility`:

```csharp
new ScrollView()
    .VerticalScrollBarVisibility(ScrollBarVisibility.Always);
```

## Bindings

`Bind` connects a property of the scroll view to a property of the view model. The scroll view changes when the view model raises `PropertyChanged`:

```csharp
new ScrollView()
    .Bind(ScrollView.OrientationProperty, static (TermsViewModel vm) => vm.Direction);
```

In this sample, `TermsViewModel` stands for your own view model. It must be the binding context of the scroll view: set it as the `BindingContext` of the page, as in the first sample.

The lambda must name a property, such as `vm.Direction`. Logic in the lambda compiles but throws an `InvalidOperationException`. To change the value, add `convert`.

For more, see [Bindings](../bindings.md).

## Events

`ScrollView` has the event `Scrolled`. `Invoke` gives you the scroll view, so you can subscribe in the same chain:

```csharp
class ReaderPage : ContentPage
{
    public ReaderPage()
    {
        Content = new ScrollView()
            .Content(new Label()
                .Text(string.Join("\n\n", Enumerable.Repeat("A long story.", 60)))
                .Padding(24))
            .Invoke(scrollView => scrollView.Scrolled += HandleScrolled);
    }

    void HandleScrolled(object? sender, ScrolledEventArgs e)
    {
        Title = e.ScrollY > 100 ? "Reading" : "Start";
    }
}
```

For more, see [Events](../events.md).

## Colors

```csharp
new ScrollView()
    .Content(new Label().Text("Welcome", Colors.White))
    .BackgroundColor(Colors.DarkSlateBlue);
```

## Size and margin

```csharp
new ScrollView()
    .Height(300)
    .Margin(16, 8)
    .Padding(24, 12);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin-padding.md)]

## Position

A scroll view fills the space that its layout gives it. You can position it:

```csharp
new ScrollView()
    .Width(320)
    .CenterHorizontal();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

On a scroll view that scrolls up and down, avoid `Top`, `CenterVertical`, `Center` and `Bottom`. The scroll view is then only as tall as its content, and doesn't fill the page when the content is short.

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new ScrollView()
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. The scroll view changes when the theme changes:

```csharp
new ScrollView()
    .AppThemeBinding(ScrollView.BackgroundColorProperty, Colors.White, Colors.Black);
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<ScrollView>` holds property values that several scroll views share:

```csharp
static class ScrollStyles
{
    public static Style<ScrollView> Page { get; } = new Style<ScrollView>(
            (ScrollView.PaddingProperty, new Thickness(24)))
        .AddAppThemeBinding(ScrollView.BackgroundColorProperty, Colors.White, Colors.Black);
}
```

```csharp
new ScrollView()
    .Style(ScrollStyles.Page);
```

For more, see [Styles](../styles.md).

## Disable or hide

`IsEnabled(false)` disables the scroll view and every view inside it. To only stop scrolling, use `Orientation(ScrollOrientation.Neither)`. `IsVisible(false)` hides the scroll view.

## Accessibility and UI tests

Screen readers read the views inside a scroll view. Describe those views, not the scroll view:

```csharp
new ScrollView()
    .Content(new Label().Text("Terms of use").SemanticHeadingLevel(SemanticHeadingLevel.Level1))
    .AutomationId("TermsScrollView");
```

`AutomationId` is the name that UI tests use to find the scroll view. For more, see [Accessibility](../accessibility.md).

## Properties

`ScrollView` declares these properties or gets them from `Layout`. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `ScrollView` property | Type | In C# Markup |
| --------------------- | ---- | ------------ |
| `CascadeInputTransparent` | `bool` | `CascadeInputTransparent(false)` |
| `Content` | `View` | `Content(new Label())` |
| `ContentSize` | `Size` | Read-only: the size of the content |
| `HorizontalScrollBarVisibility` | `ScrollBarVisibility` | `HorizontalScrollBarVisibility(ScrollBarVisibility.Never)`, `ScrollBarVisibility(ScrollBarVisibility.Never)` |
| `IsClippedToBounds` | `bool` | `new ScrollView { IsClippedToBounds = true }` |
| `Orientation` | `ScrollOrientation` | `Orientation(ScrollOrientation.Horizontal)` |
| `Padding` | `Thickness` | `Padding(24, 12)`, `Paddings(left: 24)` |
| `SafeAreaEdges` | `SafeAreaEdges` | `SafeAreaEdges(SafeAreaEdges.None)` |
| `ScrollX` | `double` | Read-only: how far it has scrolled sideways |
| `ScrollY` | `double` | Read-only: how far it has scrolled down |
| `VerticalScrollBarVisibility` | `ScrollBarVisibility` | `VerticalScrollBarVisibility(ScrollBarVisibility.Never)`, `ScrollBarVisibility(ScrollBarVisibility.Never)` |

In .NET MAUI 11, a scroll view with `InputTransparent(true)` blocks input to its content, even with `CascadeInputTransparent(false)`. To let taps through a container and keep its views usable, use a layout.

To keep the content clear of the keyboard, set `SafeAreaEdges` on the page or layout around the scroll view, not on the scroll view.

## Examples

You can find a `ScrollView` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/LayoutsPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [ScrollView in .NET MAUI](/dotnet/maui/user-interface/controls/scrollview)
- [CollectionView in C# Markup](collectionview.md)
- [VerticalStackLayout in C# Markup](../layouts/verticalstacklayout.md)
