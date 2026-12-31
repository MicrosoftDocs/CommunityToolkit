---
title: Expander - .NET MAUI Community Toolkit
author: VladislavAntonyuk
description: "The Expander control provides an expandable container to host any content."
ms.date: 12/31/2026
---

# Expander

The `Expander` control provides an expandable container to host any content. The control has two main properties to store your content:

## Header

This `Header` property can be provided with any view to allow for full customization. The `Header` will always be visible and interacting with it (clicking, tapping, or using the keyboard or a screen reader) will show/collapse the `Content`. See [Accessibility](#accessibility).

> [!NOTE]
> It is not recommended to place controls inside the header that allow user interaction. VoiceOver doesn't read a header that holds a control as one button, so that it can still reach the control.

## Content

This is the main content that will show when the `Header` property is interacted with it (clicked or tapped) or the `IsExpanded` property is modified.

> [!NOTE]
> `Expander` may work unexpectedly if it is placed inside `ListView` or `CollectionView`. However, it can be controlled with the custom implementation by setting `public Action<TappedEventArgs>? HandleHeaderTapped { get; set; }`. This action is executed each time the header is tapped. Please pay attention, by changing this action you may receive different behavior in `CollectionView` and `ListView` on all platforms.

> [!NOTE]
> The `Expander` lays out its `Header` and `Content` in a `Grid` of its own. An implicit `Style` for `Grid`, for example one in _App.xaml_, doesn't apply to that `Grid` unless the `Style` sets `ApplyToDerivedTypes`. Even then the `Background` and `BackgroundColor` of that `Grid` stay `null`, so the background of the `Expander` shows behind the `Header` and the `Content`.

![Screenshot of an Expander in collapsed and expanded states](../images/views/Expander.gif "Expander showing in MacCatalyst")

## Basic usage

The following examples show how to use the `Expander` view by setting the `Header` property to be a `Label` control and the `Content` to be a `HorizontalStackLayout` with an `Image` and a `Label` inside. Add a picture named `baboon.jpg` to the *Resources/Images* folder of your app.

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the Expander

The following example shows how to add an `Expander` view in XAML.

```xml
<toolkit:Expander>
    <toolkit:Expander.Header>
        <Label Text="Baboon"
               FontAttributes="Bold"
               FontSize="18" />
    </toolkit:Expander.Header>
    <HorizontalStackLayout Padding="10">
        <Image Source="baboon.jpg"
               Aspect="AspectFill"
               HeightRequest="120"
               WidthRequest="120" />
        <Label Text="Baboons are African and Arabian Old World monkeys belonging to the genus Papio, part of the subfamily Cercopithecinae."
               FontAttributes="Italic"
               WidthRequest="200" />
    </HorizontalStackLayout>
</toolkit:Expander>
```

### C#

The following example shows how to add an `Expander` view in C#.

```csharp
using CommunityToolkit.Maui.Views;

var expander = new Expander
{
    Header = new Label
    {
        Text = "Baboon",
        FontAttributes = FontAttributes.Bold,
        FontSize = 18
    }
};

expander.Content = new HorizontalStackLayout
{
    Padding = new Thickness(10),

    Children =
    {
        new Image
        {
            Source = "baboon.jpg",
            Aspect = Aspect.AspectFill,
            HeightRequest = 120,
            WidthRequest = 120
        },

        new Label
        {
            Text = "Baboons are African and Arabian Old World monkeys belonging to the genus Papio, part of the subfamily Cercopithecinae.",
            FontAttributes = FontAttributes.Italic,
            WidthRequest = 200
        }
    }
};
```

### C# Markup

The following example uses [C# Markup](/dotnet/communitytoolkit/maui/markup/markup).

```csharp
using CommunityToolkit.Maui.Markup;
using CommunityToolkit.Maui.Views;

Content = new Expander
{
    Header = new Label()
        .Text("Baboon")
        .Font(bold: true, size: 18),

    Content = new HorizontalStackLayout
    {
        new Image()
            .Source("baboon.jpg")
            .Size(120)
            .Aspect(Aspect.AspectFill),

        new Label()
            .Text("Baboons are African and Arabian Old World monkeys belonging to the genus Papio, part of the subfamily Cercopithecinae.")
            .Font(italic: true)
            .Width(200)

    }.Padding(10)

}.CenterHorizontal();
```

## Animate expanding and collapsing

By default, the `Content` appears and disappears at once. Add an `ExpanderAnimationBehavior` to the `Behaviors` of the `Expander` to make it open and close smoothly. The `Expander` grows or shrinks over time. The `Content` keeps its full size, and the `Expander` cuts off the part of it that isn't shown.

In XAML:

```xml
<toolkit:Expander Margin="20">
    <toolkit:Expander.Behaviors>
        <toolkit:ExpanderAnimationBehavior />
    </toolkit:Expander.Behaviors>
    <toolkit:Expander.Header>
        <Label Text="Shipping"
               FontAttributes="Bold" />
    </toolkit:Expander.Header>
    <VerticalStackLayout Padding="10">
        <Label Text="Orders ship within two business days." />
        <Label Text="Returns are free for 30 days." />
    </VerticalStackLayout>
</toolkit:Expander>
```

![A tap on the header Shipping opens the Expander smoothly and shows two lines of text below it. A second tap closes it, on iOS.](../images/views/expander-animation.gif)

Expanding and collapsing each have their own length and easing:

```xml
<toolkit:ExpanderAnimationBehavior ExpandingLength="400"
                                   ExpandingEasing="{x:Static Easing.CubicOut}"
                                   CollapsingLength="200"
                                   CollapsingEasing="{x:Static Easing.CubicIn}" />
```

In C#:

```csharp
using CommunityToolkit.Maui.Behaviors;
using CommunityToolkit.Maui.Views;

var expander = new Expander
{
    Header = new Label
    {
        Text = "Shipping",
        FontAttributes = FontAttributes.Bold
    },
    Margin = 20,
    Content = new VerticalStackLayout
    {
        Padding = new Thickness(10),
        Children =
        {
            new Label { Text = "Orders ship within two business days." },
            new Label { Text = "Returns are free for 30 days." }
        }
    }
};

expander.Behaviors.Add(new ExpanderAnimationBehavior
{
    ExpandingLength = 400,
    ExpandingEasing = Easing.CubicOut,
    CollapsingLength = 200,
    CollapsingEasing = Easing.CubicIn
});
```

### ExpanderAnimationBehavior properties

|Property  |Type  |Description  |
|---------|---------|---------|
| `ExpandingLength` | `uint` | How long the expand animation takes, in milliseconds. The default is 250. With 0, the `Expander` expands at once. |
| `ExpandingEasing` | `Easing` | How the speed of the expand animation changes over time. The default is `Easing.Linear`, a steady speed. |
| `CollapsingLength` | `uint` | How long the collapse animation takes, in milliseconds. The default is 250. With 0, the `Expander` collapses at once. |
| `CollapsingEasing` | `Easing` | How the speed of the collapse animation changes over time. The default is `Easing.Linear`, a steady speed. |

### How the animation behaves

- A tap during an animation reverses it from the height it reached. So does a change of `IsExpanded` from code or a binding, except the changes listed below that show at once.
- `IsExpanded` changes at once. `Command` and `ExpandedChanged` run when the animation starts, not when it ends.
- The `Content` stays visible until a collapse ends.
- While it animates, the `Expander` cuts off anything its `Header` and `Content` draw outside its edges, such as a `Shadow`. At rest, it cuts off nothing.
- Removing the behavior from `Behaviors` gives the `Expander` back the `ExpansionController` it had before. If that's `null`, the default, the `Expander` changes at once again.

These changes show at once, without an animation:

- A change before the first layout of the `Expander`, such as `IsExpanded="True"` in XAML.
- A change that a new `BindingContext` makes, as in a recycled `CollectionView` item.
- A change that code makes on a thread other than the UI thread.
- Every change while the system's animations are off, for example with Reduce Motion on iOS and Mac Catalyst, "Remove animations" on Android, or "Animation effects" off on Windows.

### In lists

- **`CollectionView`:** the item grows and shrinks along with the `Expander`, except in the Windows case below.
- **`ListView` on iOS and Mac Catalyst:** the row changes its height only when the animation ends, so it jumps at the end. Use a `CollectionView` instead.
- **Windows, with the older `CollectionView` handler** (`<UseWindowsCollectionView2Handler>false</UseWindowsCollectionView2Handler>` in the project file): the tapped row of a `GridItemsLayout`, or the tapped item of a horizontal `LinearItemsLayout`, changes its height only when the animation ends.

### Custom animations with `IExpansionController`

`ExpanderAnimationBehavior` animates the height of the `Expander`. For another animation, such as a fade, implement `IExpansionController` (namespace `CommunityToolkit.Maui`) and set it as the `ExpansionController` of the `Expander`. `ExpanderAnimationBehavior` is an `IExpansionController` too: it sets `ExpansionController` to itself when you add it, and restores the earlier value when you remove it.

| Method | When the `Expander` calls it |
|---------|---------|
| `Task ExpandContentAsync(Expander expander, CancellationToken token)` | `IsExpanded` became `true`. The `Content` is already visible. |
| `Task CollapseContentAsync(Expander expander, CancellationToken token)` | `IsExpanded` became `false`. The `Expander` hides the `Content` when the returned `Task` ends. |

- The `Expander` calls them on the UI thread, right after `IsExpanded` changes. It doesn't wait for the `Task` before it runs `Command` and raises `ExpandedChanged`.
- It doesn't call them for a change before the first layout, for a change that a new `BindingContext` makes, or for a change that code makes on a thread other than the UI thread. Those show at once. It still calls them while the system's animations are off.
- While the `Task` runs, the `Expander` shows the whole `Content` and cuts off anything that its `Header` and `Content` draw outside its edges. So with your own controller, the height changes when an expand starts and when a collapse ends.
- If the `Task` still runs, the next change of `IsExpanded`, or a new `BindingContext`, cancels its token, and only the latest change shows its state. A new `BindingContext` cancels it even when `IsExpanded` keeps its value, and then the `Expander` calls neither method.
- When the `Task` ends, even if it fails, the `Expander` shows the state of `IsExpanded`. It writes an exception from either method to `System.Diagnostics.Trace`.
- The `Expander` doesn't set back the properties your controller animates, such as `Opacity` or `TranslationY`. Set them back to their resting values when your animation ends. After a cancel, set them back as soon as the animation stops, before you await anything else, because the next change doesn't wait for a cancelled `Task`.

## Accessibility

Keyboard and screen reader users can expand and collapse an `Expander` through its `Header` whenever a tap on the `Header` can: while the `Header` is visible, enabled and not input transparent. While a tap can't toggle the `Expander`, it offers no action to the keyboard or to a screen reader.

|Platform  |Behavior  |
|---------|---------|
| Windows | The `Expander` is a Tab stop. Enter and Space toggle it when they are released, like a `Button`, and pressing another key before the release cancels the toggle. The focus visual frames only the row of the `Header`. UI Automation exposes the `Expander` as a button with the class name `Expander`, and with the `ExpandCollapse` and `Invoke` patterns. Its name comes from the `Header`: the semantic description, the text, or the texts of the views a layout `Header` holds. Its help text comes from the `SemanticProperties.Hint` of the `Header`. The button is disabled while a tap can't toggle the `Expander`. It raises the `ExpandCollapseState` property changed event whenever `IsExpanded` changes, also when code changes it. |
| Android | TalkBack announces the `Header` as collapsed or expanded, and lists the expand action in its actions menu while the `Expander` is collapsed, and the collapse action while it is expanded. A double tap with TalkBack still taps the `Header`, which toggles the `Expander`. |
| iOS and Mac Catalyst | VoiceOver reads the whole `Header` as one button that a double tap toggles. The element has the button trait, the header trait when the `Header` is a heading, and the not enabled trait while a tap can't toggle the `Expander`. Its label, hint and `AutomationId` come from the `Header`. VoiceOver announces it as collapsed or expanded from iOS and Mac Catalyst 18. A `Header` that holds a control, such as a `Button`, a `Switch` or an `Entry`, keeps the default accessibility elements of UIKit, and VoiceOver doesn't announce the state of the `Expander` for it. A `Header` with another `TapGestureRecognizer` lets VoiceOver tap it, so that every recognizer runs. |

Every activation from the keyboard or from assistive technology goes through the same code as a tap, so `IsExpanded`, `Command` and `CommandParameter`, `ExpandedChanged` and `HandleHeaderTapped` behave as for a tap. In a `CollectionView` on Windows, such an activation still resizes the item that holds the `Expander`.

> [!IMPORTANT]
> `HandleHeaderTapped` also runs when the `Header` is activated without a tap: from the keyboard or by UI Automation on Windows, by the expand or collapse action of TalkBack on Android, and by VoiceOver on iOS and Mac Catalyst. For these activations `TappedEventArgs.Parameter` is `null`, and `TappedEventArgs.GetPosition` returns the center of the `Header` on Windows and `null` on Android, iOS and Mac Catalyst. A custom `HandleHeaderTapped` that assumes a pointer position must handle `null`.

The `UseMauiCommunityToolkit` method registers a handler for the layout of the `Expander`, which provides this on Windows, iOS and Mac Catalyst. A handler that your app registers for `Grid` no longer applies to the `Grid` of the `Expander`. Changes to `LayoutHandler.Mapper` still apply. If your app sets `LayoutHandler.PlatformViewFactory`, that factory doesn't create the platform view of the layout of the `Expander` on Windows, iOS and Mac Catalyst, because only the toolkit's own platform view provides this support. Your factory still creates the platform views of your other layouts, including the ones in the `Header` and the `Content`, and on Android also the platform view of the layout of the `Expander`.

### UI tests

The accessibility support changes what UI automation finds:

- **Windows:** a button with the class name `Expander`, named after the `Header`, wraps the `Header` and the `Content` in the UI Automation tree. A test that finds the `Header` by name can match this element first, and its bounds include the expanded `Content`. The element of the `Header` itself, with its `AutomationId`, is still there as a child.
- **iOS and Mac Catalyst:** the views inside a `Header` are no longer separate accessibility elements, unless the `Header` holds a control. The element of the `Header` has the `AutomationId` of the `Header`, so a query for a view inside a layout `Header` by its own `AutomationId`, for example with XCUITest or Appium, no longer finds it.

## Properties

|Property  |Type  |Description  |
|---------|---------|---------|
`Command` | `ICommand` | Executes when `IsExpanded` changes, for example when the `Expander` header is tapped.
`CommandParameter` | `object` | The parameter that's passed to `Command`.
`Direction` | `ExpandDirection` | Defines the expander direction. The default is `Down`.
`Content` | `IView?` | Defines the content to be displayed when the `Expander` expands.
`ExpansionController` | `IExpansionController?` | Animates the `Content` when `IsExpanded` changes. The default is `null`: the `Content` appears and disappears at once. `ExpanderAnimationBehavior` sets it. See [Animate expanding and collapsing](#animate-expanding-and-collapsing).
`Header` | `IView?` | Defines the header content.
`IsExpanded` | `bool` | Determines if the `Expander` is expanded. The default is `false`. It binds two-way by default, so the view model knows when the user opens or closes the `Expander`.

From CommunityToolkit.Maui v9.0.3 through v18.0.0, a binding of `IsExpanded` without a `Mode` was one-way. When you update from one of these versions, check these bindings:

- **A binding with a one-way converter**, such as [`IsNotNullConverter`](../converters/is-not-null-converter.md), needs `Mode=OneWay`. Without it, the converter throws a `NotSupportedException` when the binding writes to the view model.
- **A `Command` or an `ExpandedChanged` handler that toggles the bound property itself**, for example with `IsExpanded = !IsExpanded`: remove that code, or set `Mode=OneWay` on the binding. The binding has already updated the property when the handler runs, so the handler undoes the tap and runs again, without end.

The `ExpandDirection` enumeration defines the following members:

|Value  |Description  |
|---------|---------|
| `Down` | Indicates that the `Expander` content is under the header. |
| `Up` | Indicates that the `Expander` content is above the header. |

The `Expander` control also defines two events. Both are raised for every change of `IsExpanded`: when the `Expander` header is tapped, or activated from the keyboard or by assistive technology, and when code or a binding changes `IsExpanded`.

- `ExpandedChanging` is raised just before `IsExpanded` changes, so `IsExpanded` still has its old value in the handler. Its `State` is `ExpanderState.Expanding` or `ExpanderState.Collapsing`. It can't cancel the change.
- `ExpandedChanged` is raised after `IsExpanded` has changed and `Command` has run.

Both run on the thread that sets `IsExpanded`, before the setter returns. With `ExpanderAnimationBehavior`, `ExpandedChanged` doesn't wait for the animation to end.

### ExpandedChangedEventArgs

Event argument which contains `Expander` `IsExpanded` state.

#### Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| IsExpanded | `bool` | Determines if the `Expander` is expanded. |

### ExpandedChangingEventArgs

Event argument which says whether the `Expander` is about to expand or to collapse. `ExpandedChangingEventArgs` and `ExpanderState` are in the `CommunityToolkit.Maui.Core` namespace.

#### Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| State | `ExpanderState` | `Expanding` when `IsExpanded` changes to `true`, `Collapsing` when it changes to `false`. |

## Examples

You can find an example of this feature in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Views/Expander/).

## API

You can find the source code for `Expander` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Views/Expander). The source code for [`ExpanderAnimationBehavior`](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Behaviors/ExpanderAnimationBehavior.shared.cs) and [`IExpansionController`](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Interfaces/IExpansionController.shared.cs) is there too.
