Here’s the implementation of the `IdentityRevalidatingAuthenticationStateProvider` class, which ensures that the user's security stamp is revalidated every 30 minutes while the user is connected to an interactive circuit in a Blazor Server app:

### Code Explanation:
- **`IdentityRevalidatingAuthenticationStateProvider`**: This server-side authentication state provider regularly checks the security stamp of the user to ensure their authentication is still valid.
- **Revalidation Interval**: The provider revalidates every 30 minutes (`TimeSpan.FromMinutes(30)`).

### Code Implementation:
```csharp
using CodeMonkeys.CMS.Public.Shared.Entities;
using Microsoft.AspNetCore.Components.Authorization;
using Microsoft.AspNetCore.Components.Server;
using Microsoft.AspNetCore.Identity;
using Microsoft.Extensions.Options;
using System.Security.Claims;

namespace CodeMonkeys.CMS.Public.Components.Account
{
    // Server-side AuthenticationStateProvider that revalidates the security stamp for the connected user
    // every 30 minutes an interactive circuit is connected.
    internal sealed class IdentityRevalidatingAuthenticationStateProvider : RevalidatingServerAuthenticationStateProvider
    {
        private readonly IServiceScopeFactory scopeFactory;
        private readonly IOptions<IdentityOptions> options;

        public IdentityRevalidatingAuthenticationStateProvider(
            ILoggerFactory loggerFactory,
            IServiceScopeFactory scopeFactory,
            IOptions<IdentityOptions> options)
            : base(loggerFactory)
        {
            this.scopeFactory = scopeFactory;
            this.options = options;
        }

        protected override TimeSpan RevalidationInterval => TimeSpan.FromMinutes(30);

        protected override async Task<bool> ValidateAuthenticationStateAsync(
            AuthenticationState authenticationState, CancellationToken cancellationToken)
        {
            // Create a new scope to fetch the UserManager
            await using var scope = scopeFactory.CreateAsyncScope();
            var userManager = scope.ServiceProvider.GetRequiredService<UserManager<User>>();

            return await ValidateSecurityStampAsync(userManager, authenticationState.User);
        }

        private async Task<bool> ValidateSecurityStampAsync(UserManager<User> userManager, ClaimsPrincipal principal)
        {
            var user = await userManager.GetUserAsync(principal);
            if (user == null)
            {
                return false; // User no longer exists
            }

            if (!userManager.SupportsUserSecurityStamp)
            {
                return true; // If security stamps are not supported, consider it valid
            }

            var principalStamp = principal.FindFirstValue(options.Value.ClaimsIdentity.SecurityStampClaimType);
            var userStamp = await userManager.GetSecurityStampAsync(user);

            return principalStamp == userStamp;
        }
    }
}
```

### Breakdown:
1. **Constructor (`IdentityRevalidatingAuthenticationStateProvider`)**:
   - Initializes with `loggerFactory`, `scopeFactory`, and `options` dependencies.
   - The `scopeFactory` allows creating new service scopes to fetch services like `UserManager` for fresh data.
   
2. **`RevalidationInterval`**:
   - Sets the revalidation interval to 30 minutes, meaning it will check if the user's authentication is still valid at that interval.
   
3. **`ValidateAuthenticationStateAsync`**:
   - Called every 30 minutes to revalidate the user's security stamp.
   - Uses the `UserManager` to fetch the user and check if their security stamp matches the one stored in the `ClaimsPrincipal`.

4. **`ValidateSecurityStampAsync`**:
   - Retrieves the user's security stamp and compares it with the stamp stored in the `ClaimsPrincipal` (which represents the authenticated user).
   - If the security stamps match, the user is still considered valid.

### Usage:
- This class is essential for securing Blazor Server apps, ensuring users remain authenticated by regularly checking their security stamps.
