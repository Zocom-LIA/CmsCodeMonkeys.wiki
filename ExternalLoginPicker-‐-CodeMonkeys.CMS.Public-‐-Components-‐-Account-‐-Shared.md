Here is the Razor component for handling external authentication services in an ASP.NET application:

### Razor Component Implementation:

```razor
@using Microsoft.AspNetCore.Authentication
@using Microsoft.AspNetCore.Identity
@using CodeMonkeys.CMS.Public.Shared.Data
@using CodeMonkeys.CMS.Public.Shared.Entities

@inject SignInManager<User> SignInManager
@inject IdentityRedirectManager RedirectManager

@if (externalLogins.Length == 0)
{
    <div>
        <p>
            There are no external authentication services configured. See this 
            <a href="https://go.microsoft.com/fwlink/?LinkID=532715">article
            about setting up this ASP.NET application to support logging in via external services</a>.
        </p>
    </div>
}
else
{
    <form class="form-horizontal" action="Account/PerformExternalLogin" method="post">
        <div>
            <AntiforgeryToken />
            <input type="hidden" name="ReturnUrl" value="@ReturnUrl" />
            <p>
                @foreach (var provider in externalLogins)
                {
                    <button type="submit" class="btn btn-primary" name="provider" value="@provider.Name" 
                        title="Log in using your @provider.DisplayName account">
                        Log in using your @provider.DisplayName
                    </button>
                }
            </p>
        </div>
    </form>
}

@code {
    private AuthenticationScheme[] externalLogins = [];

    [SupplyParameterFromQuery]
    private string? ReturnUrl { get; set; }

    protected override async Task OnInitializedAsync()
    {
        externalLogins = (await SignInManager.GetExternalAuthenticationSchemesAsync()).ToArray();
    }
}
```

### Key Points:

1. **External Logins Check**:
   - The component checks if external authentication services (`externalLogins`) are available. If none are configured, a message with a helpful link is displayed to guide the user.

2. **External Login Form**:
   - A form is created using external authentication providers (e.g., Google, Facebook, etc.). Each provider is listed with a button for the user to click and log in using that service.
   - The form includes an `AntiforgeryToken` to protect against CSRF attacks, and the `ReturnUrl` is passed as a hidden input, allowing the user to be redirected to their original destination after login.

3. **Data Injection**:
   - The `SignInManager` is injected to access the available external authentication schemes.
   - The `IdentityRedirectManager` is injected to manage redirection logic for the application, though not used directly in this example.

4. **External Authentication Handling**:
   - The `OnInitializedAsync()` method is used to load external authentication schemes asynchronously. These schemes are then rendered as buttons that allow users to sign in with their chosen external provider.

This component simplifies the external login process for users by dynamically listing all available authentication services configured for the application.