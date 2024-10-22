Here is the implementation of the `IdentityComponentsEndpointRouteBuilderExtensions` class. This class extends the `IEndpointRouteBuilder` to map additional Identity-related endpoints required for the authentication and user management components in your application.

### Code Implementation:

```csharp
using CodeMonkeys.CMS.Public.Components.Account.Pages;
using CodeMonkeys.CMS.Public.Components.Account.Pages.Manage;
using CodeMonkeys.CMS.Public.Shared.Entities;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Components.Authorization;
using Microsoft.AspNetCore.Http.Extensions;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Primitives;
using System.Security.Claims;
using System.Text.Json;

namespace Microsoft.AspNetCore.Routing
{
    internal static class IdentityComponentsEndpointRouteBuilderExtensions
    {
        // These endpoints are required by the Identity Razor components defined in the /Components/Account/Pages directory of this project.
        public static IEndpointConventionBuilder MapAdditionalIdentityEndpoints(this IEndpointRouteBuilder endpoints)
        {
            ArgumentNullException.ThrowIfNull(endpoints);

            // Map the group for the /Account related endpoints.
            var accountGroup = endpoints.MapGroup("/Account");

            // Endpoint for performing external login.
            accountGroup.MapPost("/PerformExternalLogin", (
                HttpContext context,
                [FromServices] SignInManager<User> signInManager,
                [FromForm] string provider,
                [FromForm] string returnUrl) =>
            {
                IEnumerable<KeyValuePair<string, StringValues>> query = [
                    new("ReturnUrl", returnUrl),
                    new("Action", ExternalLogin.LoginCallbackAction)];

                var redirectUrl = UriHelper.BuildRelative(
                    context.Request.PathBase,
                    "/Account/ExternalLogin",
                    QueryString.Create(query));

                var properties = signInManager.ConfigureExternalAuthenticationProperties(provider, redirectUrl);
                return TypedResults.Challenge(properties, [provider]);
            });

            // Endpoint for logging out the user.
            accountGroup.MapPost("/Logout", async (
                ClaimsPrincipal user,
                SignInManager<User> signInManager,
                [FromForm] string returnUrl) =>
            {
                await signInManager.SignOutAsync();
                return TypedResults.LocalRedirect($"~/{returnUrl}");
            });

            // Map a sub-group for /Manage related endpoints, which requires authorization.
            var manageGroup = accountGroup.MapGroup("/Manage").RequireAuthorization();

            // Endpoint to link an external login provider.
            manageGroup.MapPost("/LinkExternalLogin", async (
                HttpContext context,
                [FromServices] SignInManager<User> signInManager,
                [FromForm] string provider) =>
            {
                // Clear the external cookie to ensure a clean login process.
                await context.SignOutAsync(IdentityConstants.ExternalScheme);

                var redirectUrl = UriHelper.BuildRelative(
                    context.Request.PathBase,
                    "/Account/Manage/ExternalLogins",
                    QueryString.Create("Action", ExternalLogins.LinkLoginCallbackAction));

                var properties = signInManager.ConfigureExternalAuthenticationProperties(provider, redirectUrl, signInManager.UserManager.GetUserId(context.User));
                return TypedResults.Challenge(properties, [provider]);
            });

            // Logger for tracking personal data download requests.
            var loggerFactory = endpoints.ServiceProvider.GetRequiredService<ILoggerFactory>();
            var downloadLogger = loggerFactory.CreateLogger("DownloadPersonalData");

            // Endpoint for downloading personal data.
            manageGroup.MapPost("/DownloadPersonalData", async (
                HttpContext context,
                [FromServices] UserManager<User> userManager,
                [FromServices] AuthenticationStateProvider authenticationStateProvider) =>
            {
                var user = await userManager.GetUserAsync(context.User);
                if (user is null)
                {
                    return Results.NotFound($"Unable to load user with ID '{userManager.GetUserId(context.User)}'.");
                }

                var userId = await userManager.GetUserIdAsync(user);
                downloadLogger.LogInformation("User with ID '{UserId}' asked for their personal data.", userId);

                // Only include personal data for download.
                var personalData = new Dictionary<string, string>();
                var personalDataProps = typeof(User).GetProperties().Where(
                    prop => Attribute.IsDefined(prop, typeof(PersonalDataAttribute)));
                foreach (var p in personalDataProps)
                {
                    personalData.Add(p.Name, p.GetValue(user)?.ToString() ?? "null");
                }

                var logins = await userManager.GetLoginsAsync(user);
                foreach (var l in logins)
                {
                    personalData.Add($"{l.LoginProvider} external login provider key", l.ProviderKey);
                }

                personalData.Add("Authenticator Key", (await userManager.GetAuthenticatorKeyAsync(user))!);
                var fileBytes = JsonSerializer.SerializeToUtf8Bytes(personalData);

                context.Response.Headers.TryAdd("Content-Disposition", "attachment; filename=PersonalData.json");
                return TypedResults.File(fileBytes, contentType: "application/json", fileDownloadName: "PersonalData.json");
            });

            return accountGroup;
        }
    }
}
```

### Explanation of Key Parts:

1. **`MapAdditionalIdentityEndpoints`**:
   - Maps several endpoints related to Identity components and external authentication.
   - The `/Account/PerformExternalLogin` endpoint allows users to log in using external providers such as Google or Facebook.
   - The `/Account/Logout` endpoint allows users to log out.
   - The `/Manage/LinkExternalLogin` endpoint allows users to link an external login provider to their account.
   - The `/Manage/DownloadPersonalData` endpoint allows users to download their personal data, including information stored in their account, logins, and authenticator keys.

2. **`Personal Data Download`**:
   - The personal data download logs a request and serializes the user's personal information into a JSON file for download.
   - Includes all properties of the `User` entity marked with the `[PersonalData]` attribute.

3. **External Login**:
   - The `/PerformExternalLogin` and `/LinkExternalLogin` endpoints allow users to authenticate with external providers and link external accounts to their profile.
   - These endpoints redirect to external login providers and handle callback redirections.

This implementation integrates Identity management and external authentication into your application, allowing users to log in, manage their accounts, link external accounts, and download their data securely.