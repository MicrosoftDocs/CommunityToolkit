---
title: PopupService - .NET MAUI Community Toolkit
author: bijington
description: The PopupService provides a mechanism for displaying Popups within an application using the MVVM pattern.
ms.date: 12/31/2026
---

# PopupService

The `PopupService` provides a mechanism for displaying [Popups](./Popup.md) within an application using the MVVM pattern.

The following sections will incrementally build on how to use the `PopupService` in a .NET MAUI application.

## Creating a Popup

In order to use the `PopupService` to present a `Popup`, the `Popup` must first be registered. Based on the steps in [Displaying a Popup](./Popup.md#displaying-a-popup) the following can be created.

The XAML contents of the `Popup` can be defined as:

```xaml
<ContentView
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:viewModels="clr-namespace:MyProject.ViewModels"
    x:Class="MyProject.Popups.NamePopup"
    HorizontalOptions="Center"
    VerticalOptions="Center"
    x:DataType="viewModels:NamePopupViewModel">

    <VerticalStackLayout Spacing="6">
        <Label Text="What is your name?" />
        <Entry Text="{Binding Name}" />

        <Button Text="Save" Command="{Binding SaveCommand}" />
        <Button Text="Cancel" Command="{Binding CancelCommand}" />
    </VerticalStackLayout>
    
</ContentView>
```

![The popup asks "What is your name?" and has a text field with the name Ana, a Save button and a Cancel button, on iOS.](../images/views/popup/popup-service-name.png)

The C# contents of the `Popup` can be defined as:

```csharp
using MyProject.ViewModels;

namespace MyProject.Popups;

public partial class NamePopup : ContentView
{
    public NamePopup(NamePopupViewModel namePopupViewModel)
    {
        InitializeComponent();
        BindingContext = namePopupViewModel;
    }
}
```

The backing view model for the `Popup` can be defined as follows. It needs the `CommunityToolkit.Mvvm` NuGet package, the [MVVM Toolkit](/dotnet/communitytoolkit/mvvm/):

```csharp
using CommunityToolkit.Maui;
using CommunityToolkit.Mvvm.ComponentModel;
using CommunityToolkit.Mvvm.Input;

namespace MyProject.ViewModels;

public partial class NamePopupViewModel : ObservableObject
{
    [ObservableProperty, NotifyCanExecuteChangedFor(nameof(SaveCommand))]
    public partial string Name { get; set; } = string.Empty;

    readonly IPopupService popupService;

    public NamePopupViewModel(IPopupService popupService)
    {
        this.popupService = popupService;
    }

    [RelayCommand]
    void OnCancel()
    {
    }

    [RelayCommand(CanExecute = nameof(CanSave))]
    void OnSave()
    {
    }

    bool CanSave() => string.IsNullOrWhiteSpace(Name) is false;
}
```

## Registering a Popup

In order to first use the `IPopupService` to display a popup in your application you will need to register the popup and view model with the `MauiAppBuilder`, this can be done through the use of [Register Popup View and View Model](../extensions/servicecollection-extensions.md#register-popup-view-and-view-model).

Based on the example above the following code can be added to the MauiProgram.cs file.

```csharp
builder.Services.AddTransientPopup<NamePopup, NamePopupViewModel>();
```

A popup can also be registered without a view model, such as the `SimplePopup` from [Popup](./Popup.md#building-a-popup-in-xaml). You then show it by its own type:

```csharp
// In MauiProgram.cs
builder.Services.AddTransientPopup<SimplePopup>();

// Where you show the popup
await popupService.ShowPopupAsync<SimplePopup>(Shell.Current, PopupOptions.Empty);
```

`AddScopedPopup` and `AddSingletonPopup` register a popup with another lifetime.

## Presenting a Popup

The .NET MAUI Community Toolkit provides a mechanism to instantiate and present popups in a .NET MAUI application. The popup service is automatically registered with the `MauiAppBuilder` when using the `UseMauiCommunityToolkit` initialization method. This enables you to resolve an `IPopupService` implementation in any part of your application.

The `IPopupService` makes it possible to register a popup view and its associated view model. The ability to show a `Popup` requires a developer to pass in the current `Page`, `Shell` or `INavigation` implementation for the current window in the application. The easiest way to achieve this is through the following example.

The following example shows how to use the `IPopupService` to create and display a popup in a .NET MAUI application:

```csharp
using CommunityToolkit.Maui;
using MyProject.ViewModels;

public class MyViewModel
{
    private readonly IPopupService popupService;

    public MyViewModel(IPopupService popupService)
    {
        this.popupService = popupService;
    }

    public void DisplayPopup()
    {
        this.popupService.ShowPopup<NamePopupViewModel>(Shell.Current);
    }
}
```

Alternatively the caller can await the ShowPopupAsync method in order to handle a [result being returned](#returning-a-result). The `DisplayPopup` method can be rewritten as:

```csharp
using CommunityToolkit.Maui.Core;

public async Task DisplayPopup()
{
    IPopupResult<string> result = await this.popupService.ShowPopupAsync<NamePopupViewModel, string>(Shell.Current);

    // Result is null when the popup closes without a name: after Cancel or a tap outside of the popup
    if (result.Result is string name)
    {
        // Use the name
    }
}
```

For a more concrete example please refer to our sample application and the example in [`PopupsViewModel`](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/ViewModels/Views/Popup/PopupsViewModel.cs)

The `IPopupService` also provides methods to handle a result being returned from a Popup as covered in [Returning a result](./popup-service.md#returning-a-result).

## Passing data to a Popup view model

When presenting a Popup we sometimes need to pass data across to the underlying view model to allow for dynamic content to be presented to the user. `IPopupService` makes this possible through the overloads of the `ShowPopup` and `ShowPopupAsync` methods that takes a `IDictionary<string, object> shellParameters` parameter. This makes use of the `IQueryAttributable` interface provided with .NET MAUI Shell, for more information on using this please refer to [Process navigation data using a single method](/dotnet/maui/fundamentals/shell/navigation#process-navigation-data-using-a-single-method).

To extend the previous example of showing a `NamePopupViewModel` and its associated Popup, we can extend the `NamePopupViewModel` to implement the `IQueryAttributable` interface as follows:

```csharp
using CommunityToolkit.Mvvm.ComponentModel;

namespace MyProject.ViewModels;

public partial class NamePopupViewModel : ObservableObject, IQueryAttributable
{
    [ObservableProperty, NotifyCanExecuteChangedFor(nameof(SaveCommand))]
    public partial string Name { get; set; } = "";

    // ... the constructor and commands shown above

    public void ApplyQueryAttributes(IDictionary<string, object> query)
    {
        // Shell also calls this method when you show the popup without shellParameters
        if (query.TryGetValue(nameof(NamePopupViewModel.Name), out var name))
        {
            Name = (string)name;
        }
    }
}
```

Then the view model that presents the popup and passes the data can look as follows:

```csharp
using CommunityToolkit.Maui;
using MyProject.ViewModels;

public class MyViewModel
{
    private readonly IPopupService popupService;

    public MyViewModel(IPopupService popupService)
    {
        this.popupService = popupService;
    }

    public async Task DisplayPopup()
    {
        var queryAttributes = new Dictionary<string, object>
        {
            [nameof(NamePopupViewModel.Name)] = "Shaun"
        };

        await this.popupService.ShowPopupAsync<NamePopupViewModel>(
            Shell.Current,
            options: PopupOptions.Empty,
            shellParameters: queryAttributes);
    }
}
```

## Closing a Popup

The `PopupService` provides the `ClosePopupAsync` method that makes it possible to close a `Popup` from a view model.

### Programmatically closing a Popup

Expanding on the previous example the following implementation can be added to the `OnCancel` method:

```csharp
[RelayCommand]
async Task OnCancel()
{
    await popupService.ClosePopupAsync(Shell.Current);
}
```

This will result in the most recently displayed `Popup` being closed.

### Returning a result

When closing a `Popup` it is possible to return a result to the caller that presented the `Popup`.

Expanding on the previous example the following implementation can be added to the `OnSave` method:

```csharp
[RelayCommand(CanExecute = nameof(CanSave))]
async Task OnSave()
{
    await popupService.ClosePopupAsync(Shell.Current, Name);
}
```

This will result in the most recently displayed `Popup` being closed and the caller being returned the value in `Name` wrapped inside of an `IPopupResult<T>` implementation. Show the popup with a `TResult` of exactly the type of `Name`, here `string`, such as `ShowPopupAsync<NamePopupViewModel, string>`. See [Results of another type](Popup.md#results-of-another-type). For more information on creating a `Popup` that can return a result see [`Popup` - Returning a result](./popup/popup-result.md).

## Apps without Shell

`Shell.Current` is `null` in an app without Shell. Pass the current page instead, also to `ClosePopupAsync`:

```csharp
if (Application.Current?.Windows[0].Page is Page page)
{
    await popupService.ShowPopupAsync<NamePopupViewModel>(page);
}
```

`shellParameters` need Shell. Without it, set the view model before you show the popup. Here `services` is the app's `IServiceProvider` and `page` is the current `Page`:

```csharp
using CommunityToolkit.Maui.Extensions;
using MyProject.Popups;
using MyProject.ViewModels;

var popup = services.GetRequiredService<NamePopup>();
((NamePopupViewModel)popup.BindingContext).Name = "Shaun";
await page.ShowPopupAsync<string>(popup);
```

## Showing and closing a Popup without exceptions

The `Try` extension methods for `IPopupService` return the failure instead of throwing it. They are extension methods in the `CommunityToolkit.Maui.Extensions` namespace, so existing `IPopupService` implementations keep compiling. Each overload of `ShowPopupAsync` and `ClosePopupAsync` has a `Try` counterpart:

| Show | Close |
| --- | --- |
| `TryShowPopupAsync<T>(Page, IPopupOptions?, CancellationToken)` | `TryClosePopupAsync(Page, CancellationToken)` |
| `TryShowPopupAsync<T>(INavigation, IPopupOptions?, CancellationToken)` | `TryClosePopupAsync<T>(Page, T, CancellationToken)` |
| `TryShowPopupAsync<T>(Shell, IPopupOptions?, IDictionary<string, object>?, CancellationToken)` | `TryClosePopupAsync(INavigation, CancellationToken)` |
| `TryShowPopupAsync<T, TResult>(Page, ...)` | `TryClosePopupAsync<T>(INavigation, T, CancellationToken)` |
| `TryShowPopupAsync<T, TResult>(INavigation, ...)` | |
| `TryShowPopupAsync<T, TResult>(Shell, ...)` | |

```csharp
using CommunityToolkit.Maui;
using CommunityToolkit.Maui.Core;
using CommunityToolkit.Maui.Extensions;

public async Task<string> AskForNameAsync(INavigation navigation, CancellationToken token)
{
    return await popupService.TryShowPopupAsync<NamePopupViewModel, string>(navigation, PopupOptions.Empty, token) switch
    {
        IPopupResult<string> { Result: string name } => $"Hello, {name}",
        IPopupResult<string> => "No name",
        OperationCanceledException => "Canceled",
        Exception exception => $"Failed: {exception.Message}"
    };
}
```

- Invalid arguments throw `ArgumentNullException` at the call.
- Every other exception comes back in the union, including the `InvalidOperationException` for a popup type that isn't registered.
- When navigation removes the popup, the result is a dismissed result.

`PopupResultOrException` and the failures it returns work the same as for the `Page`, `INavigation` and `Shell` extension methods. See [Showing and closing a Popup without exceptions](Popup.md#showing-and-closing-a-popup-without-exceptions) for the full `switch`, what comes back for each failure, and the C# 15 requirement.

Like `ClosePopupAsync`, `TryClosePopupAsync` closes the popup on the `INavigation` that you pass in. See [Closing on the INavigation you pass](Popup.md#closing-on-the-inavigation-you-pass). Both wait for a popup that has not opened yet. See [Closing a Popup that has not opened yet](Popup.md#closing-a-popup-that-has-not-opened-yet).

## Examples

You can find an example of this feature in action in the [.NET MAUI Community Toolkit Sample Application](https://github.com/CommunityToolkit/Maui/blob/main/samples/CommunityToolkit.Maui.Sample/Pages/Views/).

## API

You can find the source code for `PopupService` over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui/blob/main/src/CommunityToolkit.Maui/Services/PopupService.shared.cs).

## Additional Resources

- [`Popup` - Returning a result](./popup/popup-result.md)
- [`IPopupService`](./popup-service.md)
- [`PopupOptions` - Customizing a `Popup` behavior and appearance](./popup/popup-options.md)
- [`Popup` - Combining Popup features to provide a comprehensive example](./popup/popup-complex.md)
