---
title: Assign, Invoke and Behaviors in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Keep a control in a variable with Assign, run your own code in a chain with Invoke, add behaviors and effects, and set .NET MAUI properties that have no C# Markup method.
ms.date: 12/25/2026
---

# Assign, Invoke and Behaviors in C# Markup

`Assign` keeps a control in a variable, and `Invoke` runs your own code with it. Both return the control, so the chain goes on. In the following page, a slider changes the text size of a label. The label needs the slider for its binding, so `Assign` puts the slider in a variable:

```csharp
using CommunityToolkit.Maui.Markup;

class TextSizePage : ContentPage
{
    public TextSizePage()
    {
        Content = new VerticalStackLayout
        {
            Spacing = 24,
            Children =
            {
                new Label()
                    .Text("Text size")
                    .Font(size: 20, bold: true),

                new Slider { Maximum = 40, Minimum = 12, Value = 28 }
                    .Assign(out Slider sizeSlider)
                    .SemanticDescription("Text size"),

                new Label()
                    .Text("Move the slider until you can read this text well.")
                    .Bind(
                        Label.FontSizeProperty,
                        static (Slider slider) => slider.Value,
                        source: sizeSlider)
            }
        }.Padding(24);
    }
}
```

![The bold heading Text size, a slider, and a long sentence in large text below it](../images/markup/assign-text-size.png)

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

## Assign

Write the type of the variable: `.Assign(out Slider sizeSlider)`. With `out var`, the code doesn't compile.

C# creates the controls from top to bottom, so assign a control before you use it. In the first sample, the slider must come before the label that binds to it. For more, see [Bind to another object](bindings.md#bind-to-another-object).

To use the control in other methods of the page, assign it to a field:

```csharp
class LoginPage : ContentPage
{
    readonly Entry passwordEntry;

    public LoginPage()
    {
        Content = new VerticalStackLayout
        {
            Spacing = 16,
            Children =
            {
                new Entry()
                    .Placeholder("User name")
                    .Invoke(entry => entry.Completed += HandleUserNameCompleted),

                new Entry { IsPassword = true }
                    .Placeholder("Password")
                    .Assign(out passwordEntry)
            }
        }.Padding(24);
    }

    void HandleUserNameCompleted(object? sender, EventArgs e) => passwordEntry.Focus();
}
```

## Invoke

Use `Invoke` for everything that has no method of its own. Its most common use is an event:

```csharp
class CitiesPage : ContentPage
{
    public CitiesPage()
    {
        Title = "Cities";

        Content = new CollectionView { SelectionMode = SelectionMode.Single }
            .ItemsSource((string[])["Lisbon", "Nairobi", "Seattle"])
            .Invoke(collectionView => collectionView.SelectionChanged += HandleSelectionChanged);
    }

    void HandleSelectionChanged(object? sender, SelectionChangedEventArgs e)
    {
        Title = e.CurrentSelection.FirstOrDefault() as string;
    }
}
```

For more, see [Events](events.md).

You can also call a method of the control, or write several lines in braces. `PointerGestureRecognizer` has no C# Markup method, so this sample adds it with `Invoke`. The border becomes a little transparent while the mouse pointer is over it:

```csharp
new Border { Content = new Label().Text("Quarterly report"), Stroke = Colors.Gray }
    .Padding(16)
    .Invoke(static border =>
    {
        PointerGestureRecognizer pointer = new();
        pointer.PointerEntered += (_, _) => border.Opacity = 0.7;
        pointer.PointerExited += (_, _) => border.Opacity = 1;
        border.GestureRecognizers.Add(pointer);
    });
```

`Invoke` runs your code at once, at its place in the chain. A method after `Invoke` can replace a value that your code has set.

`Assign` and `Invoke` work with every object, not only with controls. For example, use them on a `Span`, a `GradientStop` or a `ToolbarItem`.

## Behaviors

A behavior adds a feature to a control, such as checking the text of an entry. This behavior removes everything that isn't a digit:

```csharp
class DigitsOnlyBehavior : Behavior<Entry>
{
    protected override void OnAttachedTo(Entry entry)
    {
        base.OnAttachedTo(entry);
        entry.TextChanged += HandleTextChanged;
    }

    protected override void OnDetachingFrom(Entry entry)
    {
        entry.TextChanged -= HandleTextChanged;
        base.OnDetachingFrom(entry);
    }

    static void HandleTextChanged(object? sender, TextChangedEventArgs e)
    {
        if (sender is Entry entry)
        {
            string digits = string.Concat((e.NewTextValue ?? "").Where(char.IsAsciiDigit));

            if (entry.Text != digits)
            {
                entry.Text = digits;
            }
        }
    }
}
```

`Behaviors` adds it to an entry:

```csharp
new Entry { Keyboard = Keyboard.Numeric, MaxLength = 6 }
    .Placeholder("Code from the text message")
    .Behaviors(new DigitsOnlyBehavior());
```

- To add several behaviors, separate them with commas: `.Behaviors(first, second)`. A second `Behaviors` call adds to the first one and replaces nothing.
- A `Behavior<Entry>` is only for an `Entry`. On another control, it throws an `InvalidOperationException`.
- A behavior doesn't get the binding context of its control. To bind a property of a behavior, pass your view model to `Bind` as `source`.

The .NET MAUI Community Toolkit has [ready-made behaviors](../behaviors/index.md), for example to check an email address or to run a command when an event is raised. To add a behavior with a style, see [Styles](styles.md).

## Effects

`Effects` adds one or more effects to a control. An effect changes the native view of a control, with separate code for each platform:

```csharp
new Entry()
    .Placeholder("Search")
    .Effects(new FocusRoutingEffect());
```

`FocusRoutingEffect` stands for your own class that derives from `RoutingEffect`. Register its platform code with `ConfigureEffects` in *MauiProgram.cs*. If your app never calls `ConfigureEffects`, showing a control with an effect throws an `InvalidOperationException`. For the steps, see [Reuse effects in .NET MAUI](/dotnet/maui/migration/effects).

## Set a property that has no method

Not every .NET MAUI property has a C# Markup method. There are other ways to set it:

| You want to | Write |
| ----------- | ----- |
| Set a value when you create the control | `new Label { MaxLines = 2 }` |
| Set a bindable property later in the chain | `Set(Label.MaxLinesProperty, 2)` |
| Set a property that isn't bindable | `Invoke(static label => label.StyleClass = ["Headline"])` |
| Bind the property to your view model | `Bind(Label.MaxLinesProperty, ...)` |
| Use one value for the light theme and one for the dark theme | `AppThemeBinding(Label.BackgroundColorProperty, Colors.White, Colors.Black)` |
| Use a value from the resources | `DynamicResource(Label.MaxLinesProperty, "PreviewLines")` |

The braces come right after `new Label`, before the first method:

```csharp
new Label { MaxLines = 2, LineBreakMode = LineBreakMode.TailTruncation }
    .Text("The museum opens its new building on Saturday, with free entry for families.")
    .FontSize(18);
```

`Set` sets any bindable property, also an attached property, such as the tooltip of a control:

```csharp
new Button()
    .Text("Sync")
    .Set(ToolTipProperties.TextProperty, "Copies your files to the cloud");
```

Pass a value of the property's own type. .NET MAUI can ignore a value that it can't convert, without an exception.

For the properties of your own controls and controls of other libraries, you can [generate methods](generate-markup-extensions.md). When you set the same .NET MAUI property in many places, [write your own method](custom-controls.md#write-your-own-extension-method) for it.

## Examples

You can find `Assign`, `Invoke` and `Behaviors` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/SettingsPage.cs).

## API

You can find the source code for `Assign` and `Invoke` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/ObjectExtensions.cs). `Set` is in [BindableObjectExtensions.Set.cs](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/BindableObjectExtensions.Set.cs). `Behaviors` is in [VisualElementExtensions.cs](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/VisualElementExtensions.cs), and `Effects` is in [ElementExtensions.cs](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/ElementExtensions.cs).

## See also

- [Bindings in C# Markup](bindings.md)
- [Events in C# Markup](events.md)
- [Your own and third-party controls](custom-controls.md)
- [Behaviors in .NET MAUI](/dotnet/maui/fundamentals/behaviors)
