---
title: SearchHandler in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Add a search box to a .NET MAUI Shell page in C# Markup, show results while the user types, open the picked one, run a command, and set its look.
ms.date: 01/02/2027
---

# SearchHandler in C# Markup

A [`SearchHandler`](xref:Microsoft.Maui.Controls.SearchHandler) is the search box of a [Shell](../pages/shell.md) page. The following page shows the animals that match what the user types:

```csharp
using CommunityToolkit.Maui.Markup;

class AnimalShell : Shell
{
    public AnimalShell() => this.Items(new ShellContent().Content(new AnimalsPage()));
}

class AnimalsPage : ContentPage
{
    readonly Animal[] animals = [new("Badger"), new("Bear"), new("Beaver"), new("Otter")];

    public AnimalsPage()
    {
        this.Title("Animals").ShellSearchHandler(new SearchHandler()
            .Placeholder("Search animals")
            .ShowsResults(true)
            .ItemTemplate(static () => new Label()
                .Height(48)
                .Padding(16, 0)
                .TextCenterVertical()
                .BackgroundColor(light: Colors.White, dark: Colors.Black)
                .TextColor(light: Colors.Black, dark: Colors.White)
                .Bind(Label.TextProperty, static (Animal animal) => animal.Name))
            .OnQueryChanged((searchHandler, query) =>
                searchHandler.ItemsSource(FindAnimals(query))));

        Content = new Label().Text("Type a name, such as be").Center();
    }

    Animal[] FindAnimals(string? query) => string.IsNullOrWhiteSpace(query)
        ? []
        : [.. animals.Where(animal =>
            animal.Name.Contains(query, StringComparison.CurrentCultureIgnoreCase))];
}

record Animal(string Name);
```

![A Shell page with the text be in its search box, and the results Bear and Beaver below it](../../images/markup/searchhandler-results.png)

Each method returns the `SearchHandler`, so you can chain them. [Properties](#properties) lists its properties.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## On a page

`ShellSearchHandler` gives a page its search box. The page must be in a `Shell` app:

```csharp
new ContentPage()
    .Title("Animals")
    .ShellSearchHandler(new SearchHandler().Placeholder("Search animals"));
```

Set it on the page. On a `ShellContent`, `Tab` or `FlyoutItem` it works only on Windows, and on the `Shell` it does nothing. The build [warns about this](../diagnostics.md#mctm020). `ShellSearchHandler(null)` removes the search box.

`SearchBoxVisibility` says how the box shows:

| Value | What the user sees |
| ----- | ------------------ |
| `SearchBoxVisibility.Expanded` | The box always shows. This is the default. On Android, it takes the place of the title. |
| `SearchBoxVisibility.Collapsible` | On iOS and Mac Catalyst, the box shows at first and hides when the user scrolls down. On Android, it's a search button. Windows always shows it. |
| `SearchBoxVisibility.Hidden` | No search box |

```csharp
new SearchHandler()
    .Placeholder("Search animals")
    .SearchBoxVisibility(SearchBoxVisibility.Collapsible);
```

## Search results

To show results under the search box, set these:

- `ShowsResults(true)`. Without it, no list shows.
- `ItemsSource`: the results. Set it again when the text changes, as the first sample does with [`OnQueryChanged`](#events), or [bind it](#bindings).
- `ItemTemplate`: how one result looks. It takes a lambda that creates a view. Without it, a result shows the text of its `ToString()`, which is enough for a list of strings.

Give the view of a result a `Height` and a `BackgroundColor`. On iOS, the height of a row ignores the padding of a `Label`, and the page shows through a row without a background.

On iOS, the list of results currently starts lower than the search box ([dotnet/maui#32930](https://github.com/dotnet/maui/issues/32930)).

On Mac Catalyst, use `SearchBoxVisibility.Expanded` for a box that shows results. With `Collapsible`, the first result of a later search can be behind the box.

### Open the picked result

To act when the user picks a result, derive from `SearchHandler` and override `OnItemSelected`:

```csharp
class AnimalSearchHandler(Func<Animal, Task> openAnimal) : SearchHandler
{
    protected override async void OnItemSelected(object item)
    {
        base.OnItemSelected(item);

        if (item is Animal animal)
        {
            await openAnimal(animal);
        }
    }
}
```

.NET MAUI calls it for every pick, also when the user picks the same result again. The methods of C# Markup return your own type:

```csharp
new AnimalSearchHandler(animal =>
        Shell.Current.GoToAsync($"details?name={Uri.EscapeDataString(animal.Name)}"))
    .Placeholder("Search animals")
    .ShowsResults(true);
```

For routes such as `details`, see [Shell navigation](../pages/shell-navigation.md#routes).

On Android, the keyboard currently stays open when the picked result opens a page ([dotnet/maui#16298](https://github.com/dotnet/maui/issues/16298)).

## Placeholder and input

The placeholder is the hint that shows while the box is empty. `Placeholder` sets the text, and optionally its color. `PlaceholderColor` sets only the color:

```csharp
new SearchHandler()
    .Placeholder("Search animals", Colors.Gray);
```

| In C# Markup | What it does |
| ------------ | ------------ |
| `Query("cat")` | Sets the text in the box |
| `Keyboard(Keyboard.Numeric)` | Chooses the on-screen keyboard. It has no effect on Windows. |
| `IsSearchEnabled(false)` | Stops the user from typing |

## Bindings

The search box gets the binding context of its page. `BindTwoWay` connects `Query` to the view model, and `Bind` shows the results:

```csharp
new SearchHandler()
    .Placeholder("Search animals")
    .ShowsResults(true)
    .BindTwoWay(SearchHandler.QueryProperty, static (AnimalsViewModel vm) => vm.Query)
    .Bind(
        SearchHandler.ItemsSourceProperty,
        static (AnimalsViewModel vm) => vm.Results,
        mode: BindingMode.OneWay);
```

To search as the user types, run the search in the setter of `Query` in your view model. `AnimalsViewModel` stands for your own view model.

Write `mode: BindingMode.OneWay` for a value that changes later. Without it, later results never show, because the default binding mode of these properties is `OneTime`: `ItemsSource`, `ItemTemplate`, `ShowsResults`, `Command`, `ClearPlaceholderCommand`, and the icons with their names and help texts.

`SelectedItem` is read-only, so save the picked result with the second lambda of `Bind`:

```csharp
new SearchHandler()
    .ShowsResults(true)
    .Bind(
        SearchHandler.SelectedItemProperty,
        static (AnimalsViewModel vm) => vm.SelectedAnimal,
        static (AnimalsViewModel vm, Animal? animal) => vm.SelectedAnimal = animal);
```

It doesn't change when the user picks the same result again. To act on every pick, [override `OnItemSelected`](#open-the-picked-result).

A lambda that takes the wrong type of view model doesn't throw an exception here. The property stays empty, and the build doesn't report it.

For more, see [Bindings](../bindings.md).

## Commands

`BindCommand` binds `Command`. The command runs when the user presses the search button on the keyboard, and when they pick a result.

The command doesn't get the text by itself. To pass it, add `parameterGetter` with [`parameterSource: Relative.Self`](../relative-bindings.md#the-control-itself), which binds `CommandParameter`:

```csharp
new SearchHandler()
    .Placeholder("Search animals")
    .BindCommand(
        static (AnimalsViewModel vm) => vm.SearchCommand,
        parameterGetter: static (SearchHandler searchHandler) => searchHandler.Query,
        parameterSource: Relative.Self);
```

- The command's `CanExecute` turns the whole search box on and off. If it returns `false` for an empty text, the user can never type. Check for an empty text in the command itself.
- On Android, the text is already empty when the command runs for a picked result.

When you already have the command, set it with `Command(searchCommand)`, and a parameter that never changes with `Command(searchCommand, "animals")`.

For more, see [Commands](../commands.md).

## Events

`OnQueryChanged` adds a handler that runs each time the text changes, also when your code sets `Query`. A binding has already written the text to the view model. The text can be `null`.

The handler can take nothing, the text, or the `SearchHandler` and the text. It can also be async. The next change doesn't wait for an async handler, so a slow search can end after a newer one. Check that the text is still the same before you show the results:

```csharp
new SearchHandler()
    .Placeholder("Search animals")
    .ShowsResults(true)
    .OnQueryChanged(async (searchHandler, query) =>
    {
        var animals = await FindAnimalsAsync(query);

        if (searchHandler.Query == query)
        {
            searchHandler.ItemsSource(animals);
        }
    });
```

`FindAnimalsAsync` stands for your own search.

`SearchHandler` also has the events `Focused` and `Unfocused`. `OnFocused` and `OnUnfocused` add handlers to them. For more, see [Events](../events.md).

## Text and fonts

```csharp
new SearchHandler()
    .Placeholder("Search animals")
    .Font(family: "OpenSansRegular", size: 16)
    .TextCenterHorizontal();
```

| In C# Markup | Sets |
| ------------ | ---- |
| `TextColor(Colors.Black)` | The color of the text |
| `FontSize(16)` | The font size |
| `Bold()`, `Italic()` | Bold or italic text. The last one wins. For both, use `Font(bold: true, italic: true)`. |
| `Font(family, size, bold, italic)` | Several font properties at once. Each parameter is optional. |
| `FontFamily("OpenSansSemibold")` | The font |
| `FontAttributes(FontAttributes.Bold)` | Bold, italic, both or neither |
| `FontAutoScalingEnabled(false)` | Keeps the font size when the user changes the text size of the device. It has no effect on Android. |
| `CharacterSpacing(1)` | Space between the characters |
| `Uppercase()`, `Lowercase()` | Capital or small letters |
| `TextTransform(TextTransform.None)` | The text as written |

`family` is a font name that your app registers with `ConfigureFonts` in *MauiProgram.cs*, see [Text and fonts](../text-and-fonts.md).

`Uppercase`, `Lowercase` and `TextTransform` can also change some letters of `Query`, so ignore case when you search with it. They ignore the app's language, so a Turkish i becomes I, not İ.

These methods place the text inside the search box:

| In C# Markup | Places the text |
| ------------ | --------------- |
| `TextStart()`, `TextCenterHorizontal()`, `TextEnd()` | Horizontally |
| `TextTop()`, `TextCenterVertical()`, `TextBottom()` | Vertically |
| `TextCenter()` | In the middle, in both directions |

To choose the alignment in your code, pass a value: `HorizontalTextAlignment(TextAlignment.End)` or `VerticalTextAlignment(TextAlignment.Center)`. For left and right, see [Text and fonts](../text-and-fonts.md#text-alignment).

## Icons and extra button

```csharp
new SearchHandler()
    .QueryIcon("search.png")
    .ClearIcon("delete.png");
```

| In C# Markup | What it sets |
| ------------ | ------------ |
| `QueryIcon("search.png")` | The icon of the search box, a magnifier by default. Windows shows only an image file. |
| `ClearIcon("delete.png")` | The icon of the button that clears the box. It has no effect on Windows. |
| `ClearPlaceholderIcon("share.png")` | The icon of an extra button in the empty box. Without it, iOS shows a bookmark and Android shows no button. |

The extra button can, for example, scan a code. Windows never shows it. `ClearPlaceholderCommand` sets what it does, and the command's `CanExecute` shows and hides the button:

```csharp
new SearchHandler()
    .ClearPlaceholderIcon("share.png")
    .ClearPlaceholderCommand(scanCommand, "barcode");
```

`scanCommand` stands for your own command. Pass its parameter in the same call, as here, or set `ClearPlaceholderCommandParameter` before the command. `ClearPlaceholderEnabled(true)` shows the button without a command.

## Colors

Set the text color and the background color together, so that the text is readable in the light and the dark theme:

```csharp
new SearchHandler()
    .Placeholder("Search animals", Colors.DimGray)
    .TextColor(Colors.Black)
    .BackgroundColor(Colors.WhiteSmoke)
    .CancelButtonColor(Colors.DarkRed);
```

`CancelButtonColor` colors the button that clears the box, and the **Cancel** button on iOS. On iOS 26, **Cancel** keeps its color. Mac Catalyst has no **Cancel** button.

## Light and dark theme

A search box without colors of its own follows the theme. Its color methods take only one color, because .NET MAUI currently doesn't update the colors of a `SearchHandler` when the theme changes ([dotnet/maui#42428](https://github.com/dotnet/maui/issues/42428)). Set them again when [the theme changes](../theming.md#choose-or-read-the-theme):

```csharp
class AnimalSearchPage : ContentPage
{
    readonly SearchHandler searchHandler = new SearchHandler().Placeholder("Search animals");

    public AnimalSearchPage()
    {
        this.ShellSearchHandler(searchHandler);
        SetSearchColors(Application.Current?.RequestedTheme is AppTheme.Dark);
        Application.Current?.OnRequestedThemeChanged(HandleThemeChanged);
    }

    void HandleThemeChanged(object? sender, AppThemeChangedEventArgs e) =>
        SetSearchColors(e.RequestedTheme is AppTheme.Dark);

    void SetSearchColors(bool isDark) => searchHandler
        .TextColor(isDark ? Colors.White : Colors.Black)
        .BackgroundColor(isDark ? Colors.Black : Colors.WhiteSmoke);
}
```

## Styles

A `SearchHandler` has no `Style` property, so a [style](../styles.md) can't set its look. To share a look, write a method of your own:

```csharp
static class SearchLooks
{
    public static TSearchHandler CatalogLook<TSearchHandler>(this TSearchHandler searchHandler)
        where TSearchHandler : SearchHandler
        => searchHandler
            .FontSize(16)
            .CharacterSpacing(1);
}
```

Then write `new SearchHandler().CatalogLook()`.

## Disable or hide

`IsSearchEnabled(false)` stops the user from typing. To follow the view model, bind it:

```csharp
new SearchHandler()
    .Bind(SearchHandler.IsSearchEnabledProperty, static (AnimalsViewModel vm) => vm.IsReady);
```

When the search box has a command, the command's `CanExecute` overwrites this value.

To hide the box, use `SearchBoxVisibility(SearchBoxVisibility.Hidden)`, or remove it with `ShellSearchHandler(null)` on the page. On Windows, neither changes the page that is showing: the box is hidden when the user comes back to the page, and removed at the next navigation.

## Accessibility and UI tests

`AutomationId` is the name that UI tests use to find the search box. It has no effect on Windows:

```csharp
new SearchHandler()
    .Placeholder("Search animals")
    .AutomationId("Search animals");
```

On Android, a screen reader can read the `AutomationId` instead of the placeholder. Choose an id that reads well.

For Android's screen reader, give your icons a name and a hint: `QueryIconName`, `QueryIconHelpText`, `ClearIconName`, `ClearIconHelpText`, `ClearPlaceholderName` and `ClearPlaceholderHelpText`. Other platforms ignore them. Set `ClearIconName` and `ClearIconHelpText` after `ClearIcon`, or they're lost:

```csharp
new SearchHandler()
    .ClearIcon("delete.png")
    .ClearIconName("Clear")
    .ClearIconHelpText("Removes the search text");
```

## Properties

`SearchHandler` has these properties. It isn't a view, so it has no margin, size or position.

| `SearchHandler` property | Type | In C# Markup |
| ------------------------ | ---- | ------------ |
| `AutomationId` | `string` | `AutomationId("Search animals")` |
| `BackgroundColor` | `Color` | `BackgroundColor(Colors.WhiteSmoke)` |
| `CancelButtonColor` | `Color` | `CancelButtonColor(Colors.DarkRed)` |
| `CharacterSpacing` | `double` | `CharacterSpacing(1)` |
| `ClearIcon` | `ImageSource` | `ClearIcon("delete.png")` |
| `ClearIconHelpText` | `string` | `ClearIconHelpText("Removes the search text")` |
| `ClearIconName` | `string` | `ClearIconName("Clear")` |
| `ClearPlaceholderCommand` | `ICommand` | `ClearPlaceholderCommand(scanCommand)` |
| `ClearPlaceholderCommandParameter` | `object` | `ClearPlaceholderCommandParameter("barcode")` |
| `ClearPlaceholderEnabled` | `bool` | `ClearPlaceholderEnabled(true)` |
| `ClearPlaceholderHelpText` | `string` | `ClearPlaceholderHelpText("Opens the camera")` |
| `ClearPlaceholderIcon` | `ImageSource` | `ClearPlaceholderIcon("share.png")` |
| `ClearPlaceholderName` | `string` | `ClearPlaceholderName("Scan")` |
| `Command` | `ICommand` | `BindCommand(...)`, or `Command(searchCommand)` |
| `CommandParameter` | `object` | `BindCommand(..., parameterGetter: ...)`, or `CommandParameter("animals")` |
| `FontAttributes` | `FontAttributes` | `Bold()`, `Italic()`, `Font(bold: true, italic: true)` or `FontAttributes(FontAttributes.Bold)` |
| `FontAutoScalingEnabled` | `bool` | `FontAutoScalingEnabled(false)` |
| `FontFamily` | `string` | `FontFamily("OpenSansSemibold")`, or `Font(family: "OpenSansSemibold")` |
| `FontSize` | `double` | `FontSize(16)` |
| `HorizontalTextAlignment` | `TextAlignment` | `TextStart()`, `TextCenterHorizontal()`, `TextEnd()`, `HorizontalTextAlignment(TextAlignment.End)` |
| `IsFocused` | `bool` | Read-only. See [Events](#events). |
| `IsSearchEnabled` | `bool` | `IsSearchEnabled(false)` |
| `ItemsSource` | `IEnumerable` | `ItemsSource(animals)` |
| `ItemTemplate` | `DataTemplate` | `ItemTemplate(() => new Label())` |
| `Keyboard` | `Keyboard` | `Keyboard(Keyboard.Numeric)` |
| `Placeholder` | `string` | `Placeholder("Search animals")` |
| `PlaceholderColor` | `Color` | `PlaceholderColor(Colors.Gray)` |
| `Query` | `string` | `Query("cat")` |
| `QueryIcon` | `ImageSource` | `QueryIcon("search.png")` |
| `QueryIconHelpText` | `string` | `QueryIconHelpText("Searches the animals")` |
| `QueryIconName` | `string` | `QueryIconName("Search")` |
| `SearchBoxVisibility` | `SearchBoxVisibility` | `SearchBoxVisibility(SearchBoxVisibility.Collapsible)` |
| `SelectedItem` | `object` | Read-only. See [Bindings](#bindings). |
| `ShowsResults` | `bool` | `ShowsResults(true)` |
| `TextColor` | `Color` | `TextColor(Colors.Black)` |
| `TextTransform` | `TextTransform` | `Uppercase()`, `Lowercase()`, `TextTransform(TextTransform.None)` |
| `VerticalTextAlignment` | `TextAlignment` | `TextTop()`, `TextCenterVertical()`, `TextBottom()`, `VerticalTextAlignment(TextAlignment.Center)` |

## Examples

You can find a `SearchHandler` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Views/News/StorySearchHandler.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [Search in .NET MAUI Shell](/dotnet/maui/fundamentals/shell/search)
- [Shell in C# Markup](../pages/shell.md)
- [SearchBar in C# Markup](searchbar.md)
