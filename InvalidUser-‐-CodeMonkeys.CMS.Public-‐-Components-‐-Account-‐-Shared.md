### Razor Component: `InvalidUser.razor`

```razor
@page "/Account/InvalidUser"

<PageTitle>Invalid user</PageTitle>

<h3>Invalid user</h3>

<StatusMessage />
```

### Key Features:
- **Page Title**: The `<PageTitle>` component sets the browser tab title to "Invalid user."
- **Header**: Displays a simple `<h3>` header indicating the user is invalid.
- **StatusMessage Component**: Displays any relevant status message regarding the invalid user.

This page serves as a notification to users in case of an invalid user state.