Here is the implementation of the `IdentityNoOpEmailSender` class. This class provides a mock or no-operation implementation of the `IEmailSender<User>` interface, allowing you to use it for sending email confirmation, password reset links, and reset codes in an identity management system.

### Code Implementation:

```csharp
using CodeMonkeys.CMS.Public.Shared.Entities;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Identity.UI.Services;
using System.Threading.Tasks;

namespace CodeMonkeys.CMS.Public.Components.Account
{
    // Remove the "else if (EmailSender is IdentityNoOpEmailSender)" block from RegisterConfirmation.razor after updating with a real implementation.
    internal sealed class IdentityNoOpEmailSender : IEmailSender<User>
    {
        private readonly IEmailSender emailSender = new NoOpEmailSender();

        public Task SendConfirmationLinkAsync(User user, string email, string confirmationLink) =>
            emailSender.SendEmailAsync(email, "Confirm your email", $"Please confirm your account by <a href='{confirmationLink}'>clicking here</a>.");

        public Task SendPasswordResetLinkAsync(User user, string email, string resetLink) =>
            emailSender.SendEmailAsync(email, "Reset your password", $"Please reset your password by <a href='{resetLink}'>clicking here</a>.");

        public Task SendPasswordResetCodeAsync(User user, string email, string resetCode) =>
            emailSender.SendEmailAsync(email, "Reset your password", $"Please reset your password using the following code: {resetCode}");
    }

    // This is a simple "No-Operation" (NoOp) email sender that does nothing. 
    // It's used for testing purposes where actual email sending is not required.
    internal class NoOpEmailSender : IEmailSender
    {
        public Task SendEmailAsync(string email, string subject, string htmlMessage)
        {
            // Simulate sending an email without actually performing any actions
            return Task.CompletedTask;
        }
    }
}
```

### Breakdown:

1. **`IdentityNoOpEmailSender`**:
   - Implements `IEmailSender<User>` and uses an internal instance of `NoOpEmailSender` to handle email sending operations.
   - This implementation provides three methods for sending emails:
     - `SendConfirmationLinkAsync`: Sends a confirmation email with a confirmation link.
     - `SendPasswordResetLinkAsync`: Sends a password reset email with a reset link.
     - `SendPasswordResetCodeAsync`: Sends a password reset email with a reset code.

2. **`NoOpEmailSender`**:
   - This is a mock implementation of `IEmailSender`, where email sending operations are simulated, but no real emails are sent.
   - Useful for scenarios where you need an email sender during development or testing but don't want to send actual emails.

### Use Case:
This no-op email sender can be used during development, testing, or in environments where real email sending is not required but the system still depends on email functionality. It ensures that your application can still perform email-related operations without external email service dependencies.