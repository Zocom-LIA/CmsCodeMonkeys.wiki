Here is the Razor component for the "PostConfirmation" page:

### Razor Component: `PostConfirmation.razor`

```razor
@page "/PostConfirmation"
@inherits BaseComponent<PostConfirmation>
@using Microsoft.AspNetCore.Identity
@using CodeMonkeys.CMS.Public.Shared.Entities;

@inject UserManager<User> UserManager

@if (IsLoading)
{
    <Loading />
}
else
{
    <h3>Loading...</h3>
    <p>@loadingMessage</p>
}

@code {
    private string loadingMessage = "Kontrollerar och omdirigerar...";

    protected override async Task OnInitializedAsync()
    {
        // Hämta den inloggade användaren
        var authState = await AuthenticationStateProvider.GetAuthenticationStateAsync();
        var user = authState.User;

        // Hämta användaren från UserManager
        var appUser = await UserManager.GetUserAsync(user);

        if (appUser != null)
        {
            // Fördröjning för att säkerställa att meddelandet visas
            await Task.Delay(500);

            // Kontrollera om användaren är i rollen "Admin"
            if (await UserManager.IsInRoleAsync(appUser, "Admin"))
            {
                loadingMessage = "Omdirigerar till adminpanelen...";
                StateHasChanged();  // Uppdatera sidan med meddelandet
                await Task.Delay(1000);  // Fördröjning för att visa meddelandet
                Navigation.NavigateTo("/admin");
            }
            // Kontrollera om användaren är i rollen "User"
            else if (await UserManager.IsInRoleAsync(appUser, "User"))
            {
                loadingMessage = "Omdirigerar till användarpanelen...";
                StateHasChanged();  // Uppdatera sidan med meddelandet
                await Task.Delay(1000);  // Fördröjning för att visa meddelandet
                Navigation.NavigateTo("/user");
            }
            else
            {
                // Om ingen roll matchas, omdirigera till en standard sida
                loadingMessage = "Omdirigerar till startsidan...";
                StateHasChanged();  // Uppdatera sidan med meddelandet
                await Task.Delay(1000);  // Fördröjning för att visa meddelandet
                Navigation.NavigateTo("/");
            }
        }
        else
        {
            // Om användaren inte hittas, omdirigera till en felsida eller startsida
            loadingMessage = "Användare hittades inte. Omdirigerar till startsidan...";
            StateHasChanged();  // Uppdatera sidan med meddelandet
            await Task.Delay(1000);  // Fördröjning för att visa meddelandet
            Navigation.NavigateTo("/");
        }
    }
}
```

### Key Features:
- **Loading Display**: Shows a "Loading..." message while the user's role is being checked.
- **Role-Based Redirection**: After identifying the user, it checks their role (`Admin`, `User`, or neither) and redirects them to the corresponding page (`/admin`, `/user`, or `/`).
- **Delay for Message**: The page waits for a brief moment before each redirection to show the appropriate message to the user.

This logic helps ensure that users are redirected based on their roles after an action or confirmation.