---
title: VerticalStackLayout in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Stack views from top to bottom with a .NET MAUI VerticalStackLayout in C# Markup, set spacing and padding, show a list of items, and make it scroll.
ms.date: 12/25/2026
---

# VerticalStackLayout in C# Markup

The following page shows a sign-in form with its views stacked from top to bottom:

```csharp
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

class SignInPage : ContentPage
{
    public SignInPage(SignInViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout()
            .Spacing(16)
            .Padding(24)
            .CenterVertical()
            .Children(
                new Label().Text("Welcome back").FontSize(28).Bold(),
                new Entry()
                    .Placeholder("Email")
                    .Bind(
                        Entry.TextProperty,
                        static (SignInViewModel vm) => vm.Email,
                        static (SignInViewModel vm, string? email) => vm.Email = email ?? ""),
                new Entry { IsPassword = true }
                    .Placeholder("Password")
                    .Bind(
                        Entry.TextProperty,
                        static (SignInViewModel vm) => vm.Password,
                        static (SignInViewModel vm, string? password) =>
                            vm.Password = password ?? ""),
                new Button { CornerRadius = 8 }
                    .Text("Sign in", Colors.White)
                    .BackgroundColor(Colors.DarkGreen)
                    .BindCommand(static (SignInViewModel vm) => vm.SignInCommand));
    }
}

class SignInViewModel
{
    public string Email { get; set; } = "ana@contoso.com";
    public string Password { get; set; } = "";
    public ICommand SignInCommand { get; } = new Command(
        static () => Console.WriteLine("Signed in"));
}
```

![A sign-in form: the title Welcome back, an email box, a password box and a green Sign in button, one below the other](../../images/markup/verticalstacklayout-signin.png)

Each method returns the [`VerticalStackLayout`](xref:Microsoft.Maui.Controls.VerticalStackLayout), so you can chain them. Properties without a method, such as `Shadow`, go in the braces after `new VerticalStackLayout`. [Properties](#properties) lists the layout's own properties.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Child views

`Children` adds views to the layout. The layout shows them from top to bottom, in the order you write them. `Spacing` is the space between two views, and it's 0 when you don't set it:

```csharp
new VerticalStackLayout()
    .Spacing(8)
    .Children(
        new Label().Text("Shipping address").Bold(),
        new Entry().Placeholder("Street"),
        new Entry().Placeholder("City"));
```

`Children` skips `null`, so you can leave a view out with a condition. It adds to the views that the layout already has, and doesn't replace them:

```csharp
bool isMember = false;

new VerticalStackLayout()
    .Children(
        new Label().Text("Your order").Bold(),
        isMember ? new Label().Text("Member discount") : null);
```

To add one view for each item of an array or a list, spread it into the call. The views don't change when the list changes:

```csharp
string[] steps = ["Cart", "Shipping", "Payment"];

new VerticalStackLayout()
    .Children([.. steps.Select(step => new Label().Text(step))]);
```

Inside your own class that derives from a layout, write `this.Children(...)`. For code that uses object initializers, such as `Children = { ... }`, the editor can suggest these methods and convert it, see [`MCTM007`](../diagnostics.md#mctm007).

The layout has no text or font properties. Set them on each view, or use a [style](../styles.md).

To give one view the height that's left, use a [`Grid`](grid.md).

## Items from a list

To create one view for each item of a list, give the layout an `ItemsSource` and an `ItemTemplate`. In the template, a binding uses the item:

```csharp
new VerticalStackLayout()
    .Spacing(8)
    .Bind(BindableLayout.ItemsSourceProperty, static (CartViewModel vm) => vm.Products)
    .ItemTemplate(() => new Label()
        .Bind(Label.TextProperty, static (Product product) => product.Name))
    .EmptyView("Your cart is empty");
```

`CartViewModel` and `Product` stand for your own types. Set the view model as the `BindingContext` of the page, as in the first sample.

| In C# Markup | Does |
| ------------ | ---- |
| `ItemsSource(products)` | Sets the list |
| `ItemTemplate(() => new Label())` | Creates the view of each item. Also takes a `DataTemplate`. |
| `ItemTemplateSelector(selector)` | Chooses a template for each item |
| `EmptyView("No products")` | Shows a text or a view while the list is empty |
| `EmptyViewTemplate(() => new Label())` | Creates the empty view from a template |

- With a list, the layout replaces the views that you put in `Children`.
- With an `ObservableCollection`, the layout changes when you add or remove an item.
- The layout creates a view for every item. For a long list, use a [`CollectionView`](../controls/collectionview.md), which creates views as they're needed.

For more, see [BindableLayout](bindablelayout.md).

## Scrolling

A `VerticalStackLayout` doesn't scroll. When its views can be taller than the screen, put it in a [`ScrollView`](../controls/scrollview.md):

```csharp
new ScrollView()
    .Content(new VerticalStackLayout()
        .Spacing(8)
        .Padding(24)
        .Children(new Label().Text("Terms of use"), new Button().Text("I agree")));
```

Don't put a `CollectionView` or a `ScrollView` in a `VerticalStackLayout`, because it then has no fixed height to scroll in. Put it in a `Star` row of a [`Grid`](grid.md).

## Bindings

`Bind` connects a property of the layout to a property of the view model. This layout is visible only when there's an error to show:

```csharp
new VerticalStackLayout()
    .Children(new Label().Text("Check your email and password."))
    .Bind(VisualElement.IsVisibleProperty, static (FormViewModel vm) => vm.HasError);
```

`FormViewModel` stands for your own view model. The views in a layout have the same binding context as the layout, unless you set another one.

For more, see [Bindings](../bindings.md).

## Commands

A layout has no `Command` property. To run a command when the user taps anywhere in the layout, use `BindTapGesture`:

```csharp
new VerticalStackLayout()
    .Children(
        new Label().Text("Quarterly report").Bold(),
        new Label().Text("Updated yesterday"))
    .BindTapGesture(static (CardViewModel vm) => vm.OpenCommand);
```

For more, see [Commands](../commands.md) and [Gestures](../gestures.md).

## Events

`VerticalStackLayout` has no events of its own. It has the events that every view has, such as `Loaded` and `SizeChanged`. `Invoke` gives you the layout, so you can subscribe in the same chain:

```csharp
class GalleryPage : ContentPage
{
    public GalleryPage()
    {
        Content = new VerticalStackLayout()
            .Invoke(layout => layout.SizeChanged += HandleSizeChanged);
    }

    void HandleSizeChanged(object? sender, EventArgs e)
    {
        if (sender is VerticalStackLayout layout)
        {
            Title = $"Width: {layout.Width:F0}";
        }
    }
}
```

For more, see [Events](../events.md).

## Colors

`BackgroundColor` sets one color. `Background` takes a brush, for example a gradient:

```csharp
new VerticalStackLayout()
    .Children(new Label().Text("Premium", Colors.White))
    .Padding(16)
    .Background(new LinearGradientBrush(
        [new GradientStop(Colors.Purple, 0), new GradientStop(Colors.DarkBlue, 1)],
        new Point(0, 0),
        new Point(1, 0)));
```

For a border or rounded corners, put the layout in a [`Border`](../controls/border.md).

For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

```csharp
new VerticalStackLayout()
    .Width(320)
    .Margin(16, 8)
    .Padding(24);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin-padding.md)]

## Position

This layout is as wide as its views need and sits in the middle of the screen:

```csharp
new VerticalStackLayout()
    .Children(new Label().Text("No messages"))
    .Center();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

The same methods place the views inside your `VerticalStackLayout`. Here, the title is in the middle and the button at the end:

```csharp
new VerticalStackLayout()
    .Spacing(16)
    .Children(
        new Label().Text("Your order").CenterHorizontal(),
        new Button().Text("Pay").End());
```

In a [`Grid`](grid.md), choose the cell of the layout with `Row` and `Column`:

```csharp
new VerticalStackLayout()
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` sets one value for the light theme and one for the dark theme. The layout changes when the theme changes:

```csharp
new VerticalStackLayout()
    .AppThemeBinding(VisualElement.BackgroundColorProperty, Colors.LightGray, Colors.DimGray);
```

For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<VerticalStackLayout>` holds property values that several layouts share:

```csharp
static class StackStyles
{
    public static Style<VerticalStackLayout> Form { get; } = new Style<VerticalStackLayout>(
        (StackBase.SpacingProperty, 12.0),
        (Layout.PaddingProperty, new Thickness(24)));
}
```

```csharp
new VerticalStackLayout()
    .Style(StackStyles.Form);
```

Give each value the type of its property.

To use the style for every `VerticalStackLayout` of the app, call `Resources.Add(StackStyles.Form)` in the constructor of your `App` class, after `InitializeComponent()`. For more, see [Styles](../styles.md).

## Disable or hide

`IsEnabled(false)` disables the layout and every view in it:

```csharp
new VerticalStackLayout()
    .Children(new Entry().Placeholder("Coupon code"), new Button().Text("Apply"))
    .IsEnabled(false);
```

`IsVisible(false)` hides the layout with its views. A hidden layout takes no space in a stack layout.

## Accessibility and UI tests

`AutomationId` is the name that UI tests use to find the layout:

```csharp
new VerticalStackLayout()
    .AutomationId("SignInForm");
```

Don't set `SemanticDescription` on a layout that has views in it. On iOS, the screen reader then can't reach those views. Describe the views instead. For more, see [Accessibility](../accessibility.md).

## Properties

`VerticalStackLayout` gets these properties from its base types `StackBase` and `Layout`. Properties that every view has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `VerticalStackLayout` property | Type | In C# Markup |
| ------------------------------ | ---- | ------------ |
| `CascadeInputTransparent` | `bool` | `CascadeInputTransparent(false)` |
| `IsClippedToBounds` | `bool` | `IsClippedToBounds(true)` |
| `Padding` | `Thickness` | `Padding(24, 12)`, `Paddings(left: 24)` |
| `SafeAreaEdges` | `SafeAreaEdges` | `SafeAreaEdges(SafeAreaEdges.All)` |
| `Spacing` | `double` | `Spacing(12)` |

## Examples

You can find a `VerticalStackLayout` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/LayoutsPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [VerticalStackLayout in .NET MAUI](/dotnet/maui/user-interface/layouts/verticalstacklayout)
- [HorizontalStackLayout in C# Markup](horizontalstacklayout.md)
- [Grid in C# Markup](grid.md)
