---
title: FuncMultiConverter in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Make one value from several view model properties with FuncMultiConverter in C# Markup, for two, three, four or more bindings, with a parameter, and in both directions.
ms.date: 12/25/2026
---

# FuncMultiConverter in C# Markup

`FuncMultiConverter` makes one value from several bindings. You write it as a lambda, not as a class. In the following page, two labels share one converter, which gets two numbers and returns a text:

```csharp
using CommunityToolkit.Maui.Markup;

class BackupPage : ContentPage
{
    static readonly FuncMultiConverter<int, int, string> progressConverter = new(
        static ((int Done, int Total) files) => $"{files.Done} of {files.Total} saved");

    public BackupPage(BackupViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout
        {
            Spacing = 8,
            Children =
            {
                new Label().Text("Photos").Font(size: 20, bold: true),

                new Label()
                    .Bind(
                        Label.TextProperty,
                        [
                            BindingBase.Create(static (BackupViewModel vm) => vm.SavedPhotos),
                            BindingBase.Create(static (BackupViewModel vm) => vm.AllPhotos)
                        ],
                        progressConverter),

                new Label().Text("Videos").Font(size: 20, bold: true),

                new Label()
                    .Bind(
                        Label.TextProperty,
                        [
                            BindingBase.Create(static (BackupViewModel vm) => vm.SavedVideos),
                            BindingBase.Create(static (BackupViewModel vm) => vm.AllVideos)
                        ],
                        progressConverter)
            }
        }.Padding(24);
    }
}

class BackupViewModel
{
    public int SavedPhotos => 184;
    public int AllPhotos => 250;
    public int SavedVideos => 3;
    public int AllVideos => 12;
}
```

![The heading Photos with 184 of 250 saved below it, and the heading Videos with 3 of 12 saved below it](../../images/markup/func-multi-converter-backup.png)

The label changes when one of the bound properties changes. The lambda gets the values in the order of the bindings.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## When to use it

When only one control needs the conversion, pass two, three or four bindings and the lambda to `Bind`. `Bind` makes the converter for you:

```csharp
new Button()
    .Text("Sign in")
    .Bind(
        Button.IsEnabledProperty,
        BindingBase.Create(static (SignInViewModel vm) => vm.Email),
        BindingBase.Create(static (SignInViewModel vm) => vm.Password),
        convert: static ((string? Email, string? Password) form) =>
            !string.IsNullOrEmpty(form.Email) && !string.IsNullOrEmpty(form.Password));
```

For more, see [Multiple bindings](../bindings.md#multiple-bindings).

Create a `FuncMultiConverter` in these cases:

- Several controls share the conversion, as in the first sample.
- You need [more than four values](#any-number-of-values).
- Something else needs an object that implements [`IMultiValueConverter`](xref:Microsoft.Maui.Controls.IMultiValueConverter), such as the `Converter` of a `MultiBinding`.

To convert the value of a single binding, use a [`FuncConverter`](func-converter.md).

## FuncMultiConverter&lt;TSource1, TSource2, TDest>

`TSource1` and `TSource2` are the types of the properties in your view model. `TDest` is the type of the property of the control.

The first lambda, `convert`, gets the two values as a tuple and returns the value for the control. For a control that the user changes, add the second lambda, `convertBack`. It gets the value of the control and returns one value for each binding. In this sample, one entry edits a first and a last name:

```csharp
new Entry()
    .Bind(
        Entry.TextProperty,
        [
            BindingBase.Create(static (ContactViewModel vm) => vm.FirstName),
            BindingBase.Create(static (ContactViewModel vm) => vm.LastName)
        ],
        new FuncMultiConverter<string, string, string>(
            convert: static ((string? First, string? Last) name) => $"{name.First} {name.Last}",
            convertBack: static fullName =>
            {
                string[] names = (fullName ?? "").Split(' ', 2);
                return (names[0], names.Length > 1 ? names[1] : "");
            }));
```

Both lambdas are optional, but give the ones that the binding needs. Without `convertBack`, the user's change doesn't reach the view model.

### Three or four values

Add a type for each value. The last type is always the type of the result:

```csharp
new Label()
    .Bind(
        Label.TextProperty,
        [
            BindingBase.Create(static (ContactViewModel vm) => vm.Street),
            BindingBase.Create(static (ContactViewModel vm) => vm.PostalCode),
            BindingBase.Create(static (ContactViewModel vm) => vm.City)
        ],
        new FuncMultiConverter<string, string, string, string>(
            static ((string? Street, string? PostalCode, string? City) address) =>
                $"{address.Street}, {address.PostalCode} {address.City}"));
```

<a id="funcmulticonvertertsource1-tsource2-tdest-tparam"></a>

## FuncMultiConverterWithParam&lt;TSource1, TSource2, TDest, TParam>

To pass a value that never changes to the converter, use `FuncMultiConverterWithParam` and `converterParameter`. The last type is the type of the parameter. The lambda gets it as its second value. It also exists for three and four values.

```csharp
new Label()
    .Bind(
        Label.TextProperty,
        [
            BindingBase.Create(static (ContactViewModel vm) => vm.LastName),
            BindingBase.Create(static (ContactViewModel vm) => vm.FirstName)
        ],
        new FuncMultiConverterWithParam<string, string, string, string>(
            static ((string? Last, string? First) name, string? separator) =>
                $"{name.Last}{separator}{name.First}"),
        converterParameter: ", ");
```

`convertBack` gets the parameter as its second value too.

## Any number of values

`FuncMultiConverter<TDest, TParam>` accepts any number of bindings. The lambda gets the values as an array of `object`. Without a parameter, use `object` for `TParam`. This button is enabled when the user has completed every step:

```csharp
new Button()
    .Text("Create account")
    .Bind(
        Button.IsEnabledProperty,
        [
            BindingBase.Create(static (SignUpViewModel vm) => vm.HasName),
            BindingBase.Create(static (SignUpViewModel vm) => vm.HasEmail),
            BindingBase.Create(static (SignUpViewModel vm) => vm.HasPassword),
            BindingBase.Create(static (SignUpViewModel vm) => vm.IsAdult),
            BindingBase.Create(static (SignUpViewModel vm) => vm.HasAcceptedTerms)
        ],
        new FuncMultiConverter<bool, object>(
            static (object?[] values) => values.All(static value => value is true)));
```

## Types and missing values

- **Type:** Each type must be the exact type of its property. An `int` for a `double` throws an `InvalidCastException`.
- **Number of bindings:** Pass as many bindings as the converter has source types. When one is missing, the converter throws an `IndexOutOfRangeException`.
- **Missing values:** The lambda also runs before the page has its binding context, and when a value is `null`. A `string` then arrives as `null`, and a number or a `bool` as 0 or `false`. To get another value, add `targetNullValue` or `fallbackValue` to the `BindingBase.Create` of that binding. `targetNullValue` replaces `null`, and `fallbackValue` is used when the binding context or a nested object is missing.

## API

You can find the source code for the `FuncMultiConverter` feature over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/FuncMultiConverter.cs).

## See also

- [Bindings in C# Markup](../bindings.md)
- [FuncConverter in C# Markup](func-converter.md)
- [Multi-bindings in .NET MAUI](/dotnet/maui/fundamentals/data-binding/multibinding)
