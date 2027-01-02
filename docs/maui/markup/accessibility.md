---
title: Accessibility in C# Markup - .NET MAUI Community Toolkit
author: bijington
description: Help people who use a screen reader with your .NET MAUI app. Add descriptions, hints, headings and tooltips in C# Markup, and set AutomationId for UI tests.
ms.date: 01/01/2027
---

# Accessibility in C# Markup

A screen reader reads your app aloud. It reads the text of a control, but it can't tell what an icon or a picture shows. C# Markup adds that information in the same chain as the rest of the control:

```csharp
using CommunityToolkit.Maui.Markup;

class ProfilePage : ContentPage
{
    public ProfilePage()
    {
        Content = new VerticalStackLayout()
            .Spacing(12)
            .Padding(24)
            .Children(
                new Label()
                    .Text("Your profile")
                    .FontSize(24)
                    .Bold()
                    .SemanticHeadingLevel(SemanticHeadingLevel.Level1),

                new Image()
                    .Source("dotnet_bot.png")
                    .Height(120)
                    .SemanticDescription("Your profile picture, a robot on a rocket"),

                new ImageButton()
                    .Source("share.png")
                    .Size(44, 44)
                    .SemanticDescription("Share")
                    .SemanticHint("Sends a link to your profile")
                    .AutomationId("ShareButton"));
    }
}
```

[!INCLUDE [NuGet package](../includes/markup-setup.md)]

## SemanticDescription

`SemanticDescription` sets the short text that the screen reader reads for a control:

```csharp
new ImageButton()
    .Source("delete.png")
    .SemanticDescription("Delete");
```

A `Switch`, a `CheckBox` and a `Slider` have no text of their own. Give them the text of the label next to them:

```csharp
new Switch()
    .SemanticDescription("Dark mode");
```

To take the description from your view model, bind `SemanticProperties.DescriptionProperty`. In this sample, `PhotoViewModel` stands for your own view model, and it must be the binding context:

```csharp
new Image()
    .Source("photo.png")
    .Bind(SemanticProperties.DescriptionProperty, static (PhotoViewModel vm) => vm.Caption);
```

Some controls don't work well with a description:

- Don't set one on a `Label`. The screen reader then doesn't read the text of the label.
- Don't set one on an `Entry` or `Editor`. On Android, it stops TalkBack from using the field. Use `Placeholder` or `SemanticHint`.
- On iOS, don't set one on a layout or another control with children. The screen reader then can't reach the children.
- Don't set a description or a hint on a `Stepper`. With one of them, the screen reader currently can't reach its two buttons on iOS ([dotnet/maui#11762](https://github.com/dotnet/maui/issues/11762)). Use a label next to it.

`SemanticDescription(null)` and `SemanticHint(null)` clear the value.

## SemanticHint

`SemanticHint` adds more information, such as what happens when the user taps:

```csharp
new Button()
    .Text("Archive")
    .SemanticHint("Moves the message to the archive");
```

On an `Entry`, `Editor` or `SearchBar`, Android uses the same place for the hint and the placeholder. Don't set both to different texts.

On iOS, a hint on a `Border` or a `ContentView` also hides the views inside it from VoiceOver. If you set one, such as on a card that the user taps, set a description with the text of the card too.

## SemanticHeadingLevel

`SemanticHeadingLevel` marks a control as a heading. Screen reader users can jump from heading to heading:

```csharp
new Label()
    .Text("Payment")
    .SemanticHeadingLevel(SemanticHeadingLevel.Level2);
```

The levels go from `Level1` to `Level9`. Windows uses all of them. Android and iOS only know whether a control is a heading.

## HideFromScreenReader

`HideFromScreenReader` hides a control that is only decoration, such as a divider or a background picture:

```csharp
new BoxView()
    .Color(Colors.Gray)
    .Height(1)
    .HideFromScreenReader();
```

It does the same as `AutomationIsInAccessibleTree(false)` and `AutomationExcludedWithChildren(true)` together, because not every platform reads both. The views inside the control are hidden too, except on Windows, where .NET MAUI can't do that. To hide only the control itself, write `HideFromScreenReader(includeChildren: false)`.

## AutomationIsInAccessibleTree

`AutomationIsInAccessibleTree` sets whether the screen reader can reach a control:

```csharp
new Image()
    .Source("photo.png")
    .AutomationIsInAccessibleTree(false);
```

Leave it unset for every control that isn't decoration.

## AutomationExcludedWithChildren

`AutomationExcludedWithChildren(true)` hides a control and everything inside it from the screen reader, such as a panel that is covered by another one:

```csharp
new VerticalStackLayout()
    .Children(
        new Label().Text("Old results"))
    .AutomationExcludedWithChildren(true);
```

## AutomationId

`AutomationId` is the name that UI tests use to find a control. Set it only once: a second call throws an `InvalidOperationException`.

```csharp
new Button()
    .Text("Sign in")
    .AutomationId("SignInButton");
```

It works on controls, layouts and pages, and also on elements that aren't views, such as a `ToolbarItem` or a `MenuItem`:

```csharp
new ToolbarItem()
    .Text("Settings")
    .AutomationId("Settings");
```

On Android, a screen reader reads the `AutomationId` of a toolbar item instead of its text. Give a toolbar item an id that reads well.

## ToolTipText

`ToolTipText` sets the tooltip of a control. On Windows and on Mac Catalyst 15 and later, it shows when the pointer rests on the control. On Android, it shows when the user touches and holds the control. iPhones and iPads don't show it:

```csharp
new Button()
    .Text("Save")
    .ToolTipText("Saves the order");
```

`ToolTipText(null)` removes the tooltip. To take the text from your view model, bind `ToolTipProperties.TextProperty`. In this sample, `ProductViewModel` stands for your own view model, and it must be the binding context:

```csharp
new Button()
    .Text("Details")
    .Bind(ToolTipProperties.TextProperty, static (ProductViewModel vm) => vm.Name);
```

For more, see [Display tooltips](/dotnet/maui/user-interface/tooltips).

## Announce a message

To tell the screen reader user that something happened, use the `SemanticScreenReader` class of .NET MAUI:

```csharp
class UploadPage : ContentPage
{
    public void ShowUploadFinished()
    {
        SemanticScreenReader.Default.Announce("Upload finished");
    }
}
```

Announce an error message too, so that the user hears it without searching for it on the page.

## Which controls

| Method | Works on |
| ------ | -------- |
| `SemanticDescription`, `SemanticHint`, `SemanticHeadingLevel` | Every [`BindableObject`](xref:Microsoft.Maui.Controls.BindableObject) |
| `HideFromScreenReader`, `AutomationIsInAccessibleTree`, `AutomationExcludedWithChildren` | Every `BindableObject` |
| `AutomationId` | Every [`Element`](xref:Microsoft.Maui.Controls.Element): controls, layouts, pages, menu items and toolbar items. Also [`SearchHandler`](controls/searchhandler.md#accessibility-and-ui-tests). |
| `ToolTipText` | Every [`VisualElement`](xref:Microsoft.Maui.Controls.VisualElement): controls, layouts and pages |

Test your pages with the screen reader of each platform: TalkBack on Android, VoiceOver on iOS and macOS, and Narrator on Windows.

## Examples

You can find `SemanticHint` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/NewsDetailPage.cs).

## API

You can find the source code for [the semantic methods](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/SemanticPropertiesExtensions.cs), [the automation methods](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/AutomationPropertiesExtensions.cs), [`ToolTipText`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/ToolTipPropertiesExtensions.cs) and [`AutomationId`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/VisualElementExtensions.cs) over on the .NET MAUI Community Toolkit GitHub repository.

## See also

- [Accessibility in .NET MAUI](/dotnet/maui/fundamentals/accessibility)
