---
title: CharactersValidationBehavior - .NET MAUI Community Toolkit
author: bijington
description: "The CharactersValidationBehavior is a Behavior that allows the user to validate text input depending on specified parameters."
ms.date: 12/25/2026
---

# CharactersValidationBehavior

The `CharactersValidationBehavior` is a `Behavior` that allows the user to validate text input depending on specified parameters. For example, an `Entry` control can be styled differently depending on whether a valid or an invalid text value is provided. This behavior includes built-in checks such as checking for a certain number of digits or alphanumeric characters.

[!INCLUDE [important note on bindings within behaviors](../includes/behavior-bindings.md)]

## Syntax

The following examples show how to add the `CharactersValidationBehavior` to an `Entry` and change the `TextColor` based on whether the entered text contains at least 3 digits.

### XAML

#### Including the XAML namespace

[!INCLUDE [XAML usage guidance](../includes/xaml-usage.md)]

#### Using the CharactersValidationBehavior

The `CharactersValidationBehavior` can be used as follows in XAML:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:toolkit="http://schemas.microsoft.com/dotnet/2022/maui/toolkit"
             x:Class="CommunityToolkit.Maui.Sample.Pages.Behaviors.CharactersValidationBehaviorPage">

    <ContentPage.Resources>
        <Style x:Key="InvalidEntryStyle" TargetType="Entry">
            <Setter Property="TextColor" Value="Red" />
        </Style>
        <Style x:Key="ValidEntryStyle" TargetType="Entry">
            <Setter Property="TextColor" Value="Green" />
        </Style>
    </ContentPage.Resources>

    <Entry>
        <Entry.Behaviors>
            <toolkit:CharactersValidationBehavior 
                InvalidStyle="{StaticResource InvalidEntryStyle}"
                ValidStyle="{StaticResource ValidEntryStyle}"
                Flags="ValidateOnValueChanged"
                CharacterType="Digit"
                MinimumCharacterTypeCount="3" />
        </Entry.Behaviors>
    </Entry>

</ContentPage>
```

### C#

The `CharactersValidationBehavior` can be used as follows in C#:

```csharp
using CommunityToolkit.Maui.Behaviors;

class CharactersValidationBehaviorPage : ContentPage
{
    public CharactersValidationBehaviorPage()
    {
        var entry = new Entry();

        var validStyle = new Style(typeof(Entry));
        validStyle.Setters.Add(new Setter
        {
            Property = Entry.TextColorProperty,
            Value = Colors.Green
        });

        var invalidStyle = new Style(typeof(Entry));
        invalidStyle.Setters.Add(new Setter
        {
            Property = Entry.TextColorProperty,
            Value = Colors.Red
        });

        var charactersValidationBehavior = new CharactersValidationBehavior
        {
            InvalidStyle = invalidStyle,
            ValidStyle = validStyle,
            Flags = ValidationFlags.ValidateOnValueChanged,
            CharacterType = CharacterType.Digit,
            MinimumCharacterTypeCount = 3
        };

        entry.Behaviors.Add(charactersValidationBehavior);

        Content = entry;
    }
}
```

### C# Markup

Our [`CommunityToolkit.Maui.Markup`](../markup/markup.md) package provides a much more concise way to use this `Behavior` in C#.

```csharp
using CommunityToolkit.Maui.Behaviors;
using CommunityToolkit.Maui.Markup;

class CharactersValidationBehaviorPage : ContentPage
{
    public CharactersValidationBehaviorPage()
    {
        Content = new Entry()
            .Behaviors(new CharactersValidationBehavior
            {
                InvalidStyle = new Style<Entry>(Entry.TextColorProperty, Colors.Red),
                ValidStyle = new Style<Entry>(Entry.TextColorProperty, Colors.Green),
                Flags = ValidationFlags.ValidateOnValueChanged,
                CharacterType = CharacterType.Digit,
                MinimumCharacterTypeCount = 3
            });
    }
}
```

The following screenshot shows the resulting CharactersValidationBehavior on Android:
![Screenshot of an CharactersValidationBehavior on Android](../images/behaviors/character-validation-behavior-android.gif "CharactersValidationBehavior on Android")

## Properties

|Property  |Type  |Description  |
|---------|---------|---------|
| `CharacterType` | `CharacterType` | Provides an enumerated value to use to set how to handle comparisons. |
| `DecorationFlags` | `TextDecorationFlags` | Provides enumerated value to use to set how to handle white spaces. |
| `MaximumCharacterTypeCount` | `int` | The maximum number of `CharacterType` characters required. |
| `MaximumLength` | `int` | The maximum length of the value that will be allowed. |
| `MinimumCharacterTypeCount` | `int` | The minimum number of `CharacterType` characters required. |
| `MinimumLength` | `int` | The minimum length of the value that will be allowed. |
| `RegexOptions` | `RegexOptions` | Provides enumerated values to use to set regular expression options. |
| `RegexPattern` | `string` | The regular expression pattern which the value will have to match before it will be allowed. |

### CharacterType

`CharacterType` says which characters `MinimumCharacterTypeCount` and `MaximumCharacterTypeCount` count. You can combine values. The default is `Any`.

|Value  |Characters that count  |
|---------|---------|
| `LowercaseLetter` | Lowercase letters of any alphabet. |
| `UppercaseLetter` | Uppercase letters of any alphabet. |
| `Letter` | `LowercaseLetter` and `UppercaseLetter`. |
| `Digit` | Digits. |
| `Alphanumeric` | `Letter` and `Digit`. |
| `Whitespace` | White space. |
| `NonAlphanumericSymbol` | Characters that aren't letters, digits or white space. |
| `LowercaseLatinLetter` | Only `a` to `z`. |
| `UppercaseLatinLetter` | Only `A` to `Z`. |
| `LatinLetter` | `LowercaseLatinLetter` and `UppercaseLatinLetter`. |
| `Any` | `Alphanumeric`, `NonAlphanumericSymbol` and `Whitespace`. Letters without uppercase and lowercase forms, such as Chinese characters, don't count. |

[!INCLUDE [text decoration flags](../includes/text-decoration-flags.md)]

[!INCLUDE [common validation properties](../includes/validation-behavior.md)]

## Examples

You can find an example of this behavior in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Behaviors/CharactersValidationBehaviorPage.xaml).

## API

You can find the source code for `CharactersValidationBehavior` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Behaviors/Validators/CharactersValidationBehavior.shared.cs).