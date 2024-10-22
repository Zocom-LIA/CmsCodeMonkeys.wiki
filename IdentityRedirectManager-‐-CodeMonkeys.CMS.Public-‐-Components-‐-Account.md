Here is the implementation of the `IdentityRedirectManager` class. It handles user redirects, manages status messages using cookies, and ensures that redirects are safe from open redirect vulnerabilities.

### Code Explanation:
- **`RedirectTo` Methods**: These methods redirect the user to the specified URI or the current page, appending optional query parameters and status messages via cookies.
- **Security Considerations**: The class ensures that redirects are only to well-formed URIs, preventing open redirect vulnerabilities.
- **Status Messages**: Status messages are stored in a cookie for a short time (5 seconds) and are marked as essential and `HttpOnly` for security.

### Code Implementation:

```csharp
using Microsoft.AspNetCore.Components;
using System.Diagnostics.CodeAnalysis;

namespace CodeMonkeys.CMS.Public.Components.Account
{
    internal sealed class IdentityRedirectManager
    {
        private readonly NavigationManager navigationManager;

        public IdentityRedirectManager(NavigationManager navigationManager)
        {
            this.navigationManager = navigationManager;
        }

        public const string StatusCookieName = "Identity.StatusMessage";

        private static readonly CookieBuilder StatusCookieBuilder = new()
        {
            SameSite = SameSiteMode.Strict,
            HttpOnly = true,
            IsEssential = true,
            MaxAge = TimeSpan.FromSeconds(5),
        };

        [DoesNotReturn]
        public void RedirectTo(string? uri)
        {
            uri ??= "";

            // Prevent open redirects.
            if (!Uri.IsWellFormedUriString(uri, UriKind.Relative))
            {
                uri = navigationManager.ToBaseRelativePath(uri);
            }

            // During static rendering, NavigateTo throws a NavigationException which is handled by the framework as a redirect.
            navigationManager.NavigateTo(uri);
            throw new InvalidOperationException($"{nameof(IdentityRedirectManager)} can only be used during static rendering.");
        }

        [DoesNotReturn]
        public void RedirectTo(string uri, Dictionary<string, object?> queryParameters)
        {
            var uriWithoutQuery = navigationManager.ToAbsoluteUri(uri).GetLeftPart(UriPartial.Path);
            var newUri = navigationManager.GetUriWithQueryParameters(uriWithoutQuery, queryParameters);
            RedirectTo(newUri);
        }

        [DoesNotReturn]
        public void RedirectToWithStatus(string uri, string message, HttpContext context)
        {
            context.Response.Cookies.Append(StatusCookieName, message, StatusCookieBuilder.Build(context));
            RedirectTo(uri);
        }

        private string CurrentPath => navigationManager.ToAbsoluteUri(navigationManager.Uri).GetLeftPart(UriPartial.Path);

        [DoesNotReturn]
        public void RedirectToCurrentPage() => RedirectTo(CurrentPath);

        [DoesNotReturn]
        public void RedirectToCurrentPageWithStatus(string message, HttpContext context)
            => RedirectToWithStatus(CurrentPath, message, context);
    }
}
```

### Breakdown:
1. **Constructor**:
   - Takes `NavigationManager` as a dependency to handle Blazor navigation.

2. **`RedirectTo(string? uri)`**:
   - Redirects the user to a specified URI, ensuring it is well-formed.
   - Throws an `InvalidOperationException` to signal that the redirect should occur during static rendering only.

3. **`RedirectTo(string uri, Dictionary<string, object?> queryParameters)`**:
   - Appends query parameters to the URI and performs the redirect.

4. **`RedirectToWithStatus(string uri, string message, HttpContext context)`**:
   - Adds a status message to the response cookies and redirects the user to the specified URI.
   - The status message is stored in a cookie using `HttpOnly` for security, ensuring it’s only accessible server-side.

5. **`RedirectToCurrentPage()`**:
   - Redirects the user to the current page.

6. **`RedirectToCurrentPageWithStatus(string message, HttpContext context)`**:
   - Adds a status message in a cookie and redirects the user to the current page.

### Key Features:
- **Open Redirect Protection**: By ensuring the URI is well-formed and relative, the class helps prevent open redirect attacks.
- **Status Messages via Cookies**: Temporary status messages are stored in a cookie for use in the next response cycle.
