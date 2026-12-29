---
title: SelectAllTextBehavior - .NET MAUI Community Toolkit
author: vhugogarcia
description: "The SelectAllTextBehavior is a Behavior that will select all text in an Entry, Editor or SearchBar when it becomes focused."
ms.date: 12/25/2026
---

# SelectAllTextBehavior

The `SelectAllTextBehavior` is a [`Behavior`](/dotnet/maui/fundamentals/behaviors) that will select all text in an `Entry`, `Editor` or `SearchBar` when it becomes focused. On Android it works with and without Material 3 (`<UseMaterial3>true</UseMaterial3>`).

[!INCLUDE [important note on bindings within behaviors](../includes/behavior-bindings.md)]

## Syntax

The following examples show how to add the `SelectAllTextBehavior` to an `Entry`.

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the SelectAllTextBehavior

The `SelectAllTextBehavior` can be used as follows in XAML:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
             x:Class="CommunityToolkit.Maui.Sample.Pages.Behaviors.SelectAllTextBehaviorPage">

    <Entry>
        <Entry.Behaviors>
            <toolkit:SelectAllTextBehavior />
        </Entry.Behaviors>
    </Entry>

</ContentPage>
```

### C#

The `SelectAllTextBehavior` can be used as follows in C#:

```csharp
using CommunityToolkit.Maui.Behaviors;

class SelectAllTextBehaviorPage : ContentPage
{
    public SelectAllTextBehaviorPage()
    {
        var entry = new Entry();

        var selectAllTextBehavior = new SelectAllTextBehavior();

        entry.Behaviors.Add(selectAllTextBehavior);

        Content = entry;
    }
}
```

### C# Markup

Our [`CommunityToolkit.Maui.Markup`](../markup/markup.md) package provides a much more concise way to use this `Behavior` in C#.

```csharp
using CommunityToolkit.Maui.Behaviors;
using CommunityToolkit.Maui.Markup;

class SelectAllTextBehaviorPage : ContentPage
{
    public SelectAllTextBehaviorPage()
    {
        Content = new Entry()
            .Behaviors(new SelectAllTextBehavior());
    }
}
```

> [!NOTE]
> On MacCatalyst, the behavior “SelectAllText” only works by performing a right-click in the `editor` due to platform specific functionality.

### SearchBar

The `SelectAllTextBehavior` also works on a `SearchBar`:

```xaml
<SearchBar>
    <SearchBar.Behaviors>
        <toolkit:SelectAllTextBehavior />
    </SearchBar.Behaviors>
</SearchBar>
```

## Migrate a subclass from v17.0.0

> [!IMPORTANT]
> **Breaking change in CommunityToolkit.Maui v18.0.0:** on Android and Windows, `SelectAllTextBehavior` derives from `BasePlatformBehavior<InputView>`. This affects only classes that derive from `SelectAllTextBehavior`.

- **Android:** the platform view is now an `Android.Views.View` (v17.0.0: `EditText`). Override `OnAttachedTo(InputView, Android.Views.View)` and `OnDetachedFrom(InputView, Android.Views.View)` instead of the `EditText` overloads. To get the text field:

    ```csharp
    using Android.Widget;
    using Google.Android.Material.TextField;
    using Microsoft.Maui.Platform;

    var editText = platformView as EditText ?? (platformView as TextInputLayout)?.EditText ?? (platformView as Android.Views.ViewGroup)?.GetFirstChildOfType<EditText>();
    ```

- **Windows:** the platform view is now a `FrameworkElement` (v17.0.0: `TextBox`). Overrides take `(InputView, FrameworkElement)`. `platformView as TextBox` is the `TextBox` of an `Entry` or `Editor`. A `SearchBar`'s platform view is an `AutoSuggestBox`, and the `TextBox` in its template is the `OriginalSource` of its `GotFocus` event.

## Examples

You can find an example of this behavior in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Behaviors/SelectAllTextBehaviorPage.xaml).
