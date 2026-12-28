---
title: WebView in C# Markup - .NET MAUI Community Toolkit
author: TheCodeTraveler
description: Show a web page or HTML in a .NET MAUI WebView with C# Markup, go back and forward, run JavaScript, react to navigation and set its size and position.
ms.date: 12/25/2026
---

# WebView in C# Markup

The following page shows a web page, with a **Back** and a **Forward** button below it:

```csharp
using CommunityToolkit.Maui.Markup;
using static CommunityToolkit.Maui.Markup.GridRowsColumns;

class HelpPage : ContentPage
{
    public HelpPage(HelpViewModel viewModel)
    {
        BindingContext = viewModel;

        Content = new Grid()
            .RowDefinitions(Star, Auto)
            .ColumnDefinitions(Star, Star)
            .Spacing(12)
            .Children(
                new WebView()
                    .Row(0).Column(0, 2)
                    .Bind(WebView.SourceProperty, static (HelpViewModel vm) => vm.Url)
                    .Assign(out WebView webView),

                new Button()
                    .Text("Back")
                    .Row(1).Column(0)
                    .Margins(left: 16, bottom: 16)
                    .Bind(Button.IsEnabledProperty,
                        static (WebView view) => view.CanGoBack, source: webView)
                    .OnClicked(() => webView.GoBack()),

                new Button()
                    .Text("Forward")
                    .Row(1).Column(1)
                    .Margins(right: 16, bottom: 16)
                    .Bind(Button.IsEnabledProperty,
                        static (WebView view) => view.CanGoForward, source: webView)
                    .OnClicked(() => webView.GoForward()));
    }
}

class HelpViewModel
{
    public string Url { get; } = "https://learn.microsoft.com/dotnet/maui";
}
```

![The .NET MAUI documentation in a web view, with a Back button and a Forward button below it](../../images/markup/webview-help.png)

Each method returns the [`WebView`](xref:Microsoft.Maui.Controls.WebView), so you can chain them. Properties without a method go in the braces after `new WebView`. [Properties](#properties) lists the web view's own properties.

[!INCLUDE [NuGet package](../../includes/markup-setup.md)]

## Web pages

To show a web page, pass its address to `Source`, as a `string` or a `Uri`. Write the whole address, with `https://`:

```csharp
new WebView().Source("https://learn.microsoft.com/dotnet/maui");
```

Android, iOS and Mac Catalyst block addresses that start with `http://` unless your app allows them. See [Android network configuration](/dotnet/maui/data-cloud/local-web-services#android-network-configuration) and, for iOS and Mac Catalyst, [App Transport Security](/dotnet/maui/user-interface/controls/webview#configure-app-transport-security-on-ios-and-mac-catalyst).

## HTML

To show HTML that your app builds, pass it to `SourceFromHtml`:

```csharp
new WebView()
    .SourceFromHtml("""
        <html>
        <head><meta name="viewport" content="width=device-width, initial-scale=1"></head>
        <body><h1>Welcome</h1><p>Thanks for joining.</p></body>
        </html>
        """);
```

Keep the `viewport` line in your HTML. Without it, the text is very small on an iPhone.

Relative links, images and scripts in the HTML start from the app's own files, in the *Resources/Raw* folder. To start them from a website, pass `baseUrl`. End a folder's address with `/`, or its last part is dropped:

```csharp
new WebView()
    .SourceFromHtml("""
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <a href="faq.html">Questions and answers</a>
        """,
        baseUrl: "https://example.com/help/");
```

This link goes to `https://example.com/help/faq.html`.

`SourceFromHtml` sets the HTML once. For HTML that changes, [bind it](#bindings).

To clear the web view, call `SourceFromHtml("")`. `Source(null)` doesn't always remove the page, and for a `string` variable that is `null`, Windows shows an error page.

To show an HTML file of your app, put it in the *Resources/Raw* folder of your project and pass its name to `Source`:

```csharp
new WebView().Source("terms.html");
```

Pass the name as a `string`, not as a `Uri`. A `Uri` works only with a whole address: `new Uri("terms.html")` throws a `UriFormatException`. The file can load CSS files, scripts and images that are also in *Resources/Raw*.

## Navigation

`GoBack` and `GoForward` move through the pages that the user visited. `CanGoBack` and `CanGoForward` say whether there's a page to go to, as in the first sample. `Reload` loads the current page again:

```csharp
new Button()
    .Text("Reload")
    .OnClicked(() => webView.Reload());
```

In this sample and the next ones, `webView` is a `WebView` that you keep with `Assign`, as in the first sample.

## JavaScript

`EvaluateJavaScriptAsync` runs JavaScript in the page and returns the result as a `string`. Call it after the page has loaded, for example in an `OnNavigated` handler:

```csharp
class ArticlePage : ContentPage
{
    public ArticlePage()
    {
        Content = new WebView()
            .Source("https://learn.microsoft.com/dotnet/maui")
            .OnNavigated(HandleNavigated);
    }

    async Task HandleNavigated(WebView webView, WebNavigatedEventArgs e)
    {
        if (e.Result is WebNavigationResult.Success)
        {
            Title = await webView.EvaluateJavaScriptAsync("document.title");
        }
    }
}
```

To send messages between JavaScript and C#, use a [`HybridWebView`](hybridwebview.md).

## Cookies and user agent

To send a cookie with the requests of the web view, pass a `CookieContainer` with the cookie to `Cookies`:

```csharp
using System.Net;

var cookies = new CookieContainer();
cookies.Add(new Cookie("theme", "compact", "/", "example.com"));

new WebView()
    .Cookies(cookies)
    .UserAgent("ContosoApp/1.0")
    .Source("https://example.com");
```

`UserAgent` is the name that the web view sends to the web server.

In .NET MAUI 11, cookies behave differently on each platform:

| While `Cookies` is set | iOS and Mac Catalyst | Android | Windows |
| ---------------------- | -------------------- | ------- | ------- |
| The first request has the app's cookies | Yes | Yes | No, only later requests |
| A cookie that the website sets | Is kept, also in the container | Is deleted | Is deleted |
| The app adds a cookie after the page has loaded, then the user follows a link | It isn't sent, and it's removed from the container | It's sent | It isn't sent, and it's removed from the container |
| The app adds a cookie after the page has loaded, then changes `Source` | It's sent | It's sent | It's sent |

- Add your cookies before the page loads. When the app adds one later and the user follows a link, iOS, Mac Catalyst and Windows currently drop it ([dotnet/maui#42499](https://github.com/dotnet/maui/issues/42499)). To send it anyway, call `Source` with the current address again, which loads the page again.
- Don't keep `Cookies` set on a web view in which the user signs in on a website. Android and Windows currently delete the website's session cookie, even when the container is empty, so the sign-in doesn't last ([dotnet/maui#42495](https://github.com/dotnet/maui/issues/42495)). They also delete the cookies that JavaScript sets. If the web view needs cookies from your app, call `Cookies(null)` in `OnNavigated`, when the first page has loaded. The web view then keeps the cookies that it has.
- On Windows, the first request currently doesn't have the app's cookies ([dotnet/maui#42497](https://github.com/dotnet/maui/issues/42497)). The issue shows a workaround.

## Bindings

`Bind` connects a property of the web view to a property of the view model. The web view loads the new page when the view model raises `PropertyChanged`:

```csharp
new WebView()
    .Bind(WebView.SourceProperty, static (ArticleViewModel vm) => vm.Url);
```

In this sample and the next ones, `ArticleViewModel` stands for your own view model. It must be the web view's binding context: set it as the `BindingContext` of the page, as in the first sample.

The property can be a `string` or a `Uri`. To show HTML from the view model, bind the `Html` of an `HtmlWebViewSource`. The source gets the web view's binding context:

```csharp
new WebView()
    .Source(new HtmlWebViewSource()
        .Bind(HtmlWebViewSource.HtmlProperty, static (ArticleViewModel vm) => vm.Html));
```

To clear the page, set `Html` in the view model to an empty string. With `null`, iOS and Mac Catalyst currently keep the old page ([dotnet/maui#42500](https://github.com/dotnet/maui/issues/42500)).

For more, see [Bindings](../bindings.md).

## Commands

A `WebView` has no command, and `BindCommand` throws an `ArgumentException` on it. To run a command of the view model, call it from an event handler:

```csharp
class ReaderPage : ContentPage
{
    public ReaderPage(ArticleViewModel viewModel)
    {
        Content = new WebView()
            .Source(viewModel.Url)
            .OnNavigated(e => viewModel.MarkAsReadCommand.Execute(e.Url));
    }
}
```

For more, see [Commands](../commands.md).

## Events

| Event | Raised when |
| ----- | ----------- |
| `Navigating` | The web view is about to load a page. Set `e.Cancel` to `true` to stop it. |
| `Navigated` | The web view finished loading. `e.Result` says whether it succeeded. |
| `ProcessTerminated` | The system process that shows the page stopped unexpectedly |

`OnNavigating`, `OnNavigated` and `OnProcessTerminated` add a handler and return the web view:

```csharp
new WebView()
    .OnNavigating(e => e.Cancel = !e.Url.StartsWith("https://", StringComparison.Ordinal));
```

The handler of `OnNavigating` can't be async, because .NET MAUI reads `e.Cancel` as soon as it returns. An async handler is a build error, [`MCTM011`](../diagnostics.md#mctm011). When your handler must `await` something after it sets `e.Cancel`, add it to the event with `Invoke` and `+=`. The following page opens links to other sites in the browser of the device:

```csharp
class DocsPage : ContentPage
{
    public DocsPage()
    {
        Content = new WebView()
            .Source("https://learn.microsoft.com/dotnet/maui")
            .Invoke(webView => webView.Navigating += HandleNavigating);
    }

    async void HandleNavigating(object? sender, WebNavigatingEventArgs e)
    {
        if (Uri.TryCreate(e.Url, UriKind.Absolute, out Uri? uri)
            && uri.Scheme is "https"
            && uri.Host is not "learn.microsoft.com")
        {
            e.Cancel = true;
            await Launcher.OpenAsync(uri);
        }
    }
}
```

Set `e.Cancel` before the first `await` of your handler.

The following page shows an activity indicator while a page loads:

```csharp
class NewsPage : ContentPage
{
    public NewsPage()
    {
        ActivityIndicator indicator = new ActivityIndicator().Row(0).Column(0).Center();

        Content = new Grid()
            .Children(
                new WebView()
                    .Source("https://learn.microsoft.com/dotnet/maui")
                    .Row(0).Column(0)
                    .OnNavigating(() => indicator.IsRunning = true)
                    .OnNavigated(() => indicator.IsRunning = false),

                indicator);
    }
}
```

For more, see [Events](../events.md).

## Colors

A web view shows the colors of the web page. To change them, change the HTML or CSS.

## Size and margin

A web view has no size of its own. In a [`Grid`](../layouts/grid.md) or as the content of a page, it fills its space. In a `VerticalStackLayout`, `HorizontalStackLayout` or `StackLayout`, set its size, or it doesn't show:

```csharp
new WebView()
    .Source("terms.html")
    .Height(300)
    .Margin(16, 8);
```

[!INCLUDE [Size and margin](../../includes/markup-size-margin.md)]

## Position

Let a web view fill the space that its layout gives it. To place a web view that doesn't fill its layout, also set its size:

```csharp
new WebView()
    .Source("terms.html")
    .Size(320, 400)
    .CenterHorizontal()
    .Top();
```

[!INCLUDE [Position](../../includes/markup-position.md)]

In a [`Grid`](../layouts/grid.md), choose the cell with `Row` and `Column`:

```csharp
new WebView()
    .Source("terms.html")
    .Row(0)
    .Column(0);
```

For more, see [Size, margin and position](../size-and-position.md).

## Light and dark theme

For your own HTML, `AppThemeBinding` can choose one page for the light theme and one for the dark theme. The web view loads the other page when the theme changes:

```csharp
new WebView()
    .AppThemeBinding<WebView, WebViewSource>(
        WebView.SourceProperty,
        new HtmlWebViewSource().Html("""
            <meta name="viewport" content="width=device-width, initial-scale=1">
            <body style="background:white;color:black"><h1>Welcome</h1></body>
            """),
        new HtmlWebViewSource().Html("""
            <meta name="viewport" content="width=device-width, initial-scale=1">
            <body style="background:black;color:white"><h1>Welcome</h1></body>
            """));
```

`BackgroundColor` and `Background` also take a `light` and a `dark` value, such as `BackgroundColor(light: Colors.White, dark: Colors.Black)`. For more, see [Light and dark theme](../theming.md).

## Styles

A `Style<WebView>` holds property values that several web views share:

```csharp
static class WebViewStyles
{
    public static Style<WebView> Preview { get; } = new(
        (WebView.HeightRequestProperty, 300.0),
        (WebView.MarginProperty, new Thickness(16, 8)));
}
```

```csharp
new WebView()
    .Source("terms.html")
    .Style(WebViewStyles.Preview);
```

For more, see [Styles](../styles.md).

## Disable or hide

`IsVisible(false)` hides the web view. To show it only when there's something to show, bind `IsVisible`:

```csharp
new WebView()
    .Bind(WebView.SourceProperty, static (ArticleViewModel vm) => vm.Url)
    .Bind(WebView.IsVisibleProperty, static (ArticleViewModel vm) => vm.HasArticle);
```

## Accessibility and UI tests

Screen readers read the content of the web page, so give your own HTML headings and descriptions for its images. `AutomationId` is the name that UI tests use to find the web view:

```csharp
new WebView()
    .Source("terms.html")
    .AutomationId("TermsWebView");
```

For more, see [Accessibility](../accessibility.md).

## Properties

`WebView` itself declares these properties. Properties that every control has, such as `BackgroundColor`, `Margin` and `IsVisible`, are in the sections above.

| `WebView` property | Type | In C# Markup |
| ------------------ | ---- | ------------ |
| `CanGoBack` | `bool` | Read-only: `true` when `GoBack` has a page to go to |
| `CanGoForward` | `bool` | Read-only: `true` when `GoForward` has a page to go to |
| `Cookies` | `CookieContainer` | `new WebView().Cookies(new System.Net.CookieContainer())` |
| `Source` | `WebViewSource` | `new WebView().Source("https://learn.microsoft.com")`, or `SourceFromHtml` for HTML |
| `UserAgent` | `string` | `new WebView().UserAgent("ContosoApp/1.0")` |

`Source` holds a `UrlWebViewSource` or an `HtmlWebViewSource`. Their properties have methods too:

| Property of the source | Type | In C# Markup |
| ---------------------- | ---- | ------------ |
| `HtmlWebViewSource.BaseUrl` | `string` | `new HtmlWebViewSource().BaseUrl("https://example.com/")` |
| `HtmlWebViewSource.Html` | `string` | `new HtmlWebViewSource().Html("<h1>Welcome</h1>")` |
| `UrlWebViewSource.Url` | `string` | `new UrlWebViewSource().Url("https://example.com/")` |

## Examples

You can find a `WebView` in action in the [.NET MAUI Community Toolkit Markup Sample Application](https://github.com/CommunityToolkit/Maui.Markup/blob/main/samples/CommunityToolkit.Maui.Markup.Sample/Pages/WebViewsPage.cs).

## API

You can find the source code for the C# Markup methods over on the [.NET MAUI Community Toolkit GitHub repository](https://github.com/CommunityToolkit/Maui.Markup/tree/main/src/CommunityToolkit.Maui.Markup).

## See also

- [WebView in .NET MAUI](/dotnet/maui/user-interface/controls/webview)
- [HybridWebView in C# Markup](hybridwebview.md)
