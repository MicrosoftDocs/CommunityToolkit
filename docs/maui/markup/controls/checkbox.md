---
title: CheckBox in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Create a .NET MAUI CheckBox in C# Markup with a label, bind it to a view model in both directions, run a command when it changes, and set its color and position.
ms.date: 12/25/2026
---

# CheckBox in C# Markup

The following page shows a **Remember me** check box on a sign-in page:

```csharp
using System.ComponentModel;
using CommunityToolkit.Maui.Markup;

class SignInPage : ContentPage
{
    public SignInPage(SignInViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new HorizontalStackLayout()
            .Spacing(8)
            .Padding(24)
            .Top()
            .Children(
                new CheckBox()
                    .SemanticDescription("Remember me")
                    .Bind(
                        CheckBox.IsCheckedProperty,
                        static (SignInViewModel vm) => vm.RememberMe,
                        static (SignInViewModel vm, bool isChecked) => vm.RememberMe = isChecked),

                new Label().Text("Remember me").FontSize(18).CenterVertical());
    }
}

class SignInViewModel : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler? PropertyChanged;

    public bool RememberMe
    {
        get;
        set { field = value; PropertyChanged?.Invoke(this, new(nameof(RememberMe))); }
    } = true;
}
```

![A checked check box followed by the text Remember me](../../images/markup/checkbox-remember-me.png)

Each method returns the [`CheckBox`](xref:Microsoft.Maui.Controls.CheckBox), so you can chain them. Properties without a method, such as `Shadow`, go in the braces after `new CheckBox`. [Properties](#properties) lists the check box's own properties.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Label

A `CheckBox` shows no text. Put a [`Label`](label.md) next to it. A tap on the label doesn't check the box. To make it do that, add `TapGesture` to the label and change the property of the view model:

```csharp
class OptionsPage : ContentPage
{
    public OptionsPage(AccountViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new HorizontalStackLayout()
            .Spacing(8)
            .Padding(24)
            .Top()
            .Children(
                new CheckBox()
                    .Bind(
                        CheckBox.IsCheckedProperty,
                        static (AccountViewModel vm) => vm.RememberMe,
                        static (AccountViewModel vm, bool isChecked) => vm.RememberMe = isChecked),

                new Label()
                    .Text("Remember me")
                    .CenterVertical()
                    .TapGesture(() => viewModel.RememberMe = !viewModel.RememberMe));
    }
}
```

The box follows the tap when the view model raises `PropertyChanged`.

## Bindings

`Bind` connects `IsChecked` to a property of the view model. The second lambda saves the user's choice:

```csharp
new CheckBox()
    .Bind(
        CheckBox.IsCheckedProperty,
        static (AccountViewModel vm) => vm.HasAcceptedTerms,
        static (AccountViewModel vm, bool isChecked) => vm.HasAcceptedTerms = isChecked);
```

Without the second lambda, the user's change doesn't reach the view model. The box changes when the view model raises `PropertyChanged`.

In this sample and the next ones, `AccountViewModel` stands for your own view model. It must be the check box's binding context: set it as the `BindingContext` of the page, as in the first sample.

The lambda must name a property, such as `vm.HasAcceptedTerms`. Logic, such as `!vm.HasAcceptedTerms`, compiles but throws an `InvalidOperationException`. To change the value, add `convert`. When the binding also writes to the view model, add `convertBack` too: without it, the user's change doesn't reach the view model.

For a value that doesn't come from a view model, use `IsChecked`:

```csharp
new CheckBox()
    .IsChecked(true);
```

For more, see [Bindings](../bindings.md).

## Commands

A `CheckBox` runs its `Command` each time `IsChecked` changes: when the box is checked and when it's cleared, also when your code or a binding changes it. `BindCommand` connects it to a command of the view model. Bind `IsChecked` first:

```csharp
new CheckBox()
    .Bind(
        CheckBox.IsCheckedProperty,
        static (AccountViewModel vm) => vm.RememberMe,
        static (AccountViewModel vm, bool isChecked) => vm.RememberMe = isChecked)
    .BindCommand(static (AccountViewModel vm) => vm.SavePreferenceCommand);
```

When the command runs, the view model already has the new value. If you bind the command first, it also runs when the page opens with a checked box.

`Command` sets a command that you already have, such as `saveCommand` here:

```csharp
new CheckBox()
    .Command(saveCommand);
```

`.Command(saveCommand).IsChecked(true)` runs the command right away, and `.IsChecked(true).Command(saveCommand)` doesn't. With `Command`, a bound `IsChecked` that starts as `true` runs the command when the page opens.

To pass a value to the command, use `CommandParameter`, or give `Command` the value as its second argument, such as `Command(saveCommand, "newsletter")`:

```csharp
new CheckBox()
    .CommandParameter("newsletter")
    .BindCommand(static (AccountViewModel vm) => vm.SubscribeCommand);
```

In a list, such as a [`CollectionView`](collectionview.md), don't use the command of a check box. The list reuses its rows while the user scrolls. `IsChecked` can then change, and the command runs although the user changed nothing. Its parameter can even be the item that the row showed before. Instead, bind `IsChecked` to a property of the item with a second lambda, and do the work in the setter of that property.

For more, see [Commands](../commands.md).

## Events

A `CheckBox` raises `CheckedChanged` when `IsChecked` changes, whether the user, your code or a binding changes it. `OnCheckedChanged` adds a handler and returns the check box:

```csharp
class TermsPage : ContentPage
{
    readonly Button continueButton = new Button().Text("Continue").IsEnabled(false);

    public TermsPage()
    {
        Content = new VerticalStackLayout()
            .Padding(24)
            .Children(
                new HorizontalStackLayout()
                    .Spacing(8)
                    .Children(
                        new CheckBox()
                            .SemanticDescription("I accept the terms")
                            .OnCheckedChanged(e => continueButton.IsEnabled = e.Value),

                        new Label().Text("I accept the terms").CenterVertical()),
                continueButton);
    }
}
```

`e.Value` is the new value of `IsChecked`.

For more, see [Events](../events.md).

## Colors

`Color` colors the box:

```csharp
new CheckBox()
    .Color(Colors.SeaGreen);
```

`BackgroundColor` colors the area behind the box. For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new CheckBox()
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

To draw a larger box, use `Scale(1.5)`, with a margin for the extra size. `Width` and `Height` may change only the space around it.

## Position

A check box can fill the space that its layout gives it, so position it where you want it:

```csharp
new CheckBox()
    .Start()
    .CenterVertical();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new CheckBox()
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. The check box changes when the theme changes:

```csharp
new CheckBox()
    .AppThemeBinding(CheckBox.ColorProperty, Colors.DarkGreen, Colors.LightGreen);
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<CheckBox>` holds property values that several check boxes share:

```csharp
static class CheckBoxStyles
{
    public static Style<CheckBox> Option { get; } = new Style<CheckBox>(
            (View.VerticalOptionsProperty, LayoutOptions.Center))
        .AddAppThemeBinding(CheckBox.ColorProperty, Colors.DarkGreen, Colors.LightGreen);
}
```

```csharp
new CheckBox()
    .Style(CheckBoxStyles.Option);
```

Give each value the type of its property.

To use the style for every check box of the app, add it in the constructor of your `App` class, after `InitializeComponent()`. It replaces the whole `CheckBox` style in the app template's *Styles.xaml*, including the disabled look:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(CheckBoxStyles.Option);
    }

    // Keep the rest of your App class.
}
```

To keep its values, see [Style every control of a type](../styles.md#style-every-control-of-a-type).

A second `Style` call replaces the first one.

For more, see [Styles](../styles.md).

## Disable or hide

A check box with a command is disabled when the `CanExecute` of the command returns `false`. When that result changes, call `ChangeCanExecute` on the `Command`: `((Command)SavePreferenceCommand).ChangeCanExecute()`.

Without a command, bind `IsEnabled`:

```csharp
new CheckBox()
    .Bind(CheckBox.IsEnabledProperty, static (AccountViewModel vm) => vm.IsSignedIn);
```

For a value that doesn't change, use `IsEnabled(false)`. `IsVisible(false)` hides the check box.

In the app template's *Styles.xaml*, a disabled check box is gray, also when you set your own colors. If you replace that style, use [visual states](../styles.md#visual-states) to give a disabled check box its own look.

## Accessibility and UI tests

A check box has no text, so tell screen readers what it stands for:

```csharp
new CheckBox()
    .SemanticDescription("Send me the newsletter")
    .SemanticHint("We send one email each month")
    .AutomationId("NewsletterCheckBox");
```

`AutomationId` is the name that UI tests use to find the check box. For more, see [Accessibility](../accessibility.md).

## Properties

`CheckBox` itself declares these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `CheckBox` property | Type | In C# Markup |
| ------------------- | ---- | ------------ |
| `Color` | `Color` | `Color(Colors.SeaGreen)` |
| `Command` | `ICommand` | `BindCommand(...)`, or `Command(saveCommand)` |
| `CommandParameter` | `object` | `CommandParameter("newsletter")`, or `Command(saveCommand, "newsletter")` |
| `IsChecked` | `bool` | `Bind(CheckBox.IsCheckedProperty, ...)`, or `IsChecked(true)` |

## Examples

You can find a `CheckBox` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/TogglesAndRangesPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [CheckBox in .NET MAUI](/dotnet/maui/user-interface/controls/checkbox)
- [Switch in C# Markup](switch.md)
- [RadioButton in C# Markup](radiobutton.md)
