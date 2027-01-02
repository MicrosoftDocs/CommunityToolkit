---
title: Hot Reload in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: See your edits in a running .NET MAUI app that builds its UI in C#. Add [RebuildOnHotReload] to a page, and C# Markup rebuilds it after each .NET Hot Reload.
ms.date: 01/01/2027
---

# C# Markup Hot Reload

With .NET Hot Reload, you change the C# code of your app while it runs. .NET MAUI doesn't run the constructor of an open page again, so your edit doesn't show on it. Add `[RebuildOnHotReload]` to the page, and C# Markup builds its UI again after each edit.

## Basic Usage

Add the attribute to your page, and make the class `partial`. The constructor stays as it is:

```csharp
using CommunityToolkit.Maui.Markup;

[RebuildOnHotReload]
partial class SettingsPage : ContentPage
{
    public SettingsPage(SettingsViewModel viewModel)
    {
        BindingContext = viewModel;

        Title = "Settings";

        Content = new VerticalStackLayout()
            .Spacing(12)
            .Padding(16)
            .Children(
                new Label()
                    .Text("Your name"),
                new Entry()
                    .Bind(
                        Entry.TextProperty,
                        static (SettingsViewModel vm) => vm.UserName,
                        static (SettingsViewModel vm, string? name) => vm.UserName = name ?? ""));
    }
}

class SettingsViewModel
{
    public string UserName { get; set; } = "Ana";
}
```

- Add the attribute before you start the app, because Hot Reload can't add it to a class that is already running.
- Every page needs its own attribute, also a page that derives from one that has it.
- A view with `Content`, such as a `ContentView`, can have the attribute too.
- A `Release` build ignores the attribute.

There's nothing to register: you only need `UseMauiCommunityToolkitMarkup()` in *MauiProgram.cs*, as described in [NuGet package](markup.md#nuget-package).

If your app already has a hot reload handler that opens the page again, see [Replace a handler that reloads pages](#replace-a-handler-that-reloads-pages).

### Start your app

Hot Reload works only in the `Debug` configuration.

**With [`dotnet watch`](/dotnet/core/tools/dotnet-watch)**, you don't need a debugger. Run it in your project folder, with the target framework of your platform:

```dotnetcli
dotnet watch -f net11.0-android
```

Then save your edits. This works on the iOS simulator, the Android emulator and Windows. On Mac Catalyst, `dotnet watch` currently stops with an error before the app starts. The cause is a default build setting, which changes in .NET 12 ([dotnet/macios#26804](https://github.com/dotnet/macios/issues/26804)). On a Mac, use the iOS simulator or the Android emulator. If `dotnet watch` rejects your edits on Android with `CS0518` errors, leave only the Android framework in `TargetFrameworks` while you use it.

**In Visual Studio**, start your app with the debugger (**F5**), change the code, and select the **Hot Reload** button (the 🔥 button) in the toolbar, or press **Alt+F10**.

For the changes that Hot Reload supports, see [Hot Reload in Visual Studio](/visualstudio/debugger/hot-reload).

## What runs again

C# Markup runs only the code that builds the UI:

| Code | After an edit |
| ---- | ------------- |
| `Content`, with the bindings, commands and event handlers of its views | Runs again. |
| Locals that the UI needs, and fields with a view, such as a field that `.Assign(out field)` sets | Runs again, also for a `readonly` field. |
| A field that is declared with a color, a number or a text, such as `readonly Color accent = Colors.Teal;` | Runs again. |
| A field with a view model, a command or a list, such as `readonly List<string> sizes = ["S", "M"];` | Doesn't run again. |
| The page's own properties, such as `BindingContext`, `Title`, `BackgroundColor` and `ToolbarItems` | Doesn't run again. |
| Other work in the constructor, such as loading data, timers, or event handlers on a service | Doesn't run again. |

An edit of code that doesn't run again shows when your app creates the page again. If your app creates the page each time you open it, open it again. If your app keeps the page object, restart the app. An app keeps its first page, the page in a tab of a `Shell`, and a page that is registered with `AddSingleton`.

You can also set `Content` in a `void` method without parameters that the constructor calls. Then everything in that method runs again, so an edit of `BackgroundColor` in it shows at once. Keep what must happen only once in the constructor.

The method can't await. A page whose `async` method sets `Content` keeps its old UI after an edit, and the build reports [MCTM024](diagnostics.md#mctm024). The same goes for an `async` callback that sets `Content` and that the code hands to the dispatcher or to a task, such as `Dispatcher.Dispatch(async () => ...)` or `Task.Run(async () => ...)`. Set `Content` first, load the data in `OnAppearing` or another method, and show it through a binding. A callback that doesn't await, such as `Dispatcher.Dispatch(() => Content = grid)`, is fine: the whole method runs again.

### The Content method

`this.Content(...)` is rebuilt like `Content = ...`. In a chain in the constructor, only `Content(...)` runs again. The other calls, such as `BindingContext(...)` and `Title(...)`, run once:

```csharp
[RebuildOnHotReload]
partial class InboxPage : ContentPage
{
    public InboxPage(InboxViewModel viewModel) => this
        .BindingContext(viewModel)
        .Title("Inbox")
        .Content(new Label()
            .Bind(Label.TextProperty, static (InboxViewModel vm) => vm.BadgeText));
}

class InboxViewModel
{
    public string BadgeText { get; set; } = "3 new";
}
```

Call your own methods in a statement of their own. A chain with your own method before `Content(...)`, such as `this.ApplyTheme().Content(grid)`, isn't rebuilt, and the build reports [MCTM024](diagnostics.md#mctm024).

Some libraries add bindings to the finished UI, such as ReactiveUI with `this.Bind(ViewModel, ...)`. In the constructor, they aren't created again. Put them in the method that sets `Content`.

## What stays and what starts over

A rebuild replaces the views in `Content`. The page itself and its view model stay.

**Stays:**

- Everything that is bound to the view model, also the text of an `Entry`.
- What other code of the page gave a view, such as a text that a click handler, `ApplyQueryAttributes` or a property of the page sets. When you edit the code that sets the first value, the page shows your edit instead.
- The position that other code of the page gave a view, such as `Grid.SetColumn(details, 1)` in a `SizeChanged` handler. This covers the attached properties of `Grid`, `AbsoluteLayout`, `FlexLayout` and `BindableLayout`. An edit of the first position wins here too.
- Children that other code of the page added to a layout that is empty in `Content`.

**Starts over:**

- The scroll position, the position of a `CarouselView`, and what the user entered in a view without a binding, such as the text of an `Entry` or the value of a `Slider`. A label that shows such a value starts over too.
- A list that the constructor loads in the background and gives to a view. Bind the view to the view model, or load the list in `OnAppearing`.
- What another class sets directly on a view of the page, such as `popup.MessageLabel.Text = "Saved"`. Give the popup a property that sets the text instead, such as `popup.Message = "Saved"`.
- Children that other code adds to a layout that already has children in `Content`. Give them an empty layout of their own.
- The `Content` of a `ScrollView`, and attached properties other than those of the four layout classes above, when other code of the page sets them.
- Bindings and event handlers that other code adds to a view. Add them where you create the view.
- A handler that a page adds to a view inside another view with the attribute, such as `card.SaveButton.Clicked`. Add the attribute to the page too.
- What other code changes in an object that isn't a view, such as the text of a `Span` or the height of a `RowDefinition`.

## OnAppearing and OnDisappearing

Many pages use their views in `OnAppearing`. When such a page is on the screen, C# Markup calls `OnDisappearing` before the rebuild and `OnAppearing` after it. In this sample, `OnAppearing` sets the focus on the new `Entry`:

```csharp
[RebuildOnHotReload]
partial class SearchPage : ContentPage
{
    readonly Entry searchEntry;

    public SearchPage()
    {
        Content = new Entry()
            .Placeholder("Search")
            .Assign(out searchEntry);
    }

    protected override void OnAppearing()
    {
        base.OnAppearing();
        searchEntry.Focus();
    }
}
```

Turn both off when they do something that you don't want after each edit, such as loading data from a server or opening another page:

```csharp
[RebuildOnHotReload(shouldRunOnDisappearing: false, shouldRunOnAppearing: false)]
partial class NewsPage : ContentPage
{
    readonly Label statusLabel;

    public NewsPage()
    {
        Content = new Label()
            .Assign(out statusLabel);
    }

    protected override void OnAppearing()
    {
        base.OnAppearing();
        statusLabel.Text = $"Opened at {DateTime.Now:t}";
    }
}
```

The new views then keep the values that `OnAppearing` set, until you edit `OnAppearing` itself. Those values, and the children that it added, come back when the page opens again.

Turn off only one of them when it works without the other. Without `OnAppearing`, what `OnDisappearing` stops stays stopped until the page opens again. Without `OnDisappearing`, `OnAppearing` starts everything once more after each edit.

C# Markup also calls neither method in these two cases, because they can't run again safely. The new views then keep the values and the children that `OnAppearing` gave them, and an edit of `OnAppearing` shows when the page opens again:

- `OnAppearing` adds an event handler to an object that isn't a view in `Content`, such as a view model or a service, and neither method removes it.
- `OnDisappearing` cancels a `CancellationTokenSource` that the page never replaces with a new one.

This is decided for each class. When a base page repeats its `OnAppearing`, a derived page whose own `OnAppearing` can't run again safely still gets only its UI again.

`OnSizeAllocated` runs again too, when it uses one of the views. The same goes for `OnHandlerChanging`, when it builds the UI for `args.NewHandler` and cleans up for `args.OldHandler`.

## Views in a list

An item template can create a view that has the attribute:

```csharp
[RebuildOnHotReload]
partial class StoryView : ContentView
{
    public StoryView()
    {
        Content = new Label()
            .Padding(16)
            .Bind(Label.TextProperty, static (Story story) => story.Title);
    }
}

class StoriesPage : ContentPage
{
    public StoriesPage(StoriesViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new CollectionView()
            .ItemTemplate(new DataTemplate(static () => new StoryView()))
            .Bind(
                CollectionView.ItemsSourceProperty,
                static (StoriesViewModel vm) => vm.Stories);
    }
}
```

`StoriesPage` doesn't have the attribute here, so after an edit only the items are rebuilt, and the list stays. `Story` and `StoriesViewModel` stand for your own types.

## A base page

Add the attribute to the pages that set `Content`. A base page that only sets the `BindingContext` or the `Title` doesn't need it:

```csharp
abstract class BasePage<TViewModel> : ContentPage where TViewModel : class
{
    protected BasePage(TViewModel viewModel) => BindingContext = viewModel;
}

[RebuildOnHotReload]
partial class ProfilePage : BasePage<ProfileViewModel>
{
    public ProfilePage(ProfileViewModel viewModel) : base(viewModel)
    {
        Content = new Label()
            .Bind(Label.TextProperty, static (ProfileViewModel vm) => vm.DisplayName);
    }
}
```

When the base page sets `Content`, add the attribute to the base page and to each page that derives from it. `ProfileViewModel` stands for your own view model.

## When pages are rebuilt

After each edit, C# Markup rebuilds every page and view with the attribute in an open window, whichever class you edited. That includes modal pages and the pages under the current page. The code runs on the main thread.

A page that was closed during an edit is rebuilt when your app opens the same page object again, for example a page registered with `AddSingleton`. A page object that was created before an edit, but is shown for the first time after it, keeps its old UI until the next edit.

## Limits

- **Some pages can't be rebuilt.** The build warning [MCTM024](diagnostics.md#mctm024) says why, and often has a code fix.
- **Some edits need a restart.** `dotnet watch` or Visual Studio tells you when. On Windows, a new page that you add while the app runs can need one too.
- **An edit in other code shows when that code runs again**, for example in a click handler, or in the method that fills a popup.
- **Children that are added only the first time are missing**, for example when `OnAppearing` checks a field such as `isLoaded` and then adds nothing. The same goes for such a check in the `Loaded` handler of a view. They come back when your app creates the page again.
- **A page that replaces its `Content` later shows the first one again.** For example, when the constructor sets a loading view and another method sets the real UI, the loading view stays until that method runs again. When an event handler such as `Loaded` sets the real UI, that is when the page opens again. Set the real UI in `OnAppearing` instead, which runs again after the rebuild.
- **A view that isn't created together with `Content` keeps its old look**, such as one that a property creates on first use, or that only a click shows. Open the page again to see an edit of it.
- **A new field for something that the constructor gets or creates once is empty on an open page**, such as a field for the view model. Open the page again before you use it. New fields for views, numbers and text work at once.
- **A value that is created once keeps its old value**, such as a style in a static property. Restart the app to see the change.
- **A handler that the UI code adds to an event of the page itself is added once more with each edit**, such as `SizeChanged += ...`. The older handlers only change the views of their own UI, and they go away with the page.
- **A toolbar item can show twice after an edit**, when a base class or another method adds items to the same `ToolbarItems` as the method that sets `Content`. Open the page again.

If the code of a page throws an exception after an edit, the app keeps running, and the other pages and views are still rebuilt. The page gets back its UI from before the edit, with its toolbar items, its title view and its resources. `OnAppearing` then runs only when something has to start again, such as what `OnDisappearing` stopped. C# Markup writes a message that names the class, such as `MyApp.SettingsPage threw an exception after a Hot Reload`. In Visual Studio, look for it in the **Output** window. With `dotnet watch`, on the iOS simulator and the Android emulator, it shows in the terminal. Fix the code, and your next edit rebuilds the page. [What stays after an edit](#what-stays-and-what-starts-over) also stays then.

## Advanced Usage

To run your own code after each edit, such as clearing a cache, implement `ICommunityToolkitHotReloadHandler`. To show edited UI, you don't need it.

### Example Implementation of `ICommunityToolkitHotReloadHandler`

Implement the handler, and register it in *MauiProgram.cs*. `StoryCache` stands for your own class:

```csharp
class ClearCacheHandler(StoryCache storyCache) : ICommunityToolkitHotReloadHandler
{
    public void OnHotReload(IReadOnlyList<Type> types) => storyCache.Clear();
}

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder()
            .UseMauiApp<App>()
            .UseMauiCommunityToolkitMarkup();

        builder.Services.AddSingleton<StoryCache>();
        builder.Services.AddSingleton<ICommunityToolkitHotReloadHandler, ClearCacheHandler>();

        return builder.Build();
    }
}
```

- `OnHotReload` runs on the main thread, after the pages and views are rebuilt, also with `dotnet watch`. So a page that reads the cache while it builds its UI does so before the cache is cleared.
- `types` holds the types whose code changed. The list is empty when .NET doesn't name them.
- Don't block in `OnHotReload`, for example with `.Wait()` on work for the main thread, because the app could freeze. To wait for work, make the method `async void` and use `await`.
- An exception in `OnHotReload` is logged, and the app keeps running. In an `async void` method, catch your exceptions yourself.

Through version 9.0.0, C# Markup called the handler only when the app was started with a debugger, and on the thread on which .NET applied the edit.

## Replace a handler that reloads pages

If your app has its own code that shows edits, [add `[RebuildOnHotReload]`](#basic-usage) to your pages, and then delete:

- A `HotReloadHandler` that opens the visible page again, and its `AddSingleton<ICommunityToolkitHotReloadHandler, HotReloadHandler>()` line in *MauiProgram.cs*.
- A class with `[assembly: MetadataUpdateHandler(...)]` that only raises an event to rebuild pages.
- The code in a base page that subscribes to that event and unsubscribes from it.

If you keep this code, a page is rebuilt and then opened again, or built twice. The attribute works with pages that are registered as transient and with pages that are registered as singletons.

While some pages don't have the attribute yet, keep your handler, and let it do nothing for the pages that have it: `if (visiblePage.GetType().IsDefined(typeof(RebuildOnHotReloadAttribute), false)) { return; }`. Also keep a handler that does other work, such as clearing a cache.

## Examples

The pages of the sample app have the attribute, such as [SettingsPage.cs](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/SettingsPage.cs).

## API

You can find the source code for [`RebuildOnHotReloadAttribute`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/RebuildOnHotReloadAttribute.cs) and [`ICommunityToolkitHotReloadHandler`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/ICommunityToolkitHotReloadHandler.cs) over on the .NET MAUI Community Toolkit GitHub repository.

## See also

- [C# Markup](markup.md)
- [C# Markup diagnostics](diagnostics.md)
- [Hot Reload in Visual Studio](/visualstudio/debugger/hot-reload)
