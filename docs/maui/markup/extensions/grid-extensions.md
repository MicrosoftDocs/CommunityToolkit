---
title: Grid extensions - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: The Grid extensions set a Grid's rows, columns and spacing, and place views in its cells.
ms.date: 12/23/2026
---

# Grid extensions

The `Grid` extensions set a `Grid`'s rows, columns and spacing, and place views in its cells.

```csharp
using CommunityToolkit.Maui.Markup;
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

// ...

new Grid()
    .RowDefinitions(Auto, Star)
    .ColumnDefinitions(80, Star)
    .Spacing(12)
    .Children(
        new Label().Text("Notes").Row(0).Column(0),
        new Entry().Row(0).Column(1),
        new Editor().Row(1).Column(0, 2));
```

`Auto`, `Star` and `Stars` need `using static CommunityToolkit.Maui.Markup.GridRowsColumns;`. To add views, use [`Children`](layout-extensions.md#children).

## Rows and columns

`RowDefinitions` takes one height for each row. `ColumnDefinitions` takes one width for each column. Each call replaces the rows or columns that the `Grid` already has.

```csharp
new Grid()
    .RowDefinitions(Auto, Stars(2), Star)
    .ColumnDefinitions(30, Star);
```

| `GridLength` | XAML | C# Markup |
| --- | --- | --- |
| `GridLength.Auto` | `Auto` | `Auto` |
| `GridLength.Star` | `*` | `Star` |
| `new GridLength(2, GridUnitType.Star)` | `2*` | `Stars(2)` |
| `new GridLength(20)` | `20` | `20` |

Inside a class that derives from `Grid`, write `this.RowDefinitions(...)`. The same goes for `ColumnDefinitions` and the [spacing methods](#spacing). A call without `this.` doesn't compile.

### Named rows and columns

Name your rows and columns with an `enum`, and use the names to place views. A name says more than a number, and you can add a row without renumbering your views.

```csharp
using CommunityToolkit.Maui.Markup;
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

class LoginPage : ContentPage
{
    public LoginPage()
    {
        Content = new Grid()
            .RowDefinitions(
                (Row.Username, Auto),
                (Row.Password, Auto),
                (Row.Submit, Star))
            .ColumnDefinitions(
                (Column.Description, Star),
                (Column.UserInput, Star))
            .Children(
                new Label()
                    .Text("Username")
                    .Row(Row.Username).Column(Column.Description),

                new Entry()
                    .Placeholder("Username")
                    .Row(Row.Username).Column(Column.UserInput),

                new Label()
                    .Text("Password")
                    .Row(Row.Password).Column(Column.Description),

                new Entry { IsPassword = true }
                    .Placeholder("Password")
                    .Row(Row.Password).Column(Column.UserInput),

                new Button()
                    .Text("Submit")
                    .Row(Row.Submit).Column(Column.Description).ColumnSpan(All<Column>()));
    }

    enum Row { Username, Password, Submit }

    enum Column { Description, UserInput }
}
```

The names must have the values 0, 1, 2 and so on, in the order you pass them. Otherwise the call throws an `ArgumentException`.

### XAML text

Both methods also take the text that XAML uses, which helps when you move a page from XAML:

```csharp
new Grid()
    .RowDefinitions("Auto,*,2*")
    .ColumnDefinitions("100,*");
```

- A comma separates two rows or columns. A number always has a decimal point, such as `"2.5*"`, in every culture.
- Don't build the text from numbers. `$"{width},*"` writes a decimal comma in some cultures. Pass the numbers instead: `.ColumnDefinitions(width, Star)`.
- Pass the text on its own. Next to other lengths, as in `.RowDefinitions("1,5*", Star)`, .NET MAUI converts it, and the first row becomes `15*`.
- A value that isn't `Auto`, a star value or a number throws a `FormatException`. A negative number throws an `ArgumentException`. An empty text sets no rows or columns, and `null` throws an `ArgumentNullException`.

### `Rows.Define` and `Columns.Define`

`Rows.Define` and `Columns.Define` create the collection without setting it, for example for an object initializer. They take lengths or names:

```csharp
new Grid
{
    RowDefinitions = Rows.Define(Auto, Star),
    ColumnDefinitions = Columns.Define(30, Star, Stars(2))
};
```

Don't pass XAML text to them. `Rows.Define("Auto,*")` throws a `FormatException`, and `Columns.Define("100,*")` creates a single column.

### A collection that you have

`RowDefinitions` and `ColumnDefinitions` also take a `RowDefinitionCollection` or `ColumnDefinitionCollection`. This helps when a row changes later:

```csharp
var detailsRow = new RowDefinition(0);

new Grid()
    .RowDefinitions([new RowDefinition(Star), detailsRow]);

// Later, when the details open
detailsRow.Height = 200;
```

The `Grid` keeps the collection itself, not a copy. Give each `Grid` its own, because a row that you add to a shared collection appears in every `Grid` that uses it.

## Spacing

`Spacing` sets the space between rows and the space between columns to the same value:

```csharp
new Grid().Spacing(12);
```

For two different values, use `RowSpacing` and `ColumnSpacing`:

```csharp
new Grid()
    .RowSpacing(8)
    .ColumnSpacing(16);
```

## Repeat

`Repeat` gives the same length several times. The length comes first: `Repeat(40, 3)` is three rows or columns of 40.

A keypad with four equal rows and three equal columns:

```csharp
new Grid()
    .RowDefinitions(Repeat(Star, 4))
    .ColumnDefinitions(Repeat(Star, 3));
```

It helps most when the count comes from your data. This creates one column for each size:

```csharp
string[] sizes = ["S", "M", "L"];

new Grid()
    .ColumnDefinitions(Repeat(Star, sizes.Length))
    .Children(
    [
        .. sizes.Select(static (size, column) => new Button().Text(size).Row(0).Column(column))
    ]);
```

Next to other lengths, spread the result with `..`. This creates one `Auto` row for each item, then a `Star` row:

```csharp
string[] items = ["Tea", "Coffee"];

new Grid().RowDefinitions([.. Repeat(Auto, items.Length), Star]);
```

When each row holds something different, as in a form, use [named rows](#named-rows-and-columns).

## Row

`Row` sets the row of a view. With numbers, a second argument sets how many rows the view spans: `.Row(0, 2)`. With names, it is the last row that the view covers: `.Row(Row.Header, Row.Body)`.

```csharp
new Grid()
    .RowDefinitions(Star, Star)
    .ColumnDefinitions(Star, Star)
    .Children(
        new Button()
            .Text("This Button starts in Row 0 and spans 2 Rows")
            .Row(0, 2).Column(0),

        new Label()
            .Text("This Label is in Row 1")
            .Row(1).Column(1));
```

## Column

`Column` sets the column of a view. With numbers, a second argument sets how many columns the view spans: `.Column(0, 2)`. With names, it is the last column that the view covers: `.Column(Column.Label, Column.Input)`.

```csharp
new Grid()
    .RowDefinitions(Star, Star)
    .ColumnDefinitions(Star, Star)
    .Children(
        new Button()
            .Text("This Button starts in Column 0 and spans 2 Columns")
            .Row(0).Column(0, 2),

        new Label()
            .Text("This Label is in Column 1")
            .Row(1).Column(1));
```

## RowSpan

`RowSpan` sets how many rows a view spans. This `Button` spans 3 rows:

```csharp
new Button()
    .Text("This Button spans 3 Rows")
    .Row(0).Column(0).RowSpan(3);
```

## ColumnSpan

`ColumnSpan` sets how many columns a view spans. This `Button` spans 3 columns:

```csharp
new Button()
    .Text("This Button spans 3 Columns")
    .Row(0).Column(0).ColumnSpan(3);
```

## All&lt;TEnum>

`All<TEnum>()` returns the value of the last name in your `enum`, plus one. For names with the values 0, 1, 2 and so on, that is the number of rows or columns. Use it with `RowSpan` and `ColumnSpan`:

```csharp
new Grid()
    .RowDefinitions((Row.Header, Auto), (Row.Body, Star))
    .ColumnDefinitions((Column.Label, Auto), (Column.Input, Star))
    .Children(
        new Label()
            .Text("This Label spans every Column")
            .Row(Row.Header).Column(Column.Label).ColumnSpan(All<Column>()));

// ...

enum Row { Header, Body }

enum Column { Label, Input }
```

This `Button` spans every row:

```csharp
new Button()
    .Text("This Button spans every Row")
    .Row(Row.Header).Column(Column.Label).RowSpan(All<Row>());

// ...

enum Row { Header, Body }

enum Column { Label, Input }
```

## Last&lt;TEnum>

`Last<TEnum>()` returns the value of the last name in your `enum`. Use it with `Row` and `Column`:

```csharp
new Button()
    .Text("This Button is in the last Row and the last Column")
    .Row(Last<Row>()).Column(Last<Column>());

// ...

enum Row { Header, Body }

enum Column { Label, Input }
```
