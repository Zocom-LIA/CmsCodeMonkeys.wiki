Here is the Razor component for the reset password confirmation page:

### Razor Component: `ResetPasswordConfirmation.razor`

```razor
@page "/Account/ResetPasswordConfirmation"
<PageTitle>Reset password confirmation</PageTitle>

<h1>Reset password confirmation</h1>
<p>
    Your password has been reset. Please <a href="Account/Login">click here to log in</a>.
</p>
```

### Key Points:
- **Page Directive**: The `@page` directive specifies the route for this page (`"/Account/ResetPasswordConfirmation"`).
- **Title Setting**: The `<PageTitle>` component is used to set the page title to "Reset password confirmation."
- **User Information**: The message informs the user that their password has been reset and provides a link to the login page for convenience.

This simple page provides a clear confirmation message after a successful password reset.