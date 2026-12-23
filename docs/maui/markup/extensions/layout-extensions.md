---
title: Layout extensions - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: The Layout extensions provide a series of extension methods that support adding children to and configuring layouts.
ms.date: 12/22/2026
---

# Layout extensions

The `Layout` extensions provide a series of extension methods that support adding children to and configuring layouts.

The extensions offer the following methods:

## Children

The `Children` method adds views to a layout, in order, and returns the layout so you can keep chaining. It works on any `Layout`, including `Grid`, `FlexLayout`, `AbsoluteLayout`, `StackLayout`, `VerticalStackLayout` and `HorizontalStackLayout`.

`Children` skips `null`, so you can leave a view out inline:

```csharp
new VerticalStackLayout().Children(
    new Label().Text("Product"),
    isAdmin ? new Button().Text("Edit") : null);
```

`Children` adds to the existing children. It doesn't replace them.

To convert the `Children = { ... }` initializers in your code, use the [`MCTM007`](../diagnostics.md#mctm007) code fix.

To add a view for each item in a list, spread the list into the call:

```csharp
new VerticalStackLayout()
    .Children([.. items.Select(CreateRow)]);
```

The views don't update when the list changes. For that, use [`BindableLayout`](bindable-layout-extensions.md) or `CollectionView`.

Inside a class that derives from a layout, write `this.Children(...)`. A call without `this.` doesn't compile.

```csharp
class HeaderLayout : VerticalStackLayout
{
    public HeaderLayout() => Build();

    void Build()
    {
        Children.Clear();
        this.Children(new Label().Text("Header"));
    }
}
```

`Children.Clear()` matters when `Build()` runs again on [Hot Reload](../dotnet-hot-reload.md): without it, the views are added a second time. In a page, assign a new layout as `Content` instead.

## IsClippedToBounds

The `IsClippedToBounds` method sets whether a layout clips its children to its own bounds. Pass `true` or `false`.

```csharp
new Grid().IsClippedToBounds(true);
```

## CascadeInputTransparent

The `CascadeInputTransparent` method sets whether an input-transparent layout makes its children input transparent too. It has no effect while `InputTransparent` is `false`. Pass `true` or `false`. The .NET MAUI default is `true`.

The following example lets input pass through the layout itself, while the `Button` still responds to taps:

```csharp
new Grid()
    .InputTransparent(true)
    .CascadeInputTransparent(false)
    .Children(new Button().Text("Tap me"));
```

`ScrollView` has its own [`CascadeInputTransparent`](scroll-view-extensions.md#cascadeinputtransparent) method.

## SafeAreaEdges

The `SafeAreaEdges` method sets how content avoids areas such as the notch, the system bars and the on-screen keyboard. It works on layouts, `ContentPage`, `ContentView` (including `RefreshView`, `SwipeView` and `SwipeItemView`), `Border` and `ScrollView`. Inside your own page or view, write `this.SafeAreaEdges(...)`.

A custom view can also implement `ISafeAreaElement` without deriving from one of these classes. Give it a public `SafeAreaEdges` property with a setter, backed by a public `SafeAreaEdgesProperty` field, and [opt it in](../generate-markup-extensions.md#names-that-c-markup-already-has). Without the attribute, `SafeAreaEdges` throws a `NotSupportedException`.

| Arguments | Edges covered |
| --- | --- |
| `SafeAreaEdges(SafeAreaEdges safeAreaEdges)` | The edges in the value you pass |
| `SafeAreaEdges(SafeAreaRegions uniformValue)` | All four edges |
| `SafeAreaEdges(SafeAreaRegions horizontal, SafeAreaRegions vertical)` | `horizontal`: left and right. `vertical`: top and bottom |
| `SafeAreaEdges(SafeAreaRegions left, SafeAreaRegions top, SafeAreaRegions right, SafeAreaRegions bottom)` | Each edge, in that order |

For what each region value does, see the [Microsoft documentation](/dotnet/maui/user-interface/safe-area#safeareaedges-enum).

The following example keeps content clear of the left and right insets and lets it run edge to edge at the top and bottom:

```csharp
new Grid().SafeAreaEdges(SafeAreaRegions.Container, SafeAreaRegions.None);
```

## API

You can find the source code for the `Layout` extension methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).
