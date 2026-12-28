---
title: SearchBar in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Create a .NET MAUI SearchBar in C# Markup, search as the user types or when they press the search button, show the results, and set its look.
ms.date: 12/25/2026
---

# SearchBar in C# Markup

The following page shows a `SearchBar` that filters a list of fruit while the user types:

```csharp
using System.Collections.ObjectModel;
using CommunityToolkit.Maui.Markup;
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

class FruitPage : ContentPage
{
    public FruitPage(FruitViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new Grid
        {
            RowDefinitions = Rows.Define(Auto, Star), RowSpacing = 12, Padding = 16,
            Children =
            {
                new SearchBar()
                    .Placeholder("Search fruit")
                    .Bind(
                        SearchBar.TextProperty,
                        static (FruitViewModel vm) => vm.Query,
                        static (FruitViewModel vm, string? query) => vm.Query = query ?? "")
                    .Row(0).Column(0),

                new CollectionView().ItemsSource(viewModel.Results).Row(1).Column(0)
            }
        };
    }
}

class FruitViewModel
{
    readonly string[] fruit = ["Apple", "Apricot", "Banana", "Grape", "Mango", "Pineapple"];

    public FruitViewModel() => Query = "ap";
    public ObservableCollection<string> Results { get; } = [];

    public string Query
    {
        get;
        set
        {
            field = value;
            Results.Clear();
            foreach (var name in fruit.Where(
                name => name.Contains(value, StringComparison.CurrentCultureIgnoreCase)))
                Results.Add(name);
        }
    } = "";
}
```

![A search bar with the text ap above a list that shows Apple, Apricot, Grape and Pineapple](../../images/markup/searchbar-results.png)

Each method returns the [`SearchBar`](xref:Microsoft.Maui.Controls.SearchBar), so you can chain them. Properties without a method, such as `SearchIconColor`, go in the braces after `new SearchBar`. [Properties](#properties) lists both kinds.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Placeholder

The placeholder is the hint that shows while the search bar is empty. `Placeholder` sets the text, and optionally its color:

```csharp
new SearchBar()
    .Placeholder("Search fruit", Colors.Gray);
```

`PlaceholderColor` sets only the color.

## Keyboard and input

Set these properties in the braces:

| In C# Markup | What it does |
| ------------ | ------------ |
| `new SearchBar { Keyboard = Keyboard.Email }` | Chooses the on-screen keyboard |
| `new SearchBar { ReturnType = ReturnType.Done }` | Changes the look of the return key. The default is `Search`. |
| `new SearchBar { MaxLength = 50 }` | Limits the number of characters |
| `new SearchBar { IsReadOnly = true }` | Shows the text but doesn't let the user change it |
| `new SearchBar { IsSpellCheckEnabled = false }` | Turns off spell check |
| `new SearchBar { IsTextPredictionEnabled = false }` | Turns off suggestions and auto-correction |

## Bindings

`Bind` connects `Text` to a property of the view model. Pass a second lambda that writes what the user types back:

```csharp
new SearchBar()
    .Bind(
        SearchBar.TextProperty,
        static (CatalogViewModel vm) => vm.Query,
        static (CatalogViewModel vm, string? query) => vm.Query = query ?? "");
```

Without the second lambda, the user's change doesn't reach the view model. To search as the user types, run the search in the setter of your view model property, as in the first sample.

In this sample and the next ones, `CatalogViewModel` stands for your own view model. It must be the search bar's binding context: set it as the `BindingContext` of the page, as in the first sample.

The first lambda must name a public property, such as `vm.Query` or `vm.Filter.Query`. Logic, such as `vm.Query.Trim()`, compiles but throws an `InvalidOperationException`. To change the value, add `convert`, and `convertBack` for the way back. Without `convertBack`, the user's change doesn't reach the view model.

For more, see [Bindings](../bindings.md).

## Commands

To search only when the user presses the search button on the keyboard, bind `SearchCommand`:

```csharp
new SearchBar()
    .Bind(
        SearchBar.TextProperty,
        static (CatalogViewModel vm) => vm.Query,
        static (CatalogViewModel vm, string? query) => vm.Query = query ?? "")
    .Bind(SearchBar.SearchCommandProperty, static (CatalogViewModel vm) => vm.SearchCommand);
```

The command reads the text from the view model. To pass a value to the command instead, bind or set `SearchCommandParameter`.

Don't use `BindCommand` on a `SearchBar`: it compiles, but throws an `ArgumentException`.

For more, see [Commands](../commands.md).

## Events

`SearchBar` has the events `TextChanged` and `SearchButtonPressed`. `TextChanged` is raised on every change of the text, also when the user clears it. `Invoke` gives you the search bar, so you can subscribe in the same chain:

```csharp
class SearchPage : ContentPage
{
    public SearchPage()
    {
        Content = new SearchBar()
            .Placeholder("Search")
            .Invoke(searchBar => searchBar.SearchButtonPressed += HandleSearchButtonPressed);
    }

    void HandleSearchButtonPressed(object? sender, EventArgs e)
    {
        if (sender is SearchBar searchBar)
            Title = $"Results for {searchBar.Text}";
    }
}
```

For more, see [Events](../events.md).

## Text and fonts

```csharp
new SearchBar()
    .Font(family: "OpenSansRegular", size: 16)
    .Text("Mango");
```

| In C# Markup | Sets |
| ------------ | ---- |
| `Text("Mango")` | The text |
| `Text("Mango", Colors.Black)` | The text and its color |
| `TextColor(Colors.Black)` | The color of the text |
| `FontSize(16)` | The font size |
| `Bold()`, `Italic()` | Bold or italic text. The last one wins. For both, use `Font(bold: true, italic: true)`. |
| `Font(family, size, bold, italic)` | Several font properties at once. Each parameter is optional. |
| `new SearchBar { TextTransform = TextTransform.Uppercase }` | Changes the text to capital letters |
| `new SearchBar { CharacterSpacing = 1 }` | Adds space between the characters |

`family` is a font name that your app registers with `ConfigureFonts` in *MauiProgram.cs*. On iOS and Mac Catalyst, bold and italic have no effect on such a font, and the app template's *Styles.xaml* sets one. For more, see [Bold](../text-and-fonts.md#bold).

### Text alignment

These methods place the text inside the search bar:

```csharp
new SearchBar()
    .Placeholder("Search")
    .TextCenterHorizontal();
```

| In C# Markup | Places the text |
| ------------ | --------------- |
| `TextStart()`, `TextCenterHorizontal()`, `TextEnd()` | Horizontally |
| `TextTop()`, `TextCenterVertical()`, `TextBottom()` | Vertically |
| `TextCenter()` | In the middle, in both directions |

`TextCenter` moves the text, and `Center` moves the whole search bar. For left and right, see [Text and fonts](../text-and-fonts.md#text-alignment).

## Colors

Set the text color and the background color together, so that the text is readable in the light and the dark theme. The colors of the search icon and the cancel button go in the braces:

```csharp
new SearchBar { SearchIconColor = Colors.DarkGreen, CancelButtonColor = Colors.DarkRed }
    .Placeholder("Search fruit", Colors.DarkSlateGray)
    .Text("Mango", Colors.Black)
    .BackgroundColor(Colors.WhiteSmoke);
```

The cancel button clears the text. On iOS and Mac Catalyst, it shows only while the search bar has text. For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new SearchBar()
    .Placeholder("Search")
    .Width(300)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

## Position

A search bar fills the space that its layout gives it, unless you position it:

```csharp
new SearchBar()
    .Placeholder("Search")
    .Width(300)
    .CenterHorizontal();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new SearchBar()
    .Placeholder("Search")
    .Row(0)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

A search bar without colors of its own follows the theme. To choose the colors, use `AppThemeBinding`, which sets one value for the light theme and one for the dark theme:

```csharp
new SearchBar()
    .Placeholder("Search")
    .AppThemeBinding(SearchBar.TextColorProperty, Colors.Black, Colors.White)
    .AppThemeBinding(SearchBar.BackgroundColorProperty, Colors.WhiteSmoke, Colors.Black);
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<SearchBar>` holds property values that several search bars share:

```csharp
static class SearchStyles
{
    public static Style<SearchBar> Catalog { get; } = new Style<SearchBar>(
            (SearchBar.FontSizeProperty, 16.0),
            (SearchBar.SearchIconColorProperty, Colors.Gray))
        .AddAppThemeBinding(SearchBar.TextColorProperty, Colors.Black, Colors.White)
        .AddAppThemeBinding(SearchBar.BackgroundColorProperty, Colors.WhiteSmoke, Colors.Black);
}
```

```csharp
new SearchBar()
    .Placeholder("Search")
    .Style(SearchStyles.Catalog);
```

Give each value the type of its property.

To use the style for every search bar of the app, add it in the constructor of your `App` class, after `InitializeComponent()`. It replaces the whole `SearchBar` style in the app template's *Styles.xaml*, including the disabled look:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(SearchStyles.Catalog);
    }

    // Keep the rest of your App class.
}
```

To keep its values, see [Style every control of a type](../styles.md#style-every-control-of-a-type).

A second `Style` call replaces the first one. For more, see [Styles](../styles.md).

## Disable or hide

A search bar is disabled when the `CanExecute` of its `SearchCommand` returns `false`. Don't return `false` for an empty text, or the user can't type anything. When the result changes, call `ChangeCanExecute` on the `Command`.

Without a command, bind `IsEnabled`:

```csharp
new SearchBar()
    .Bind(SearchBar.IsEnabledProperty, static (CatalogViewModel vm) => vm.IsReady);
```

For a value that doesn't change, use `IsEnabled(false)`. `IsVisible(false)` hides the search bar.

## Accessibility and UI tests

Give each search bar a placeholder that says what it searches. `SemanticHint` and `Placeholder` share one value on Android, so don't give them different texts:

```csharp
new SearchBar()
    .Placeholder("Search fruit")
    .AutomationId("FruitSearchBar");
```

`AutomationId` is the name that UI tests use to find the search bar. For more, see [Accessibility](../accessibility.md).

## Properties

`SearchBar` has these properties, its own and those of `InputView`. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `SearchBar` property | Type | In C# Markup |
| -------------------- | ---- | ------------ |
| `CancelButtonColor` | `Color` | `new SearchBar { CancelButtonColor = Colors.DarkRed }` |
| `CharacterSpacing` | `double` | `new SearchBar { CharacterSpacing = 1 }` |
| `CursorPosition` | `int` | `new SearchBar { CursorPosition = 3 }` |
| `FontAttributes` | `FontAttributes` | `Bold()`, `Italic()`, or `Font(bold: true, italic: true)` |
| `FontAutoScalingEnabled` | `bool` | `new SearchBar { FontAutoScalingEnabled = false }` |
| `FontFamily` | `string` | `Font(family: "OpenSansRegular")` |
| `FontSize` | `double` | `FontSize(16)` |
| `HorizontalTextAlignment` | `TextAlignment` | `TextStart()`, `TextCenterHorizontal()`, `TextEnd()` |
| `IsReadOnly` | `bool` | `new SearchBar { IsReadOnly = true }` |
| `IsSpellCheckEnabled` | `bool` | `new SearchBar { IsSpellCheckEnabled = false }` |
| `IsTextPredictionEnabled` | `bool` | `new SearchBar { IsTextPredictionEnabled = false }` |
| `Keyboard` | `Keyboard` | `new SearchBar { Keyboard = Keyboard.Email }` |
| `MaxLength` | `int` | `new SearchBar { MaxLength = 50 }` |
| `Placeholder` | `string` | `Placeholder("Search")` |
| `PlaceholderColor` | `Color` | `PlaceholderColor(Colors.Gray)` |
| `ReturnType` | `ReturnType` | `new SearchBar { ReturnType = ReturnType.Done }` |
| `SearchCommand` | `ICommand` | `Bind(...)`, or `new SearchBar { SearchCommand = searchCommand }` |
| `SearchCommandParameter` | `object` | `Bind(...)`, or `new SearchBar { SearchCommandParameter = "fruit" }` |
| `SearchIconColor` | `Color` | `new SearchBar { SearchIconColor = Colors.DarkGreen }` |
| `SelectionLength` | `int` | `new SearchBar { SelectionLength = 4 }` |
| `Text` | `string` | `Text("Mango")` |
| `TextColor` | `Color` | `TextColor(Colors.Black)` |
| `TextTransform` | `TextTransform` | `new SearchBar { TextTransform = TextTransform.Uppercase }` |
| `VerticalTextAlignment` | `TextAlignment` | `TextTop()`, `TextCenterVertical()`, `TextBottom()` |

## Examples

You can find C# Markup pages in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/tree/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [SearchBar in .NET MAUI](/dotnet/maui/user-interface/controls/searchbar)
- [Entry in C# Markup](entry.md)
- [CollectionView in C# Markup](collectionview.md)
