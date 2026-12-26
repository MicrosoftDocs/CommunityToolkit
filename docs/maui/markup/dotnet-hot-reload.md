---
title: Hot Reload in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: See your edits in a running .NET MAUI app that builds its UI in C#. Implement IRebuildOnHotReload, and C# Markup rebuilds your pages after each .NET Hot Reload.
ms.date: 12/25/2026
---

# C# Markup Hot Reload

With .NET Hot Reload, you change the C# code of your app while it runs. .NET MAUI doesn't run the constructor of an open page again, so your edit doesn't show on it. Implement `IRebuildOnHotReload`, and C# Markup rebuilds the page after each edit.

## Basic Usage

Create the UI in a `Build()` method, and call it as the last line of the constructor:

```csharp
using CommunityToolkit.Maui.Markup;

class SettingsPage : ContentPage, IRebuildOnHotReload
{
    public SettingsPage(SettingsViewModel viewModel)
    {
        BindingContext = viewModel;

        Build();
    }

    public void Build()
    {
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

C# Markup calls `Build()` again after each edit. There's nothing to register: you only need `UseMauiCommunityToolkitMarkup()` in *MauiProgram.cs*, as described in [NuGet package](markup.md#nuget-package). A view, such as a `ContentView`, can implement the interface too.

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

## What goes in Build()

In `Build()`, only create UI and assign it. Anything else in it also runs again after each edit.

| Code | Where | Why |
| ---- | ----- | --- |
| `Content`, with the bindings, commands and events of its views | `Build()` | The old views go away, with everything on them. |
| `Title`, `BackgroundColor` and other properties of the page | `Build()` | In the constructor, an edit of them doesn't show. |
| `BindingContext = viewModel` | Constructor | The page keeps its view model. |
| Adding toolbar items or menus to the page, such as `ToolbarItems.Add(...)` | Constructor | Each edit would add them again. |
| Gestures of the view itself, such as `this.TapGesture(...)` | Constructor | Each edit would add the gesture again. |
| Event handlers on a view model or a service | Constructor | Each edit would add the handler again. |
| `Resources.Add(...)` | Constructor | The second call throws an `ArgumentException`. |
| Loading data, timers, navigation | Constructor, or where you have them now | Each edit would start them again. |

An edit of a line in the constructor doesn't show on a page that already exists. If your app creates the page each time you open it, open it again. If your app keeps the page object, restart the app. An app keeps its first page, the page in a tab of a `Shell`, and a page that is registered with `AddSingleton`.

A view that adds children to itself, such as your own `HorizontalStackLayout`, calls `Clear()` first in `Build()`. Without it, each edit adds the children again.

A field that keeps a view can't be `readonly`, because `Build()` assigns it. `[MemberNotNull]` tells the compiler that `Build()` sets the field:

```csharp
using System.Diagnostics.CodeAnalysis;

class SearchPage : ContentPage, IRebuildOnHotReload
{
    Entry searchEntry;

    public SearchPage() => Build();

    [MemberNotNull(nameof(searchEntry))]
    public void Build()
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

## Views in a list

An item template can create a view that implements the interface:

```csharp
class StoryView : ContentView, IRebuildOnHotReload
{
    public StoryView() => Build();

    public void Build()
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

`StoriesPage` doesn't implement the interface here, so after an edit only the items are rebuilt, and the list stays. `Story` and `StoriesViewModel` stand for your own types.

## A base page

When your base page implements the interface, every page that derives from it is rebuilt. Declare the method in the base page as `public abstract void Build();`. If it already has a `protected` `Build()` method, keep that one, and implement the interface like this:

```csharp
abstract class BasePage<TViewModel> : ContentPage, IRebuildOnHotReload where TViewModel : class
{
    protected BasePage(TViewModel viewModel) => BindingContext = viewModel;

    protected abstract void Build();

    void IRebuildOnHotReload.Build() => Build();
}

class ProfilePage : BasePage<ProfileViewModel>
{
    readonly Color accentColor;

    public ProfilePage(ProfileViewModel viewModel) : base(viewModel)
    {
        accentColor = Colors.DarkOrange;

        Build();
    }

    protected override void Build()
    {
        Content = new Label()
            .TextColor(accentColor)
            .Bind(Label.TextProperty, static (ProfileViewModel vm) => vm.DisplayName);
    }
}
```

Call `Build()` in the constructor of each page, not of the base page. The base constructor runs first, when `accentColor` has no value yet. `ProfileViewModel` stands for your own view model.

## When pages are rebuilt

After each edit, C# Markup calls `Build()` on the main thread for every page and view in an open window that implements the interface, whichever class you edited. That includes modal pages and the pages under the current page.

A page that was closed during an edit is rebuilt when your app opens the same page object again, for example a page registered with `AddSingleton`. A page object that was created before an edit, but is shown for the first time after it, keeps its old UI until the next edit.

## Limits

- **A rebuild replaces the views.** The scroll position, the focus and text that isn't bound are lost. Bound text stays, because your view model keeps it.
- **`OnAppearing` doesn't run again.** What it did with a view, such as setting the focus, is lost until the page opens again.
- **Some edits need a restart.** `dotnet watch` or Visual Studio tells you when.
- **A value that is created once keeps its old value**, such as a style in a static property. Restart the app to see the change.
- **Hot Reload is off in a `Release` app.** There, `Build()` runs only when your code calls it.

If `Build()` throws an exception after an edit, the app keeps running, and the other pages and views are still rebuilt. C# Markup writes a message that names the class, such as `MyApp.SettingsPage threw an exception after a Hot Reload`. In Visual Studio, look for it in the **Output** window. With `dotnet watch`, on the iOS simulator and the Android emulator, it shows in the terminal. Fix the code, and your next edit rebuilds the page.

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

- `OnHotReload` runs on the main thread, after the pages and views are rebuilt, also with `dotnet watch`. So a `Build()` that reads the cache runs before the cache is cleared.
- `types` holds the types whose code changed. The list is empty when .NET doesn't name them.
- Don't block in `OnHotReload`, for example with `.Wait()` on work for the main thread, because the app could freeze. To wait for work, make the method `async void` and use `await`.
- An exception in `OnHotReload` is logged, and the app keeps running. In an `async void` method, catch your exceptions yourself.

Through version 9.0.0, C# Markup called the handler only when the app was started with a debugger, and on the thread on which .NET applied the edit.

## Replace a handler that reloads pages

If your app has its own code that shows edits, [implement `IRebuildOnHotReload`](#basic-usage) on your pages, and then delete:

- A `HotReloadHandler` that opens the visible page again, and its `AddSingleton<ICommunityToolkitHotReloadHandler, HotReloadHandler>()` line in *MauiProgram.cs*.
- A class with `[assembly: MetadataUpdateHandler(...)]` that only raises an event to rebuild pages.
- The code in a base page that subscribes to that event and unsubscribes from it.

If you keep this code, a page is rebuilt and then opened again, or built twice. `IRebuildOnHotReload` works with pages that are registered as transient and with pages that are registered as singletons.

While some pages don't implement the interface yet, keep your handler, and let it do nothing for the pages that do: `if (visiblePage is IRebuildOnHotReload) { return; }`. Also keep a handler that does other work, such as clearing a cache.

## Examples

The pages of the sample app implement `IRebuildOnHotReload`, such as [SettingsPage.cs](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/SettingsPage.cs).

## API

You can find the source code for [`IRebuildOnHotReload`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/IRebuildOnHotReload.cs) and [`ICommunityToolkitHotReloadHandler`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/ICommunityToolkitHotReloadHandler.cs) over on the .NET MAUI Community Toolkit GitHub repository.

## See also

- [C# Markup](markup.md)
- [Hot Reload in Visual Studio](/visualstudio/debugger/hot-reload)
