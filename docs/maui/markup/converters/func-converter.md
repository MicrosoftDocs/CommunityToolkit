---
title: FuncConverter in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Write a .NET MAUI value converter as a lambda with FuncConverter in C# Markup, share it between bindings, and use the ready-made NotConverter and ToStringConverter.
ms.date: 12/25/2026
---

# FuncConverter in C# Markup

`FuncConverter` is a value converter that you write as a lambda, not as a class. The lambda gets a value with the right type, so you need no casts. In the following page, two labels share one converter that turns a `TimeSpan` into text:

```csharp
using CommunityToolkit.Maui.Markup;

class MoviePage : ContentPage
{
    public MoviePage(MovieViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout
        {
            Spacing = 8,
            Children =
            {
                new Label()
                    .Font(size: 28, bold: true)
                    .Bind(Label.TextProperty, static (MovieViewModel vm) => vm.Title),

                new Label()
                    .Bind(
                        Label.TextProperty,
                        BindingBase.Create(
                            static (MovieViewModel vm) => vm.Length,
                            converter: Converters.Duration,
                            stringFormat: "Length: {0}")),

                new Label()
                    .Bind(
                        Label.TextProperty,
                        BindingBase.Create(
                            static (MovieViewModel vm) => vm.TimeLeft,
                            converter: Converters.Duration,
                            stringFormat: "Time left: {0}"))
            }
        }.Padding(24);
    }
}

static class Converters
{
    public static FuncConverter<TimeSpan, string> Duration { get; } = new(
        static duration => $"{(int)duration.TotalHours} h {duration.Minutes} min");
}

class MovieViewModel
{
    public string Title => "The Long Way Home";
    public TimeSpan Length => TimeSpan.FromMinutes(128);
    public TimeSpan TimeLeft => TimeSpan.FromMinutes(45);
}
```

![The title The Long Way Home in large bold text, with Length: 2 h 8 min and Time left: 0 h 45 min below it](../../images/markup/func-converter-movie.png)

`BindingBase.Create` is the method of .NET MAUI that creates a [compiled binding](../bindings.md#compiled-bindings). Pass the converter to it, not to `Bind`: `Bind` with a lambda and only a `converter` doesn't compile.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## When to use it

When only one binding needs the conversion, pass the lambda to `Bind` as `convert`. `Bind` makes the converter for you:

```csharp
new Label()
    .Bind(
        Label.TextProperty,
        static (MovieViewModel vm) => vm.TimeLeft,
        convert: static (TimeSpan timeLeft) => $"{timeLeft.TotalMinutes} minutes left");
```

For more, see [Inline conversion](../bindings.md#inline-conversion).

Create a `FuncConverter` when several bindings share the conversion, or for a place that needs an object that implements [`IValueConverter`](xref:Microsoft.Maui.Controls.IValueConverter), such as [`BindingBase.Create`](../bindings.md#compiled-bindings) or the binding of a trigger. This trigger shows a text when the cart is empty:

```csharp
new Label
{
    Triggers =
    {
        new DataTrigger(typeof(Label))
        {
            Binding = BindingBase.Create(
                static (CartViewModel vm) => vm.ItemCount,
                converter: new FuncConverter<int, bool>(static itemCount => itemCount == 0)),
            Value = true,
            Setters = { new Setter { Property = Label.TextProperty, Value = "Your cart is empty" } }
        }
    }
};
```

A `FuncConverter` converts one value. To make one value from several, use a [`FuncMultiConverter`](func-multi-converter.md).

## FuncConverter&lt;TSource, TDest>

`TSource` is the type of the property in your view model, and `TDest` is the type of the property of the control.

The first lambda, `convert`, makes the value for the control. For a control that the user changes, add the second lambda, `convertBack`. It makes the value for the view model:

```csharp
new Slider { Maximum = 120 }
    .Bind(
        Slider.ValueProperty,
        BindingBase.Create(
            static (TimerViewModel vm) => vm.Duration,
            BindingMode.TwoWay,
            new FuncConverter<TimeSpan, double>(
                convert: static duration => duration.TotalMinutes,
                convertBack: static minutes => TimeSpan.FromMinutes(minutes))));
```

Both lambdas are optional, but give the ones that the binding needs. `BindingBase.Create` binds the value of an input control, such as `Slider.Value` or `Entry.Text`, in both directions, also without `BindingMode.TwoWay`. Without `convertBack`, such a binding sets the property of your view model to 0, `false` or `null` as soon as the page opens. To only show the value, pass `BindingMode.OneWay`.

## FuncConverter&lt;TSource, TDest, TParam>

`TParam` is the type of the `converterParameter` of the binding. Both lambdas get the parameter as their second value. Here, the parameter is the number of decimals:

```csharp
new Label()
    .Bind(
        Label.TextProperty,
        BindingBase.Create(
            static (WeatherViewModel vm) => vm.Temperature,
            converter: new FuncConverter<double, string, int>(
                static (temperature, decimals) => $"{Math.Round(temperature, decimals)} °C"),
            converterParameter: 1));
```

The names of the lambdas are `convertWithParam` and `convertBackWithParam`.

To also get the culture of the binding, write lambdas with three values. Their names are `convertWithParamAndCulture` and `convertBackWithParamAndCulture`. .NET MAUI passes the current UI culture, the language of the app:

```csharp
new FuncConverter<DateTime, string, string>(
    static (date, format, culture) => date.ToString(format, culture));
```

## FuncConverter&lt;TSource>

`FuncConverter<TSource>` leaves the type of the target open: `convert` returns an `object`, and `convertBack` gets an `object`. Use it when the type of the result isn't always the same. Otherwise use `FuncConverter<TSource, TDest>`, which checks both types.

```csharp
new FuncConverter<TimeSpan>(
    convert: static duration => duration.TotalSeconds,
    convertBack: static seconds =>
        seconds is double value ? TimeSpan.FromSeconds(value) : TimeSpan.Zero);
```

`FuncConverter` without type parameters gets and returns an `object` in both directions.

## Types and null

- **Type:** `TSource` must be the exact type of the property. A `FuncConverter<double, string>` doesn't accept an `int`. The binding then shows no text and throws no exception.
- **null:** The lambda also runs when the value is `null`. A `string` arrives as `null`. A number, a date or a `bool` arrives as `default`, such as 0 or `false`. To tell them apart, use a nullable type: `FuncConverter<int?, string>`.

## NotConverter

`NotConverter` changes `true` to `false` and `false` to `true`, in both directions. `NotConverter.Instance` is one object that all your bindings can share. This switch is on when notifications aren't muted:

```csharp
new Switch()
    .Bind(
        Switch.IsToggledProperty,
        BindingBase.Create(
            static (NotificationViewModel vm) => vm.IsMuted,
            BindingMode.TwoWay,
            NotConverter.Instance));
```

## ToStringConverter

`ToStringConverter` changes any value to text with a format string:

```csharp
new Label()
    .Bind(
        Label.TextProperty,
        BindingBase.Create(
            static (OrderViewModel vm) => vm.OrderNumber,
            converter: new ToStringConverter("INV-{0:D6}")));
```

It always formats numbers and dates in the same way, in every language (the invariant culture). That's right for codes and file names. For text that the user reads, use the `stringFormat` parameter of `Bind`, which follows the region settings of the device:

```csharp
new Label()
    .Bind(
        Label.TextProperty,
        static (OrderViewModel vm) => vm.Total,
        stringFormat: "Total: {0:N2}");
```

For a German user, `stringFormat` shows 1.234,50 and `ToStringConverter` shows 1,234.50. `ToStringConverter` can't convert text back to a value.

## API

You can find the source code for the `FuncConverter` feature over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/FuncConverter.cs).

## See also

- [Bindings in C# Markup](../bindings.md)
- [FuncMultiConverter in C# Markup](func-multi-converter.md)
- [Converters of the .NET MAUI Community Toolkit](../../converters/index.md)
- [Binding value converters in .NET MAUI](/dotnet/maui/fundamentals/data-binding/converters)
