---
title: ContentView extensions - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: The ContentView extensions provide extension methods that set the Content of ContentView, ContentPage, Border, ScrollView and ContentPresenter.
ms.date: 12/22/2026
---

# ContentView extensions

The `ContentView` extensions provide the `Content` method for controls that hold a single view.

## Content

The `Content` method sets a control's content and returns the control, so you can keep chaining. It works on:

- `ContentView`, including `RefreshView`, `SwipeView` and `SwipeItemView`
- `ContentPage`
- `Border`
- `ScrollView`
- `ContentPresenter`

```csharp
new Border().Content(new Label().Text("Hello"));
```

Passing `null` clears the content.

Inside a class that derives from one of these controls, such as your own page, assign `Content`:

```csharp
class ProfilePage : ContentPage
{
    public ProfilePage()
    {
        Content = new VerticalStackLayout()
            .Children(new Label().Text("Profile"));
    }
}
```

Use `this.Content(...)` to set the content at the end of a chain on the page or view itself. A call without `this.` doesn't compile.

```csharp
class SettingsPage : ContentPage
{
    public SettingsPage()
    {
        this.SafeAreaEdges(SafeAreaRegions.Container)
            .Content(new Label().Text("Settings"));
    }
}
```

[`MCTM001`](../diagnostics.md#mctm001) checks the bindings inside `Content = ...`. Inside `this.Content(...)`, it doesn't check a binding that gets its `BindingContext` from that page or view.

CommunityToolkit.Maui's `Expander` hides `Content` with its own property, so use `new Expander().Set(Expander.ContentProperty, view)` instead of `Content`.

To go edge to edge or avoid the keyboard, see [`SafeAreaEdges`](layout-extensions.md#safeareaedges).

## API

You can find the source code for the `Content` extension methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).
