---
title: Resources in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Use .NET MAUI resources in C# Markup. Follow changes with DynamicResource, or read a color, style or other value once with StaticResource and TryGetValue.
ms.date: 12/25/2026
---

# Resources in C# Markup

A resource is a value with a name, such as a color, that your pages share. `DynamicResource` connects a property of a control to a resource. When the resource changes, the control changes too:

```csharp
using CommunityToolkit.Maui.Markup;

class ReaderPage : ContentPage
{
    public ReaderPage()
    {
        Resources = new ResourceDictionary
        {
            { "PageColor", Colors.White },
            { "PageTextColor", Colors.Black }
        };

        Content = new VerticalStackLayout()
            .Spacing(12)
            .Padding(24)
            .Children(
                new Label()
                    .Text("Chapter 1")
                    .FontSize(24)
                    .DynamicResource(Label.TextColorProperty, "PageTextColor"),

                new Button()
                    .Text("Night mode")
                    .OnClicked(() =>
                    {
                        Resources["PageColor"] = Colors.Black;
                        Resources["PageTextColor"] = Colors.White;
                    }))
            .DynamicResource(VisualElement.BackgroundColorProperty, "PageColor");
    }
}
```

![The black text Chapter 1 on a white page, above the blue text Night mode of a button](../images/markup/resources-reader.png)

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

To follow the light and dark theme of the device, you don't need resources. See [Light and dark theme](theming.md). To read a resource without a connection, use [`StaticResource`](#read-a-resource-once).

## Define resources

Every control, layout and page has a `Resources` property, and so does your `Application`. A resource is available to the object that has it and to everything inside it.

`Resources` sets the whole dictionary of a control or layout, at its place in the chain. It replaces the current dictionary, and `null` removes it:

```csharp
new VerticalStackLayout()
    .Resources(new ResourceDictionary { ["Accent"] = Colors.SeaGreen })
    .Children(
        new Label()
            .Text("New")
            .DynamicResource(Label.TextColorProperty, "Accent"));
```

In your own page or view class, write `this.Resources(...)`, or assign `Resources` as in the first sample.

Set a resource of the whole app by name, for example in the constructor of your `App` class:

```csharp
public partial class App : Application
{
    public App()
    {
        InitializeComponent();
        Resources["BrandColor"] = Colors.SeaGreen;
    }

    // Keep the rest of your App class.
}
```

The colors and styles of the app template's *Colors.xaml* and *Styles.xaml* are resources of the app too. Use them by their `x:Key`, such as `Primary`:

```csharp
new Label()
    .Text("Today")
    .TextColor(Colors.White)
    .DynamicResource(VisualElement.BackgroundColorProperty, "Primary");
```

## DynamicResource

`DynamicResource` takes a property and the name of a resource:

```csharp
new Label()
    .Text("News")
    .DynamicResource(Label.TextColorProperty, "BrandColor");
```

.NET MAUI looks for the name in the control, then in each parent, and then in the resources of the app. When there's no resource with that name, the property keeps its value until the resource is added.

When you set the same property twice, the last call wins. For example, `TextColor(Colors.Red)` after `DynamicResource` for the text color keeps the text red.

## DynamicResources

`DynamicResources` connects several properties in one call:

```csharp
new Label()
    .Text("News")
    .DynamicResources(
        (Label.TextColorProperty, "BrandColor"),
        (Label.FontFamilyProperty, "HeadingFont"));
```

## Change a style while the app runs

A style can be a resource too. Store it under a name, and connect `VisualElement.StyleProperty` to that name. For a [`Style<T>`](styles.md), store its `MauiStyle`, which is the .NET MAUI style inside it:

```csharp
class OrdersPage : ContentPage
{
    public OrdersPage()
    {
        Resources.Add("StatusStyle", new Style<Label>(Label.FontSizeProperty, 16.0).MauiStyle);

        Content = new Label()
            .Text("Your order is on its way")
            .DynamicResource(VisualElement.StyleProperty, "StatusStyle")
            .Center();
    }

    public void ShowLargeText()
    {
        Resources["StatusStyle"] = new Style<Label>(Label.FontSizeProperty, 28.0).MauiStyle;
    }
}
```

## RemoveDynamicResources

`RemoveDynamicResources` disconnects properties from their resources. Each property keeps the value that it has, and later changes of the resource don't reach it:

```csharp
new Label()
    .Text("News")
    .DynamicResource(Label.TextColorProperty, "BrandColor")
    .RemoveDynamicResources(Label.TextColorProperty);
```

## Read a resource once

`StaticResource` reads a resource one time, like `{StaticResource}` in XAML. Later changes of the resource don't reach the control. Add this line at the top of the file to use the short name:

```csharp
using static CommunityToolkit.Maui.Markup.MarkupValues;
```

For the whole project, write `global using static CommunityToolkit.Maui.Markup.MarkupValues;` in one file. Without the line, `StaticResource<Color>("Primary")` gives the error CS0103.

### A value for any method

`StaticResource<T>` returns the resource, so you can pass it to any method. `T` is the type of the resource:

```csharp
using static CommunityToolkit.Maui.Markup.MarkupValues;

new Label()
    .Text("Today")
    .TextColor(Colors.White)
    .BackgroundColor(StaticResource<Color>("Primary"))
    .Style(StaticResource<Style>("Headline"));
```

It looks in the `Resources` of your app and in the dictionaries merged into them. Unlike XAML, it doesn't look in the resources of the page or of another parent. For those, use [`DynamicResource`](#dynamicresource). The resource must have the type `T` or a type that derives from it. For example, `StaticResource<double>` doesn't take an `int` resource.

### Set a property

The `StaticResource` method of a control takes a property and the name of a resource:

```csharp
new Label()
    .Text("Today")
    .StaticResource(VisualElement.StyleProperty, "Headline");
```

It looks in the `Resources` of the control first, and then in the resources of your app. It doesn't look in the parents of the control. .NET MAUI converts some types, such as a `Color` resource for a `Brush` property. When it can't convert the value, it logs a warning and the property keeps its value. When the analyzer is sure that a resource of your project has the wrong type, the build reports error [`MCTM021`](diagnostics.md#mctm021), here and for `StaticResource<T>`.

In a list, use `StaticResource<T>` or a shared style: this method gives each control a `ResourceDictionary` of its own.

A [`Style<T>`](styles.md#staticresource) has a `StaticResource` method too.

### Look for a resource

`TryGetValue<T>` returns `true` only when the dictionary has a resource with that name and type:

```csharp
static class BrandColors
{
    public static Color Primary =>
        Application.Current?.Resources.TryGetValue("BrandColor", out Color? color) is true
            ? color
            : Colors.SeaGreen;
}
```

### When the resource is missing

| What happens | When |
| ------------ | ---- |
| `KeyNotFoundException` | There's no resource with that name where `StaticResource` looks |
| `InvalidOperationException` | The app doesn't exist yet, because `Application.Current` is `null` |
| `InvalidCastException` | The resource of `StaticResource<T>` has another type |
| `ArgumentNullException` | The name or the property is `null` |

The resources of your app must be there before you read them:

- Create your first page in `CreateWindow` of your `App` class. A page or Shell that the constructor of `App` receives is created before the app.
- Don't read resources in a `static` field that is filled before the resources are there.
- A dictionary that is still being built isn't part of the app yet. When styles read colors with `StaticResource`, add the dictionary of the colors first, and then create the styles:

```csharp
public partial class App : Application
{
    public App()
    {
        Resources.MergedDictionaries.Add(new AppColors());
        Resources.MergedDictionaries.Add(new AppStyles());
    }
}
```

`AppColors` and `AppStyles` stand for your own classes that derive from `ResourceDictionary`.

A XAML `OnPlatform` or `OnIdiom` resource that has no value for the current platform or device, and no default, gives `null` for a class such as `string`, and `0` for a `double`.

## Which controls

| Method | Works on |
| ------ | -------- |
| `DynamicResource`, `DynamicResources`, `RemoveDynamicResources` | Every [`Element`](xref:Microsoft.Maui.Controls.Element): controls, layouts, pages and `Span` |
| `StaticResource(property, name)` | Every [`BindableObject`](xref:Microsoft.Maui.Controls.BindableObject) |
| `StaticResource<T>` | Returns a value, for any method |
| `TryGetValue<T>` | A [`ResourceDictionary`](xref:Microsoft.Maui.Controls.ResourceDictionary) |

## Examples

You can find `StaticResource` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/LayoutsPage.cs).

## API

You can find the source code for [`DynamicResource` and `DynamicResources`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/DynamicResourceHandlerExtensions.cs) and for [`RemoveDynamicResources`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/ElementExtensions.cs) over on the .NET MAUI Community Toolkit GitHub repository. `StaticResource` and `TryGetValue` are in [MarkupValues.cs](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/MarkupValues.cs), [BindableObjectExtensions.StaticResource.cs](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/BindableObjectExtensions.StaticResource.cs) and [ResourceDictionaryExtensions.cs](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/ResourceDictionaryExtensions.cs).

## See also

- [Styles](styles.md)
- [Light and dark theme](theming.md)
- [Resource dictionaries in .NET MAUI](/dotnet/maui/fundamentals/resource-dictionaries)
