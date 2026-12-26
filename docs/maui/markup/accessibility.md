---
title: Accessibility in C# Markup - .NET MAUI Community Toolkit
author: bijington
description: Help people who use a screen reader with your .NET MAUI app. Add descriptions, hints and headings in C# Markup, and set AutomationId for UI tests.
ms.date: 12/25/2026
---

# Accessibility in C# Markup

A screen reader reads your app aloud. It reads the text of a control, but it can't tell what an icon or a picture shows. C# Markup adds that information in the same chain as the rest of the control:

```csharp
using CommunityToolkit.Maui.Markup;

class ProfilePage : ContentPage
{
    public ProfilePage()
    {
        Content = new VerticalStackLayout
        {
            Spacing = 12,
            Children =
            {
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
                    .AutomationId("ShareButton")
            }
        }
        .Padding(24);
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

## AutomationIsInAccessibleTree

`AutomationIsInAccessibleTree(false)` hides a control from the screen reader. Use it for a picture that is only decoration:

```csharp
new Image()
    .Source("photo.png")
    .AutomationIsInAccessibleTree(false);
```

Leave it unset for every other control.

## AutomationExcludedWithChildren

`AutomationExcludedWithChildren(true)` hides a control and everything inside it from the screen reader, such as a panel that is covered by another one:

```csharp
new VerticalStackLayout
{
    new Label().Text("Old results")
}
.AutomationExcludedWithChildren(true);
```

## AutomationId

`AutomationId` is the name that UI tests use to find a control. Set it only once: a second call throws an `InvalidOperationException`.

```csharp
new Button()
    .Text("Sign in")
    .AutomationId("SignInButton");
```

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
| `AutomationIsInAccessibleTree`, `AutomationExcludedWithChildren` | Every `BindableObject` |
| `AutomationId` | Every [`VisualElement`](xref:Microsoft.Maui.Controls.VisualElement): controls, layouts and pages |

Test your pages with the screen reader of each platform: TalkBack on Android, VoiceOver on iOS and macOS, and Narrator on Windows.

## Examples

You can find `SemanticHint` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/NewsDetailPage.cs).

## API

You can find the source code for [the semantic methods](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/SemanticPropertiesExtensions.cs), [the automation methods](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/AutomationPropertiesExtensions.cs) and [`AutomationId`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/VisualElementExtensions.cs) over on the .NET MAUI Community Toolkit GitHub repository.

## See also

- [Accessibility in .NET MAUI](/dotnet/maui/fundamentals/accessibility)
