---
title: C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Build .NET MAUI pages in C#, without XAML. See a finished page, find the C# Markup method for a property, and find the page about each control, layout and topic.
ms.date: 12/25/2026
---

# C# Markup

<a id="overview"></a>

With C# Markup, you build the pages of your .NET MAUI app in C#, without XAML. You create a control and call one method after the other to set its text, look, position and bindings. The following page is a sign-in form:

```csharp
using System.Windows.Input;
using CommunityToolkit.Maui.Markup;

class SignInPage : ContentPage
{
    public SignInPage(SignInViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new VerticalStackLayout()
            .Spacing(16)
            .Padding(24)
            .CenterVertical()
            .Children(
                new Image()
                    .Source("dotnet_bot.png")
                    .Height(140),

                new Label()
                    .Text("Welcome back")
                    .Font(size: 28, bold: true)
                    .CenterHorizontal(),

                new Entry { Keyboard = Keyboard.Email }
                    .Placeholder("Email address")
                    .Bind(
                        Entry.TextProperty,
                        static (SignInViewModel vm) => vm.Email,
                        static (SignInViewModel vm, string? email) => vm.Email = email ?? ""),

                new Button()
                    .Text("Sign in", Colors.White)
                    .BackgroundColor(Colors.DarkGreen)
                    .BindCommand(static (SignInViewModel vm) => vm.SignInCommand));
    }
}

class SignInViewModel
{
    public string Email { get; set; } = "";
    public ICommand SignInCommand { get; } = new Command(
        static () => Console.WriteLine("Signing in"));
}
```

![A sign-in form with the .NET robot, the bold heading Welcome back, a field for the email address and a dark green Sign in button](../images/markup/overview-sign-in.png)

- Each method, such as `Text` or `Height`, sets something and returns the control, so you can chain the methods.
- Properties without a method, such as `Keyboard`, go in the braces after `new`. When you set a property in the braces that has a method, the editor can suggest the method and convert your code, see [`MCTM007`](diagnostics.md#mctm007).
- [`Bind`](bindings.md) connects a control to your view model. The first lambda reads the value, and the second one writes what the user types.
- [`BindCommand`](commands.md) runs a command of your view model when the user clicks the button.

C# Markup works on every platform that .NET MAUI supports. You can write some pages with C# Markup and others in XAML. With [.NET Hot Reload](dotnet-hot-reload.md), you can change a page while the app runs. To see the change, open the page again, or add a hot reload handler that does it for you.

## NuGet package

C# Markup is in the `CommunityToolkit.Maui.Markup` NuGet package. Add it to your project, and call `UseMauiCommunityToolkitMarkup` in *MauiProgram.cs*:

```csharp
using CommunityToolkit.Maui.Markup;

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        MauiAppBuilder builder = MauiApp.CreateBuilder();
        builder
            .UseMauiApp<App>()
            .UseMauiCommunityToolkitMarkup();

        return builder.Build();
    }
}
```

Every file that uses the methods needs `using CommunityToolkit.Maui.Markup;` at the top. For the whole project, write `global using CommunityToolkit.Maui.Markup;` in one file. When the compiler doesn't find a method such as `Center`, check this line first.

For more, see [Get started](../get-started.md?tabs=CommunityToolkitMauiMarkup).

## Show your page

To show the page when the app starts, create it in `CreateWindow` of your `App` class:

```csharp
public partial class App : Application
{
    // Keep the constructor of your App class.

    protected override Window CreateWindow(IActivationState? activationState)
    {
        return new Window(new SignInPage(new SignInViewModel()));
    }
}
```

When your app uses *AppShell.xaml*, name the page there instead: `ContentTemplate="{DataTemplate local:SignInPage}"`. Then register the view model in *MauiProgram.cs* with `builder.Services.AddTransient<SignInViewModel>()`, so that the page gets it.

## Controls, layouts and pages

Each page starts with a finished sample, and lists all properties of the control and how to set them in C# Markup.

| For | Pages |
| --- | ----- |
| Text | [Label](controls/label.md) |
| Text that the user types | [Entry](controls/entry.md), [Editor](controls/editor.md), [SearchBar](controls/searchbar.md) |
| Buttons | [Button](controls/button.md), [ImageButton](controls/imagebutton.md) |
| Choosing a value | [Switch](controls/switch.md), [CheckBox](controls/checkbox.md), [RadioButton](controls/radiobutton.md), [Slider](controls/slider.md), [Stepper](controls/stepper.md), [Picker](controls/picker.md), [DatePicker](controls/datepicker.md), [TimePicker](controls/timepicker.md) |
| Lists | [CollectionView](controls/collectionview.md), [CarouselView](controls/carouselview.md), [IndicatorView](controls/indicatorview.md), [BindableLayout](layouts/bindablelayout.md) |
| Data templates and template selectors | [Data templates](data-templates.md) |
| Pull to refresh and swipe | [RefreshView](controls/refreshview.md), [SwipeView](controls/swipeview.md) |
| Images and drawings | [Image](controls/image.md), [Shapes](controls/shapes.md), [BoxView](controls/boxview.md), [GraphicsView](controls/graphicsview.md) |
| Progress | [ActivityIndicator](controls/activityindicator.md), [ProgressBar](controls/progressbar.md) |
| Web content | [WebView](controls/webview.md), [HybridWebView](controls/hybridwebview.md) |
| A frame or scrolling around other views | [Border](controls/border.md), [ContentView](controls/contentview.md), [ScrollView](controls/scrollview.md) |
| Layouts | [Grid](layouts/grid.md), [VerticalStackLayout](layouts/verticalstacklayout.md), [HorizontalStackLayout](layouts/horizontalstacklayout.md), [StackLayout](layouts/stacklayout.md), [FlexLayout](layouts/flexlayout.md), [AbsoluteLayout](layouts/absolutelayout.md) |
| Pages | [ContentPage](pages/contentpage.md) |
| Your own controls and controls of other libraries | [Your own and third-party controls](custom-controls.md), [Generate methods for any control](generate-markup-extensions.md) |

<a id="extensions"></a>

## Find a method

These tables show what you can set with C# Markup, and which method does it. Some methods have a shorter name than the .NET MAUI property: `WidthRequest` is `Width`, and `HorizontalOptions` is `Start`, `CenterHorizontal`, `End` or `FillHorizontal`.

A few methods need one more line at the top of the file:

- `Left`, `Right`, `TextLeft` and `TextRight`: `using CommunityToolkit.Maui.Markup.LeftToRight;`, or [`RightToLeft`](size-and-position.md#righttoleft) for a language that reads from right to left
- `Auto`, `Star`, `Stars`, `Repeat`, `All`, `Last`, `Rows.Define` and `Columns.Define`: `using static CommunityToolkit.Maui.Markup.GridRowsColumns;`

A .NET MAUI property that isn't in the tables has no method. See [Set a property that has no method](assign-and-invoke.md#set-a-property-that-has-no-method). For the properties of your own controls and controls of other libraries, see [Generate methods for any control](generate-markup-extensions.md).

### Content of layouts, pages and other views

| To set | .NET MAUI property | In C# Markup | Page |
| ------ | ------------------ | ------------ | ---- |
| Views of a layout | `Children` | `Children` | [VerticalStackLayout](layouts/verticalstacklayout.md) and the other layouts |
| The one view of a page or container | `Content` | `Content` | [ContentPage](pages/contentpage.md), [ContentView](controls/contentview.md), [Border](controls/border.md), [ScrollView](controls/scrollview.md) |
| Space between the views of a stack layout | `Spacing` | `Spacing` | [Size, margin and position](size-and-position.md#spacing) |
| Direction of a `StackLayout` | `Orientation` | `Orientation` | [StackLayout](layouts/stacklayout.md) |
| Arrangement of a `FlexLayout` | `Direction`, `Wrap`, `JustifyContent`, `AlignItems`, `AlignContent` | `Direction`, `Wrap`, `JustifyContent`, `AlignItems`, `AlignContent` | [FlexLayout](layouts/flexlayout.md) |
| Template that draws a view or a page | `ControlTemplate` | `ControlTemplate` | [ContentView](controls/contentview.md), [ContentPage](pages/contentpage.md), [RadioButton](controls/radiobutton.md) |
| Scroll direction of a `ScrollView` | `Orientation` | `Orientation` | [ScrollView](controls/scrollview.md) |
| Scroll bars of a `ScrollView` | `HorizontalScrollBarVisibility`, `VerticalScrollBarVisibility` | `HorizontalScrollBarVisibility`, `VerticalScrollBarVisibility`, `ScrollBarVisibility` | [ScrollView](controls/scrollview.md) |
| Stay clear of the notch, system bars and keyboard | `SafeAreaEdges` | `SafeAreaEdges` | [Size, margin and position](size-and-position.md#safe-area) |
| Cut off what's outside a layout | `IsClippedToBounds` | `IsClippedToBounds` | [Colors, visibility and transforms](appearance.md#isclippedtobounds) |

### Size and position

| To set | .NET MAUI property | In C# Markup | Page |
| ------ | ------------------ | ------------ | ---- |
| Width and height | `WidthRequest`, `HeightRequest` | `Width`, `Height`, `Size` | [Size, margin and position](size-and-position.md) |
| Smallest width and height | `MinimumWidthRequest`, `MinimumHeightRequest` | `MinWidth`, `MinHeight`, `MinSize` | [Size, margin and position](size-and-position.md) |
| Space around a view | `Margin` | `Margin`, `Margins` | [Size, margin and position](size-and-position.md) |
| Space inside a view | `Padding` | `Padding`, `Paddings` | [Size, margin and position](size-and-position.md) |
| Horizontal position | `HorizontalOptions` | `Start`, `CenterHorizontal`, `End`, `FillHorizontal` | [Size, margin and position](size-and-position.md) |
| Vertical position | `VerticalOptions` | `Top`, `CenterVertical`, `Bottom`, `FillVertical` | [Size, margin and position](size-and-position.md) |
| Both positions | `HorizontalOptions`, `VerticalOptions` | `Center`, `Fill` | [Size, margin and position](size-and-position.md) |
| Left or right side | `HorizontalOptions` | `Left`, `Right` | [Size, margin and position](size-and-position.md) |
| Right-to-left layout | `FlowDirection` | `FlowDirection` | [Size, margin and position](size-and-position.md) |
| Rows and columns of a `Grid` | `RowDefinitions`, `ColumnDefinitions` | `RowDefinitions`, `ColumnDefinitions`, `Repeat` | [Grid](layouts/grid.md) |
| Space between rows and columns of a `Grid` | `RowSpacing`, `ColumnSpacing` | `RowSpacing`, `ColumnSpacing`, `Spacing` | [Grid](layouts/grid.md) |
| Cell of a `Grid` | `Grid.Row`, `Grid.Column` | `Row`, `Column` | [Grid](layouts/grid.md) |
| Several cells of a `Grid` | `Grid.RowSpan`, `Grid.ColumnSpan` | `RowSpan`, `ColumnSpan` | [Grid](layouts/grid.md) |
| Place in a `FlexLayout` | `FlexLayout.Grow` and others | `Grow`, `Shrink`, `Basis`, `BasisPercentage`, `Order`, `AlignSelf` | [FlexLayout](layouts/flexlayout.md) |
| Place in an `AbsoluteLayout` | `AbsoluteLayout.LayoutBounds`, `AbsoluteLayout.LayoutFlags` | `LayoutBounds`, `LayoutFlags`, `ClearLayoutFlags` | [AbsoluteLayout](layouts/absolutelayout.md) |

### Text

| To set | .NET MAUI property | In C# Markup | Page |
| ------ | ------------------ | ------------ | ---- |
| Text | `Text` | `Text` | [Text and fonts](text-and-fonts.md) |
| Text color | `TextColor` | `TextColor`, or a second value in `Text` | [Text and fonts](text-and-fonts.md) |
| Font size | `FontSize` | `FontSize`, `Font` | [Text and fonts](text-and-fonts.md) |
| Bold or italic text | `FontAttributes` | `Bold`, `Italic`, `Font` | [Text and fonts](text-and-fonts.md) |
| Font | `FontFamily` | `Font` | [Text and fonts](text-and-fonts.md) |
| Horizontal text alignment | `HorizontalTextAlignment` | `TextStart`, `TextCenterHorizontal`, `TextEnd`, `TextJustify`, `TextLeft`, `TextRight` | [Text and fonts](text-and-fonts.md) |
| Vertical text alignment | `VerticalTextAlignment` | `TextTop`, `TextCenterVertical`, `TextBottom` | [Text and fonts](text-and-fonts.md) |
| Both text alignments | `HorizontalTextAlignment`, `VerticalTextAlignment` | `TextCenter` | [Text and fonts](text-and-fonts.md) |
| Text with several styles | `FormattedText` | `FormattedText` | [Label](controls/label.md) |
| Placeholder and its color | `Placeholder`, `PlaceholderColor` | `Placeholder`, `PlaceholderColor` | [Entry](controls/entry.md) |

### Colors and look

| To set | .NET MAUI property | In C# Markup | Page |
| ------ | ------------------ | ------------ | ---- |
| Background | `BackgroundColor`, `Background` | `BackgroundColor`, `Background` | [Colors, visibility and transforms](appearance.md) |
| Hide or disable a view | `IsVisible`, `IsEnabled` | `IsVisible`, `IsEnabled` | [Colors, visibility and transforms](appearance.md) |
| Transparency | `Opacity` | `Opacity` | [Colors, visibility and transforms](appearance.md) |
| Let taps through | `InputTransparent`, `CascadeInputTransparent` of a layout, `ScrollView` or `ContentView` | `InputTransparent`, `CascadeInputTransparent` | [Colors, visibility and transforms](appearance.md) |
| Show only a part of a view, such as a circle | `Clip` | `Clip` | [Colors, visibility and transforms](appearance.md) |
| Which view is in front | `ZIndex` | `ZIndex` | [Colors, visibility and transforms](appearance.md) |
| Rotation | `Rotation`, `RotationX`, `RotationY` | `Rotation`, `RotationX`, `RotationY` | [Colors, visibility and transforms](appearance.md) |
| Scale | `Scale`, `ScaleX`, `ScaleY` | `Scale`, `ScaleX`, `ScaleY` | [Colors, visibility and transforms](appearance.md) |
| Move a view | `TranslationX`, `TranslationY` | `TranslationX`, `TranslationY` | [Colors, visibility and transforms](appearance.md) |
| Center of a rotation or scale | `AnchorX`, `AnchorY` | `AnchorX`, `AnchorY`, `Anchor` | [Colors, visibility and transforms](appearance.md) |
| Style | `Style` | `Style`, `Style<T>` | [Styles](styles.md) |
| Values for the light and dark theme | Any property | `AppThemeBinding` | [Light and dark theme](theming.md) |
| Values from the resources | Any property | `DynamicResource`, `DynamicResources`, `RemoveDynamicResources` | [Resources](resources.md) |

### Images and lists

| To set | .NET MAUI property | In C# Markup | Page |
| ------ | ------------------ | ------------ | ---- |
| Image | `Source`, `Aspect`, `IsOpaque` | `Source`, `Aspect`, `IsOpaque` | [Image](controls/image.md) |
| Items of a list and their look | `ItemsSource`, `ItemTemplate` | `ItemsSource`, `ItemTemplate` | [CollectionView](controls/collectionview.md), [CarouselView](controls/carouselview.md) |
| A different look for different items | `ItemTemplate` with a `DataTemplateSelector` | `TemplateSelector<TItem>`, `ItemTemplateSelector`, `FuncDataTemplateSelector<TItem>` | [Data templates](data-templates.md#choose-a-template-for-each-item) |
| A template that creates your own view or page | `new DataTemplate(typeof(...))` | `DataTemplate<T>` | [Data templates](data-templates.md#template-for-a-type) |
| Values and bindings on what a `DataTemplate` creates | Any bindable property | `Set`, `Bind` | [Data templates](data-templates.md#set-values-on-a-template) |
| Layout of the items | `ItemsLayout` | `VerticalList`, `HorizontalList`, `VerticalGrid`, `HorizontalGrid`, `ItemsLayout` | [CollectionView](controls/collectionview.md#layout), [CarouselView](controls/carouselview.md#layout) |
| Space and snap points of an item layout | `ItemSpacing`, `Span`, `VerticalItemSpacing`, `HorizontalItemSpacing`, `SnapPointsType`, `SnapPointsAlignment` | `ItemSpacing`, `Span`, `VerticalItemSpacing`, `HorizontalItemSpacing`, `SnapPointsType`, `SnapPointsAlignment` | [CollectionView](controls/collectionview.md#layout) |
| Header and footer of a list | `Header`, `Footer`, `HeaderTemplate`, `FooterTemplate` | `Header`, `Footer`, `HeaderTemplate`, `FooterTemplate` | [CollectionView](controls/collectionview.md#header-and-footer) |
| Faster long lists | `ItemSizingStrategy` | `ItemSizingStrategy` | [CollectionView](controls/collectionview.md#item-template) |
| Selection of a list | `SelectionMode`, `SelectedItem`, `SelectedItems`, `SelectionChangedCommand` | `SelectionMode`, `SelectedItem`, `SelectedItems`, `SelectionChangedCommand`, `SelectionChangedCommandParameter`, `BindCommand` | [CollectionView](controls/collectionview.md#selection) |
| Groups and reordering | `IsGrouped`, `GroupHeaderTemplate`, `GroupFooterTemplate`, `CanReorderItems`, `CanMixGroups` | `IsGrouped`, `GroupHeaderTemplate`, `GroupFooterTemplate`, `CanReorderItems`, `CanMixGroups` | [CollectionView](controls/collectionview.md#grouping) |
| Current item of a carousel | `CurrentItem`, `Position` and their commands | `CurrentItem`, `Position`, `CurrentItemChangedCommand`, `PositionChangedCommand`, `CurrentItemChangedCommandParameter`, `PositionChangedCommandParameter` | [CarouselView](controls/carouselview.md#current-item) |
| Swiping of a carousel | `Loop`, `PeekAreaInsets`, `IsSwipeEnabled`, `IsBounceEnabled`, `IsScrollAnimated` | `Loop`, `PeekAreaInsets`, `IsSwipeEnabled`, `IsBounceEnabled`, `IsScrollAnimated` | [CarouselView](controls/carouselview.md#swiping-and-scrolling) |
| Dots of a carousel | `CarouselView.IndicatorView` | `IndicatorView`, `LinkTo` | [IndicatorView](controls/indicatorview.md) |
| Look and number of the dots | `IndicatorColor`, `SelectedIndicatorColor`, `IndicatorSize`, `IndicatorsShape`, `MaximumVisible`, `HideSingle`, `IndicatorTemplate`, `ItemsSource`, `Count`, `Position` | The same names | [IndicatorView](controls/indicatorview.md) |
| What an empty list shows | `EmptyView`, `EmptyViewTemplate` | `EmptyView`, `EmptyViewTemplate` | [CollectionView](controls/collectionview.md) |
| Load more items while scrolling | `RemainingItemsThreshold` | `RemainingItemsThreshold`, `RemainingItemsThresholdReachedCommand`, `RemainingItemsThresholdReachedCommandParameter` | [CollectionView](controls/collectionview.md) |
| Scroll position after new items | `ItemsUpdatingScrollMode` | `ItemsUpdatingScrollMode` | [CollectionView](controls/collectionview.md) |
| Scroll bars of a list | `HorizontalScrollBarVisibility`, `VerticalScrollBarVisibility` | `HorizontalScrollBarVisibility`, `VerticalScrollBarVisibility`, `ScrollBarVisibility` | [CollectionView](controls/collectionview.md) |
| Items of a layout | `BindableLayout.ItemsSource` and others | `ItemsSource`, `ItemTemplate`, `ItemTemplateSelector`, `EmptyView`, `EmptyViewTemplate` | [BindableLayout](layouts/bindablelayout.md) |

### Bindings, commands and events

| You want to | In C# Markup | Page |
| ----------- | ------------ | ---- |
| Bind a property to a view model or to another control | `Bind`, `RemoveTypedBinding` | [Bindings](bindings.md) |
| Run a command when the user clicks a button | `BindCommand` | [Commands](commands.md) |
| Handle an event | `On<Event>` such as `OnClicked` and `OnTextChanged`, `Invoke` for an event without one | [Events](events.md) |
| React to a tap or swipe | `BindTapGesture`, `TapGesture`, `BindSwipeGesture`, `SwipeGesture` | [Gestures](gestures.md) |
| Move or zoom with the fingers | `PanGesture`, `PinchGesture` | [Gestures](gestures.md) |
| Set any bindable property, also an attached one | `Set` | [Generate methods for any control](generate-markup-extensions.md#set-any-bindable-property) |
| Keep a control in a variable | `Assign` | [Assign, Invoke and Behaviors](assign-and-invoke.md) |
| Add a behavior or an effect | `Behaviors`, `Effects` | [Assign, Invoke and Behaviors](assign-and-invoke.md) |

### Accessibility and UI tests

| To set | .NET MAUI property | In C# Markup | Page |
| ------ | ------------------ | ------------ | ---- |
| Text for screen readers | `SemanticProperties.Description`, `SemanticProperties.Hint` | `SemanticDescription`, `SemanticHint` | [Accessibility](accessibility.md) |
| Heading for screen readers | `SemanticProperties.HeadingLevel` | `SemanticHeadingLevel` | [Accessibility](accessibility.md) |
| Hide from screen readers | `AutomationProperties.IsInAccessibleTree`, `AutomationProperties.ExcludedWithChildren` | `AutomationIsInAccessibleTree`, `AutomationExcludedWithChildren` | [Accessibility](accessibility.md) |
| Name for UI tests | `AutomationId` | `AutomationId` | [Accessibility](accessibility.md) |

## Converters

These converters change a value on its way from the view model to the control. You write them as a lambda.

| Converter | Use it to |
| --------- | --------- |
| [`FuncConverter`](converters/func-converter.md) | Convert the value of one binding |
| [`FuncMultiConverter`](converters/func-multi-converter.md) | Make one value from several bindings |

For a single binding, you often don't need them: [`Bind`](bindings.md#inline-conversion) takes the lambda directly.

## Reference

- [Diagnostics](diagnostics.md): the messages that C# Markup reports when you build, and how to fix them
- [Obsolete APIs](obsoletions.md): what to use instead of them

## Examples

The [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/tree/main/samples/CommunityToolkit.Maui.Markup.Sample) is a complete news app that is built with C# Markup.

## API

You can find the source code for C# Markup over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup).

## See also

- [Controls in .NET MAUI](/dotnet/maui/user-interface/controls/)
- [Data binding in .NET MAUI](/dotnet/maui/fundamentals/data-binding/)

## Moved from this page

- <a id="bindings"></a>Bindings: see [Bindings](bindings.md)
- <a id="sizing"></a>Sizing: see [Size, margin and position](size-and-position.md)
- <a id="in-depth-example"></a>In-depth example with a `Grid`: see [Grid](layouts/grid.md)
