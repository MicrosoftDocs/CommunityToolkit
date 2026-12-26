---
title: ImpliedOrderGridBehavior - .NET MAUI Community Toolkit
author: bijington
description: The ImpliedOrderGridBehavior gives each child of a Grid its row and column from the order in which the children are added.
ms.date: 12/25/2026
---

# ImpliedOrderGridBehavior

The `ImpliedOrderGridBehavior` is a `Behavior` that gives each child of a `Grid` its row and column from the order in which the children are added. You define the rows and columns, and the behavior fills them from left to right and from top to bottom.

- Set the rows and columns of the `Grid` and add the behavior before you add the children. The behavior reads the rows and columns when the first child is added, and it doesn't place children that the `Grid` already has.
- The cell of a child that you remove stays taken, so use the behavior for a `Grid` whose children don't change.
- A row or column that you set on a child yourself is kept.
- `RowSpan` and `ColumnSpan` of a child are taken into account.

[!INCLUDE [important note on bindings within behaviors](../includes/behavior-bindings.md)]

## Syntax

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the ImpliedOrderGridBehavior

The `ImpliedOrderGridBehavior` can be used as follows in XAML:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
             x:Class="MyLittleApp.MainPage">

    <Grid Padding="20"
          RowSpacing="10"
          RowDefinitions="Auto,Auto"
          ColumnDefinitions="*,*">
        <Grid.Behaviors>
            <toolkit:ImpliedOrderGridBehavior />
        </Grid.Behaviors>

        <Label Text="Row 0, column 0" />
        <Label Text="Row 0, column 1" />
        <Label Text="Row 1, column 0" />
        <Label Text="Row 1, column 1" />
    </Grid>

</ContentPage>
```

![Four labels in two rows and two columns: the first two labels are in row 0, the next two in row 1.](../images/behaviors/implied-order-grid-behavior-cells.png)

### C#

The `ImpliedOrderGridBehavior` can be used as follows in C#:

```csharp
using CommunityToolkit.Maui.Behaviors;

class ImpliedOrderGridBehaviorPage : ContentPage
{
    public ImpliedOrderGridBehaviorPage()
    {
        var grid = new Grid
        {
            Padding = 20,
            RowSpacing = 10,
            RowDefinitions = { new RowDefinition(GridLength.Auto), new RowDefinition(GridLength.Auto) },
            ColumnDefinitions = { new ColumnDefinition(), new ColumnDefinition() }
        };

        grid.Behaviors.Add(new ImpliedOrderGridBehavior());

        grid.Children.Add(new Label { Text = "Row 0, column 0" });
        grid.Children.Add(new Label { Text = "Row 0, column 1" });
        grid.Children.Add(new Label { Text = "Row 1, column 0" });
        grid.Children.Add(new Label { Text = "Row 1, column 1" });

        Content = grid;
    }
}
```

## Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| ThrowOnLayoutWarning | `bool` | Set to `true` to throw an exception when the children don't fit: no free cell is left, a child or its span goes past the last row or column, or two children use the same cell. The default is `false`: the behavior then writes a warning to the trace output. |

## API

You can find the source code for `ImpliedOrderGridBehavior` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Behaviors/ImpliedOrderGridBehavior.shared.cs).
