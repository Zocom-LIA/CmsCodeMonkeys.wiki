This Blazor page handles the creation of a new site and is accessible only to authenticated users with the "User" or "Admin" roles. Here’s a breakdown of its functionality:

---

### **Blazor Page for Creating a New Site**

#### **Route and Authorization**
- The `@page "/sites/create"` directive defines the route for this page.
- The `[Authorize(Roles = "User, Admin")]` attribute restricts access to authenticated users with "User" or "Admin" roles.

```razor
@page "/sites/create"
@using System.ComponentModel.DataAnnotations
@using CodeMonkeys.CMS.Public.Shared.Services
@using Microsoft.AspNetCore.Authorization
@using Microsoft.AspNetCore.Identity

@inherits AuthenticationBaseComponent<SitesCreate>
@rendermode InteractiveServer
@attribute [Authorize(Roles = "User, Admin")]
```

### **User Interface and Layout**
The page layout is wrapped within the `UserViewer` component, ensuring the user is authenticated and authorized.

```razor
<UserViewer>
    <div class="create-container">
        <div class="backbutton">
            <a href="javascript:history.back()"><button>Gå tillbaka</button></a>
        </div>

        <div class="create-main-content">
            <aside class="create-toolbar">
                <tbody>
                    @foreach (Site site in Sites ?? [])
                    {
                        <tr>
                            <td style="font-weight: bold; text-decoration: underline;">@site.Name</td>
                            <td>
                                <a class="btn btn-success" href="/sites/@site.SiteId/edit">Edit</a>
                            </td>
                        </tr>
                    }
                </tbody>
            </aside>

            <section class="create-preview">
                <h3>Create new Site</h3>

                <EditForm Model="Input" method="post" OnValidSubmit="HandleValidSubmit" FormName="createsite">
                    <DataAnnotationsValidator />
                    <ValidationSummary />
                    <StatusMessage Message="@ErrorMessage" />

                    <div class="create-form-floating create-mb-3">
                        <InputText @bind-Value="Input.Name" class="create-form-control" autocomplete="name" aria-required="true" placeholder="Unique site name" />
                        <label for="name" class="create-form-label"></label>
                        <ValidationMessage For="() => Input.Name" class="create-text-danger" />
                    </div>
                    <div>
                        <button type="submit" class="create-w-100 create-btn create-btn-lg create-btn-primary">Create site</button>
                    </div>
                </EditForm>
            </section>
        </div>
    </div>
</UserViewer>
```

#### **Form Elements**
- **EditForm**: Used to handle the form submission. It binds to an `InputModel` and submits the form on valid inputs.
- **DataAnnotationsValidator**: Validates the input fields based on the `InputModel` properties.
- **ValidationSummary**: Displays a summary of any validation errors.
- **InputText**: Used for entering the site name.
- **StatusMessage**: Displays success or error messages depending on form submission status.

### **Form Logic and Initialization**

The logic for handling form submission and site creation is defined in the `@code` block.

```razor
@code {
    [SupplyParameterFromForm]
    private InputModel Input { get; set; } = new InputModel();

    private IEnumerable<Site> Sites = [];

    private string ErrorMessage { get; set; } = string.Empty;

    protected override async Task OnInitializedAsync()
    {
        await base.OnInitializedAsync();
        User? user = await GetCurrentUserAsync();

        if (user == null)
        {
            Logger.LogWarning("Authenticated User is not authenticated");
            return;
        }

        Sites = await SiteService.GetUserSitesAsync(user.Id);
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

        var site = new Site()
        {
            Name = Input.Name,
            CreatedDate = DateTime.Now,
            LastModifiedDate = DateTime.Now,
            CreatorId = user?.Id
        };

        await SiteService.CreateSiteAsync(site);
        Navigation.NavigateTo($"sites/{site.SiteId}/webpages");
    }

    private sealed class InputModel
    {
        [Required]
        public string Name { get; set; } = string.Empty;
    }
}
```

### **Key Code Elements**
- **OnInitializedAsync**: This method initializes the component and retrieves a list of sites that the user owns, displaying them in the toolbar.
  
- **HandleValidSubmit**: This method is invoked upon form submission. It:
  - Validates that the site name is provided.
  - Retrieves the currently authenticated user.
  - Creates a new `Site` entity and saves it via the `SiteService`.
  - Redirects the user to the newly created site's page after successful creation.

- **InputModel**: Defines the input model for the form. The site name is required.

---

### **Summary**
This page allows authorized users to create a new site by entering a site name. It includes validation and feedback to ensure that the process is secure and user-friendly. After successfully creating the site, the user is redirected to the site’s page management interface.