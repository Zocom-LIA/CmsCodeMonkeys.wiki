Here is the implementation for redirecting the user to the login page with a return URL when a component is initialized:

### Code Implementation:

```razor
@inject NavigationManager NavigationManager

@code {
    protected override void OnInitialized()
    {
        // Redirect to the login page with a returnUrl parameter that contains the current URI.
        var currentUrl = Uri.EscapeDataString(NavigationManager.Uri);
        NavigationManager.NavigateTo($"Account/Login?returnUrl={currentUrl}", forceLoad: true);
    }
}
```

### Key Points:

1. **NavigationManager Injection**:
   - The `NavigationManager` is injected to handle navigation and redirection in the application.

2. **OnInitialized Method**:
   - The `OnInitialized` lifecycle method is used to trigger a redirection as soon as the component is initialized.
   - The current URL is encoded using `Uri.EscapeDataString()` to ensure the URL is safe for use in a query string.
   - The user is redirected to the `Account/Login` page, with a `returnUrl` parameter that contains the current page's URL, allowing the user to return to the original page after successful authentication.

This structure ensures smooth navigation to the login page while retaining the return URL for redirecting back to the original page after login.