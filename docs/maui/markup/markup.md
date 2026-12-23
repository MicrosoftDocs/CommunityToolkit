---
title: .NET MAUI Community Toolkit - Markup
author: bijington
description: C# Markup is a set of fluent helper methods and classes designed to simplify the process of building declarative .NET Multi-platform App UI (.NET MAUI) user interfaces in code.
ms.date: 12/23/2026
---

# C# Markup

## Overview

C# Markup is a set of fluent helper methods and classes designed to simplify the process of building declarative .NET Multi-platform App UI (.NET MAUI) user interfaces in code. The fluent API provided by C# Markup is available in the `CommunityToolkit.Maui.Markup` namespace.

Just as with XAML, C# Markup enables a clean separation between UI (View) and Business Logic (View Model).

C# Markup is available on all platforms supported by .NET MAUI, and supports [.NET Hot Reload](dotnet-hot-reload.md).

## NuGet package

The C# Markup package can be included in your project(s) as described in our [Getting started](../get-started.md) guide.

## Examples

Here are some brief examples showing how common tasks can be achieved through the use of the Markup package.

### Bindings

C# Markup allows us to define the binding fluently and therefore chain multiple methods together to reduce the verbosity of our code:

```csharp
new Entry().Bind(Entry.TextProperty, static (ViewModel vm) => vm.RegistrationCode, static (ViewModel vm, string? text) => vm.RegistrationCode = text ?? string.Empty)
```

For further details on the possible options for the `Bind` method refer to the [`BindableObject` extensions documentation](extensions/bindable-object-extensions.md).

### Sizing

C# Markup allows us to define the sizing fluently and therefore chain multiple methods together to reduce the verbosity of our code:

```csharp
new Entry().Size(200, 40);
```

For further details on the possible options for the `Size` method refer to the [`VisualElement` extensions documentation](extensions/visual-element-extensions.md).

### In-depth example

This example creates a [`Grid`](xref:Microsoft.Maui.Controls.Grid) with a [`Label`](xref:Microsoft.Maui.Controls.Label) and an [`Entry`](xref:Microsoft.Maui.Controls.Entry). The `Label` displays text, and the `Entry` data binds to the `RegistrationCode` property of the view model. Each view is set to appear in a row and a column of the `Grid`. The `Entry` also gets a keyboard, colors, a font size, a height and a margin.

An `enum` gives the rows and columns names, such as `Column.Input`. The [`Grid` extensions](extensions/grid-extensions.md) define them, and [`Children`](extensions/layout-extensions.md#children) adds the views:

```csharp
using CommunityToolkit.Maui.Markup;

using static CommunityToolkit.Maui.Markup.GridRowsColumns;

class SampleContentPage : ContentPage
{
    public SampleContentPage()
    {
        Content = new Grid()
            .RowDefinitions(
                (Row.TextEntry, Auto))
            .ColumnDefinitions(
                (Column.Description, Star),
                (Column.Input, Stars(2)))
            .Children(
                new Label()
                    .Text("Code:")
                    .Row(Row.TextEntry).Column(Column.Description),

                new Entry
                {
                    Keyboard = Keyboard.Numeric,
                }.Row(Row.TextEntry).Column(Column.Input)
                 .BackgroundColor(Colors.AliceBlue)
                 .FontSize(15)
                 .Placeholder("Enter number")
                 .TextColor(Colors.Black)
                 .Height(44)
                 .Margin(5, 5)
                 .Bind(Entry.TextProperty, static (ViewModel vm) => vm.RegistrationCode, static (ViewModel vm, string? text) => vm.RegistrationCode = text ?? string.Empty));
    }

    enum Row { TextEntry }
    enum Column { Description, Input }
}
```

## Controls from other libraries

C# Markup's methods are written for .NET MAUI's controls. For your own controls, and for controls from libraries such as CommunityToolkit.Maui, add [`[GenerateMarkupExtensions]`](generate-markup-extensions.md), and your app gets methods for their properties:

```csharp
using CommunityToolkit.Maui.Markup;
using CommunityToolkit.Maui.Views;

[assembly: GenerateMarkupExtensions(typeof(Expander))]
```

```csharp
new Expander().IsExpanded(true);
```

`Set` sets any bindable property that has no method, including attached properties:

```csharp
new Label().Set(ToolTipProperties.TextProperty, "Order total");
```

## Converters

The C# Markup package provides the ability to define [`IValueConverter`](xref:Microsoft.Maui.Controls.IValueConverter) and [`IMultiValueConverter`](xref:Microsoft.Maui.Controls.IMultiValueConverter) implementations inline when building your applications UI.

| Converter | Description |
| --------- | ----------- |
| [`FuncConverter`](converters/func-converter.md) | The `FuncConverter` provides the ability to define an [`IValueConverter`](xref:Microsoft.Maui.Controls.IValueConverter) implementation inline when build your UI. |
| [`FuncMultiConverter`](converters/func-multi-converter.md) | The `FuncMultiConverter` provides the ability to define an [`IMultiValueConverter`](xref:Microsoft.Maui.Controls.IMultiValueConverter) implementation inline when build your UI. |

## Extensions

> [!NOTE]
> C# Markup includes extension methods that set specific view properties. They are designed to improve code readability, and can be used in combination with property setters. It's recommended to always use an extension method when one exists for a property, but you can choose your preferred balance.

| Extension | Description |
| --------- | ----------- |
| [`AbsoluteLayout`](extensions/absolute-layout-extensions.md) | The AbsoluteLayout extensions provide a series of extension methods that support positioning [`View`](xref:Microsoft.Maui.Controls.View)s in [`AbsoluteLayout`](xref:Microsoft.Maui.Controls.AbsoluteLayout)s. |
| [`AutomationProperties`](extensions/automation-properties.md) | The `AutomationProperties` extensions provide a series of extension methods that support the configuring of accessibility related settings. |
| [`BindableLayout`](extensions/bindable-layout-extensions.md) | The `BindableLayout` extensions provide a series of extension methods that support configuring its `EmptyView`, `ItemSource` and `ItemTemplate`. |
| [`BindableObject`](extensions/bindable-object-extensions.md) | The [`BindableObject`](xref:Microsoft.Maui.Controls.BindableObject) extensions provide a series of extension methods that support configuring [`Binding`](xref:Microsoft.Maui.Controls.Binding)s on a [`BindableObject`](xref:Microsoft.Maui.Controls.BindableObject). |
| [`ContentView`](extensions/content-view-extensions.md) | The `ContentView` extensions provide the `Content` method for [`ContentView`](xref:Microsoft.Maui.Controls.ContentView), [`ContentPage`](xref:Microsoft.Maui.Controls.ContentPage), [`Border`](xref:Microsoft.Maui.Controls.Border), [`ScrollView`](xref:Microsoft.Maui.Controls.ScrollView) and [`ContentPresenter`](xref:Microsoft.Maui.Controls.ContentPresenter). |
| [`DynamicResourceHandler`](extensions/dynamic-resource-handler-extensions.md) | The `DynamicResourceHandler` extensions provide a series of extension methods that support configuring dynamic resources on an [`Element`](xref:Microsoft.Maui.Controls.Element) which can be used to theme an App. |
| [`Element`](extensions/element-extensions.md) | The [`Element`](xref:Microsoft.Maui.Controls.Element) extensions provide a series of extension methods that support configuring the padding, effects, font attributes, dynamic resources, text, and text color of an [`Element`](xref:Microsoft.Maui.Controls.Element). |
| [`Event`](extensions/events.md) | The event extensions add an event handler to a control, page, window or `Application` without leaving the method chain. |
| [`FlexLayout`](extensions/flex-layout-extensions.md) | The FlexLayout extensions provide a series of extension methods that support configuring a [`FlexLayout`](xref:Microsoft.Maui.Controls.FlexLayout) and positioning [`View`](xref:Microsoft.Maui.Controls.View)s in it. |
| [`Grid`](extensions/grid-extensions.md) | The Grid extensions provide a series of extension methods that support configuring a Grid. |
| [`Image`](extensions/image-extensions.md) | The [`Image`](xref:Microsoft.Maui.Controls.Image) extensions provide a series of extension methods that support configuring [`Image`](xref:Microsoft.Maui.Controls.Image) and [`ImageButton`](xref:Microsoft.Maui.Controls.ImageButton) controls. |
| [`ItemsView`](extensions/itemsview-extensions.md) | The [`ItemsView`](xref:Microsoft.Maui.Controls.ItemsView) extensions provide a series of extension methods that support configuring [`ItemsView`](xref:Microsoft.Maui.Controls.ItemsView) controls such as [`CarouselView`](xref:Microsoft.Maui.Controls.CarouselView) and [`CollectionView`](xref:Microsoft.Maui.Controls.CollectionView). |
| [`Label`](extensions/label-extensions.md) | The [`Label`](xref:Microsoft.Maui.Controls.Label) extensions provide a series of extension methods that support configuring [`Label`](xref:Microsoft.Maui.Controls.Label) controls. |
| [`Layout`](extensions/layout-extensions.md) | The `Layout` extensions provide a series of extension methods that support adding children to and configuring [`Layout`](xref:Microsoft.Maui.Controls.Layout)s. |
| [`Placeholder`](extensions/placeholder-extensions.md) | The `Placeholder` extensions provide a series of extension methods that support configuring [`InputView`](xref:Microsoft.Maui.Controls.InputView) and [`SearchHandler`](xref:Microsoft.Maui.Controls.SearchHandler) controls. |
| [`ScrollView`](extensions/scroll-view-extensions.md) | The [`ScrollView`](xref:Microsoft.Maui.Controls.ScrollView) extensions provide a series of extension methods that support configuring scrolling and scroll bars. |
| [`SemanticProperties`](extensions/semantic-properties.md) | The `SemanticProperties` extensions provide a series of extension methods that support the configuring of accessibility related settings. |
| [`StackLayout`](extensions/stack-layout-extensions.md) | The `StackLayout` extensions provide a series of extension methods that support configuring the spacing and orientation of stack layouts. |
| [`Style`](extensions/style.md) | `Style<T>` provides a series of fluent extension methods that support configuring [`Microsoft.Maui.Controls.Style`](xref:Microsoft.Maui.Controls.Style). |
| [`TextAlignment`](extensions/text-alignment-extensions.md) | The `TextAlignment` extensions provide a series of extension methods that support configuring the `HorizontalTextAlignment` and `VeticalTextAlignment` properties on controls implementing [`ITextAlignment`](xref:Microsoft.Maui.ITextAlignment). |
| [`View`](extensions/view-extensions.md) | The [`View`](xref:Microsoft.Maui.Controls.View) extensions provide a series of extension methods that support configuring the alignment of controls inheriting from [`View`](xref:Microsoft.Maui.Controls.View). |
| [`VisualElement`](extensions/visual-element-extensions.md) | The [`VisualElement`](xref:Microsoft.Maui.Controls.VisualElement) extensions provide a series of extension methods that support configuring the sizing, styling and behaviors of a [`VisualElement`](xref:Microsoft.Maui.Controls.VisualElement). |
