Here is the Razor component for the `AccessDenied.razor` page:

### Razor Component: `AccessDenied.razor`

```razor
@page "/Account/AccessDenied"

<PageTitle>Access denied</PageTitle>

<header>
    <h1 class="text-danger">Access denied</h1>
    <p class="text-danger">You do not have access to this resource.</p>
</header>
```

### Key Features:
- **Page Title**: Sets the title of the page to "Access denied."
- **Simple Layout**: Displays a clear message that the user does not have permission to access the requested resource.
- **User Experience**: Uses red (`text-danger`) styling to emphasize the severity of the access denial.