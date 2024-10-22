This page provides a navigation bar with dynamic menu entries based on the user's authentication state, and it includes logout functionality for authenticated users.

### **Key Components**
1. **Dynamic Menu Entries**: The menu displays different entries based on whether the user is authenticated.
2. **Logout Form**: For authenticated users, a logout button is available, which submits a form to log out the user.
3. **Customizable Menu**: The menu entries are injected from a `MenuConfigurationService`, which allows the menu to be dynamically updated.

### **Razor Markup**
The navigation bar uses the Bootstrap framework and dynamically generates menu entries based on the authentication state of the user. It also supports the disposal of event handlers for cleanup.

### **Code Breakdown**
- **`MenuConfigurationService`**: This service manages the menu entries and updates them dynamically.
- **Default Menu Entries**: A set of default entries is created as an immutable list and set in the configuration service.
- **Event Handlers**: The component listens to location changes (`LocationChanged`) to update the current URL and triggers state changes whenever the menu data is updated.

### **Razor Code**
```razor
@implements IDisposable
@rendermode InteractiveServer

@inject AuthenticationStateProvider AuthenticationStateProvider
@inject NavigationManager NavigationManager
@using CodeMonkeys.CMS.Public.Services
@using Microsoft.AspNetCore.Components.Authorization
@using System.Collections.Immutable

<style>
    html {
        scroll-padding-top: 92px;
        overflow-y: scroll; /* Adjust based on the height of your navigation bar */
    }

    [id]::before {
        display: block;
        height: 25px; /* Adjust this height based on your navigation bar */
        margin-top: -30px; /* Same as the height above */
    }
</style>

<header>
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
        <div class="container">
            <a class="navbar-brand" href="#Home">CODE MONKEYS</a>
            <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav"
                    aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav mr-auto">
                    <AuthorizeView>
                        <Authorized>
                            @foreach (NavMenuEntry entry in ConfigurationService.NavMenuEntries)
                            {
                                if (entry.ShowWhenAuthorized)
                                {
                                    <li class="nav-item">
                                        <NavLink class="nav-link" href=@entry.Href style="color: white;">
                                            @if (entry.EmptySpanClass != null)
                                            {
                                                <span class=@entry.EmptySpanClass aria-hidden="true"></span>
                                            }
                                            @entry.LinkText
                                        </NavLink>
                                    </li>
                                }
                            }
                        </Authorized>
                        <NotAuthorized>
                            @foreach (NavMenuEntry entry in ConfigurationService.NavMenuEntries)
                            {
                                if (entry.ShowWhenUnauthorized)
                                {
                                    <li class="nav-item">
                                        <NavLink class="nav-link" href=@entry.Href style="color: white;">
                                            @if (entry.EmptySpanClass != null)
                                            {
                                                <span class=@entry.EmptySpanClass aria-hidden="true"></span>
                                            }
                                            @entry.LinkText
                                        </NavLink>
                                    </li>
                                }
                            }
                        </NotAuthorized>
                    </AuthorizeView>
                </ul>
                <ul class="navbar-nav">
                    <AuthorizeView>
                        <Authorized>
                            <li class="nav-item">
                                <form action="Account/Logout" method="post" id="logout-form" class="form-inline">
                                    <AntiforgeryToken />
                                    <input type="hidden" name="ReturnUrl" value="@currentUrl" />
                                    <button type="submit" class="btn btn-link nav-link text-white">
                                        Logout <span class="bi bi-box-arrow-right" aria-hidden="true"></span>
                                    </button>
                                </form>
                            </li>
                        </Authorized>
                    </AuthorizeView>
                </ul>
            </div>
        </div>
    </nav>
</header>

@code {
    [Inject] private MenuConfigurationService ConfigurationService { get; set; }
    private static ImmutableList<NavMenuEntry> DefaultEntries { get; set; } =
        new List<NavMenuEntry>()
        {
            new NavMenuEntry()
            {
                Href = "/",
                LinkText = "Home",
                ShowWhenUnauthorized = false
            },
            new NavMenuEntry()
            {
                Href = "sites",
                LinkText = "Site Index",
                ShowWhenUnauthorized = false,
                EmptySpanClass = "bi bi-list-nested-nav-menu"
            },
            new NavMenuEntry()
            {
                Href = "#Home",
                LinkText = "Home",
                ShowWhenAuthorized = false
            },
            new NavMenuEntry()
            {
                Href = "#Specs",
                LinkText = "Om Verktyget",
                ShowWhenAuthorized = false
            },
            new NavMenuEntry()
            {
                Href = "#Templates",
                LinkText = "Våra Mallar",
                ShowWhenAuthorized = false
            },
            new NavMenuEntry()
            {
                Href = "#Team",
                LinkText = "Möt Teamet",
                ShowWhenAuthorized = false
            },
            new NavMenuEntry()
            {
                Href = "#Zocom",
                LinkText = "ZoCom",
                ShowWhenAuthorized = false
            },
            new NavMenuEntry()
            {
                Href = "#Contact",
                LinkText = "Kontakta Oss",
                ShowWhenAuthorized = false
            },
            new NavMenuEntry()
            {
                Href = "Account/Login",
                LinkText = "Login",
                ShowWhenAuthorized = false
            },
            new NavMenuEntry()
            {
                Href = "Account/Register",
                LinkText = "Register",
                ShowWhenAuthorized = false
            }
        }.ToImmutableList();
    private string? currentUrl;

    protected override void OnInitialized()
    {
        currentUrl = NavigationManager.ToBaseRelativePath(NavigationManager.Uri);
        NavigationManager.LocationChanged += OnLocationChanged;
        ConfigurationService.SetEntries(DefaultEntries, 1);
        ConfigurationService.DataUpdated += (StateHasChanged);
    }

    private void OnLocationChanged(object? sender, LocationChangedEventArgs e)
    {
        currentUrl = NavigationManager.ToBaseRelativePath(e.Location);
        StateHasChanged();
    }

    public void Dispose()
    {
        NavigationManager.LocationChanged -= OnLocationChanged;
        ConfigurationService.DataUpdated -= StateHasChanged;
    }
}
```

### **Explanation**
1. **Menu Configuration**: The `MenuConfigurationService` is used to manage and update the navigation menu. Based on whether the user is authenticated, different menu entries are displayed.
2. **Logout**: If the user is authenticated, a logout button is shown, which submits a form to log out the user and return them to the current page (`currentUrl`).
3. **Dynamic Menu**: The menu items are defined in `DefaultEntries`, and each entry can specify whether it should be shown to authorized or unauthorized users.
4. **Location Changed Event**: The component listens for changes in the URL and updates the state accordingly.
5. **Disposal**: When the component is destroyed, event handlers are removed to avoid memory leaks.

### **Styling**
The CSS adjusts the scroll padding for smooth scrolling when navigating to sections with IDs and compensates for the height of the navigation bar. 

This approach creates a flexible and dynamic navigation bar that adjusts based on the user's authentication status while maintaining a clean structure for future modifications.