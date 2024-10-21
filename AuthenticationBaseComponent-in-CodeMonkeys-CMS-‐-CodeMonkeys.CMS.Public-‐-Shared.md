#### Overview

The **AuthenticationBaseComponent** is an abstract Blazor component that extends the **BaseComponent** to handle authenticated users. It enforces authentication and provides access to various services, such as `UserManager`, `ISiteService`, `IWebPageService`, and `IContentService`. This component ensures that only authorized users (with "User" or "Admin" roles) can access certain parts of the application, and it automatically redirects unauthenticated users to the login page.

---

### Key Features

#### **Inheritance from BaseComponent**

The `AuthenticationBaseComponent` inherits from the **BaseComponent**, which provides common functionality such as loading states, error handling, and user role management. By extending **BaseComponent**, the `AuthenticationBaseComponent` builds upon its features while adding more specific logic for authenticated users.

```csharp
public abstract partial class AuthenticationBaseComponent<T> : BaseComponent<T> where T : class
{
    // Component implementation
}
```

---

#### **Authorized Access Control**

The component uses the **`[Authorize]`** attribute to enforce role-based access control. Only users with the "User" or "Admin" roles can access components derived from `AuthenticationBaseComponent`.

```csharp
[Authorize(Roles = "User, Admin")]
public abstract partial class AuthenticationBaseComponent<T> : BaseComponent<T> where T : class
{
    // Component implementation
}
```

---

#### **Injected Services**

Several services are injected into the component, allowing it to manage users and content:

- **`UserManager<User>`**: Handles user-related operations, such as retrieving the current user.
- **`ISiteService`**: Manages site-related operations.
- **`IWebPageService`**: Manages webpage-related operations.
- **`IContentService`**: Manages content-related operations.

These services are essential for components that need to interact with users and manage content on the CMS platform.

```csharp
[Inject] protected UserManager<User> UserManager { get; set; }
[Inject] protected ISiteService SiteService { get; set; }
[Inject] protected IWebPageService WebPageService { get; set; }
[Inject] protected IContentService ContentService { get; set; }
```

---

#### **Authenticated User Management**

The `AuthenticationBaseComponent` retrieves and stores the authenticated user when the component is initialized. If the user is not authenticated, the component logs a warning and redirects them to the login page.

- **`OnInitializedAsync`**: Called when the component is initialized. It checks if the user is authenticated and navigates to the login page if not.
- **`GetCurrentUserAsync`**: Retrieves the authenticated user using the `AuthenticationStateProvider` and `UserManager`.

```csharp
protected override async Task OnInitializedAsync()
{
    await base.OnInitializedAsync();

    User = await GetCurrentUserAsync();

    if (User == null)
    {
        Logger.LogWarning("Authenticated User is not authenticated");
        Navigation.NavigateTo("account/login");
    }
}

protected async Task<User?> GetCurrentUserAsync()
{
    var authState = await AuthenticationStateProvider.GetAuthenticationStateAsync();
    var user = authState.User;

    if (user?.Identity?.IsAuthenticated == true)
    {
        return await UserManager.GetUserAsync(user);
    }

    return null;
}
```

This ensures that only authenticated users can proceed with interacting with the component, and unauthenticated users are handled gracefully.

---

### Conclusion

The **AuthenticationBaseComponent** in **CodeMonkeys CMS** is a crucial part of ensuring secure access control for authenticated users. By extending the **BaseComponent**, it leverages shared functionality while adding authentication logic, ensuring that only users with the correct roles can access specific components. It manages user authentication, provides access to various services, and enforces a redirection for unauthenticated users to the login page, making it an essential component for building secure, role-based CMS features.