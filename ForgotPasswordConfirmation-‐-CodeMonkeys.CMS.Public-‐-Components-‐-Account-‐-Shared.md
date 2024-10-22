Here is the Razor component for the "ForgotPasswordConfirmation" page:

### Razor Component: `ForgotPasswordConfirmation.razor`

```razor
@page "/Account/ForgotPasswordConfirmation"

<PageTitle>Forgot password confirmation</PageTitle>

<h1>Forgot password confirmation</h1>
<p>
    Please check your email to reset your password.
</p>
```

### Key Features:
- **Page Title**: The `<PageTitle>` component sets the browser tab title to "Forgot password confirmation."
- **Header**: Displays a `<h1>` header indicating the confirmation of a forgotten password request.
- **Paragraph**: Provides a message instructing the user to check their email to reset their password.

This page confirms that a password reset email has been sent to the user.