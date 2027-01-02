---
title: ContentView in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Build your own reusable view from a .NET MAUI ContentView in C# Markup, give it bindable properties, use it on a page, and respond to taps.
ms.date: 12/25/2026
---

# ContentView in C# Markup

The following page shows two cards of a `ProfileCard`, a reusable view that is built from a `ContentView`:

```csharp
using CommunityToolkit.Maui.Markup;

class ProfileCard : ContentView
{
    public static readonly BindableProperty FullNameProperty =
        BindableProperty.Create(nameof(FullName), typeof(string), typeof(ProfileCard), "");

    public ProfileCard()
    {
        Content = new Label()
            .Bind(Label.TextProperty, static (ProfileCard card) => card.FullName, source: this)
            .FontSize(20);

        this.Padding(16, 12)
            .BackgroundColor(light: Colors.WhiteSmoke, dark: Colors.DarkSlateGray);
    }

    public string FullName
    {
        get => (string)GetValue(FullNameProperty);
        set => SetValue(FullNameProperty, value);
    }
}

class TeamPage : ContentPage
{
    public TeamPage(TeamViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout()
            .Spacing(12)
            .Padding(24)
            .Children(
                new ProfileCard { FullName = "Ada Lovelace" },
                new ProfileCard()
                    .Bind(ProfileCard.FullNameProperty, static (TeamViewModel vm) => vm.LeadName));
    }
}

class TeamViewModel
{
    public string LeadName { get; set; } = "Grace Hopper";
}
```

![Two light gray cards below each other, with the names Ada Lovelace and Grace Hopper](../../images/markup/contentview-cards.png)

Each method returns the [`ContentView`](xref:Microsoft.Maui.Controls.ContentView), so you can chain them. Properties without a method, such as `IsClippedToBounds`, go in the braces after `new ContentView`. [Properties](#properties) lists both kinds.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Your own view

A `ContentView` shows one view, its `Content`. To reuse a group of views, derive a class from `ContentView` and set `Content` in the constructor. For several views, make `Content` a layout:

```csharp
class SectionHeader : ContentView
{
    public SectionHeader(string title, string subtitle)
    {
        Content = new VerticalStackLayout()
            .Children(
                new Label().Text(title).FontSize(22).Bold(),
                new Label().Text(subtitle));
    }
}
```

A value that a page sets or binds needs a bindable property, such as `FullName` in the first sample. Inside the view, bind to it with `source: this`. The label then follows each change. Don't set the `BindingContext` of your view, because the bindings that the page adds read from it.

The `Content` method is for a view that you create with `new`, such as `new ContentView().Content(new Label())`. In your own class, assign `Content`, as above. To set it at the end of a chain on the view itself, write `this.Content(...)`. `Content(null)` removes the content.

C# Markup methods that fit every view also work on your class:

```csharp
new ProfileCard { FullName = "Ada Lovelace" }
    .CenterHorizontal()
    .Width(240)
    .AutomationId("LeadCard");
```

To get methods for your view's own properties, such as `FullName`, add [`[GenerateMarkupExtensions]`](../generate-markup-extensions.md) to the class. For more, see [Your own and third-party controls](../custom-controls.md).

## Bindings

`Bind` connects a property of the view to a property of the view model. The view changes when the view model raises `PropertyChanged`:

```csharp
new ProfileCard()
    .Bind(ProfileCard.FullNameProperty, static (TeamViewModel vm) => vm.LeadName)
    .Bind(ProfileCard.RoleProperty, static (TeamViewModel vm) => vm.LeadRole);
```

In this sample and the next ones, `TeamViewModel` stands for your own view model. It must be the binding context of the view: set it as the `BindingContext` of the page, as in the first sample. `RoleProperty` is a second property, made like `FullNameProperty`.

The lambda must name a property, such as `vm.LeadName`. Logic, such as `vm.LeadName.ToUpper()`, compiles but throws an `InvalidOperationException`. To change the value, add `convert`.

For more, see [Bindings](../bindings.md).

## Commands

A `ContentView` has no command. To run one when the user taps the view, add a tap gesture with `BindTapGesture`:

```csharp
new ProfileCard { FullName = "Grace Hopper" }
    .BindTapGesture(static (TeamViewModel vm) => vm.OpenLeadCommand);
```

To run your own code without a command, use `TapGesture(HandleCardTapped)`. `HandleCardTapped` is a method without parameters.

`BindCommand` doesn't work on a `ContentView`: it throws an `ArgumentException`.

For more, see [Commands](../commands.md) and [Gestures](../gestures.md).

## Control template

A `ControlTemplate` draws a frame around whatever `Content` is. The `ContentPresenter` marks where the content goes:

```csharp
new ContentView()
    .ControlTemplate(() => new Border()
        .Stroke(Colors.Gray)
        .Padding(16, 12)
        .Content(new ContentPresenter()))
    .Content(new Label().Text("Your order is on its way"));
```

The views of the template get the binding context of the `ContentView`. In your own class, write `this.ControlTemplate(...)`. To show a property of your class in the template, see [Control templates](../data-templates.md#control-templates).

For more, see [Control templates in .NET MAUI](/dotnet/maui/fundamentals/controltemplate).

## Colors

```csharp
new ContentView()
    .Content(new Label().Text("New", Colors.White))
    .BackgroundColor(Colors.DarkGreen);
```

## Size and margin

```csharp
new ContentView()
    .Size(240, 80)
    .Margin(16, 8)
    .Padding(12, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin-padding.md)]

## Position

A content view fills the space that its layout gives it, unless you position it:

```csharp
new ContentView()
    .CenterHorizontal()
    .Bottom();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new ContentView()
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`BackgroundColor` and `Background` take a `light` and a `dark` value. The view changes when the theme changes:

```csharp
new ContentView()
    .BackgroundColor(light: Colors.WhiteSmoke, dark: Colors.DarkSlateGray);
```

For a property without such a method, use `AppThemeBinding`. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<ContentView>` holds property values that several content views share:

```csharp
static class CardStyles
{
    public static Style<ContentView> Card { get; } = new Style<ContentView>(
            (ContentView.PaddingProperty, new Thickness(16)))
        .AddAppThemeBinding(
            ContentView.BackgroundColorProperty, Colors.WhiteSmoke, Colors.DarkSlateGray);
}
```

```csharp
new ContentView()
    .Style(CardStyles.Card);
```

A `Style<ContentView>` in the app's resources doesn't apply to a class that derives from `ContentView`. Set it on the view, with `MauiStyle`: `new SectionHeader("Team", "Four people").Style(CardStyles.Card.MauiStyle)`. A style doesn't change values that the class sets itself, such as the padding of `ProfileCard`.

For more, see [Styles](../styles.md).

## Disable or hide

`IsEnabled(false)` disables the view and every view inside it. `IsVisible(false)` hides them.

## Accessibility and UI tests

Screen readers read the views inside a content view. Describe those views, not the container:

```csharp
new ContentView()
    .Content(new Image()
        .Source("dotnet_bot.png")
        .SemanticDescription("The .NET bot riding a rocket"))
    .AutomationId("Mascot");
```

`AutomationId` is the name that UI tests use to find a view. For more, see [Accessibility](../accessibility.md).

## Properties

`ContentView` declares these properties or gets them from a base type. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `ContentView` property | Type | In C# Markup |
| ---------------------- | ---- | ------------ |
| `CascadeInputTransparent` | `bool` | `CascadeInputTransparent(false)`, but an input-transparent view still blocks input to its content |
| `Content` | `View` | `Content(new Label())` |
| `ControlTemplate` | `ControlTemplate` | `ControlTemplate(...)`, see [Control template](#control-template) |
| `IsClippedToBounds` | `bool` | `new ContentView { IsClippedToBounds = true }` |
| `Padding` | `Thickness` | `Padding(16, 8)`, `Paddings(left: 16)` |
| `SafeAreaEdges` | `SafeAreaEdges` | `SafeAreaEdges(SafeAreaEdges.None)` |

## Examples

The sample app has no `ContentView` page. For more C# Markup, see the pages of the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/tree/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [ContentView in .NET MAUI](/dotnet/maui/user-interface/controls/contentview)
- [Your own and third-party controls](../custom-controls.md)
