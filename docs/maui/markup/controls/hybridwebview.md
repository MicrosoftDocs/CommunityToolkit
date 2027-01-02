---
title: HybridWebView in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Host your own HTML and JavaScript in a .NET MAUI HybridWebView with C# Markup, send messages both ways, call JavaScript from C# and call C# from JavaScript.
ms.date: 12/25/2026
---

# HybridWebView in C# Markup

The following page shows your own web page, sends it a message when a button is clicked and shows the messages that it sends back:

```csharp
using CommunityToolkit.Maui.Markup;
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

class WebContentPage : ContentPage
{
    readonly HybridWebView webView;
    readonly Label statusLabel;

    public WebContentPage()
    {
        Content = new Grid()
            .RowDefinitions(Star, Auto, Auto)
            .RowSpacing(12)
            .Children(
                new HybridWebView()
                    .Row(0).Column(0)
                    .Assign(out webView)
                    .OnRawMessageReceived(HandleRawMessageReceived),

                new Label()
                    .Text("No message yet")
                    .Row(1).Column(0)
                    .CenterHorizontal()
                    .Assign(out statusLabel),

                new Button()
                    .Text("Send to web page")
                    .Row(2).Column(0)
                    .Margins(left: 16, right: 16, bottom: 16)
                    .OnClicked(() => webView.SendRawMessage("Hello from .NET")));
    }

    void HandleRawMessageReceived(HybridWebViewRawMessageReceivedEventArgs e)
    {
        Dispatcher.Dispatch(() => statusLabel.Text = e.Message);
    }
}
```

![A web page with the bold heading My web page and a Send to .NET button, above the text No message yet and a blue Send to web page button](../../images/markup/hybridwebview-messages.png)

Each method returns the [`HybridWebView`](xref:Microsoft.Maui.Controls.HybridWebView), so you can chain them. Properties without a method go in the braces after `new HybridWebView`. [Properties](#properties) lists the view's own properties.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Web content

Put your web files in the *Resources/Raw/wwwroot* folder of your project. The view shows *index.html* from that folder. This *index.html* goes with the sample above:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <style>
        body { background: white; color: black; font-family: sans-serif; }
        @media (prefers-color-scheme: dark) {
            body { background: black; color: white; }
        }
    </style>
    <script src="_framework/hybridwebview.js"></script>
    <script>
        window.addEventListener("HybridWebViewMessageReceived",
            e => document.getElementById("message").textContent = e.detail.message);
    </script>
</head>
<body>
    <h1 id="message">My web page</h1>
    <button onclick="window.HybridWebView.SendRawMessage('Hello from JavaScript')">
        Send to .NET
    </button>
</body>
</html>
```

The `_framework/hybridwebview.js` script is part of .NET MAUI. You don't add that file to your project.

For another folder or start page, call `HybridRoot` and `DefaultFile`. This view shows *Resources/Raw/help/start.html*:

```csharp
new HybridWebView()
    .HybridRoot("help")
    .DefaultFile("start.html");
```

Call both before the view is shown. A later change does nothing until the page loads again. With `null`, both methods throw an `ArgumentNullException`, because the app would currently crash when the page loads ([dotnet/maui#42496](https://github.com/dotnet/maui/issues/42496)). For a value that may be missing, write the default yourself, such as `.DefaultFile(startPage ?? "index.html")`.

To inspect your web page with the developer tools of a browser, call `builder.Services.AddHybridWebViewDeveloperTools()` in *MauiProgram.cs* for debug builds.

## Messages

A raw message is a `string` that you send between C# and JavaScript:

| Direction | Send | Receive |
| --------- | ---- | ------- |
| C# to JavaScript | `webView.SendRawMessage(text)` | The `HybridWebViewMessageReceived` event of `window` |
| JavaScript to C# | `window.HybridWebView.SendRawMessage(text)` | The `RawMessageReceived` event |

Android currently raises `RawMessageReceived` on a background thread, and the app crashes when the handler changes a control there ([dotnet/maui#42498](https://github.com/dotnet/maui/issues/42498)). Use `Dispatcher.Dispatch` for such a change, as in the first sample.

## Call JavaScript

`InvokeJavaScriptAsync` calls a JavaScript function of your web page and returns its result. For example, your web page can have this function:

```javascript
function addNumbers(a, b) {
    return a + b;
}
```

The values travel as JSON, so list their types in a `JsonSerializerContext`. The following method calls `addNumbers`:

```csharp
using System.Text.Json.Serialization;

static class Calculator
{
    public static Task<double> AddNumbers(HybridWebView webView, double first, double second) =>
        webView.InvokeJavaScriptAsync<double>(
            "addNumbers",
            CalculatorJsonContext.Default.Double,
            [first, second],
            [CalculatorJsonContext.Default.Double, CalculatorJsonContext.Default.Double]);
}

[JsonSerializable(typeof(double))]
partial class CalculatorJsonContext : JsonSerializerContext;
```

Call it after your web page has loaded, for example when the user clicks a button. Before that, the call never returns.

For a short piece of JavaScript, `await webView.EvaluateJavaScriptAsync("document.title")` returns the result as a `string`. If a function that you call with `InvokeJavaScriptAsync` throws an error, your C# code gets an exception.

## Call C# from JavaScript

Give the view an object with `SetInvokeJavaScriptTarget`. JavaScript can then call its public methods. List every parameter type and return type in a `JsonSerializerContext`:

```csharp
using System.Text.Json.Serialization;

class CartPage : ContentPage
{
    public CartPage()
    {
        Content = new HybridWebView()
            .Invoke(view => view.SetInvokeJavaScriptTarget(
                new CartActions(), CartJsonContext.Default));
    }
}

public class CartActions
{
    public string AddToCart(string product) => $"Added {product}";
}

[JsonSerializable(typeof(string))]
partial class CartJsonContext : JsonSerializerContext;
```

In your web page, call the method by its name:

```javascript
const result = await window.HybridWebView.InvokeDotNet('AddToCart', ['Coffee']);
```

Use the `SetInvokeJavaScriptTarget` overload with the JSON context, as shown. It works with trimming and Native AOT.

When JavaScript passes an object, its property names must match the C# property names, including upper and lower case: `{ Name: 'Coffee' }`, not `{ name: 'Coffee' }`.

Android runs the C# method on a background thread. To change a control in it, use `MainThread.BeginInvokeOnMainThread`.

## Bindings

`Bind` connects a property of the view to a property of the view model:

```csharp
new HybridWebView()
    .Bind(HybridWebView.HybridRootProperty, static (HelpViewModel vm) => vm.ContentFolder);
```

In this sample, `HelpViewModel` stands for your own view model. It must be the view's binding context: set it as the `BindingContext` of the page. A new value of `HybridRoot` or `DefaultFile` doesn't reload a page that the view already shows. The binding must not give `null`: the app currently crashes when the page loads.

For more, see [Bindings](../bindings.md).

## Commands

A `HybridWebView` has no command, and `BindCommand` throws an `ArgumentException` on it. To run a command of the view model, call it from an event handler:

```csharp
class SupportPage : ContentPage
{
    public SupportPage(HelpViewModel viewModel)
    {
        Content = new HybridWebView()
            .OnRawMessageReceived(e =>
                Dispatcher.Dispatch(() => viewModel.OpenTopicCommand.Execute(e.Message)));
    }
}
```

For more, see [Commands](../commands.md).

## Events

Each event has a method with `On` in front of its name, such as `OnRawMessageReceived`, which adds a handler and returns the view. The handlers of `OnWebViewInitializing` and `OnWebResourceRequested` can't be async, because .NET MAUI uses what they set as soon as they return. An async handler is a build error, [`MCTM011`](../diagnostics.md#mctm011).

| Event | Raised when |
| ----- | ----------- |
| `RawMessageReceived` | JavaScript sends a raw message. `e.Message` holds it. |
| `WebViewInitializing` | The web view of the platform is being created, so you can configure it |
| `WebViewInitialized` | The web view of the platform is ready |
| `WebResourceRequested` | The web page asks for a file or address. You can answer the request yourself. iOS and Mac Catalyst don't raise it for `http` and `https` addresses. |

The following view answers the request for *settings.json* from C#. In your web page, load it with `fetch("/settings.json")`:

```csharp
new HybridWebView()
    .OnWebResourceRequested(e =>
    {
        if (e.Uri.AbsolutePath is "/settings.json")
        {
            byte[] json = """{ "theme": "compact" }"""u8.ToArray();
            e.Handled = true;
            e.SetResponse(200, "OK", "application/json", new MemoryStream(json));
        }
    });
```

For more, see [Events](../events.md).

## Colors

A hybrid web view shows the colors of your web page. To change them, change your CSS.

## Size and margin

In a [`Grid`](../layouts/grid.md) or as the content of a page, a hybrid web view fills its space. In a stack layout, set its size:

```csharp
new HybridWebView()
    .Height(400)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

## Position

Let a hybrid web view fill the space that its layout gives it. To place a view that doesn't fill its layout, also set its size:

```csharp
new HybridWebView()
    .Size(320, 400)
    .CenterHorizontal()
    .Top();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new HybridWebView()
    .Row(0)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

`AppThemeBinding` and the color methods with a `light` and a `dark` value change properties of the view, not the web page inside it. Set the colors of the web page in your CSS, with the `prefers-color-scheme` media query:

```html
<style>
    body { background: white; color: black; }
    @media (prefers-color-scheme: dark) {
        body { background: black; color: white; }
    }
</style>
```

Test both themes on each platform that your app supports. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<HybridWebView>` holds property values that several views share:

```csharp
static class HybridWebViewStyles
{
    public static Style<HybridWebView> Panel { get; } = new(
        (HybridWebView.HeightRequestProperty, 400.0),
        (HybridWebView.MarginProperty, new Thickness(16, 8)));
}
```

```csharp
new HybridWebView()
    .Style(HybridWebViewStyles.Panel);
```

For more, see [Styles](../styles.md).

## Disable or hide

`IsVisible(false)` hides the view. To show it only when there's something to show, bind `IsVisible`:

```csharp
new HybridWebView()
    .Bind(HybridWebView.IsVisibleProperty, static (HelpViewModel vm) => vm.HasHelp);
```

## Accessibility and UI tests

Screen readers read the content of the web page, so give your HTML headings, labels for its controls and descriptions for its images. `AutomationId` is the name that UI tests use to find the view:

```csharp
new HybridWebView()
    .AutomationId("HelpWebView");
```

For more, see [Accessibility](../accessibility.md).

## Properties

`HybridWebView` itself declares these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsVisible`, are in the sections above.

| `HybridWebView` property | Type | In C# Markup |
| ------------------------ | ---- | ------------ |
| `DefaultFile` | `string` | `new HybridWebView().DefaultFile("start.html")` |
| `HybridRoot` | `string` | `new HybridWebView().HybridRoot("help")` |

## Examples

You can find a `HybridWebView` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/WebViewsPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [HybridWebView in .NET MAUI](/dotnet/maui/user-interface/controls/hybridwebview)
- [WebView in C# Markup](webview.md)
