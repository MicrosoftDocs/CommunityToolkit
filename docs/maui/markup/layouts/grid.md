---
title: Grid in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Lay out views in rows and columns with a .NET MAUI Grid in C# Markup, name them with enums, span cells, set spacing, and set its colors, size and position.
ms.date: 12/25/2026
---

# Grid in C# Markup

The following page shows a login form in a [`Grid`](xref:Microsoft.Maui.Controls.Grid), with the names of its rows and columns in two enums:

```csharp
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

class LoginPage : ContentPage
{
    enum Row { Email, Code, SignIn }
    enum Column { Label, Input }

    public LoginPage(LoginViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new Grid()
            .RowDefinitions((Row.Email, Auto), (Row.Code, Auto), (Row.SignIn, Auto))
            .ColumnDefinitions((Column.Label, Auto), (Column.Input, Star))
            .RowSpacing(16)
            .ColumnSpacing(12)
            .Children(
                new Label().Text("Email").Row(Row.Email).Column(Column.Label).CenterVertical(),
                new Entry { Keyboard = Keyboard.Email }
                    .Row(Row.Email).Column(Column.Input)
                    .Bind(Entry.TextProperty, static (LoginViewModel vm) => vm.Email,
                        static (LoginViewModel vm, string? text) => vm.Email = text ?? ""),

                new Label().Text("Code").Row(Row.Code).Column(Column.Label).CenterVertical(),
                new Entry { Keyboard = Keyboard.Numeric }
                    .Row(Row.Code).Column(Column.Input)
                    .Bind(Entry.TextProperty, static (LoginViewModel vm) => vm.Code,
                        static (LoginViewModel vm, string? text) => vm.Code = text ?? ""),

                new Button()
                    .Text("Sign in")
                    .Row(Row.SignIn).Column(Column.Label, Column.Input)
                    .BindCommand(static (LoginViewModel vm) => vm.SignInCommand))
            .Padding(24)
            .CenterVertical();
    }
}

class LoginViewModel
{
    public string Email { get; set; } = "sam@contoso.com";
    public string Code { get; set; } = "483920";
    public ICommand SignInCommand { get; } = new Command(static () => { });
}
```

![A login form with the labels Email and Code beside their fields and a blue Sign in button below them](../../images/markup/grid-login.png)

Each method returns the view, so you can chain them. Properties without a method, such as `Shadow`, go in the braces after `new Grid`. [Properties](#properties) lists the grid's own properties.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Child views

`Children` adds views to a grid. Give each view its cell with `Row` and `Column`:

```csharp
new Grid()
    .Children(
        new Image().Source("photo.png").Row(0).Column(0),
        new Button().Text("Share").Row(0).Column(0).End().Bottom());
```

It skips `null`, so you can write a condition such as `isNew ? newLabel : null` in the call. To add the views of an array or a list, spread it into the call: `Children([.. views])`.

## Defining Rows + Columns

`RowDefinitions` and `ColumnDefinitions` set the rows and columns of a `Grid`. Give one size for each row or column. Each call replaces the rows or columns that the grid already has. To write `Auto`, `Star` and `Stars` without a class name, add this line at the top of your file:

```csharp
using static CommunityToolkit.Maui.Markup.GridRowsColumns;
```

| Size | The row or column |
| ---- | ----------------- |
| `Auto` | Is as large as its content needs |
| `Star` | Takes a share of the space that's left |
| `Stars(n)` | Takes `n` shares of it. With 2, it's twice as large as `Star`. |
| `60` | Has a fixed size of 60 |

In XAML, `Star` is `*`, and `Stars(2)` is `2*`.

### Example

The following `Grid` has two rows and three columns:

```csharp
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

new Grid()
    .RowDefinitions(Auto, Star)
    .ColumnDefinitions(60, Star, Stars(2))
    .Children(
        new Label().Text("Mon").Row(0).Column(0),
        new Label().Text("Morning").Row(0).Column(1),
        new Label().Text("Afternoon").Row(0).Column(2),
        new Label().Text("9").Row(1).Column(0),
        new Label().Text("Team meeting").Row(1).Column(1),
        new Label().Text("Design review").Row(1).Column(2));
```

Rows and columns start at 0. A `Grid` without definitions has one row and one column. Views in the same cell are drawn on top of each other, the last one in front.

To add a row later, add its size to `RowDefinitions` and its views to `Children`. Here, `grid` is a `Grid` that you keep in a variable:

```csharp
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

grid.RowDefinitions.Add(new RowDefinition(Auto));
grid.Children.Add(new Label().Text("Lunch").Row(2).Column(1));
```

Inside a class that derives from `Grid`, write `this.RowDefinitions(...)`. The same goes for `ColumnDefinitions` and the [spacing methods](#spacing). Without `this.`, the code doesn't compile.

### Repeat

`Repeat` gives the same size several times. The size comes first: `Repeat(40, 3)` is three rows or columns of 40. A keypad has four equal rows and three equal columns:

```csharp
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

new Grid()
    .RowDefinitions(Repeat(Star, 4))
    .ColumnDefinitions(Repeat(Star, 3));
```

To add other sizes before or after the repeated ones, spread the result with `..`. This grid has one `Auto` row for each item and then a `Star` row:

```csharp
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

string[] items = ["Tea", "Coffee"];

new Grid().RowDefinitions([.. Repeat(Auto, items.Length), Star]);
```

A negative count throws an `ArgumentOutOfRangeException`.

### XAML text

Both methods also take the text that XAML uses. This helps when you move a page from XAML:

```csharp
new Grid()
    .RowDefinitions("Auto,*,2*")
    .ColumnDefinitions("100,*");
```

- A comma separates two rows or columns. A number always has a decimal point, such as `2.5*`, in every culture.
- Don't build the text from numbers. `$"{width},*"` writes a decimal comma in some cultures. Pass the numbers instead: `.ColumnDefinitions(width, Star)`.
- Pass the text on its own. Next to other sizes, as in `.RowDefinitions("1,5*", Star)`, .NET MAUI reads the text as one size, and the first row becomes `15*`.
- A value that isn't `Auto`, a star value or a number throws a `FormatException`. A negative number throws an `ArgumentException`.

### A collection that you keep

`RowDefinitions` and `ColumnDefinitions` also take a `RowDefinitionCollection` or a `ColumnDefinitionCollection`. To change a row later, keep the row in a variable:

```csharp
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

RowDefinition detailsRow = new(0);

new Grid().RowDefinitions([new RowDefinition(Star), detailsRow]);

// Later, when the details open
detailsRow.Height = 200;
```

The grid keeps the collection itself, not a copy. Give each grid its own, because a row that you add to a shared collection appears in every grid that uses it.

### Rows.Define and Columns.Define

`Rows.Define` and `Columns.Define` create a collection without setting it on a grid. They take sizes or names:

```csharp
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

RowDefinitionCollection rows = Rows.Define(Auto, Star);
ColumnDefinitionCollection columns = Columns.Define(30, Star, Stars(2));
```

Don't pass XAML text to them. `Rows.Define("Auto,*")` throws a `FormatException`, and `Columns.Define("100,*")` creates a single `100*` column.

## Defining Rows + Columns Using Enums

With enums, you name the rows and columns instead of counting them. To add a row, add its name to the enum and its size to `RowDefinitions`. The other views keep their place.

### Example

```csharp
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

enum Row { Title, Price }

enum Column { Image, Text }

new Grid()
    .RowDefinitions((Row.Title, Auto), (Row.Price, Auto))
    .ColumnDefinitions((Column.Image, 80), (Column.Text, Star))
    .Children(
        new Image().Source("photo.png").Row(Row.Title, Row.Price).Column(Column.Image),
        new Label().Text("Mountain poster").Row(Row.Title).Column(Column.Text),
        new Label().Text("$12").Row(Row.Price).Column(Column.Text));
```

List the names in the order of the enum, with the values 0, 1, 2 and so on. Another order, or a gap, throws an `ArgumentException`.

The samples in the next sections use these enums:

```csharp
enum Row { Username, Password, Submit }

enum Column { Description, UserInput }
```

## Row

`Row` puts a view in a row. A second number is how many rows it covers:

```csharp
new Button().Text("Help").Row(0, 2).Column(0);
```

With enum names, `Row(first, last)` covers the rows from `first` to `last`:

```csharp
new Image()
    .Source("photo.png")
    .Row(Row.Username, Row.Password)
    .Column(Column.Description);
```

## Column

`Column` puts a view in a column. A second number is how many columns it covers:

```csharp
new Button().Text("Submit").Row(2).Column(0, 2);
```

With enum names, `Column(first, last)` covers the columns from `first` to `last`:

```csharp
new Button().Text("Submit")
    .Row(Row.Submit)
    .Column(Column.Description, Column.UserInput);
```

## RowSpan

`RowSpan` sets how many rows a view covers:

```csharp
new BoxView { Color = Colors.Teal }.Row(0).Column(0).RowSpan(3);
```

### All&lt;TEnum>

`All<TEnum>()` is the number of names in the enum, when its values are 0, 1, 2 and so on. A view covers every row with it:

```csharp
new BoxView { Color = Colors.Teal }
    .Row(Row.Username).Column(Column.Description)
    .RowSpan(All<Row>());
```

## ColumnSpan

`ColumnSpan` sets how many columns a view covers:

```csharp
new Button().Text("Submit").Row(2).Column(0).ColumnSpan(2);
```

### All&lt;TEnum>

With `All<TEnum>()`, a view covers every column:

```csharp
new Button().Text("Submit")
    .Row(Row.Submit).Column(Column.Description)
    .ColumnSpan(All<Column>());
```

## Last&lt;TEnum>

`Last<TEnum>()` is the number of the last row or column of an enum:

```csharp
new Button().Text("Help")
    .Row(Last<Row>()).Column(Last<Column>());
```

## Spacing

A `Grid` has no space between its rows and columns. `Spacing` sets the same space between the rows and between the columns. `Padding` is the space between the edge of the grid and its views:

```csharp
new Grid()
    .Spacing(12)
    .Padding(24);
```

For two different values, use `RowSpacing` and `ColumnSpacing`:

```csharp
new Grid()
    .RowSpacing(8)
    .ColumnSpacing(16);
```

## Bindings

`Bind` connects a property of the grid to a property of the view model. The grid changes when the view model raises `PropertyChanged`:

```csharp
new Grid()
    .Bind(Grid.IsVisibleProperty, static (AccountViewModel vm) => vm.IsSignedIn);
```

In this sample and the next ones, `AccountViewModel` stands for your own view model. It must be the grid's binding context: set it as the `BindingContext` of the page, as in the first sample. The views in the grid get the same binding context.

For more, see [Bindings](../bindings.md).

## Commands

A `Grid` has no command, and `BindCommand` throws an `ArgumentException` on it. To run a command when the grid is tapped, use `BindTapGesture`:

```csharp
new Grid()
    .BindTapGesture(static (AccountViewModel vm) => vm.OpenCommand);
```

For more, see [Commands](../commands.md) and [Gestures](../gestures.md).

## Colors

`BackgroundColor` sets one color. `Background` takes a brush, for example a gradient:

```csharp
new Grid()
    .Children(
        new Label().Text("Summer sale", Colors.White).Row(0).Column(0).Center())
    .Padding(24)
    .Background(new LinearGradientBrush(
        [new GradientStop(Colors.Purple, 0), new GradientStop(Colors.DarkBlue, 1)],
        new Point(0, 0),
        new Point(1, 0)));
```

For a border or rounded corners around the grid, put it in a [`Border`](../controls/border.md).

For more, see [Colors, visibility and transforms](../appearance.md).

## Size and margin

A `Grid` that's the content of a page fills it. To give it a smaller size or space around it:

```csharp
new Grid()
    .Height(160)
    .Margin(16, 8)
    .Padding(12);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin-padding.md)]

## Position

A grid fills the space that its layout gives it, unless you position it:

```csharp
new Grid()
    .CenterVertical()
    .FillHorizontal();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

A `Grid` can be a view of another `Grid`. Choose its cell with `Row` and `Column`:

```csharp
new Grid()
    .Row(1)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`BackgroundColor` and `TextColor` take a `light` and a `dark` value. When you set the background, also set the color of the text on it:

```csharp
new Grid()
    .Children(
        new Label()
            .Text("Balance: $250")
            .Row(0).Column(0)
            .TextColor(light: Colors.Black, dark: Colors.White))
    .Padding(16)
    .BackgroundColor(light: Colors.WhiteSmoke, dark: Colors.Black);
```

For a property without such a method, use `AppThemeBinding`. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<Grid>` holds property values that several grids share:

```csharp
static class GridStyles
{
    public static Style<Grid> Form { get; } = new(
        (Grid.RowSpacingProperty, 16.0),
        (Grid.ColumnSpacingProperty, 12.0),
        (Grid.PaddingProperty, new Thickness(24)));
}
```

```csharp
new Grid()
    .Style(GridStyles.Form);
```

For more, see [Styles](../styles.md).

## Disable or hide

`IsEnabled(false)` disables the grid and the views in it. `IsVisible(false)` hides them:

```csharp
new Grid()
    .IsEnabled(false);
```

To let taps and clicks go through the grid to the views behind it, use `InputTransparent(true)`. The views in the grid then ignore input too, unless you call `CascadeInputTransparent(false)`.

## Accessibility and UI tests

Screen readers go through the views of a grid by their rows and columns, so place them in reading order. Don't set a `SemanticDescription` on a grid: on iOS, screen readers then can't reach the views in it. `AutomationId` is the name that UI tests use to find the grid:

```csharp
new Grid()
    .AutomationId("LoginForm");
```

For more, see [Accessibility](../accessibility.md).

## Properties

`Grid` and its base type `Layout` declare these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsEnabled`, are in the sections above.

| `Grid` property | Type | In C# Markup |
| --------------- | ---- | ------------ |
| `CascadeInputTransparent` | `bool` | `CascadeInputTransparent(false)` |
| `ColumnDefinitions` | `ColumnDefinitionCollection` | `ColumnDefinitions(Star, Auto)` |
| `ColumnSpacing` | `double` | `ColumnSpacing(12)`, `Spacing(12)` |
| `IsClippedToBounds` | `bool` | `IsClippedToBounds(true)` |
| `Padding` | `Thickness` | `Padding(24)`, `Paddings(left: 24)` |
| `RowDefinitions` | `RowDefinitionCollection` | `RowDefinitions(Auto, Star)` |
| `RowSpacing` | `double` | `RowSpacing(16)`, `Spacing(16)` |
| `SafeAreaEdges` | `SafeAreaEdges` | `SafeAreaEdges(SafeAreaEdges.All)` |

The views in a grid have these attached properties:

| Attached property | In C# Markup |
| ----------------- | ------------ |
| `Grid.Row`, `Grid.RowSpan` | `Row(1)`, `Row(1, 2)`, `RowSpan(2)` |
| `Grid.Column`, `Grid.ColumnSpan` | `Column(1)`, `Column(0, 2)`, `ColumnSpan(2)` |

A `Grid` can also create its views from a list. See [BindableLayout](bindablelayout.md).

## Examples

You can find a `Grid` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/SubmitStoryPage.cs).

## API

You can find the source code for [`GridExtensions`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/GridExtensions.cs) and [`GridRowsColumns`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/GridRowsColumns.cs) on the .NET MAUI Community Toolkit GitHub repository.

## See also

- [Grid in .NET MAUI](/dotnet/maui/user-interface/layouts/grid)
- [BindableLayout in C# Markup](bindablelayout.md)
