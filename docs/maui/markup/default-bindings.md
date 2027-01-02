---
title: Default Bindings in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: "Bind and BindTwoWay work without the property of the control. See the default property of each .NET MAUI control, why naming the property is the better habit, and how to register a default property."
ms.date: 12/25/2026
---

# Default bindings in C# Markup

`Bind` and `BindTwoWay` also work without the property of the control. They then bind the default property of the control, such as `Text` for a `Label`.

> [!TIP]
> We recommend that you always name the property. Everyone who reads the code then sees what the binding sets. All samples on the other pages do it.

```csharp
using CommunityToolkit.Maui.Markup;

// Recommended: the code says that the binding sets the text
new Label()
    .Bind(Label.TextProperty, static (OrderViewModel vm) => vm.OrderNumber);

// Default binding: the reader has to know the default property of a label
new Label()
    .Bind(static (OrderViewModel vm) => vm.OrderNumber);
```

Both labels show the same text. To change a default binding into a named one, add the property as the first argument.

With some controls, the default property isn't the one that you may expect:

- A `SearchBar` binds `SearchCommand`, not `Text`.
- A `Button` binds `Command`, not `Text`.
- A `Picker` binds `SelectedIndex`, not `SelectedItem`.
- A `CollectionView` binds `ItemsSource`, not `SelectedItem`.
- An `ImageButton` binds `Command`, but an `Image` binds `Source`.

## The default property of each control

| Control or class | Default property |
| ---------------- | ---------------- |
| `ActivityIndicator` | `IsRunning` |
| `BackButtonBehavior` | `Command` |
| `Border`, `ContentView`, `ContentPresenter`, `SwipeView`, `SwipeItemView` | `Content` |
| `BoxView`, `SolidColorBrush`, `GradientStop` | `Color` |
| `Button`, `ImageButton`, `RefreshView` | `Command` |
| `CheckBox`, `RadioButton` | `IsChecked` |
| `CollectionView`, `CarouselView`, `IndicatorView` | `ItemsSource` |
| `ContentPage`, `NavigationPage`, `TabbedPage`, `Shell` | `Title` |
| `DatePicker` | `Date` |
| `Entry`, `Editor`, `Label`, `Span` | `Text` |
| `FileImageSource` | `File` |
| `FlyoutPage` | `IsPresented` |
| `GraphicsView` | `Drawable` |
| `HtmlWebViewSource` | `Html` |
| `Image`, `WebView` | `Source` |
| `Line` | `Stroke` |
| `MenuItem`, `MenuBarItem`, `MenuFlyoutItem`, `MenuFlyoutSubItem` | `Text` |
| `Path` | `Data` |
| `Picker` | `SelectedIndex` |
| `Polygon`, `Polyline` | `Points` |
| `ProgressBar` | `Progress` |
| `Rectangle`, `RoundRectangle`, `Ellipse` | `Fill` |
| `SearchBar` | `SearchCommand` |
| `SearchHandler` | `Command` |
| `Shadow` | `Brush` |
| `ShellContent`, `ShellSection`, `ShellItem`, `Tab`, `TabBar`, `FlyoutItem` | `Title` |
| `Slider`, `Stepper` | `Value` |
| `StreamImageSource` | `Stream` |
| `Switch` | `IsToggled` |
| `TapGestureRecognizer`, `SwipeGestureRecognizer`, `LongPressGestureRecognizer` | `Command` |
| `TemplatedView` | `ControlTemplate` |
| `TimePicker` | `Time` |
| `TitleBar` | `Title` |
| `ToolbarItem`, `SwipeItem` | `Command` |
| `UriImageSource` | `Uri` |
| `UrlWebViewSource` | `Url` |
| `Window` | `Page` |

A class that isn't in the table has the default property of the class that it derives from. For example, a class that derives from `ContentView` binds `Content`. Obsolete controls, such as `ListView`, have a default property too.

## Controls without a default property

Layouts such as `Grid` and `VerticalStackLayout`, and a `ScrollView`, have no default property. A default binding on them throws an `ArgumentException`. So does a default binding of a value that isn't a command on a control whose default property takes one, such as a text on a `SearchBar`.

The compiler reports both as [`MCTM008`](diagnostics.md#mctm008), before the app runs. [`MCTM013`](diagnostics.md#mctm013) reports a `BindTwoWay` whose default property is one that the user can't change, such as `ItemsSource`.

## Register a default property

`DefaultBindableProperties.Register` sets the default property of your own control. If you always name the property in your bindings, you don't need it. Call it when the app starts, in *MauiProgram.cs*, before the first binding. `StarRating` stands for your own control:

```csharp
DefaultBindableProperties.Register(StarRating.RatingProperty);
```

- Without this call, your control has the default property of the class that it derives from, such as `Content` for a `ContentView`.
- Classes that derive from your control need no call of their own.
- A second call for the same control replaces the first one. You can replace the default property of a .NET MAUI control too.
- When another type declares the property, such as a base class of the control, name the control. For example, `Register<SearchBar>(SearchBar.TextProperty)` makes `Text` the default property of a `SearchBar`. Without `<SearchBar>`, the call changes its base class `InputView` instead.

`BindCommand` has a list of its own. For the controls that it knows, see [Which controls](commands.md#which-controls). To add your control, see [Use BindCommand on your control](custom-controls.md#use-bindcommand-on-your-control).

## API

You can find the source code for `DefaultBindableProperties` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/DefaultBindableProperties.cs).

## See also

- [Bindings](bindings.md)
- [Commands](commands.md)
- [Your own and third-party controls](custom-controls.md)
