---
title: TitleBar in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Replace the title bar of a .NET MAUI window in C# Markup with your own icon, title, subtitle, search box and buttons on Windows and Mac Catalyst.
ms.date: 12/25/2026
---

# TitleBar in C# Markup

The following app has a green title bar with an icon, a title, the number of notes, a search box and an **Account** button:

```csharp
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

public partial class App : Application
{
    // Keep the constructor of your App class.

    protected override Window CreateWindow(IActivationState? activationState) =>
        new Window(new ContentPage())
            .TitleBar(new TitleBar { BindingContext = new NotesViewModel() }
                .Icon("dotnet_bot.png")
                .Title("Notes")
                .Height(56)
                .BackgroundColor(Colors.DarkGreen)
                .ForegroundColor(Colors.White)
                .Content(new SearchBar { MaximumWidthRequest = 360 }
                    .Placeholder("Search notes", Colors.DimGray)
                    .BackgroundColor(Colors.White)
                    .TextColor(Colors.Black)
                    .CenterVertical()
                    .Bind(
                        SearchBar.TextProperty,
                        static (NotesViewModel vm) => vm.SearchText,
                        static (NotesViewModel vm, string? text) => vm.SearchText = text))
                .TrailingContent(new Button()
                    .Text("Account", Colors.White)
                    .BackgroundColor(Colors.Transparent)
                    .BindCommand(static (NotesViewModel vm) => vm.OpenAccountCommand))
                .Bind(
                    TitleBar.SubtitleProperty,
                    static (NotesViewModel vm) => vm.NoteCount,
                    convert: static (int count) => $"{count} notes"));
}

class NotesViewModel
{
    public int NoteCount { get; set; } = 3;
    public string? SearchText { get; set; }
    public ICommand OpenAccountCommand { get; } = new Command(
        static () => Console.WriteLine("Account"));
}
```

![A dark green title bar on Windows with an icon, the title Notes, the text 3 notes, a white search box and an Account button](../../images/markup/titlebar-notes.png)

Each method returns the [`TitleBar`](xref:Microsoft.Maui.Controls.TitleBar), so you can chain them. Properties without a method go in the braces after `new TitleBar`. [Properties](#properties) lists both kinds. In your own app, keep your page or `new AppShell()` in place of `new ContentPage()`.

[!INCLUDE [How to add C# Markup to your app](../../includes/markup-setup.md)]

The `TitleBar` method of a [`Window`](../pages/window.md) shows your title bar. It works on desktop only. Android and iOS ignore it.

| | Android | iOS | Mac Catalyst | Windows |
| - | ------- | --- | ------------ | ------- |
| `TitleBar` and its methods | No | No | Yes | Yes |
| `PassthroughElements` | No | No | Not needed | Yes |

## Icon, title and subtitle

The icon is drawn at 16 by 16 units. The subtitle follows the title on the same line:

```csharp
new TitleBar()
    .Icon("dotnet_bot.png")
    .Title("Notes")
    .Subtitle("3 notes");
```

With `null`, each of these parts is hidden.

## Your own content

A title bar has three places for your views. The user can click the views, and drag the rest of the bar to move the window. On a Mac, only the top part of the bar moves the window.

| In C# Markup | Place |
| ------------ | ----- |
| `LeadingContent(view)` | At the start, before the icon |
| `Content(view)` | In the middle |
| `TrailingContent(view)` | At the end |

```csharp
new TitleBar()
    .Title("Notes")
    .LeadingContent(new Button().Text("Back"))
    .TrailingContent(new Button().Text("Account"));
```

On a Mac, a `SearchBar` draws a background in its own color and is about 51 units high. Set its `BackgroundColor`, center it with `CenterVertical` and use `Height(56)` for the title bar, as in the first sample.

## Bindings

A title bar gets the `BindingContext` of its window, not of the page. Set one on the title bar or on the window. The views in the title bar get the same one:

```csharp
new TitleBar { BindingContext = new NotesViewModel() }
    .Bind(TitleBar.TitleProperty, static (NotesViewModel vm) => vm.NotebookName);
```

In this sample and the next ones, `NotesViewModel` stands for your own view model. For more, see [Bindings](../bindings.md).

## Commands

A title bar has no command. Put a button in one of its places and use `BindCommand`:

```csharp
new TitleBar { BindingContext = new NotesViewModel() }
    .TrailingContent(new Button()
        .Text("New note")
        .BindCommand(static (NotesViewModel vm) => vm.NewNoteCommand));
```

For more, see [Commands](../commands.md).

## Text and fonts

`ForegroundColor` sets the color of the title and the subtitle, but not of the window's buttons. With `null`, they have the default text color. `TitleFontAttributes` makes the title bold or italic:

```csharp
new TitleBar()
    .Title("Notes")
    .ForegroundColor(Colors.White)
    .BackgroundColor(Colors.DarkGreen)
    .TitleFontAttributes(FontAttributes.Bold);
```

## Your own template

To build the whole title bar yourself, set `ControlTemplate`:

- Name each view that the user can click in `PassthroughElements`. Without it, Windows moves the window instead. The views of `LeadingContent`, `Content` and `TrailingContent` don't need this.
- The root of the template needs a `NameScope`, or .NET MAUI throws an `InvalidOperationException`.
- The views in a template have no binding context. Pass your view model as `source`.

```csharp
using Microsoft.Maui.Controls.Internals;

class MainWindow : Window
{
    public MainWindow(Page page, NotesViewModel viewModel) : base(page)
    {
        // Centered, because a button that fills the bar leaves no place to move the window
        Button newNoteButton = new Button()
            .Text("New note")
            .Row(0).Column(0)
            .CenterHorizontal()
            .BindCommand(static (NotesViewModel vm) => vm.NewNoteCommand, source: viewModel);

        this.TitleBar(new TitleBar
        {
            ControlTemplate = new ControlTemplate(() =>
            {
                Grid root = new Grid().Children(newNoteButton);
                NameScope.SetNameScope(root, new NameScope());
                return root;
            })
        }
        .PassthroughElements(newNoteButton));
    }
}
```

Call `PassthroughElements` before the title bar is shown. Windows doesn't notice a later addition right away.

## Colors

`BackgroundColor` sets one color. `Background` takes a brush, for example a gradient:

```csharp
new TitleBar()
    .Title("Notes")
    .ForegroundColor(Colors.White)
    .Background(new LinearGradientBrush(
        [new GradientStop(Colors.Purple, 0), new GradientStop(Colors.DeepPink, 1)],
        new Point(0, 0),
        new Point(1, 0)));
```

## Size and margin

`Height` sets the height of the title bar. Without it, the bar is at least 32 units high on Windows, and only as high as its content on a Mac:

```csharp
new TitleBar()
    .Title("Notes")
    .Height(48);
```

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. The title bar changes when the theme changes:

```csharp
new TitleBar()
    .Title("Notes")
    .AppThemeBinding(TitleBar.ForegroundColorProperty, Colors.Black, Colors.White)
    .AppThemeBinding(VisualElement.BackgroundColorProperty, Colors.White, Colors.Black);
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<TitleBar>` holds property values that several title bars share:

```csharp
static class TitleBarStyles
{
    public static Style<TitleBar> Primary { get; } = new Style<TitleBar>(
            (VisualElement.HeightRequestProperty, 48.0))
        .AddAppThemeBinding(TitleBar.ForegroundColorProperty, Colors.Black, Colors.White)
        .AddAppThemeBinding(VisualElement.BackgroundColorProperty, Colors.White, Colors.Black);
}
```

```csharp
new TitleBar()
    .Title("Notes")
    .Style(TitleBarStyles.Primary);
```

For more, see [Styles](../styles.md).

## Disable or hide

`IsVisible(false)` hides the title bar, and the content of the window takes its place.

To go back to the system's title bar, call `TitleBar(null)` on the window:

```csharp
class NotesPage : ContentPage
{
    protected override void OnDisappearing()
    {
        base.OnDisappearing();
        Window?.TitleBar(null);
    }
}
```

The title bar belongs to the window, so it stays when the user goes to another page unless you remove it. To show it again, create a new `TitleBar`. If you set a removed one again, it currently no longer dims on Windows when the window is inactive, and no longer follows `FlowDirection` on Windows and Mac Catalyst ([dotnet/maui#42506](https://github.com/dotnet/maui/issues/42506)).

## Properties

`TitleBar` declares these properties or gets them from its base types. Properties of every visual element, such as `BackgroundColor` and `IsVisible`, are in the sections above.

| `TitleBar` property | Type | In C# Markup |
| ------------------- | ---- | ------------ |
| `CascadeInputTransparent` | `bool` | `new TitleBar { CascadeInputTransparent = false }` |
| `Content` | `IView` | `Content(new SearchBar())` |
| `ControlTemplate` | `ControlTemplate` | `new TitleBar { ControlTemplate = ... }`, see [Your own template](#your-own-template) |
| `ForegroundColor` | `Color` | `ForegroundColor(Colors.White)` |
| `Icon` | `ImageSource` | `Icon("dotnet_bot.png")` |
| `IsClippedToBounds` | `bool` | `new TitleBar { IsClippedToBounds = true }` |
| `LeadingContent` | `IView` | `LeadingContent(new Button())` |
| `Padding` | `Thickness` | `Padding(8, 0)`, `Paddings(left: 8)` |
| `PassthroughElements` | `IList<IView>` | `PassthroughElements(new Button())` |
| `Subtitle` | `string` | `Subtitle("3 notes")` |
| `Title` | `string` | `Title("Notes")` |
| `TitleFontAttributes` | `FontAttributes` | `TitleFontAttributes(FontAttributes.Bold)` |
| `TrailingContent` | `IView` | `TrailingContent(new Button())` |

## Examples

You can find a `TitleBar` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/DesktopPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [TitleBar in .NET MAUI](/dotnet/maui/user-interface/controls/titlebar)
- [Window in C# Markup](../pages/window.md)
