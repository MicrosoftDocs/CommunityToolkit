---
title: C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Build .NET MAUI pages in C#, without XAML. See a finished page, find the C# Markup method for a property, and find the page about each control, layout and topic.
ms.date: 01/01/2027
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

                new Entry()
                    .Placeholder("Email address")
                    .Keyboard(Keyboard.Email)
                    .BindTwoWay(Entry.TextProperty, static (SignInViewModel vm) => vm.Email),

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
- Properties without a method, such as `RefreshColor` of a `RefreshView`, go in the braces after `new`. When you set a property in the braces that has a method, the editor can suggest the method and convert your code, see [`MCTM007`](diagnostics.md#mctm007).
- [`BindTwoWay`](bindings.md#two-way-binding) connects a control to your view model. It shows the value, and writes back what the user types. For a value that the user doesn't change, such as the text of a label, use [`Bind`](bindings.md).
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

To set the title and size of the window, see [Window](pages/window.md).

When your app uses *AppShell.xaml*, name the page there instead: `ContentTemplate="{DataTemplate local:SignInPage}"`. Then register the view model in *MauiProgram.cs* with `builder.Services.AddTransient<SignInViewModel>()`, so that the page gets it. When you write your [`Shell`](pages/shell.md) in C#, name the page with `ContentTemplate<SignInPage>()`.

## Controls, layouts and pages

Each page starts with a finished sample, and lists all properties of the control and how to set them in C# Markup.

| For | Pages |
| --- | ----- |
| Text | [Label](controls/label.md) |
| Text that the user types | [Entry](controls/entry.md), [Editor](controls/editor.md), [SearchBar](controls/searchbar.md), [SearchHandler](controls/searchhandler.md) |
| Buttons | [Button](controls/button.md), [ImageButton](controls/imagebutton.md) |
| Choosing a value | [Switch](controls/switch.md), [CheckBox](controls/checkbox.md), [RadioButton](controls/radiobutton.md), [Slider](controls/slider.md), [Stepper](controls/stepper.md), [Picker](controls/picker.md), [DatePicker](controls/datepicker.md), [TimePicker](controls/timepicker.md) |
| Lists | [CollectionView](controls/collectionview.md), [CarouselView](controls/carouselview.md), [IndicatorView](controls/indicatorview.md), [BindableLayout](layouts/bindablelayout.md) |
| Data templates and template selectors | [Data templates](data-templates.md) |
| Pull to refresh and swipe | [RefreshView](controls/refreshview.md), [SwipeView](controls/swipeview.md) |
| Images and drawings | [Image](controls/image.md), [Shapes](controls/shapes.md), [BoxView](controls/boxview.md), [GraphicsView](controls/graphicsview.md) |
| Colors and gradients | [Brushes and gradients](brushes.md) |
| Progress | [ActivityIndicator](controls/activityindicator.md), [ProgressBar](controls/progressbar.md) |
| Web content | [WebView](controls/webview.md), [HybridWebView](controls/hybridwebview.md) |
| A frame or scrolling around other views | [Border](controls/border.md), [ContentView](controls/contentview.md), [ScrollView](controls/scrollview.md) |
| Layouts | [Grid](layouts/grid.md), [VerticalStackLayout](layouts/verticalstacklayout.md), [HorizontalStackLayout](layouts/horizontalstacklayout.md), [StackLayout](layouts/stacklayout.md), [FlexLayout](layouts/flexlayout.md), [AbsoluteLayout](layouts/absolutelayout.md) |
| Pages | [ContentPage](pages/contentpage.md), [NavigationPage](pages/navigationpage.md), [TabbedPage](pages/tabbedpage.md), [FlyoutPage](pages/flyoutpage.md) |
| Shell apps | [Shell](pages/shell.md), [Shell navigation](pages/shell-navigation.md), [SearchHandler](controls/searchhandler.md) |
| The window, its bars and menus | [Window](pages/window.md), [TitleBar](controls/titlebar.md), [Toolbar](pages/toolbar.md), [Menus](pages/menus.md) |
| Your own controls and controls of other libraries | [Your own and third-party controls](custom-controls.md), [Generate methods for any control](generate-markup-extensions.md) |

<a id="extensions"></a>

## Find a method

These tables show what you can set with C# Markup, and which method does it. Some methods have a shorter name than the .NET MAUI property: `WidthRequest` is `Width`, and `HorizontalOptions` is `Start`, `CenterHorizontal`, `End` or `FillHorizontal`.

A few methods need one more line at the top of the file:

- `Left`, `Right`, `TextLeft` and `TextRight`: `using CommunityToolkit.Maui.Markup.LeftToRight;`, or [`RightToLeft`](size-and-position.md#righttoleft) for a language that reads from right to left
- `OnPlatform`, `OnIdiom` and `StaticResource<T>`: `using static CommunityToolkit.Maui.Markup.MarkupValues;`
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
| Largest width and height | `MaximumWidthRequest`, `MaximumHeightRequest` | `MaxWidth`, `MaxHeight`, `MaxSize` | [Size, margin and position](size-and-position.md) |
| Space around a view | `Margin` | `Margin`, `Margins` | [Size, margin and position](size-and-position.md) |
| Space inside a view | `Padding` | `Padding`, `Paddings` | [Size, margin and position](size-and-position.md) |
| Horizontal position | `HorizontalOptions` | `Start`, `CenterHorizontal`, `End`, `FillHorizontal` | [Size, margin and position](size-and-position.md) |
| Vertical position | `VerticalOptions` | `Top`, `CenterVertical`, `Bottom`, `FillVertical` | [Size, margin and position](size-and-position.md) |
| Both positions | `HorizontalOptions`, `VerticalOptions` | `Center`, `Fill` | [Size, margin and position](size-and-position.md) |
| Left or right side | `HorizontalOptions` | `Left`, `Right` | [Size, margin and position](size-and-position.md) |
| A position that your code computes | `HorizontalOptions`, `VerticalOptions` | `HorizontalOptions`, `VerticalOptions` | [Size, margin and position](size-and-position.md#horizontaloptions-and-verticaloptions) |
| Right-to-left layout | `FlowDirection` | `FlowDirection` | [Size, margin and position](size-and-position.md) |
| Rows and columns of a `Grid` | `RowDefinitions`, `ColumnDefinitions` | `RowDefinitions`, `ColumnDefinitions`, `Repeat` | [Grid](layouts/grid.md) |
| Space between rows and columns of a `Grid` | `RowSpacing`, `ColumnSpacing` | `RowSpacing`, `ColumnSpacing`, `Spacing` | [Grid](layouts/grid.md) |
| Cell of a `Grid` | `Grid.Row`, `Grid.Column` | `Row`, `Column` | [Grid](layouts/grid.md) |
| Several cells of a `Grid` | `Grid.RowSpan`, `Grid.ColumnSpan` | `RowSpan`, `ColumnSpan` | [Grid](layouts/grid.md) |
| Place in a `FlexLayout` | `FlexLayout.Grow` and others | `Grow`, `Shrink`, `Basis`, `BasisPercentage`, `Order`, `AlignSelf` | [FlexLayout](layouts/flexlayout.md) |
| Place in an `AbsoluteLayout` | `AbsoluteLayout.LayoutBounds`, `AbsoluteLayout.LayoutFlags` | `LayoutBounds`, `LayoutFlags`, `ClearLayoutFlags` | [AbsoluteLayout](layouts/absolutelayout.md) |

### Pages, navigation bars, tabs and flyouts

| To set | .NET MAUI property | In C# Markup | Page |
| ------ | ------------------ | ------------ | ---- |
| Title of a page | `Title` | `Title` | [ContentPage](pages/contentpage.md), [NavigationPage](pages/navigationpage.md) |
| Icon of a page's tab | `IconImageSource` | `IconImageSource` | [TabbedPage](pages/tabbedpage.md#tabs) |
| Image behind a page | `BackgroundImageSource` | `BackgroundImageSource` | [ContentPage](pages/contentpage.md#colors) |
| Hide the keyboard on a tap outside an input | `HideSoftInputOnTapped` | `HideSoftInputOnTapped` | [ContentPage](pages/contentpage.md#keyboard-and-safe-area) |
| Colors of the navigation bar | `BarBackgroundColor`, `BarBackground`, `BarTextColor`, `NavigationPage.IconColor` | `BarBackgroundColor`, `BarBackground`, `BarTextColor`, `NavigationPageIconColor` | [NavigationPage](pages/navigationpage.md#colors) |
| View or icon in the navigation bar | `NavigationPage.TitleView`, `NavigationPage.TitleIconImageSource` | `NavigationPageTitleView`, `NavigationPageTitleIconImageSource` | [NavigationPage](pages/navigationpage.md#title-view-and-icon) |
| Hide the navigation bar or the back button | `NavigationPage.HasNavigationBar`, `NavigationPage.HasBackButton` | `NavigationPageHasNavigationBar`, `NavigationPageHasBackButton` | [NavigationPage](pages/navigationpage.md#disable-or-hide) |
| Texts of the back button | `NavigationPage.BackButtonTitle`, `NavigationPage.BackButtonAccessibilityLabel` | `NavigationPageBackButtonTitle`, `NavigationPageBackButtonAccessibilityLabel` | [NavigationPage](pages/navigationpage.md#back-button) |
| Tabs | `Children`, `ItemsSource`, `ItemTemplate` | `Children`, `ItemsSource`, `ItemTemplate` | [TabbedPage](pages/tabbedpage.md#tabs) |
| Tab that is open | `CurrentPage`, `SelectedItem` | `CurrentPage`, `SelectedItem` | [TabbedPage](pages/tabbedpage.md#open-tab) |
| Colors of the tab bar | `BarBackgroundColor`, `BarBackground`, `BarTextColor`, `SelectedTabColor`, `UnselectedTabColor` | `BarBackgroundColor`, `BarBackground`, `BarTextColor`, `SelectedTabColor`, `UnselectedTabColor` | [TabbedPage](pages/tabbedpage.md#colors) |
| Badge of a tab | `TabbedPage.BadgeText`, `TabbedPage.BadgeColor`, `TabbedPage.BadgeTextColor` | `TabbedPageBadgeText`, `TabbedPageBadgeColor`, `TabbedPageBadgeTextColor` | [TabbedPage](pages/tabbedpage.md#badges) |
| Menu and detail page of a `FlyoutPage` | `Flyout`, `Detail` | `Flyout`, `Detail` | [FlyoutPage](pages/flyoutpage.md#flyout-and-detail) |
| Open the menu, and where it shows | `IsPresented`, `IsGestureEnabled`, `FlyoutLayoutBehavior` | `IsPresented`, `IsGestureEnabled`, `FlyoutLayoutBehavior` | [FlyoutPage](pages/flyoutpage.md#open-and-close) |

### Shell apps

| To set | .NET MAUI property | In C# Markup | Page |
| ------ | ------------------ | ------------ | ---- |
| Tabs and flyout entries | `Items`, `CurrentItem` | `Items`, `CurrentItem` | [Shell](pages/shell.md#tabs) |
| Page of a tab | `Content`, `ContentTemplate` | `Content`, `ContentTemplate` | [Shell](pages/shell.md#tabs) |
| Title and icons of a tab | `Title`, `Icon`, `FlyoutIcon` | `Title`, `Icon`, `FlyoutIcon` | [Shell](pages/shell.md#tabs) |
| Badge of a tab | `BadgeText`, `BadgeColor`, `BadgeTextColor` | `BadgeText`, `BadgeColor`, `BadgeTextColor` | [Shell](pages/shell.md#badges) |
| Hide or disable a tab or entry | `IsVisible`, `IsEnabled`, `FlyoutItemIsVisible`, `Shell.FlyoutItemIsVisible` | `IsVisible`, `IsEnabled`, `FlyoutItemIsVisible`, `ShellFlyoutItemIsVisible` | [Shell](pages/shell.md#disable-or-hide) |
| The flyout menu | `FlyoutBehavior`, `FlyoutIsPresented`, `FlyoutDisplayOptions`, `FlyoutIcon`, `FlyoutWidth`, `FlyoutHeight`, `Shell.FlyoutBehavior`, `Shell.FlyoutWidth`, `Shell.FlyoutHeight` | `FlyoutBehavior`, `FlyoutIsPresented`, `FlyoutDisplayOptions`, `FlyoutIcon`, `FlyoutWidth`, `FlyoutHeight`, `ShellFlyoutBehavior`, `ShellFlyoutWidth`, `ShellFlyoutHeight` | [Shell](pages/shell.md#flyout-menu) |
| Header, footer and content of the flyout | `FlyoutHeader`, `FlyoutFooter`, `FlyoutContent`, their templates, `FlyoutHeaderBehavior`, `FlyoutVerticalScrollMode` | `FlyoutHeader`, `FlyoutFooter`, `FlyoutContent`, `FlyoutHeaderTemplate`, `FlyoutFooterTemplate`, `FlyoutContentTemplate`, `FlyoutHeaderBehavior`, `FlyoutVerticalScrollMode` | [Shell](pages/shell.md#flyout-menu) |
| Rows of the flyout | `ItemTemplate`, `MenuItemTemplate`, `Shell.ItemTemplate`, `Shell.MenuItemTemplate` | `ItemTemplate`, `MenuItemTemplate`, `ShellItemTemplate`, `ShellMenuItemTemplate` | [Shell](pages/shell.md#look-of-the-rows) |
| Menu items below a flyout entry | `MenuItems` | `MenuItems` | [Shell](pages/shell.md#flyout-menu) |
| Colors of the flyout | `FlyoutBackgroundColor`, `FlyoutBackground`, `FlyoutBackgroundImage`, `FlyoutBackgroundImageAspect`, `FlyoutBackdrop`, `Shell.FlyoutBackdrop` | `FlyoutBackgroundColor`, `FlyoutBackground`, `FlyoutBackgroundImage`, `FlyoutBackgroundImageAspect`, `FlyoutBackdrop`, `ShellFlyoutBackdrop` | [Shell](pages/shell.md#colors) |
| Colors of the navigation bar and tab bar | `Shell.BackgroundColor`, `Shell.ForegroundColor`, `Shell.TitleColor`, `Shell.TabBarBackgroundColor` and others | `ShellBackgroundColor`, `ShellBackground`, `ShellForegroundColor`, `ShellTitleColor`, `ShellUnselectedColor`, `ShellDisabledColor`, `ShellTabBarBackgroundColor`, `ShellTabBarForegroundColor`, `ShellTabBarTitleColor`, `ShellTabBarUnselectedColor`, `ShellTabBarDisabledColor` | [Shell](pages/shell.md#colors) |
| Title view, and show or hide the bars | `Shell.TitleView`, `Shell.NavBarIsVisible`, `Shell.NavBarHasShadow`, `Shell.NavBarVisibilityAnimationEnabled`, `Shell.TabBarIsVisible` | `ShellTitleView`, `ShellNavBarIsVisible`, `ShellNavBarHasShadow`, `ShellNavBarVisibilityAnimationEnabled`, `ShellTabBarIsVisible` | [Shell](pages/shell.md#navigation-bar) |
| Routes | `Route`, `Routing.RegisterRoute` | `Route`, `RegisterRoute` | [Shell navigation](pages/shell-navigation.md#routes) |
| Parameters for a page | `QueryString`, `QueryParameters`, `Name`, `Value` | `QueryString`, `QueryParameter`, `QueryParameters`, `Name`, `Value` | [Shell navigation](pages/shell-navigation.md#parameters) |
| Back button | `Shell.BackButtonBehavior`, `IconOverride`, `TextOverride`, `AccessibilityLabel`, `IsVisible`, `IsEnabled`, `Command`, `CommandParameter` | `ShellBackButtonBehavior`, `IconOverride`, `TextOverride`, `AccessibilityLabel`, `IsVisible`, `IsEnabled`, `Command`, `CommandParameter`, `BindCommand` | [Shell navigation](pages/shell-navigation.md#back-button) |
| Modal page | `Shell.PresentationMode` | `ShellPresentationMode` | [Shell navigation](pages/shell-navigation.md#modal-pages) |
| Search box of a page | `Shell.SearchHandler`, `IsSearchEnabled`, `SearchBoxVisibility` | `ShellSearchHandler`, `IsSearchEnabled`, `SearchBoxVisibility` | [SearchHandler](controls/searchhandler.md#on-a-page) |
| Command of a search box | `Command`, `CommandParameter` | `Command`, `CommandParameter`, `BindCommand` | [SearchHandler](controls/searchhandler.md#commands) |
| Search results | `Query`, `ItemsSource`, `ItemTemplate`, `ShowsResults` | `Query`, `ItemsSource`, `ItemTemplate`, `ShowsResults`, `OnQueryChanged` | [SearchHandler](controls/searchhandler.md#search-results) |
| Icons and extra button of a search box | `QueryIcon`, `ClearIcon`, `ClearPlaceholderIcon`, `ClearPlaceholderCommand`, `ClearPlaceholderCommandParameter`, `ClearPlaceholderEnabled` | `QueryIcon`, `ClearIcon`, `ClearPlaceholderIcon`, `ClearPlaceholderCommand`, `ClearPlaceholderCommandParameter`, `ClearPlaceholderEnabled` | [SearchHandler](controls/searchhandler.md#icons-and-extra-button) |
| Names of the icons for Android's screen reader | `QueryIconName`, `QueryIconHelpText`, `ClearIconName`, `ClearIconHelpText`, `ClearPlaceholderName`, `ClearPlaceholderHelpText` | The same names | [SearchHandler](controls/searchhandler.md#accessibility-and-ui-tests) |

### Window, title bar and app theme

| To set | .NET MAUI property | In C# Markup | Page |
| ------ | ------------------ | ------------ | ---- |
| Title of a window | `Title` | `Title` | [Window](pages/window.md) |
| Page of a window, and its reading direction | `Page`, `FlowDirection` | `Page`, `FlowDirection` | [Window](pages/window.md) |
| Size of a window | `Width`, `Height` | `Width`, `Height`, `Size` | [Window](pages/window.md) |
| Position of a window | `X`, `Y` | `X`, `Y`, `CenterOnScreen` | [Window](pages/window.md) |
| Smallest and largest size of a window | `MinimumWidth`, `MinimumHeight`, `MaximumWidth`, `MaximumHeight` | `MinWidth`, `MinHeight`, `MinSize`, `MaxWidth`, `MaxHeight`, `MaxSize` | [Window](pages/window.md) |
| Minimize and maximize buttons | `IsMinimizable`, `IsMaximizable` | `IsMinimizable`, `IsMaximizable` | [Window](pages/window.md) |
| Status bar icons on Android and iOS | `StatusBarTheme` | `StatusBarTheme` | [Window](pages/window.md) |
| Your own title bar | `Window.TitleBar` | `TitleBar` | [TitleBar](controls/titlebar.md) |
| Icon and texts of a title bar | `Icon`, `Title`, `Subtitle` | `Icon`, `Title`, `Subtitle` | [TitleBar](controls/titlebar.md) |
| Views in a title bar | `LeadingContent`, `Content`, `TrailingContent` | `LeadingContent`, `Content`, `TrailingContent` | [TitleBar](controls/titlebar.md) |
| Look of the title and subtitle | `ForegroundColor`, `TitleFontAttributes` | `ForegroundColor`, `TitleFontAttributes` | [TitleBar](controls/titlebar.md) |
| Clickable views of a title bar template | `PassthroughElements` | `PassthroughElements` | [TitleBar](controls/titlebar.md) |
| Light or dark theme for the whole app | `Application.UserAppTheme` | `UserAppTheme` | [Light and dark theme](theming.md) |

### Toolbars and menus

| To set | .NET MAUI property | In C# Markup | Page |
| ------ | ------------------ | ------------ | ---- |
| Toolbar items of a page | `ToolbarItems` | `ToolbarItems` | [Toolbar](pages/toolbar.md) |
| Command of a toolbar item, menu item or swipe item | `Command`, `CommandParameter` | `Command`, `CommandParameter`, `BindCommand` | [Commands](commands.md) |
| Icon of an item, or disable it | `IconImageSource`, `IsEnabled` | `IconImageSource`, `IsEnabled` | [Toolbar](pages/toolbar.md) |
| Place of a toolbar item | `Order`, `Priority` | `Order`, `Priority` | [Toolbar](pages/toolbar.md) |
| Badge of a toolbar item | `BadgeText`, `BadgeColor`, `BadgeTextColor` | `BadgeText`, `BadgeColor`, `BadgeTextColor` | [Toolbar](pages/toolbar.md) |
| Menu bar of a page | `MenuBarItems` | `MenuBarItems` | [Menus](pages/menus.md) |
| Menu of the menu bar | `Text`, `IsEnabled`, `Priority` | `Text`, `IsEnabled`, `Priority` | [Menus](pages/menus.md) |
| Items of a menu or submenu | None, only the `Add` method | `Items` | [Menus](pages/menus.md) |
| Keyboard shortcut of a menu item | `KeyboardAccelerators`, `Key`, `Modifiers` | `KeyboardAccelerator`, `KeyboardAccelerators`, `Key`, `Modifiers` | [Menus](pages/menus.md) |
| Context menu of a view | `FlyoutBase.ContextFlyout` | `ContextFlyout` | [Menus](pages/menus.md) |

### Text

| To set | .NET MAUI property | In C# Markup | Page |
| ------ | ------------------ | ------------ | ---- |
| Text | `Text` | `Text` | [Text and fonts](text-and-fonts.md) |
| Text color | `TextColor` | `TextColor`, or a second value in `Text` | [Text and fonts](text-and-fonts.md) |
| Font size | `FontSize` | `FontSize`, `Font` | [Text and fonts](text-and-fonts.md) |
| Bold or italic text | `FontAttributes` | `Bold`, `Italic`, `Font`, `FontAttributes` | [Text and fonts](text-and-fonts.md#bold) |
| Font | `FontFamily` | `Font`, `FontFamily` | [Text and fonts](text-and-fonts.md#font) |
| Font size that follows the device settings | `FontAutoScalingEnabled` | `FontAutoScalingEnabled` | [Text and fonts](text-and-fonts.md#font) |
| Underline and strikethrough | `TextDecorations` | `Underline`, `Strikethrough`, `TextDecorations` | [Text and fonts](text-and-fonts.md#underline-and-strikethrough) |
| Capital or small letters | `TextTransform` | `Uppercase`, `Lowercase`, `TextTransform` | [Text and fonts](text-and-fonts.md#uppercase-and-lowercase) |
| Letter spacing and line height | `CharacterSpacing`, `LineHeight` | `CharacterSpacing`, `LineHeight` | [Text and fonts](text-and-fonts.md#letter-spacing-and-line-height) |
| Long text | `LineBreakMode`, `MaxLines` | `LineBreakMode`, `MaxLines` | [Label](controls/label.md#long-text) |
| HTML text | `TextType` | `TextType` | [Label](controls/label.md#html) |
| Link | `TextDecorations` and a tap gesture | `Hyperlink` | [Label](controls/label.md#links) |
| Horizontal text alignment | `HorizontalTextAlignment` | `TextStart`, `TextCenterHorizontal`, `TextEnd`, `TextJustify`, `TextLeft`, `TextRight`, `HorizontalTextAlignment` | [Text and fonts](text-and-fonts.md) |
| Vertical text alignment | `VerticalTextAlignment` | `TextTop`, `TextCenterVertical`, `TextBottom`, `VerticalTextAlignment` | [Text and fonts](text-and-fonts.md) |
| Both text alignments | `HorizontalTextAlignment`, `VerticalTextAlignment` | `TextCenter` | [Text and fonts](text-and-fonts.md) |
| Text with several styles | `FormattedText`, `FormattedString.Spans` | `FormattedText`, `AddSpans`, `Spans` | [Label](controls/label.md#formattedtext) |
| Placeholder and its color | `Placeholder`, `PlaceholderColor` | `Placeholder`, `PlaceholderColor` | [Entry](controls/entry.md), [SearchHandler](controls/searchhandler.md#placeholder-and-input) |

### Text input

| To set | .NET MAUI property | In C# Markup | Page |
| ------ | ------------------ | ------------ | ---- |
| On-screen keyboard | `Keyboard` | `Keyboard` | [Entry](controls/entry.md#keyboard-and-input), [Editor](controls/editor.md#keyboard-and-input), [SearchBar](controls/searchbar.md#keyboard-and-input), [SearchHandler](controls/searchhandler.md#placeholder-and-input) |
| Spell check and suggestions | `IsSpellCheckEnabled`, `IsTextPredictionEnabled` | `IsSpellCheckEnabled`, `IsTextPredictionEnabled` | [Entry](controls/entry.md#keyboard-and-input), [Editor](controls/editor.md#keyboard-and-input), [SearchBar](controls/searchbar.md#keyboard-and-input) |
| Longest text, and read-only text | `MaxLength`, `IsReadOnly` | `MaxLength`, `IsReadOnly` | [Entry](controls/entry.md#keyboard-and-input), [Editor](controls/editor.md#keyboard-and-input), [SearchBar](controls/searchbar.md#keyboard-and-input) |
| Cursor and selection | `CursorPosition`, `SelectionLength` | `CursorPosition`, `SelectionLength` | [Entry](controls/entry.md#properties), [Editor](controls/editor.md#properties), [SearchBar](controls/searchbar.md#properties) |
| Password and clear button | `IsPassword`, `ClearButtonVisibility` | `IsPassword`, `ClearButtonVisibility` | [Entry](controls/entry.md#keyboard-and-input) |
| Return key | `ReturnType` | `ReturnType` | [Entry](controls/entry.md#keyboard-and-input), [SearchBar](controls/searchbar.md#keyboard-and-input) |
| Editor that grows with its text | `AutoSize` | `AutoSize` | [Editor](controls/editor.md#lines-and-height) |
| Command of an entry or editor | `ReturnCommand`, `ReturnCommandParameter` | `ReturnCommand`, `ReturnCommandParameter`, `BindCommand` | [Entry](controls/entry.md#commands), [Editor](controls/editor.md#commands) |
| Command of a search bar | `SearchCommand`, `SearchCommandParameter` | `SearchCommand`, `SearchCommandParameter`, `BindCommand` | [SearchBar](controls/searchbar.md#commands) |
| Search icon and cancel button colors | `SearchIconColor`, `CancelButtonColor` | `SearchIconColor`, `CancelButtonColor` | [SearchBar](controls/searchbar.md#colors), [SearchHandler](controls/searchhandler.md#colors) |

### Colors and look

| To set | .NET MAUI property | In C# Markup | Page |
| ------ | ------------------ | ------------ | ---- |
| Background | `BackgroundColor`, `Background` | `BackgroundColor`, `Background` | [Colors, visibility and transforms](appearance.md) |
| Hide or disable a view | `IsVisible`, `IsEnabled` | `IsVisible`, `IsEnabled` | [Colors, visibility and transforms](appearance.md) |
| Transparency | `Opacity` | `Opacity` | [Colors, visibility and transforms](appearance.md) |
| Let taps through | `InputTransparent`, `CascadeInputTransparent` of a layout, `ScrollView` or `ContentView` | `InputTransparent`, `CascadeInputTransparent` | [Colors, visibility and transforms](appearance.md) |
| Gradient | `Background`, `Fill`, `Stroke` | `Gradients.Horizontal`, `Gradients.Vertical`, `Gradients.Linear`, `Gradients.Radial` | [Brushes and gradients](brushes.md) |
| Colors and positions in a gradient brush | `GradientStops`, `StartPoint`, `EndPoint`, `Center`, `Radius` | `GradientStop`, `GradientStops`, `StartPoint`, `EndPoint`, `Center`, `Radius` | [Brushes and gradients](brushes.md#gradient-stops) |
| Color of a `SolidColorBrush` or a `GradientStop` | `Color`, `Offset` | `Color`, `Offset` | [Brushes and gradients](brushes.md) |
| Show only a part of a view, such as a circle | `Clip` | `ClipToEllipse`, `ClipToRoundRectangle`, `Clip` | [Colors, visibility and transforms](appearance.md#cliptoellipse) |
| Which view is in front | `ZIndex` | `ZIndex` | [Colors, visibility and transforms](appearance.md) |
| Rotation | `Rotation`, `RotationX`, `RotationY` | `Rotation`, `RotationX`, `RotationY` | [Colors, visibility and transforms](appearance.md) |
| Scale | `Scale`, `ScaleX`, `ScaleY` | `Scale`, `ScaleX`, `ScaleY` | [Colors, visibility and transforms](appearance.md) |
| Move a view | `TranslationX`, `TranslationY` | `TranslationX`, `TranslationY`, `Translation` | [Colors, visibility and transforms](appearance.md) |
| Center of a rotation or scale | `AnchorX`, `AnchorY` | `AnchorX`, `AnchorY`, `Anchor` | [Colors, visibility and transforms](appearance.md) |
| Border and rounded corners of a button | `BorderColor`, `BorderWidth`, `CornerRadius` | `BorderColor`, `BorderWidth`, `CornerRadius` | [Button](controls/button.md#border-and-corners), [ImageButton](controls/imagebutton.md#border-and-corners) |
| Shadow | `Shadow` | `Shadow` | [Colors, visibility and transforms](appearance.md#shadow) |
| Style | `Style` | `Style`, `Style<T>` | [Styles](styles.md) |
| Colors for the light and dark theme | `TextColor`, `BackgroundColor`, `BorderColor`, `Stroke` and other colors and brushes | The method of the property with `light` and `dark` | [Light and dark theme](theming.md) |
| Other values for the light and dark theme | Any property | `AppThemeBinding` | [Light and dark theme](theming.md) |
| A value for each platform or type of device | Any property | `OnPlatform`, `OnIdiom` | [Platform differences](platform-differences.md) |
| Values from the resources that follow changes | Any property | `DynamicResource`, `DynamicResources`, `RemoveDynamicResources` | [Resources](resources.md) |
| A value from the resources, read once | Any property | `StaticResource`, `TryGetValue` | [Resources](resources.md#read-a-resource-once) |
| Name for CSS and name of a group | `StyleId`, `ClassId` | `StyleId`, `ClassId` | [Styles](styles.md#styleid-and-classid) |
| Resources of a control | `Resources` | `Resources` | [Resources](resources.md#define-resources) |
| When handlers disconnect | `HandlerProperties.DisconnectPolicy` | `HandlerDisconnectPolicy` | [ContentPage](pages/contentpage.md#handlers) |

### Borders, shapes and drawings

| To set | .NET MAUI property | In C# Markup | Page |
| ------ | ------------------ | ------------ | ---- |
| Rounded corners of a `Border` | `StrokeShape` | `RoundRectangle` | [Border](controls/border.md) |
| Shape of a `Border` | `StrokeShape` | `StrokeShape` | [Border](controls/border.md) |
| Rounded corners of a box or a shape | `CornerRadius`, `RadiusX`, `RadiusY` | `CornerRadius`, `RadiusX`, `RadiusY` | [BoxView](controls/boxview.md), [Shapes](controls/shapes.md) |
| Color of a box | `Color` | `Color` | [BoxView](controls/boxview.md) |
| Inside of a box or a shape | `Fill` | `Fill` | [BoxView](controls/boxview.md), [Shapes](controls/shapes.md) |
| Line around a border or a shape | `Stroke`, `StrokeThickness` | `Stroke`, `StrokeThickness` | [Border](controls/border.md), [Shapes](controls/shapes.md) |
| Dashes, line ends and corners of that line | `StrokeDashArray`, `StrokeDashOffset`, `StrokeLineCap`, `StrokeLineJoin`, `StrokeMiterLimit` | `StrokeDashArray`, `StrokeDashOffset`, `StrokeLineCap`, `StrokeLineJoin`, `StrokeMiterLimit` | [Border](controls/border.md), [Shapes](controls/shapes.md) |
| Stretch a shape | `Aspect` | `Aspect` | [Shapes](controls/shapes.md) |
| Points of a line or a polygon | `X1`, `Y1`, `X2`, `Y2`, `Points`, `FillRule` | `X1`, `Y1`, `X2`, `Y2`, `Points`, `FillRule` | [Shapes](controls/shapes.md) |
| Form of a `Path` | `Data` | `Data`, `Geometries.Circle` and others, `PathSegments.Arc`, `IsClosed` | [Shapes](controls/shapes.md#geometries) |
| Turn, scale or move what a `Path` draws | `RenderTransform` | `RenderTransform`, `Transforms.Group`, `Transforms.Matrix`, and the methods of a `CompositeTransform`, such as `ScaleX` | [Shapes](controls/shapes.md#transforms) |
| Drawing of a `GraphicsView` | `Drawable` | `Drawable` | [GraphicsView](controls/graphicsview.md) |
| Color and position of a `Shadow` | `Brush`, `Offset`, `Radius`, `Opacity` | `Brush`, `Offset`, `Radius`, `Opacity` | [Colors, visibility and transforms](appearance.md#shadow), [Border](controls/border.md#shadow) |

### Images and lists

| To set | .NET MAUI property | In C# Markup | Page |
| ------ | ------------------ | ------------ | ---- |
| Image | `Source`, `Aspect`, `IsOpaque` | `Source`, `SourceFromStream`, `Aspect`, `IsOpaque` | [Image](controls/image.md) |
| Icon next to the text of a button | `ImageSource`, `ContentLayout` | `ImageSource`, `ContentLayout` | [Button](controls/button.md#icon) |
| Play an animated GIF | `IsAnimationPlaying` | `IsAnimationPlaying` | [Image](controls/image.md#animated-images) |
| Icon from an icon font | `Glyph`, `FontFamily`, `Size`, `Color`, `FontAutoScalingEnabled` of `FontImageSource` | `Glyph`, `FontFamily`, `Size`, `Color`, `FontAutoScalingEnabled` | [Image](controls/image.md#icons-from-a-font) |
| Image from the web and its cache | `Uri`, `CachingEnabled`, `CacheValidity` of `UriImageSource` | `Uri`, `CachingEnabled`, `CacheValidity` | [Image](controls/image.md#images-from-the-web) |
| Image file of a `FileImageSource` | `File` | `File`, or `Source` with the file name | [Image](controls/image.md#source) |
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

### Switches, radio buttons, sliders and progress

| To set | .NET MAUI property | In C# Markup | Page |
| ------ | ------------------ | ------------ | ---- |
| On or off, checked | `IsToggled`, `IsChecked` | `IsToggled`, `IsChecked` | [Switch](controls/switch.md), [CheckBox](controls/checkbox.md), [RadioButton](controls/radiobutton.md) |
| Colors of a switch | `OnColor`, `OffColor`, `ThumbColor` | `OnColor`, `OffColor`, `ThumbColor` | [Switch](controls/switch.md) |
| Color of a check box or activity indicator | `Color` | `Color` | [CheckBox](controls/checkbox.md), [ActivityIndicator](controls/activityindicator.md) |
| Command of a check box | `Command`, `CommandParameter` | `Command`, `CommandParameter` | [CheckBox](controls/checkbox.md) |
| Content and value of a radio button | `Content`, `Value` | `Content`, `Value` | [RadioButton](controls/radiobutton.md) |
| Group of radio buttons | `RadioButtonGroup.GroupName`, `RadioButtonGroup.SelectedValue`, `GroupName` | `RadioButtonGroupName`, `RadioButtonGroupSelectedValue`, `GroupName` | [RadioButton](controls/radiobutton.md) |
| Text of a radio button | `FontFamily`, `FontAttributes`, `FontAutoScalingEnabled`, `CharacterSpacing`, `TextTransform` | `FontFamily`, `FontAttributes`, `FontAutoScalingEnabled`, `CharacterSpacing`, `TextTransform` | [RadioButton](controls/radiobutton.md) |
| Border of a radio button | `BorderColor`, `BorderWidth`, `CornerRadius` | `BorderColor`, `BorderWidth`, `CornerRadius` | [RadioButton](controls/radiobutton.md) |
| Range and value | `Minimum`, `Maximum`, `Value` | `Range`, `Minimum`, `Maximum`, `Value` | [Slider](controls/slider.md), [Stepper](controls/stepper.md) |
| Step of a stepper | `Increment` | `Increment` | [Stepper](controls/stepper.md) |
| Colors and image of a slider | `MinimumTrackColor`, `MaximumTrackColor`, `ThumbColor`, `ThumbImageSource` | `MinimumTrackColor`, `MaximumTrackColor`, `ThumbColor`, `ThumbImageSource` | [Slider](controls/slider.md) |
| Commands of a slider | `DragStartedCommand`, `DragCompletedCommand` | `DragStartedCommand`, `DragCompletedCommand` | [Slider](controls/slider.md) |
| Progress | `Progress`, `ProgressColor` | `Progress`, `ProgressColor` | [ProgressBar](controls/progressbar.md) |
| Spinning indicator | `IsRunning` | `IsRunning` | [ActivityIndicator](controls/activityindicator.md) |

### Pickers, dates and times

| To set | .NET MAUI property | In C# Markup | Page |
| ------ | ------------------ | ------------ | ---- |
| Title of a picker and its color | `Title`, `TitleColor` | `Title`, `TitleColor` | [Picker](controls/picker.md) |
| Items of a picker | `Items`, `ItemsSource` | `Items`, `ItemsSource` | [Picker](controls/picker.md) |
| Text of each item | `ItemDisplayBinding` | `ItemDisplayBinding` | [Picker](controls/picker.md) |
| Selected item | `SelectedIndex`, `SelectedItem` | `SelectedIndex`, `SelectedItem` | [Picker](controls/picker.md) |
| Date | `Date` | `Date` | [DatePicker](controls/datepicker.md) |
| Earliest and latest date | `MinimumDate`, `MaximumDate` | `MinimumDate`, `MaximumDate`, `Range` | [DatePicker](controls/datepicker.md) |
| Time | `Time` | `Time` | [TimePicker](controls/timepicker.md) |
| How a date or time is shown | `Format` | `Format` | [DatePicker](controls/datepicker.md), [TimePicker](controls/timepicker.md) |
| Open the list, calendar or clock | `IsOpen` | `IsOpen` | [Picker](controls/picker.md), [DatePicker](controls/datepicker.md), [TimePicker](controls/timepicker.md) |

### Web content

| To set | .NET MAUI property | In C# Markup | Page |
| ------ | ------------------ | ------------ | ---- |
| Web page or HTML of a `WebView` | `Source` | `Source`, `SourceFromHtml` | [WebView](controls/webview.md) |
| Address, HTML and base address of a web view's source | `Url`, `Html`, `BaseUrl` | `Url`, `Html`, `BaseUrl` | [WebView](controls/webview.md) |
| Cookies and user agent | `Cookies`, `UserAgent` | `Cookies`, `UserAgent` | [WebView](controls/webview.md#cookies-and-user-agent) |
| Folder and start page of a `HybridWebView` | `HybridRoot`, `DefaultFile` | `HybridRoot`, `DefaultFile` | [HybridWebView](controls/hybridwebview.md) |

### Bindings, commands and events

| You want to | In C# Markup | Page |
| ----------- | ------------ | ---- |
| Set the binding context | `BindingContext` | [Bindings](bindings.md#set-the-binding-context) |
| Show a value and save the user's change | `BindTwoWay` | [Bindings](bindings.md#two-way-binding) |
| Show a value of a view model or of another control | `Bind`, `RemoveTypedBinding` | [Bindings](bindings.md) |
| Bind to a parent, to the control itself or to the templated parent | `Relative.AncestorBindingContext`, `Relative.Ancestor`, `Relative.Self`, `Relative.TemplatedParent` | [Relative bindings](relative-bindings.md) |
| Run a command when the user clicks a button | `BindCommand`, or `Command` for a command that you already hold | [Commands](commands.md) |
| Use `BindCommand` on your own control | `DefaultBindableProperties.RegisterForCommand` | [Your own and third-party controls](custom-controls.md#use-bindcommand-on-your-control) |
| Give your own control a default property | `DefaultBindableProperties.Register` | [Default bindings](default-bindings.md#register-a-default-property) |
| Pass a fixed parameter to the command of a button | `CommandParameter` | [Commands](commands.md#pass-a-parameter) |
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
| Hide from screen readers | `AutomationProperties.IsInAccessibleTree`, `AutomationProperties.ExcludedWithChildren` | `HideFromScreenReader`, `AutomationIsInAccessibleTree`, `AutomationExcludedWithChildren` | [Accessibility](accessibility.md) |
| Name for UI tests | `AutomationId` | `AutomationId` | [Accessibility](accessibility.md) |
| Tooltip | `ToolTipProperties.Text` | `ToolTipText` | [Accessibility](accessibility.md#tooltiptext) |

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
