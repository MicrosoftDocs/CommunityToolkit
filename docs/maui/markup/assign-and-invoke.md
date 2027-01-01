---
title: Assign, Invoke and Behaviors in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Keep a control in a variable with Assign, run your own code in a chain with Invoke, add behaviors and effects, and set .NET MAUI properties that have no C# Markup method.
ms.date: 01/01/2027
---

# Assign, Invoke and Behaviors in C# Markup

`Assign` keeps a control in a variable, and `Invoke` runs your own code with it. Both return the control, so the chain goes on. In the following page, a slider changes the text size of a label. The label needs the slider for its binding, so `Assign` puts the slider in a variable:

```csharp
using CommunityToolkit.Maui.Markup;

class TextSizePage : ContentPage
{
    public TextSizePage()
    {
        Content = new VerticalStackLayout()
            .Spacing(24)
            .Padding(24)
            .Children(
                new Label()
                    .Text("Text size")
                    .Font(size: 20, bold: true),

                new Slider()
                    .Range(12, 40)
                    .Value(28)
                    .Assign(out var sizeSlider)
                    .SemanticDescription("Text size"),

                new Label()
                    .Text("Move the slider until you can read this text well.")
                    .Bind(
                        Label.FontSizeProperty,
                        static (Slider slider) => slider.Value,
                        source: sizeSlider));
    }
}
```

![The bold heading Text size, a slider, and a long sentence in large text below it](../images/markup/assign-text-size.png)

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

## Assign

With `.Assign(out var sizeSlider)`, the variable has the type of the control. To get the variable as a base type, name the type, such as `.Assign(out View view)`.

C# creates the controls from top to bottom, so assign a control before you use it. In the first sample, the slider must come before the label that binds to it. For more, see [Bind to another object](bindings.md#bind-to-another-object).

To use the control in other methods of the page, assign it to a field:

```csharp
class LoginPage : ContentPage
{
    readonly Entry passwordEntry;

    public LoginPage()
    {
        Content = new VerticalStackLayout()
            .Spacing(16)
            .Padding(24)
            .Children(
                new Entry()
                    .Placeholder("User name")
                    .OnCompleted(HandleUserNameCompleted),

                new Entry()
                    .Placeholder("Password")
                    .IsPassword(true)
                    .Assign(out passwordEntry));
    }

    void HandleUserNameCompleted() => passwordEntry.Focus();
}
```

## Invoke

Use `Invoke` for everything that has no method of its own. Events of .NET MAUI's controls have `On<Event>` methods, such as `OnClicked`. For an event without one, such as an event of your own control, use `Invoke` and `+=`. For more, see [Events](events.md).

You can call a method of the control, or write several lines in braces. `PointerGestureRecognizer` has no C# Markup method, so this sample adds it with `Invoke`. The border becomes a little transparent while the mouse pointer is over it:

```csharp
new Border()
    .Stroke(Colors.Gray)
    .Content(new Label().Text("Quarterly report"))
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
new Entry()
    .Placeholder("Code from the text message")
    .Keyboard(Keyboard.Numeric)
    .MaxLength(6)
    .Behaviors(new DigitsOnlyBehavior());
```

- To add several behaviors, separate them with commas: `.Behaviors(first, second)`. A second `Behaviors` call adds to the first one and replaces nothing.
- A `Behavior<Entry>` is only for an `Entry`. On another control, it throws an `InvalidOperationException`.
- A behavior can't be `null`: `.Behaviors(isNumeric ? new DigitsOnlyBehavior() : null)` is the build error [`MCTM018`](diagnostics.md#mctm018). To add a behavior only sometimes, pass a list, with brackets on both sides: `.Behaviors(isNumeric ? [new DigitsOnlyBehavior()] : [])`.

### Bind a property of a behavior

A behavior doesn't get the binding context of its control, so a binding on it finds nothing. Add `inheritBindingContext: true` to give each behavior the binding context of the control:

```csharp
new Entry()
    .Behaviors(inheritBindingContext: true,
        new MaxLengthBehavior()
            .Bind(
                MaxLengthBehavior.LimitProperty,
                static (AccountViewModel vm) => vm.NameLimit));
```

`MaxLengthBehavior` stands for your own behavior with a bindable `Limit` property, and `AccountViewModel` for your own view model.

- The behavior follows the control: when the binding context of the control changes, so does the one of the behavior. This works in a `DataTemplate` too.
- A behavior that has its own binding context keeps it.
- Create a new behavior for each control. A shared one takes the binding context of the control that changed last.

The .NET MAUI Community Toolkit has [ready-made behaviors](../behaviors/index.md), for example to check an email address or to run a command when an event is raised. To add a behavior with a style, see [Styles](styles.md).

## Effects

`Effects` adds one or more effects to a control. An effect changes the native view of a control, with separate code for each platform:

```csharp
new Entry()
    .Placeholder("Search")
    .Effects(new FocusRoutingEffect());
```

`FocusRoutingEffect` stands for your own class that derives from `RoutingEffect`. Register its platform code with `ConfigureEffects` in *MauiProgram.cs*. If your app never calls `ConfigureEffects`, showing a control with an effect throws an `InvalidOperationException`. For the steps, see [Reuse effects in .NET MAUI](/dotnet/maui/migration/effects).

`Effects` skips an effect that is `null`. That way, you can add an effect only under a condition:

```csharp
var isPhone = DeviceInfo.Idiom == DeviceIdiom.Phone;

new Entry()
    .Placeholder("Search")
    .Effects(isPhone ? new FocusRoutingEffect() : null);
```

## Set a property that has no method

Not every .NET MAUI property has a C# Markup method. There are other ways to set it:

| You want to | Write |
| ----------- | ----- |
| Set a value when you create the control | `new RefreshView { RefreshColor = Colors.DarkGreen }` |
| Set a bindable property later in the chain | `Set(RefreshView.RefreshColorProperty, Colors.DarkGreen)` |
| Set a property that isn't bindable | `Invoke(static label => label.StyleClass = ["Headline"])` |
| Bind the property to your view model | `Bind(RefreshView.RefreshColorProperty, ...)` |
| Use one value for the light theme and one for the dark theme | `AppThemeBinding(Label.TextDecorationsProperty, TextDecorations.None, TextDecorations.Underline)` |
| Use a value from the resources, and follow its changes | `DynamicResource(RefreshView.RefreshColorProperty, "AccentColor")` |
| Read a value from the resources once | `StaticResource(RefreshView.RefreshColorProperty, "AccentColor")` |

The braces come right after `new RefreshView`, before the first method:

```csharp
new RefreshView { RefreshColor = Colors.DarkGreen }
    .Content(new ScrollView().Content(new Label().Text("No new messages")))
    .Margin(16);
```

`Set` sets any bindable property, also an attached property, such as the one that lets iOS hide the home indicator on a page:

```csharp
using iOSPage = Microsoft.Maui.Controls.PlatformConfiguration.iOSSpecific.Page;

new ContentPage()
    .Set(iOSPage.PrefersHomeIndicatorAutoHiddenProperty, true);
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
