This Blazor page is used for creating a new webpage within a specific site. Below is an explanation of its structure and functionality:

---

### **Blazor Page for Creating a New Webpage**

#### **Route and Authorization**
- The `@page "/sites/{siteId:int}/webpages/create"` directive defines the route for this page, where `siteId` is passed as a route parameter.
- The `[Authorize(Roles = "User, Admin")]` attribute ensures that only authenticated users with the necessary roles can access this page.

```razor
@page "/sites/{siteId:int}/webpages/create"
@using System.ComponentModel.DataAnnotations
@using CodeMonkeys.CMS.Public.Components.Account.Shared
@using CodeMonkeys.CMS.Public.Shared.Services
@using Microsoft.AspNetCore.Authorization
@using Microsoft.AspNetCore.Identity
@inherits AuthenticationBaseComponent<WebPagesCreate>
@rendermode InteractiveServer
@attribute [Authorize(Roles = "User, Admin")]
```

### **User Interface and Layout**
The UI is displayed within a `UserViewer` component, which provides the context for authenticated users. The form allows the user to input a title for the new webpage and submit it for creation.

```razor
<UserViewer>
    <div class="Content_Layout">
        <h3>Create new Page</h3>
        <EditForm Model="Input" method="post" OnValidSubmit="HandleValidSubmit" FormName="createwebpage">
            <DataAnnotationsValidator />
            <ValidationSummary />
            <StatusMessage Message="@ErrorMessage" />

            <div class="form-floating mb-3">
                <InputText @bind-Value="Input.Title" class="form-control" autocomplete="name" aria-required="true" placeholder="Unique site name" />
                <label for="name" class="form-label">Page title</label>
                <ValidationMessage For="() => Input.Title" class="text-danger" />
            </div>

            <div>
                <button type="submit" class="w-100 btn btn-lg btn-primary">Create page</button>
            </div>
        </EditForm>
    </div>
</UserViewer>
```

### **Code Behind**
- The `InputModel` class is used to capture form data, in this case, the webpage title.
- The `HandleValidSubmit` method is responsible for form submission and webpage creation.

#### **Key Code Logic**
- **OnInitializedAsync**: Initializes the page and sets up any required data.
- **HandleValidSubmit**: Validates the input and creates a new webpage for the site. If the title is not provided, an error message is displayed. The new webpage is created by the currently authenticated user, and after the creation, the user is redirected to the edit page for the newly created webpage.

```razor
@code {
    [SupplyParameterFromForm]
    private InputModel Input { get; set; } = new InputModel();

    [Parameter]
    public int siteId { get; set; }

    private string ErrorMessage { get; set; } = string.Empty;

    protected override async Task OnInitializedAsync()
    {
        await base.OnInitializedAsync();
    }

    private async Task HandleValidSubmit()
    {
        if (string.IsNullOrEmpty(Input.Title))
        {
            ErrorMessage = "Title is required";
            return;
        }

        var state = await AuthenticationStateProvider.GetAuthenticationStateAsync();
        if (state == null)
        {
            Logger.LogWarning("Authenticated User is not authenticated");
            ErrorMessage = "You are not authenticated";
            return;
        }

        var user = await UserManager.GetUserAsync(state.User);
        if (user == null)
        {
            Logger.LogWarning("Authenticated User is not authenticated");
            ErrorMessage = "You are not authenticated";
            return;
        }

        var page = new WebPage()
        {
            Title = Input.Title,
            AuthorId = user.Id
        };

        await WebPageService.CreateWebPageAsync(siteId, page);

        Navigation.NavigateTo($"sites/{siteId}/webpages/{page.WebPageId}/edit");
    }

    private sealed class InputModel     
    {
        [Required]
        public string Title { get; set; } = string.Empty;
    }
}
```

### **Summary**
This page provides a form for authenticated users with the required roles to create a new webpage for a specific site. The user can input the title of the page and submit the form, triggering the creation of the webpage. After successfully creating the webpage, the user is redirected to the edit page of the newly created webpage.