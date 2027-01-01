---
title: Styles in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Share property values between .NET MAUI controls with Style<T> in C# Markup, style every control of a type, and add triggers and visual states.
ms.date: 12/31/2026
---

# Styles in C# Markup

A `Style<T>` holds property values that several controls share. `T` is the type of the control. Apply a style with the `Style` method:

```csharp
using CommunityToolkit.Maui.Markup;

class AccountPage : ContentPage
{
    public AccountPage()
    {
        Content = new VerticalStackLayout()
            .Spacing(12)
            .Padding(24)
            .Children(
                new Label()
                    .Text("Your account")
                    .Style(AppStyle.Heading),

                new Button()
                    .Text("Edit profile")
                    .Style(AppStyle.PrimaryButton),

                new Button()
                    .Text("Sign out")
                    .Style(AppStyle.PrimaryButton));
    }
}

static class AppStyle
{
    public static Style<Label> Heading { get; } = new(
        (Label.FontSizeProperty, 24.0),
        (Label.FontAttributesProperty, FontAttributes.Bold));

    public static Style<Button> PrimaryButton { get; } = new Style<Button>(
            (Button.CornerRadiusProperty, 8),
            (Button.PaddingProperty, new Thickness(24, 12)))
        .AddAppThemeBinding(Button.TextColorProperty, Colors.White, Colors.Black)
        .AddAppThemeBinding(Button.BackgroundColorProperty, Colors.DarkGreen, Colors.LightGreen);
}
```

![The bold heading Your account above two wide dark green buttons with rounded corners and white text, Edit profile and Sign out](../images/markup/styles-account.png)

The `Style` method works on every control, layout and page, and on a [`Span`](controls/label.md#formattedtext). It returns the control, so you can chain other methods.

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

Give each value the type of its property. For example, `CornerRadius` is an `int`, so write `8`, not `8.0`. A `double` for an `int` property is ignored without an error.

## Style every control of a type

Add a style to the resources of your app to use it for every control of that type. You don't call `Style` on the controls. .NET MAUI calls this an implicit style.

Add the style in the constructor of your `App` class, after `InitializeComponent()`:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(new Style<Entry>((Entry.FontSizeProperty, 18.0)));
    }

    // Keep the rest of your App class.
}
```

A style that you add this way replaces the whole implicit style for that type in the app template's *Styles.xaml*, including the colors and the disabled look. To keep them, base your style on the one from *Styles.xaml*:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources.Add(new Style<Entry>((Entry.FontSizeProperty, 18.0))
            .BasedOn((Style)Resources["Microsoft.Maui.Controls.Entry"]));
    }

    // Keep the rest of your App class.
}
```

The name of an implicit style in the resources is the full name of its type.

To style only the controls on one page, add the style to the `Resources` of the page. On that page, it also replaces the style from *Styles.xaml*:

```csharp
class SignUpPage : ContentPage
{
    public SignUpPage()
    {
        Resources.Add(new Style<Entry>((Entry.FontSizeProperty, 18.0)));

        Content = new VerticalStackLayout()
            .Spacing(12)
            .Padding(24)
            .Children(
                new Entry().Placeholder("Name"),
                new Entry().Placeholder("Email"));
    }
}
```

A control can have both an implicit style and a style from the `Style` method. When both set the same property, the `Style` method wins. A value that you set on the control itself, such as `TextColor(Colors.Red)`, wins over both.

## Use a style from Styles.xaml

A style with a name (`x:Key`) in *Styles.xaml* is a resource. Connect it with `DynamicResource`. The app template has the label styles `Headline` and `SubHeadline`:

```csharp
new Label()
    .Text("Hello, World!")
    .DynamicResource(VisualElement.StyleProperty, "Headline");
```

To read the style once instead, use `StaticResource`:

```csharp
using static CommunityToolkit.Maui.Markup.MarkupValues;

new Label()
    .Text("Hello, World!")
    .Style(StaticResource<Style>("Headline"));
```

For more, see [Resources](resources.md).

## A style for another control

C# accepts some styles that are for another control, such as a `Style<Label>` on a `Span`. .NET MAUI applies the style anyway, and only a part of it might work. When your code shows this, the build reports the error [`MCTM017`](diagnostics.md#mctm017).

## Constructors

`Style<T>` has these constructors:

| Constructor | Creates |
| ----------- | ------- |
| `new Style<Label>(Label.TextColorProperty, Colors.Red)` | A style with one value |
| `new Style<Label>((Label.TextColorProperty, Colors.Red), (Label.FontSizeProperty, 18.0))` | A style with several values |
| `new Style<Label>()` | An empty style, to fill with the methods below |
| `new Style<Label>(mauiStyle)` | A `Style<T>` around a .NET MAUI [`Style`](xref:Microsoft.Maui.Controls.Style) that you already have |

The last constructor throws an `ArgumentException` when the `TargetType` of the style isn't `T` or a type that derives from `T`.

## Properties

`Style<T>` has one property, `MauiStyle`. It's the .NET MAUI `Style` that holds the values.

A `Style<T>` converts to a `Style` by itself, for example in `Resources.Add(style)`. A `Style` also converts to a `Style<T>`.

Use `MauiStyle` in these cases:

- On a control of a derived type, such as a `Style<InputView>` on an `Entry`: `.Style(inputStyle.MauiStyle)`. Without `MauiStyle`, the call doesn't compile.
- When you store a style in resources under a name: `Resources.Add("Card", cardStyle.MauiStyle)`. Then code that reads the resource gets a .NET MAUI `Style`.

## Methods

The methods of `Style<T>` return the same style, so you can chain them.

### Add

`Add` adds values, behaviors or triggers to the style:

```csharp
new Style<Label>()
    .Add(Label.TextColorProperty, Colors.Red)
    .Add((Label.FontSizeProperty, 18.0), (Label.FontAttributesProperty, FontAttributes.Bold));
```

To add one value for the light theme and one for the dark theme, use `AddAppThemeBinding`. `AddAppThemeBindings` adds several of them at once:

```csharp
new Style<Label>()
    .AddAppThemeBindings(
        (Label.TextColorProperty, Colors.Black, Colors.White),
        (Label.BackgroundColorProperty, Colors.White, Colors.Black));
```

For more, see [Light and dark theme](theming.md).

`Add` also takes behaviors. In this sample, `EmailValidationBehavior` stands for your own [behavior](/dotnet/maui/fundamentals/behaviors):

```csharp
new Style<Entry>()
    .Add(new EmailValidationBehavior());
```

### StaticResource

`StaticResource` adds a value from the resources of your app, such as a color of the app template:

```csharp
new Style<Label>(Label.TextColorProperty, Colors.White)
    .StaticResource(Label.BackgroundColorProperty, "Primary");
```

It reads the resource once, when you call it, so the resource must exist by then. For the rules, see [Read a resource once](resources.md#read-a-resource-once).

### ApplyToDerivedTypes

An implicit style is only for controls of exactly the type `T`. `ApplyToDerivedTypes(true)` also gives it to controls of types that derive from `T`.

Your pages are classes that derive from `ContentPage`, so an implicit style for `ContentPage` needs it. In the app's resources, this style sets the background of every `ContentPage`:

```csharp
new Style<ContentPage>()
    .AddAppThemeBinding(ContentPage.BackgroundColorProperty, Colors.White, Colors.Black)
    .ApplyToDerivedTypes(true);
```

A control that has an implicit style for its own type, such as one from *Styles.xaml*, uses that style instead.

### BasedOn

`BasedOn` takes the values of another style and adds to them. A value of the same property replaces the value of the base style:

```csharp
static class TextStyle
{
    public static Style<Label> Body { get; } = new(
        (Label.FontSizeProperty, 16.0),
        (Label.TextColorProperty, Colors.Gray));

    public static Style<Label> Warning { get; } = new Style<Label>(
            (Label.TextColorProperty, Colors.Red))
        .BasedOn(Body);
}
```

Write the base style first, as in this sample. C# fills static properties from top to bottom, so a base style further down is still `null`, and the style has no base style, without an error. Through version 9.0.0, the app threw an exception instead.

The base style can be for `T` or for a type that `T` derives from. For example, a `Style<Label>` can be based on a `Style<View>`.

### CanCascade

`CanCascade` sets [`Style.CanCascade`](xref:Microsoft.Maui.Controls.Style.CanCascade):

```csharp
new Style<VerticalStackLayout>(VerticalStackLayout.SpacingProperty, 16.0)
    .CanCascade(true);
```

.NET MAUI 11 doesn't read this property, so it doesn't change how your app looks.

## Triggers

A trigger sets values while a property of the control has a certain value. `Add` it to a style. This button is half transparent while it's pressed:

```csharp
new Button()
    .Text("Save")
    .Style(new Style<Button>()
        .Add(new Trigger(typeof(Button))
        {
            Property = Button.IsPressedProperty,
            Value = true,
            Setters = { new Setter { Property = Button.OpacityProperty, Value = 0.5 } }
        }));
```

For triggers that react to events or to data of your view model, see [Triggers](/dotnet/maui/fundamentals/triggers).

## Visual states

Visual states set values for states such as `Disabled` and `Focused`. Put them in a style with the `VisualStateManager.VisualStateGroupsProperty` property. Always include the `Normal` state:

```csharp
static class ButtonStyle
{
    public static Style<Button> Fading { get; } = new(
        (VisualStateManager.VisualStateGroupsProperty, new VisualStateGroupList
        {
            new VisualStateGroup
            {
                Name = "CommonStates",
                States =
                {
                    new VisualState { Name = "Normal" },
                    new VisualState
                    {
                        Name = "Disabled",
                        Setters =
                        {
                            new Setter { Property = Button.OpacityProperty, Value = 0.4 }
                        }
                    }
                }
            }
        }));
}
```

```csharp
new Button()
    .Text("Save")
    .IsEnabled(false)
    .Style(ButtonStyle.Fading);
```

The values of the `Disabled` state win over the values that you set on the control itself. For example, a button with `Opacity(0.9)` and this style gets the opacity 0.4 while it's disabled.

For more, see [Visual states](/dotnet/maui/user-interface/visual-states).

## Change a style while the app runs

A second `Style` call on a control replaces the first style. To switch styles when the app runs, call `Style` again, or use a [dynamic resource](resources.md#change-a-style-while-the-app-runs).

Create a style once, such as in a static property, and use it for many controls. Finish its values before you apply it: a control that already has the style doesn't get values that you add later.

## StyleId and ClassId

`StyleId` gives an element the name that a `#title` selector of [a CSS style sheet](/dotnet/maui/user-interface/styles/css) matches. `ClassId` groups elements that belong together, so that your code can find them:

```csharp
new Label()
    .Text("Order summary")
    .StyleId("title")
    .ClassId("heading");
```

Both work on every [`Element`](xref:Microsoft.Maui.Controls.Element), such as controls, layouts, pages and menu items.

## Examples

You can find `Style<T>` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Resources/AppStyles.cs).

## API

You can find the source code for `Style<T>` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/Style.cs).

## See also

- [Light and dark theme](theming.md)
- [Resources](resources.md)
- [Style apps in .NET MAUI](/dotnet/maui/user-interface/styles/xaml)
