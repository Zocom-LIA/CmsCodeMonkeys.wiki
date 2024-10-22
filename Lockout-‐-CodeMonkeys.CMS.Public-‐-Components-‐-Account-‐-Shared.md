Here is the Razor component for the "Lockout" page:

### Razor Component: `Lockout.razor`

```razor
@page "/Account/Lockout"

<PageTitle>Locked out</PageTitle>

<header>
    <h1 class="text-danger">Locked out</h1>
    <p class="text-danger">This account has been locked out, please try again later.</p>
</header>
```

### Key Features:
- **Lockout Message**: A simple message indicating that the user has been locked out of their account and should try again later.
- **Header Styling**: Both the title and message are styled using the `text-danger` class to give it a red, alert-like appearance.

This component serves as a notification page for users who have been locked out of their account.