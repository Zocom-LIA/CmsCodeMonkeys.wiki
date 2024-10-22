Here’s the code you provided formatted as a helper class that deals with retrieving the current user using the `UserManager` class. If the user is not found, it uses the `IdentityRedirectManager` to handle the redirection.

### Code Explanation:
- **`IdentityUserAccessor`**: This class is intended to be used internally to ensure the user is properly retrieved from the `HttpContext`. If the user is not found, it triggers a redirection to an error page via the `IdentityRedirectManager`.
  
### Code Implementation:
```csharp
using CodeMonkeys.CMS.Public.Shared.Entities;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Http;
using System.Threading.Tasks;

namespace CodeMonkeys.CMS.Public.Components.Account
{
    internal sealed class IdentityUserAccessor
    {
        private readonly UserManager<User> userManager;
        private readonly IdentityRedirectManager redirectManager;

        public IdentityUserAccessor(UserManager<User> userManager, IdentityRedirectManager redirectManager)
        {
            this.userManager = userManager;
            this.redirectManager = redirectManager;
        }

        public async Task<User> GetRequiredUserAsync(HttpContext context)
        {
            var user = await userManager.GetUserAsync(context.User);

            if (user is null)
            {
                redirectManager.RedirectToWithStatus(
                    "Account/InvalidUser", 
                    $"Error: Unable to load user with ID '{userManager.GetUserId(context.User)}'.", 
                    context
                );
            }

            return user;
        }
    }
}
```

### Breakdown:
1. **Constructor (`IdentityUserAccessor`)**:
   - Injects the `UserManager<User>` and `IdentityRedirectManager` to handle user retrieval and redirects.
   
2. **Method (`GetRequiredUserAsync`)**:
   - Retrieves the authenticated user from the `HttpContext`. If the user is `null`, it triggers a redirect to the "Account/InvalidUser" page, passing an error message and context.

### Usage:
- This class is useful in scenarios where you need to ensure a user is authenticated and loaded properly within your Blazor or ASP.NET Core application. If the user is not found, the `redirectManager` ensures the application redirects to a proper error page.

This class simplifies user access and manages the flow when user information cannot be retrieved from the `HttpContext`.