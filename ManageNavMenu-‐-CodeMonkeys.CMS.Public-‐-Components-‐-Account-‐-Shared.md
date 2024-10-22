Here is the implementation for rendering a navigation menu for managing a user's account, including profile, email, password, external logins, two-factor authentication, and personal data, with dynamic visibility for external logins:

### Razor Component Implementation:

```razor
@using Microsoft.AspNetCore.Identity
@using CodeMonkeys.CMS.Public.Shared.Data
@using CodeMonkeys.CMS.Public.Shared.Entities

@inject SignInManager<User> SignInManager

<ul class="nav nav-pills flex-column">
    <li class="nav-item">
        <NavLink class="nav-link" href="Account/Manage" Match="NavLinkMatch.All">Profile</NavLink>
    </li>
    <li class="nav-item">
        <NavLink class="nav-link" href="Account/Manage/Email">Email</NavLink>
    </li>
    <li class="nav-item">
        <NavLink class="nav-link" href="Account/Manage/ChangePassword">Password</NavLink>
    </li>
    @if (hasExternalLogins)
    {
        <li class="nav-item">
            <NavLink class="nav-link" href="Account/Manage/ExternalLogins">External logins</NavLink>
        </li>
    }
    <li class="nav-item">
        <NavLink class="nav-link" href="Account/Manage/TwoFactorAuthentication">Two-factor authentication</NavLink>
    </li>
    <li class="nav-item">
        <NavLink class="nav-link" href="Account/Manage/PersonalData">Personal data</NavLink>
    </li>
</ul>

@code {
    private bool hasExternalLogins;

    protected override async Task OnInitializedAsync()
    {
        // Check if there are any external authentication schemes (e.g., Google, Facebook).
        hasExternalLogins = (await SignInManager.GetExternalAuthenticationSchemesAsync()).Any();
    }
}
```

### Key Points:

1. **SignInManager Injection**:
   - The `SignInManager<User>` is injected to retrieve information about the external authentication schemes (e.g., Google, Facebook, etc.).

2. **External Logins Visibility**:
   - The `hasExternalLogins` boolean determines whether the "External Logins" menu item should be shown. This is dynamically set based on whether any external authentication schemes are available.

3. **Navigation Links**:
   - The menu includes navigation links to different account management sections such as:
     - Profile
     - Email
     - Password
     - External Logins (shown only if external logins are available)
     - Two-factor Authentication
     - Personal Data

4. **Dynamic Data Fetching**:
   - In the `OnInitializedAsync` lifecycle method, the external authentication schemes are fetched, and `hasExternalLogins` is set based on whether any schemes are available.

This provides a dynamic and clean menu structure for managing different aspects of a user's account.