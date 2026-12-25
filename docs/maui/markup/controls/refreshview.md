---
title: RefreshView in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Add pull to refresh to a list with a .NET MAUI RefreshView in C# Markup, run a command of your view model, bind IsRefreshing and set the spinner color.
ms.date: 12/25/2026
---

# RefreshView in C# Markup

The following page shows a news list that the user pulls down to refresh:

```csharp
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

class NewsPage : ContentPage
{
    public NewsPage(NewsViewModel viewModel)
    {
        BindingContext = viewModel;
        Title = "News";

        Content = new RefreshView
        {
            Content = new CollectionView()
                .ItemsSource(viewModel.Stories)
                .ItemTemplate(new DataTemplate(() => new Label()
                    .Bind(Label.TextProperty, static (Story story) => story.Title)
                    .Padding(16, 12)))
        }
        .BindCommand(static (NewsViewModel vm) => vm.RefreshCommand)
        .Bind(
            RefreshView.IsRefreshingProperty,
            static (NewsViewModel vm) => vm.IsRefreshing,
            static (NewsViewModel vm, bool isRefreshing) => vm.IsRefreshing = isRefreshing);
    }
}

record Story(string Title);

class NewsViewModel : INotifyPropertyChanged
{
    public NewsViewModel() => RefreshCommand = new Command(Refresh);

    public event PropertyChangedEventHandler? PropertyChanged;

    public ObservableCollection<Story> Stories { get; } =
        [new("Library opens late on Fridays"), new("New bike lanes on Main Street")];
    public ICommand RefreshCommand { get; }

    public bool IsRefreshing
    {
        get;
        set { field = value; PropertyChanged?.Invoke(this, new(nameof(IsRefreshing))); }
    }

    void Refresh()
    {
        Stories.Insert(0, new("The farmers market is back"));
        IsRefreshing = false;
    }
}
```

![A page with the title News and a turning spinner above the stories Library opens late on Fridays and New bike lanes on Main Street](../../images/markup/refreshview-news.png)

Each method returns the [`RefreshView`](xref:Microsoft.Maui.Controls.RefreshView), so you can chain them. Properties without a method, such as `Content` and `RefreshColor`, go in the braces after `new RefreshView`. [Properties](#properties) lists both kinds.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Content

Set `Content` to a view that scrolls, such as a [`CollectionView`](collectionview.md) or a [`ScrollView`](scrollview.md):

```csharp
new RefreshView
{
    Content = new ScrollView
    {
        Content = new Label().Text("Pull down to refresh").Padding(16, 16)
    }
};
```

## Refreshing

When the user pulls down, `IsRefreshing` becomes `true`, the spinner shows and the command runs. The spinner stays until `IsRefreshing` is `false` again, so set it to `false` when your work is done. In the first sample, `Refresh` does that.

For work such as a web request, use an [asynchronous command](../commands.md#asynchronous-commands). This sample uses the `AsyncRelayCommand` of the `CommunityToolkit.Mvvm` NuGet package. Set `IsRefreshing` to `false` in `finally`, so that the spinner also stops when the request fails. Catch the exception of a failed request, because an exception that leaves the method crashes the app:

```csharp
using System.ComponentModel;
using CommunityToolkit.Mvvm.Input;

class ForecastViewModel : INotifyPropertyChanged
{
    public ForecastViewModel() => RefreshCommand = new AsyncRelayCommand(RefreshForecast);

    public event PropertyChangedEventHandler? PropertyChanged;

    public AsyncRelayCommand RefreshCommand { get; }

    public bool IsRefreshing
    {
        get;
        set { field = value; PropertyChanged?.Invoke(this, new(nameof(IsRefreshing))); }
    }

    async Task RefreshForecast()
    {
        try
        {
            // Stands for a web request
            await Task.Delay(TimeSpan.FromSeconds(1));
        }
        catch (HttpRequestException)
        {
            // Tell the user that the request failed
        }
        finally
        {
            IsRefreshing = false;
        }
    }
}
```

Setting `IsRefreshing` to `true` from code also shows the spinner and runs the command.

## Bindings

`Bind` connects a property of the refresh view to a property of the view model. Bind `IsRefreshing` with a second lambda, the setter. Without it, the user's pull doesn't reach the view model, and the spinner can keep turning:

```csharp
new RefreshView()
    .Bind(
        RefreshView.IsRefreshingProperty,
        static (NewsViewModel vm) => vm.IsRefreshing,
        static (NewsViewModel vm, bool isRefreshing) => vm.IsRefreshing = isRefreshing);
```

In this sample and the next ones, `NewsViewModel` stands for your own view model. It must be the binding context of the refresh view: set it as the `BindingContext` of the page, as in the first sample. The view model raises `PropertyChanged` when a value changes.

The lambda must name a public property, such as `vm.IsRefreshing`. Logic, such as `!vm.IsRefreshing`, compiles but throws an `InvalidOperationException`. To change the value, add `convert`. When the binding also writes to the view model, add `convertBack` too: without it, the user's change doesn't reach the view model.

For more, see [Bindings](../bindings.md).

## Commands

`BindCommand` runs a command of the view model when the user refreshes:

```csharp
new RefreshView()
    .BindCommand(static (NewsViewModel vm) => vm.RefreshCommand);
```

To pass a parameter to the command, add `parameterGetter`:

```csharp
new RefreshView()
    .BindCommand(
        static (NewsViewModel vm) => vm.RefreshSourceCommand,
        parameterGetter: static (NewsViewModel vm) => vm.Source);
```

For a parameter that never changes, set `CommandParameter`:

```csharp
new RefreshView { CommandParameter = "home" }
    .BindCommand(static (NewsViewModel vm) => vm.RefreshSourceCommand);
```

For more, see [Commands](../commands.md).

## Events

`RefreshView` has the event `Refreshing`. `Invoke` gives you the refresh view, so you can subscribe in the same chain:

```csharp
class InboxPage : ContentPage
{
    public InboxPage()
    {
        Content = new RefreshView
        {
            Content = new ScrollView
            {
                Content = new Label().Text("No new messages").Padding(16, 12)
            }
        }
        .Invoke(refreshView => refreshView.Refreshing += HandleRefreshing);
    }

    async void HandleRefreshing(object? sender, EventArgs e)
    {
        await Task.Delay(TimeSpan.FromSeconds(1));

        if (sender is RefreshView refreshView)
        {
            refreshView.IsRefreshing = false;
        }
    }
}
```

For more, see [Events](../events.md).

## Colors

`RefreshColor` is the color of the spinner. `BackgroundColor` sets the color behind it:

```csharp
new RefreshView { RefreshColor = Colors.White }
    .BackgroundColor(Colors.DarkGreen);
```

## Size and margin

```csharp
new RefreshView()
    .Height(400)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin-padding.md)]

## Position

A refresh view fills the space that its layout gives it, unless you position it:

```csharp
new RefreshView()
    .Height(400)
    .Top();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new RefreshView()
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. The spinner color changes when the theme changes:

```csharp
new RefreshView()
    .AppThemeBinding(RefreshView.RefreshColorProperty, Colors.DarkGreen, Colors.LightGreen);
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<RefreshView>` holds property values that several refresh views share:

```csharp
static class RefreshStyles
{
    public static Style<RefreshView> Primary { get; } = new Style<RefreshView>()
        .AddAppThemeBinding(RefreshView.RefreshColorProperty, Colors.DarkGreen, Colors.LightGreen);
}
```

```csharp
new RefreshView()
    .Style(RefreshStyles.Primary);
```

For more, see [Styles](../styles.md).

## Disable or hide

To turn off pull to refresh and keep the content usable, set `IsRefreshEnabled`:

```csharp
new RefreshView()
    .Bind(RefreshView.IsRefreshEnabledProperty, static (NewsViewModel vm) => vm.CanRefresh);
```

Pull to refresh is also off while the `CanExecute` of the command returns `false`. `IsEnabled(false)` disables the refresh view and its content. `IsVisible(false)` hides both.

## Accessibility and UI tests

Screen readers read the views inside the refresh view. Pulling down is a touch gesture, so also offer a button that runs the same command:

```csharp
new VerticalStackLayout
{
    new Button()
        .Text("Refresh")
        .AutomationId("RefreshButton")
        .BindCommand(static (NewsViewModel vm) => vm.RefreshCommand)
};
```

`AutomationId` is the name that UI tests use to find a view. For more, see [Accessibility](../accessibility.md).

## Properties

`RefreshView` declares these properties or gets them from a base type. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `RefreshView` property | Type | In C# Markup |
| ---------------------- | ---- | ------------ |
| `CascadeInputTransparent` | `bool` | `new RefreshView { CascadeInputTransparent = false }` |
| `Command` | `ICommand` | `BindCommand(...)`, or `new RefreshView { Command = command }` |
| `CommandParameter` | `object` | `BindCommand(..., parameterGetter: ...)`, or `new RefreshView { CommandParameter = "home" }` |
| `Content` | `View` | `new RefreshView { Content = new CollectionView() }` |
| `ControlTemplate` | `ControlTemplate` | `new RefreshView { ControlTemplate = ... }` |
| `IsClippedToBounds` | `bool` | `new RefreshView { IsClippedToBounds = true }` |
| `IsRefreshEnabled` | `bool` | `new RefreshView { IsRefreshEnabled = false }` |
| `IsRefreshing` | `bool` | `Bind(RefreshView.IsRefreshingProperty, ...)` |
| `Padding` | `Thickness` | `Padding(16, 8)`, `Paddings(left: 16)` |
| `RefreshColor` | `Color` | `new RefreshView { RefreshColor = Colors.DarkGreen }` |
| `SafeAreaEdges` | `SafeAreaEdges` | `new RefreshView { SafeAreaEdges = SafeAreaEdges.None }` |

## Examples

You can find a `RefreshView` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/NewsPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [RefreshView in .NET MAUI](/dotnet/maui/user-interface/controls/refreshview)
- [CollectionView in C# Markup](collectionview.md)
