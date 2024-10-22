This page provides an authentication check for users and is routed to `/auth`. It displays a personalized message confirming that the user is authenticated and displays their username.

---

### **Blazor Authentication Page**

---

#### **Page Setup**

- The `@page "/auth"` directive sets the route for the authentication page.
- The `AuthenticationBaseComponent<Auth>` class is inherited, which handles authentication-related functionality.
- The `[Authorize]` attribute ensures that only authenticated users can access this page.

```razor
@page "/auth"

@inherits AuthenticationBaseComponent<Auth>
@using CodeMonkeys.CMS.Public.Components.Shared
@using Microsoft.AspNetCore.Authorization
@attribute [Authorize]
```

#### **Page Title**

- The `<PageTitle>Auth</PageTitle>` sets the browser tab title to "Auth."

```razor
<PageTitle>Auth</PageTitle>
```

#### **User Authentication Message**

The page uses the `UserViewer` component to display a message confirming that the user is authenticated. Inside the `AuthorizeView` component, it greets the user by their name:

- **Authenticated Message**: The `AuthorizeView` checks if the user is authenticated and displays the user's name.

```razor
<UserViewer>
    <h1>You are authenticated</h1>

    <AuthorizeView>
        Hello @context.User.Identity?.Name!
    </AuthorizeView>
</UserViewer>
```

---

### **Summary**

This page is designed to confirm user authentication in a Blazor application. If a user is authenticated, it displays a personalized greeting with the user's name. The page is only accessible by authenticated users due to the `[Authorize]` attribute.