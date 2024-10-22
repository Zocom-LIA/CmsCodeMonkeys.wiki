This Blazor page handles the deletion of a site and is accessible only to authenticated users with "User" or "Admin" roles. Below is the detailed breakdown of how the page is structured:

---

### **Blazor Page for Deleting a Site**

#### **Route and Authorization**
- The `@page "/sites/{siteId:int}/delete"` directive defines the route for this page, where `siteId` is a required integer parameter representing the site that will be deleted.
- The `[Authorize(Roles = "User, Admin")]` attribute restricts access to users with the "User" or "Admin" roles.

```razor
@page "/sites/{siteId:int}/delete"
@using System.ComponentModel.DataAnnotations
@using CodeMonkeys.CMS.Public.Components.Account.Shared
@using CodeMonkeys.CMS.Public.Shared.Services
@using Microsoft.AspNetCore.Authorization
@using Microsoft.AspNetCore.Identity

@inherits AuthenticationBaseComponent<SitesDelete>
@rendermode InteractiveServer
@attribute [Authorize(Roles = "User, Admin")]
```

### **User Interface and Layout**
The `UserViewer` component wraps the content of the page, ensuring that the user is authenticated and authorized to view the page.

```razor
<UserViewer>
    <div class="Content_Layout">
        <h3>Delete Site</h3>

        <EditForm Model="Input" method="post" OnValidSubmit="HandleValidSubmit" FormName="deletesite">
            <DataAnnotationsValidator />
            <ValidationSummary />
            <StatusMessage Message="@ErrorMessage" />

            <div class="form-floating mb-3">
                <InputText @bind-Value="Input.Name" class="form-control" autocomplete="name" aria-required="true" placeholder="Confirm site name to delete" />
                <label for="name" class="form-label">Confirm Site Name</label>
                <ValidationMessage For="() => Input.Name" class="text-danger" />
            </div>
            <div>
                <button type="submit" class="w-100 btn btn-lg btn-danger">Delete Site</button>
            </div>
        </EditForm>
    </div>
</UserViewer>
```

#### **Form Elements**
- **EditForm Component**: Used to handle the form submission. It binds to an `InputModel` and uses `OnValidSubmit` to handle valid form submissions.
- **DataAnnotationsValidator**: Validates the form inputs based on the `InputModel` properties.
- **ValidationSummary**: Displays a summary of validation errors, if any.
- **InputText**: Used to input the site name for confirmation before deletion.
- **StatusMessage**: Displays a success or error message based on form submission status.

### **Form Logic and Initialization**
In the `@code` block, the logic for handling form submissions and site deletion is defined.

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
        if (string.IsNullOrEmpty(Input.Name))
        {
            ErrorMessage = "Name is required";
            return;
        }

        User? user = await GetCurrentUserAsync();
        if (user == null)
        {
            Logger.LogWarning("Authenticated User is not authenticated");
            return;
        }

        // Here you would implement the actual site deletion logic
        var site = await SiteService.GetUserSiteAsync(user.Id, siteId);
        if (site != null && site.Name == Input.Name)
        {
            await SiteService.DeleteSiteAsync(site);
            Navigation.NavigateTo("/sites");
        }
        else
        {
            ErrorMessage = "The site name does not match.";
        }
    }

    private sealed class InputModel     
    {
        [Required]
        public string Name { get; set; } = string.Empty;
    }
}
```

### **Key Code Elements**
- **OnInitializedAsync**: This method initializes the component and checks if the user is authenticated.
  
- **HandleValidSubmit**: This method is called when the form is successfully submitted.
  - It validates if the input is not empty and matches the site's name for confirmation.
  - If the user is authenticated and the site exists, the site is deleted via the `SiteService`.
  - If the name does not match, an error message is shown to the user.

- **InputModel**: A class that defines the form's input model, requiring the user to confirm the site name before deletion.

### **Deletion Logic**
- The form requires users to input the site name as a confirmation step before proceeding with the deletion.
- Upon valid input and form submission, the `HandleValidSubmit` method performs a lookup for the site and compares the input name with the actual site name. If they match, the site is deleted, and the user is redirected to the site list page (`"/sites"`).

---

### **Summary**
This page provides a secure interface for deleting a site, with validation to ensure that users are authorized and have confirmed the deletion by entering the correct site name. After the site is deleted, users are redirected to the main sites overview page.