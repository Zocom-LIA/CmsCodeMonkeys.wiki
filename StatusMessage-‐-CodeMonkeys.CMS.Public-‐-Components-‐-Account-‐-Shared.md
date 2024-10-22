Here's the implementation for the message display logic in your Blazor component. It checks if a message is available, retrieves it either from a parameter or from a cookie, and displays the appropriate alert based on whether the message starts with "Error".

### Code Implementation:

```razor
@if (!string.IsNullOrEmpty(DisplayMessage))
{
    var statusMessageClass = DisplayMessage.StartsWith("Error") ? "danger" : "success";
    <div class="alert alert-@statusMessageClass" role="alert">
        @DisplayMessage
    </div>
}

@code {
    private string? messageFromCookie;

    [Parameter]
    public string? Message { get; set; }

    [CascadingParameter]
    private HttpContext HttpContext { get; set; } = default!;

    // DisplayMessage property returns the message either from the parameter or from the cookie.
    private string? DisplayMessage => Message ?? messageFromCookie;

    protected override void OnInitialized()
    {
        // If the HttpContext is available, check for the status message in cookies.
        if (HttpContext != null)
        {
            // Retrieve the message from the cookie if it exists.
            messageFromCookie = HttpContext.Request.Cookies[IdentityRedirectManager.StatusCookieName];

            // If a message was found in the cookie, delete it afterward.
            if (messageFromCookie is not null)
            {
                HttpContext.Response.Cookies.Delete(IdentityRedirectManager.StatusCookieName);
            }
        }
    }
}
```

### Key Points:

1. **Message Display Logic**:
   - The component checks if the `DisplayMessage` is not null or empty. 
   - If the message starts with "Error", the class `alert-danger` is applied to the message box, otherwise `alert-success` is applied.

2. **Retrieving the Message**:
   - The message is either passed as a parameter (`Message`) or retrieved from a cookie (`messageFromCookie`).
   - The `DisplayMessage` property prioritizes the message from the parameter if provided; otherwise, it defaults to the message from the cookie.

3. **Handling Cookies**:
   - On initialization, the component looks for the status message stored in a cookie (using `IdentityRedirectManager.StatusCookieName`).
   - If a message is found in the cookie, it's deleted to avoid persisting the message after it is displayed.

This ensures that messages are displayed dynamically and the user receives clear feedback, whether from direct component parameters or from previous redirects or actions stored in cookies.