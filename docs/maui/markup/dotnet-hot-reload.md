---
title: Hot Reload in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Use .NET Hot Reload with a .NET MAUI app that builds its pages in C#, and redraw the current page automatically with a C# Markup hot reload handler.
ms.date: 12/25/2026
---

# C# Markup Hot Reload

With .NET Hot Reload, you change the C# code of your app while it runs.

## Basic Usage

1. In Visual Studio, start your app with the debugger (**F5**), in the `Debug` configuration.
1. Change the C# code of the app.
1. Select the **Hot Reload** button (the 🔥 button) in the toolbar, or press **Alt+F10**.

![The background color of a label changes from blue to green in the code, and after Hot Reload the label in the running app is green too](dotnet-hot-reload.gif)

In this picture, the page changes at once, because the app has a hot reload handler. Without a handler, the app runs the new code, but the page on the screen doesn't change, because .NET MAUI doesn't run the constructor of the page again. To see the change, leave the page and open it again. This works for a page that your app creates each time you open it. To let your app do this for you, see [Advanced Usage](#advanced-usage).

For the changes that Hot Reload supports, see [Hot Reload in Visual Studio](/visualstudio/debugger/hot-reload).

## Advanced Usage

C# Markup can call your code after each Hot Reload. Your code then replaces the page on the screen with a new one. To use this, implement `ICommunityToolkitHotReloadHandler` and register it in *MauiProgram.cs*, as in the [example below](#example-implementation-of-icommunitytoolkithotreloadhandler).

### MetadataUpdateHandler

.NET tells an app which types changed through a [`MetadataUpdateHandler`](/dotnet/api/system.reflection.metadata.metadataupdatehandlerattribute). C# Markup passes these types to `ICommunityToolkitHotReloadHandler.OnHotReload(IReadOnlyList<Type> types)`.

To get these calls:

- Call `UseMauiCommunityToolkitMarkup()` in *MauiProgram.cs*.
- Register your implementation of `ICommunityToolkitHotReloadHandler` with .NET MAUI's Dependency Injection container.
- Start the app with the debugger. Without the debugger, C# Markup doesn't call your handler.

### Example Implementation of `ICommunityToolkitHotReloadHandler`

This handler replaces the page on the screen when a Hot Reload changes the class of that page.

> [!NOTE]
> The example doesn't fit every app, because every app is built differently. Change it to work for yours.

#### MauiProgram.cs

In **MauiProgram.cs**, add your implementation of `ICommunityToolkitHotReloadHandler` to .NET MAUI's Dependency Injection container. The handler below also asks the container for a new copy of the changed page, so register your pages and your `Shell` as transient. Also register the view models that the constructors of your pages need. Without them, the handler throws an `InvalidOperationException`:

```csharp
using CommunityToolkit.Maui.Markup;

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder()
            .UseMauiApp<App>()
            .UseMauiCommunityToolkitMarkup();

        builder.Services.AddTransient<AppShell>();
        builder.Services.AddTransient<HomePage>();
        builder.Services.AddTransient<HomeViewModel>();

        // Register C# Hot Reload Handler
        builder.Services.AddSingleton<ICommunityToolkitHotReloadHandler, HotReloadHandler>();

        return builder.Build();
    }
}
```

#### HotReloadHandler.cs

In the implementation of `ICommunityToolkitHotReloadHandler`, we tell .NET MAUI to redraw the UI on the screen. .NET MAUI doesn't run the constructor of a page again, so the handler replaces the visible page with a new one.

The example handles pages in a `Shell`, in a `NavigationPage`, pages displayed modally and a single page in a window:

```csharp
using CommunityToolkit.Maui.Markup;

class HotReloadHandler : ICommunityToolkitHotReloadHandler
{
    public async void OnHotReload(IReadOnlyList<Type> types)
    {
        if (Application.Current is Application app)
        {
            foreach (Window window in app.Windows)
            {
                await window.Dispatcher.DispatchAsync(() => ReplaceVisiblePage(window, types));
            }
        }
    }

    static async Task ReplaceVisiblePage(Window window, IReadOnlyList<Type> types)
    {
        Page? topPage = window.Navigation.ModalStack.LastOrDefault() ?? window.Page;
        Page? visiblePage = topPage switch
        {
            Shell shell => shell.CurrentPage,
            NavigationPage navigationPage => navigationPage.CurrentPage,
            _ => topPage
        };

        if (visiblePage is null
            || !types.Any(type => type == visiblePage.GetType()
                || type.DeclaringType == visiblePage.GetType())
            || IPlatformApplication.Current?.Services.GetService(visiblePage.GetType())
                is not Page newPage)
        {
            return;
        }

        if (window.Navigation.ModalStack.LastOrDefault() == visiblePage)
        {
            await window.Navigation.PopModalAsync(false);
            await window.Navigation.PushModalAsync(newPage, false);
        }
        else if (visiblePage.Parent is NavigationPage
            || visiblePage.Navigation.NavigationStack.Count > 1)
        {
            INavigation navigation = visiblePage.Navigation;
            navigation.InsertPageBefore(newPage, visiblePage);
            await navigation.PopAsync(false);
        }
        else if (window.Page == visiblePage)
        {
            window.Page = newPage;
        }
        else if (window.Page is Shell currentShell
            && IPlatformApplication.Current?.Services.GetService(currentShell.GetType())
                is Shell newShell)
        {
            window.Page = newShell;
        }
    }
}
```

The new page starts fresh: it has a new view model, if the container creates one, and what the user typed is gone. For the first page of a `Shell` tab, the handler replaces the whole `Shell`, so the app shows its first tab again.

The handler reacts only to a change in the class of the visible page. After a change in another class, such as your own control, open the page again. A style in a static property is created only once, so restart the app to see its changes.

## API

You can find the source code for [`ICommunityToolkitHotReloadHandler`](https://github.com/CommunityToolkit/Maui.Markup/blob/main/src/CommunityToolkit.Maui.Markup/ICommunityToolkitHotReloadHandler.cs) over on the .NET MAUI Community Toolkit GitHub repository.

## See also

- [C# Markup](markup.md)
- [Hot Reload in Visual Studio](/visualstudio/debugger/hot-reload)
