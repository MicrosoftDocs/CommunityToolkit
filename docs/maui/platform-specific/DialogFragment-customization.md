---
title: Dialog Fragment Service - .NET MAUI Community Toolkit
author: pictos
description: The DialogFragmentService provides an easy way to control the behavior of Modal pages in Android.
ms.date: 12/25/2026
---

# Dialog Fragment Service

.NET 9.0 introduced a breaking change in how modal pages work in Android - they now use a [`DialogFragment`](https://developer.android.com/reference/android/app/DialogFragment). This breaking change resulted in broken functionality within the .NET MAUI Community Toolkit. The `DialogFragmentService` provides a mechanism to fix the breaking changes.

`IDialogFragmentService` is an interface that allows developers to customize the behavior and appearance of Modal pages in .NET MAUI for Android. The .NET MAUI Community Toolkit provides a default implementation to make sure its features, like `StatusBarColor` will work with the new Modal implementation.

## Usage

By default the .NET MAUI Community Toolkit doesn't register the `DialogFragmentService`. To let the status bar color and style of the activity apply to modal pages, enable it as follows

```csharp
using CommunityToolkit.Maui;

public static class MauiProgram
{

 public static MauiApp CreateMauiApp()
 {
  var builder = MauiApp.CreateBuilder()
        .UseMauiApp<App>()
        .UseMauiCommunityToolkit(static options =>
        {
            options.SetShouldUseStatusBarBehaviorOnAndroidModalPage(true);
        });
        return builder.Build();
    }
}
```

There will be cases where you want to fix and customize the `DialogFragment` to match your apps needs, in these scenarios you can create your own implementation of the `IDialogFragmentService` interface and use in combination with other implementations.

## Modal page layout

When a dialog fragment of the activity starts, such as the one that .NET MAUI shows a modal page in, the `DialogFragmentService` gives the window of its dialog the status bar color of the activity's window and, from Android 11 on, its light status bars appearance. Whatever that color is, the dialog's window is laid out like the toolkit lays out the activity's window: the content of the modal page extends behind the system bars, and the page receives the window insets that it uses to keep clear of them.

Earlier versions laid the dialog out differently depending on the status bar color. With a color that wasn't transparent, the system padded the content below the status bar. On Android 10 and older, a transparent color gave the page no window insets at all. A modal page that relied on the old padding must now keep clear of the status bar itself, with the safe area. For example, set the `SafeAreaEdges` of the page:

```csharp
public partial class MyModalPage : ContentPage
{
    public MyModalPage()
    {
        InitializeComponent();

        SafeAreaEdges = new SafeAreaEdges(SafeAreaRegions.Container);
    }
}
```

## Create your own service

The following example shows how to present the modals in immersive mode. In order to achieve this we need to have access to the `DialogFragment` and configure its `Window` to behave in the required way.

For that, first we will need to create a class that implements the `IDialogFragmentService` interface and customize the method that we need. And make sure this class will only compile for android, otherwise it will fail to build other targets.

```csharp
using Android.Views;
using AndroidX.Fragment.App;
using CommunityToolkit.Maui.Core;

sealed class MyDialogFragmentService : IDialogFragmentService
{
    // Omitting other methods
    
    public void OnFragmentStarted(AndroidX.Fragment.App.FragmentManager fm, AndroidX.Fragment.App.Fragment f)
    {
        if (f is not DialogFragment dialogFragment)
        {
            return;
        }

        if (dialogFragment.Dialog?.Window is not Android.Views.Window window)
        {
            return;
        }
        
        if (OperatingSystem.IsAndroidVersionAtLeast(30))
        {
           window.SetDecorFitsSystemWindows(false);
           window.InsetsController?.Hide(WindowInsets.Type.SystemBars());
           if (window.InsetsController is not null)
           {
                window.InsetsController.SystemBarsBehavior = (int)WindowInsetsControllerBehavior.ShowTransientBarsBySwipe;
           }
        }
        else
        {
           SystemUiFlags systemUiVisibility = window.DecorView.SystemUiFlags;
           systemUiVisibility |= SystemUiFlags.Fullscreen;
           systemUiVisibility |= SystemUiFlags.HideNavigation;
           systemUiVisibility |= SystemUiFlags.Immersive;
           window.DecorView.SystemUiFlags = systemUiVisibility;
        }
    }
}
```

After implementing what is needed it's time to register it into the fragment lifecycle callback, the place to do it is inside the `MauiApp` builder. Here's the code snippet:

```csharp
using CommunityToolkit.Maui;
using CommunityToolkit.Maui.Core.Services;
using Microsoft.Maui.LifecycleEvents;
using Microsoft.Maui.Platform;

public static class MauiProgram
{

 public static MauiApp CreateMauiApp()
 {
    var builder = MauiApp.CreateBuilder()
        .UseMauiApp<App>()
        .UseMauiCommunityToolkit();
#if ANDROID
    builder.ConfigureLifecycleEvents(static lifecycleBuilder =>
    {
        lifecycleBuilder.AddAndroid(static androidBuilder =>
        {
            androidBuilder.OnCreate(static (activity, _) =>
            {
                if (activity is not AndroidX.AppCompat.App.AppCompatActivity componentActivity)
                {
                    return;
                }

                if (componentActivity.GetFragmentManager() is not AndroidX.Fragment.App.FragmentManager fragmentManager)
                {
                    return;
                }

                fragmentManager.RegisterFragmentLifecycleCallbacks(new FragmentLifecycleManager(new MyDialogFragmentService()), false);
            });
        });
    });
#endif
        return builder.Build();
    }
}
```

And now, all modals will be showed in full-screen mode.

## Frequently asked questions

### Why is the content of my modal page behind the status bar on Android?

When the `DialogFragmentService` is enabled, it lays out the dialog of a modal page like the window of the activity: the content of the page extends behind the status bar, whatever the status bar color is. Keep the content clear of the status bar with the safe area, for example by setting the `SafeAreaEdges` of the page to `SafeAreaRegions.Container`. See [Modal page layout](#modal-page-layout).

## API

You can find the source code for `IDialogFragmentService` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui.Core/Interfaces/IDialogFragmentService.android.cs) and about the `FragmentLifecycleManager` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui.Core/Services/FragmentLifecycleManager.android.cs).
