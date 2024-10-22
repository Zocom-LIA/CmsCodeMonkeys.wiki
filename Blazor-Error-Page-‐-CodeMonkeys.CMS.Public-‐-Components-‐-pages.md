This page handles errors in a Blazor application and is routed to `/Error`. It displays a message about the error occurrence, including the request ID if available, and provides information for developers about switching to development mode for more detailed error messages.

---

### **Blazor Error Page**

---

#### **Page Setup**

- The `@page "/Error"` directive sets the route for the error page.
- The `BaseComponent<Error>` class is inherited for shared functionalities.
- The page uses server-side rendering through `InteractiveServer`.

```razor
@page "/Error"

@using System.Diagnostics
@using CodeMonkeys.CMS.Public.Components.Shared
@inherits BaseComponent<Error>
```

#### **Page Title**

- The `<PageTitle>Error</PageTitle>` sets the browser tab title to "Error."

```razor
<PageTitle>Error</PageTitle>
```

#### **Error Message Display**

The page displays a standard error message inside the `VisitorViewer` component:

- **Main Message**: A general message indicating an error occurred while processing the request.
  
- **Request ID**: If available, the request ID will be shown for tracking purposes.

- **Development Mode Information**: The page provides a warning about running the application in development mode and advises against it for deployed applications to prevent exposing sensitive information.

```razor
<VisitorViewer Title="Error">
    <h2 class="text-danger">An error occurred while processing your request.</h2>

    @if (ShowRequestId)
    {
        <p>
            <strong>Request ID:</strong> <code>@RequestId</code>
        </p>
    }

    <h3>Development Mode</h3>
    <p>
        Swapping to <strong>Development</strong> environment will display more detailed information about the error that occurred.
    </p>
    <p>
        <strong>The Development environment shouldn't be enabled for deployed applications.</strong>
        It can result in displaying sensitive information from exceptions to end users.
        For local debugging, enable the <strong>Development</strong> environment by setting the <strong>ASPNETCORE_ENVIRONMENT</strong> environment variable to <strong>Development</strong>
        and restarting the app.
    </p>
</VisitorViewer>
```

#### **Code Behind: Request ID Logic**

- The request ID is fetched from the current `Activity` or `HttpContext.TraceIdentifier`.
- The `ShowRequestId` property checks if the request ID is not null or empty, allowing the page to conditionally display it.

```razor
@code {
    [CascadingParameter]
    private HttpContext? HttpContext { get; set; }

    private string? RequestId { get; set; }
    private bool ShowRequestId => !string.IsNullOrEmpty(RequestId);

    protected override void OnInitialized() =>
        RequestId = Activity.Current?.Id ?? HttpContext?.TraceIdentifier;

    protected override async Task OnInitializedAsync() =>
        await base.OnInitializedAsync();
}
```

---

### **Summary**

This error page effectively informs users that an error occurred and, if available, shows a `Request ID` for debugging purposes. It also provides helpful instructions to developers about enabling development mode for more detailed error information. The content is displayed inside the `VisitorViewer` component, maintaining a consistent layout with other visitor-facing components in the application.