---
title: SearchBar in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Create a .NET MAUI SearchBar in C# Markup, search as the user types or when they press the search button, show the results, and set its look.
ms.date: 01/01/2027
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

        Content = new Grid()
            .Padding(16)
            .RowDefinitions(Auto, Star)
            .RowSpacing(12)
            .Children(
                new SearchBar()
                    .Placeholder("Search fruit")
                    .BindTwoWay(SearchBar.TextProperty, static (FruitViewModel vm) => vm.Query)
                    .Row(0).Column(0),

                new CollectionView().ItemsSource(viewModel.Results).Row(1).Column(0));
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

Each method returns the [`SearchBar`](xref:Microsoft.Maui.Controls.SearchBar), so you can chain them. Properties without a method go in the braces after `new SearchBar`. [Properties](#properties) lists the search bar's properties.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Placeholder

The placeholder is the hint that shows while the search bar is empty. `Placeholder` sets the text, and optionally its color:

```csharp
new SearchBar()
    .Placeholder("Search fruit", Colors.Gray);
```

`PlaceholderColor` sets only the color.

## Keyboard and input

These methods set how the search bar takes input:

| In C# Markup | What it does |
| ------------ | ------------ |
| `Keyboard(Keyboard.Email)` | Chooses the on-screen keyboard |
| `ReturnType(ReturnType.Done)` | Changes the look of the return key. The default is `Search`. |
| `MaxLength(50)` | Limits the number of characters. A longer text from the view model can be cut too, and `BindTwoWay` then writes the cut text to the view model. |
| `IsReadOnly(true)` | Shows the text but doesn't let the user change it |
| `IsSpellCheckEnabled(false)` | Turns off spell check |
| `IsTextPredictionEnabled(false)` | Turns off suggestions and auto-correction |

`Keyboard.Plain`, and a keyboard from `Keyboard.Create`, also decide spell check and suggestions. Choose them with the keyboard's flags, not with `IsSpellCheckEnabled` and `IsTextPredictionEnabled`.

## Bindings

`BindTwoWay` connects `Text` to a property of the view model, and writes back what the user types:

```csharp
new SearchBar()
    .BindTwoWay(SearchBar.TextProperty, static (CatalogViewModel vm) => vm.Query);
```

To search as the user types, run the search in the setter of your view model property, as in the first sample.

In this sample and the next ones, `CatalogViewModel` stands for your own view model. It must be the search bar's binding context: set it as the `BindingContext` of the page, as in the first sample.

The lambda must name a property, such as `vm.Query` or `vm.Filter.Query`. Logic, such as `vm.Query.Trim()`, is a [build error](../diagnostics.md#mctm008). To change the value, add `convert` and `convertBack`.

To only show the value, use `Bind` with `mode: BindingMode.OneWay`. To do more with the user's change than save it, give `Bind` [a second lambda](../bindings.md#bind-with-a-second-lambda).

For more, see [Bindings](../bindings.md).

## Commands

To search only when the user presses the search button on the keyboard, use `BindCommand`. It binds `SearchCommand`:

```csharp
new SearchBar()
    .BindTwoWay(SearchBar.TextProperty, static (CatalogViewModel vm) => vm.Query)
    .BindCommand(static (CatalogViewModel vm) => vm.SearchCommand);
```

The command reads the text from the view model. To pass it to the command instead, add `parameterGetter`, which binds `SearchCommandParameter`:

```csharp
new SearchBar()
    .BindTwoWay(SearchBar.TextProperty, static (CatalogViewModel vm) => vm.Query)
    .BindCommand(
        static (CatalogViewModel vm) => vm.SearchCommand,
        parameterGetter: static (CatalogViewModel vm) => vm.Query);
```

For this, the view model must raise `PropertyChanged` when `Query` changes. Otherwise the command gets the old text.

The search bar doesn't pass its text by itself. When no view model property holds the text, read it from the search bar, with [`parameterSource: Relative.Self`](../relative-bindings.md#the-control-itself):

```csharp
new SearchBar()
    .BindCommand(
        static (CatalogViewModel vm) => vm.SearchCommand,
        parameterGetter: static (SearchBar searchBar) => searchBar.Text,
        parameterSource: Relative.Self);
```

For a parameter that never changes, use `SearchCommandParameter`.

When you already have the command, set it with `SearchCommand`. A second value is a fixed parameter. In this sample, `viewModel` is your `CatalogViewModel`:

```csharp
new SearchBar()
    .SearchCommand(viewModel.SearchCommand, "fruit");
```

Don't pass the text this way: `SearchCommand(viewModel.SearchCommand, searchBar.Text)` reads the text only once, before the user types. To run a lambda or a method instead of a command, use [`OnSearchButtonPressed`](#events).

While the command can't run, the search bar is disabled, see [Disable or hide](#disable-or-hide).

For more, see [Commands](../commands.md).

## Events

`SearchBar` has the events `TextChanged` and `SearchButtonPressed`. `TextChanged` is raised on every change of the text, also when the user clears it. `OnTextChanged` and `OnSearchButtonPressed` add a handler and return the search bar:

```csharp
class SearchPage : ContentPage
{
    public SearchPage()
    {
        Content = new SearchBar()
            .Placeholder("Search")
            .OnSearchButtonPressed((searchBar, _) => Title = $"Results for {searchBar.Text}");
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
| `FontFamily("OpenSansSemibold")` | The font |
| `FontAttributes(FontAttributes.Bold)` | Bold, italic, both or neither (`FontAttributes.None`). It replaces what `Bold`, `Italic` or `Font` set before. |
| `FontAutoScalingEnabled(false)` | Keeps the font size when the user changes the text size of the device. The default is `true`. |
| `Uppercase()`, `Lowercase()` | Changes the text to capital or small letters |
| `TextTransform(TextTransform.None)` | Shows the text as written |
| `CharacterSpacing(1)` | Adds space between the characters |

`Uppercase`, `Lowercase` and `TextTransform` can change the text itself: a view model with a two-way binding can get the changed text. Platforms differ here. On Windows, a value that your code sets stays as it is in the view model.

To save text in capital or small letters, change the string in the view model. Do the same for Turkish casing: the three methods ignore the app's language, so a Turkish i becomes I, not İ.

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

To choose the alignment in your code, pass a value: `HorizontalTextAlignment(TextAlignment.End)` or `VerticalTextAlignment(TextAlignment.Center)`.

`TextCenter` moves the text, and `Center` moves the whole search bar. For left and right, see [Text and fonts](../text-and-fonts.md#text-alignment).

## Colors

Set the text color and the background color together, so that the text is readable in the light and the dark theme. `SearchIconColor` and `CancelButtonColor` color the search icon and the cancel button:

```csharp
new SearchBar()
    .Placeholder("Search fruit", Colors.DarkSlateGray)
    .Text("Mango", Colors.Black)
    .BackgroundColor(Colors.WhiteSmoke)
    .SearchIconColor(Colors.DarkGreen)
    .CancelButtonColor(Colors.DarkRed);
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

A search bar without colors of its own follows the theme. To choose the colors, pass a `light` and a `dark` value to `TextColor`, `PlaceholderColor`, `BackgroundColor`, `SearchIconColor` and `CancelButtonColor`:

```csharp
new SearchBar()
    .Placeholder("Search")
    .PlaceholderColor(light: Colors.DimGray, dark: Colors.LightGray)
    .TextColor(light: Colors.Black, dark: Colors.White)
    .BackgroundColor(light: Colors.WhiteSmoke, dark: Colors.Black)
    .SearchIconColor(light: Colors.DarkGreen, dark: Colors.LightGreen)
    .CancelButtonColor(light: Colors.DarkRed, dark: Colors.Salmon);
```

For a property without such a method, use `AppThemeBinding`. For more, see [Light and dark theme](../theming.md).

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

A search bar is disabled when the `CanExecute` of its `SearchCommand` returns `false`. Don't return `false` for an empty text, or the user can't type anything. When the result changes, call `ChangeCanExecute` on the `Command`. An `AsyncRelayCommand` also disables the search bar while it runs, see [Asynchronous commands](../commands.md#asynchronous-commands).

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
| `CancelButtonColor` | `Color` | `CancelButtonColor(Colors.DarkRed)`, `CancelButtonColor(light: Colors.DarkRed, dark: Colors.Salmon)` |
| `CharacterSpacing` | `double` | `CharacterSpacing(1)` |
| `CursorPosition` | `int` | `CursorPosition(3)` |
| `FontAttributes` | `FontAttributes` | `Bold()`, `Italic()`, `Font(bold: true, italic: true)` or `FontAttributes(FontAttributes.Bold)` |
| `FontAutoScalingEnabled` | `bool` | `FontAutoScalingEnabled(false)` |
| `FontFamily` | `string` | `FontFamily("OpenSansSemibold")`, or `Font(family: "OpenSansSemibold")` |
| `FontSize` | `double` | `FontSize(16)` |
| `HorizontalTextAlignment` | `TextAlignment` | `TextStart()`, `TextCenterHorizontal()`, `TextEnd()`, `HorizontalTextAlignment(TextAlignment.End)` |
| `IsReadOnly` | `bool` | `IsReadOnly(true)` |
| `IsSpellCheckEnabled` | `bool` | `IsSpellCheckEnabled(false)` |
| `IsTextPredictionEnabled` | `bool` | `IsTextPredictionEnabled(false)` |
| `Keyboard` | `Keyboard` | `Keyboard(Keyboard.Email)` |
| `MaxLength` | `int` | `MaxLength(50)` |
| `Placeholder` | `string` | `Placeholder("Search")` |
| `PlaceholderColor` | `Color` | `PlaceholderColor(Colors.Gray)`, `PlaceholderColor(light: Colors.Gray, dark: Colors.LightGray)` |
| `ReturnType` | `ReturnType` | `ReturnType(ReturnType.Done)` |
| `SearchCommand` | `ICommand` | `BindCommand(...)`, or `SearchCommand(searchCommand)` |
| `SearchCommandParameter` | `object` | `BindCommand(..., parameterGetter: ...)`, or `SearchCommandParameter("fruit")` |
| `SearchIconColor` | `Color` | `SearchIconColor(Colors.DarkGreen)`, `SearchIconColor(light: Colors.DarkGreen, dark: Colors.LightGreen)` |
| `SelectionLength` | `int` | `CursorPosition(0).SelectionLength(4)` |
| `Text` | `string` | `Text("Mango")` |
| `TextColor` | `Color` | `TextColor(Colors.Black)`, `TextColor(light: Colors.Black, dark: Colors.White)` |
| `TextTransform` | `TextTransform` | `Uppercase()`, `Lowercase()`, `TextTransform(TextTransform.None)` |
| `VerticalTextAlignment` | `TextAlignment` | `TextTop()`, `TextCenterVertical()`, `TextBottom()`, `VerticalTextAlignment(TextAlignment.Center)` |

## Examples

You can find a `SearchBar` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/InputsPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [SearchBar in .NET MAUI](/dotnet/maui/user-interface/controls/searchbar)
- [Entry in C# Markup](entry.md)
- [CollectionView in C# Markup](collectionview.md)
