---
title: Using the generated properties with XAML source generation - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: "Which XAML features fail with the default XAML source generator of .NET MAUI 11 when a class in the same project uses a bindable property generator, and how to fix them."
ms.date: 12/25/2026
---

# Using the generated properties with XAML source generation

.NET MAUI 11 compiles XAML with its XAML source generator by default. `MauiXamlInflator` is `SourceGen` unless your project changes it. That generator cannot see members that another source generator writes. Some XAML that uses `[BindableProperty]` or `[AttachedBindableProperty<T>]` therefore fails to build.

Declare the property field yourself, and the toolkit's generator assigns it. This is a workaround until the toolkit can use the fix in [dotnet/maui#40760](https://github.com/dotnet/maui/pull/40760), which is merged for a later .NET MAUI 11 service release. The upstream issue is [dotnet/maui#40759](https://github.com/dotnet/maui/issues/40759), and the toolkit tracks the change in [CommunityToolkit/Maui#3514](https://github.com/CommunityToolkit/Maui/issues/3514).

The examples on this page need `using CommunityToolkit.Maui;`.

## When it applies

The failures happen in every .NET MAUI 11 project that does not set `MauiXamlInflator` to `XamlC` or `Runtime`, and only when the XAML and the class are in the same project. A class in another project, or a value set from C#, needs none of this.

| Property | XAML that fails to build | Compiler error | XAML that works as is |
| -------- | ------------------------ | -------------- | --------------------- |
| `[BindableProperty]` | `{DynamicResource}` | `CS0030` | A literal, a binding, a style setter |
| `[BindableProperty]` | `{x:Static}` that names the property field | `MAUIG1001` | |
| `[BindableProperty]` | A `VisualState` setter | `MAUIX2002` | |
| `[AttachedBindableProperty<T>]` | Setting the attached property | `MAUIX2002` | |
| `[AttachedBindableProperty<T>]` | `{x:Static}` that names the property field | `MAUIG1001` | |

## Declare the field: `[BindableProperty]`

Add `public static readonly BindableProperty {PropertyName}Property;` for each property that XAML uses. The generator still writes the property body, and it assigns the field.

```csharp
public partial class DeclaredFieldBadge : ContentView
{
    public static readonly BindableProperty CaptionProperty;
    public static readonly BindableProperty LevelProperty;

    [BindableProperty]
    public partial string Caption { get; set; }

    [BindableProperty(DefaultValueCreatorMethodName = nameof(CreateLevelDefault))]
    public partial int Level { get; set; }

    static object CreateLevelDefault(BindableObject bindable) => 2;
}
```

With the field declared, the XAML source generator builds all of this:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:MyApp"
             x:Class="MyApp.DeclaredFieldRegularPage">
    <ContentPage.Resources>
        <x:String x:Key="CaptionText">from resource</x:String>
    </ContentPage.Resources>

    <VerticalStackLayout>
        <local:DeclaredFieldBadge Caption="{DynamicResource CaptionText}" />
        <local:DeclaredFieldBadge>
            <VisualStateManager.VisualStateGroups>
                <VisualStateGroup x:Name="States">
                    <VisualState x:Name="Active">
                        <VisualState.Setters>
                            <Setter Property="Level" Value="7" />
                        </VisualState.Setters>
                    </VisualState>
                </VisualStateGroup>
            </VisualStateManager.VisualStateGroups>
        </local:DeclaredFieldBadge>
        <Label BindingContext="{x:Static local:DeclaredFieldBadge.LevelProperty}" />
    </VerticalStackLayout>
</ContentPage>
```

A read-only property works the same way. The field is assigned from the property key, so `{camelCasePropertyName}PropertyKey` keeps working:

```csharp
public partial class DeclaredFieldScore : ContentView
{
    public static readonly BindableProperty ScoreProperty;

    [BindableProperty]
    public partial int Score { get; private set; }

    public void Assign(int value) => Score = value;
}
```

## Declare the field and the getter: `[AttachedBindableProperty<T>]`

Add the property field and a `partial` getter. The generator assigns the field and writes the getter body:

```csharp
[AttachedBindableProperty<int>("Level", DefaultValue = 3)]
public static partial class DeclaredFieldAttachedHost
{
    public static readonly BindableProperty LevelProperty;
    public static partial int GetLevel(BindableObject bindable);
}
```

Then XAML in the same project can set the attached property in all of these ways:

```xaml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:MyApp"
             x:Class="MyApp.DeclaredFieldAttachedPage"
             x:DataType="local:DeclaredFieldViewModel">
    <ContentPage.Resources>
        <Style x:Key="LevelStyle" TargetType="Label">
            <Setter Property="local:DeclaredFieldAttachedHost.Level" Value="5" />
        </Style>
    </ContentPage.Resources>

    <VerticalStackLayout>
        <Label local:DeclaredFieldAttachedHost.Level="4" />
        <Label local:DeclaredFieldAttachedHost.Level="{Binding Number}" />
        <Label Style="{StaticResource LevelStyle}" />
        <Label BindingContext="{x:Static local:DeclaredFieldAttachedHost.LevelProperty}" />
        <Label>
            <VisualStateManager.VisualStateGroups>
                <VisualStateGroup x:Name="States">
                    <VisualState x:Name="Active">
                        <VisualState.Setters>
                            <Setter Property="local:DeclaredFieldAttachedHost.Level" Value="7" />
                        </VisualState.Setters>
                    </VisualState>
                </VisualStateGroup>
            </VisualStateManager.VisualStateGroups>
        </Label>
    </VerticalStackLayout>
</ContentPage>
```

A property element, `{OnPlatform}` and a `DataTrigger` setter work too.

`Set{PropertyName}` can be declared the same way, and a getter or setter that you write in full is left alone. A read-only attached property, such as `SetterAccessibility = AccessModifier.Private`, is declared like this:

```csharp
[AttachedBindableProperty<int>("Stage", SetterAccessibility = AccessModifier.Private)]
public static partial class DeclaredFieldReadOnlyAttachedHost
{
    public static readonly BindableProperty StageProperty;
    public static partial int GetStage(BindableObject bindable);

    public static void Assign(BindableObject bindable, int value) => SetStage(bindable, value);
}
```

## When the class has a static constructor

When the class declares its own static constructor, the generator cannot assign the field ([`MCTSG034`](diagnostics.md#mctsg034)). Initialize the field with the generated factory instead:

```csharp
public partial class DeclaredFieldFactoryBadge : ContentView
{
    public static readonly BindableProperty CaptionProperty = CreateCaptionProperty();
    public static readonly BindableProperty LevelProperty = CreateLevelProperty();

    static DeclaredFieldFactoryBadge()
    {
    }

    [BindableProperty]
    public partial string Caption { get; set; }

    [BindableProperty(DefaultValueCreatorMethodName = nameof(CreateLevelDefault))]
    public partial int Level { get; set; }

    static object CreateLevelDefault(BindableObject bindable) => 2;
}
```

Use `= Create{PropertyName}Property();` also when a static field initializer later in the same file reads the field. For an attached property, `[AttachedBindableProperty<int>("Level", DefaultValue = 3)]` with `public static readonly BindableProperty LevelProperty = CreateLevelProperty();` works the same way (`DeclaredFieldAttachedFactoryHost`).

## Rules for declared members

| Rule | Diagnostic |
| ---- | ---------- |
| The field is `static readonly BindableProperty`, named `{PropertyName}Property`. | [`MCTSG030`](diagnostics.md#mctsg030) |
| The field has no initializer, or `= Create{PropertyName}Property();`. | [`MCTSG032`](diagnostics.md#mctsg032) |
| With a static constructor in the class, initialize the field with the factory. | [`MCTSG034`](diagnostics.md#mctsg034) |
| Don't declare a member named `Create{PropertyName}Property`. The generator reserves the name. | [`MCTSG041`](diagnostics.md#mctsg041) |
| A declared attached accessor has the signature `static T Get{PropertyName}(BindableObject bindable)` for the attribute's `T`. | [`MCTSG031`](diagnostics.md#mctsg031) |
| `BindablePropertyAccessibility`, `GetterAccessibility` and the XML documentation options are ignored for a member you declare. The declaration is yours. | [`MCTSG033`](diagnostics.md#mctsg033) (Info) |

Also:

- `[Obsolete]` and `[Experimental]` on a `[BindableProperty]` property are not copied to a field you declare. Put them on the field yourself.
- For an attached property that you declare as a `partial` setter, `SetterAccessibility` still decides whether the property is read-only.

## Alternative: compile the page with XamlC

You can compile the XAML of one page with XamlC instead of the XAML source generator. Set `Inflator` on its `MauiXaml` item in the project file:

```xml
<MauiXaml Update="Pages\MyPage.xaml" Inflator="XamlC" />
```

To compile every page with XamlC, set `MauiXamlInflator` to `XamlC` in the project file. Only that project-wide setting reports warning `MAUI1001`, which fails a build run with `-warnaserror`; the per-file `<MauiXaml Update="..." Inflator="XamlC" />` does not report it.

> [!NOTE]
> XamlC is deprecated, also when you set it per file. Prefer declaring the fields, so the page keeps using the XAML source generator.

## Examples

You can find the declared-field form in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Views/BindablePropertyDemoGauge.cs). Its `Caption` property is set with a `{DynamicResource}`.
