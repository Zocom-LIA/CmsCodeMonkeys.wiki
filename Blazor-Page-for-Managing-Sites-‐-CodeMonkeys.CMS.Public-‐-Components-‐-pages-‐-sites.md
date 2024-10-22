This Razor page is designed for managing user sites, featuring an interactive interface for authenticated users with the roles of "User" or "Admin". Below is a detailed breakdown of the components and functionality:

---

### **Blazor Page for Managing Sites**

#### **Route and Authorization**
- The `@page "/sites"` directive defines the route for this page.
- The `[Authorize(Roles = "User, Admin")]` attribute restricts access to users with the "User" or "Admin" roles.

```razor
@page "/sites"
@using CodeMonkeys.CMS.Public.Components.Shared.UI
@using CodeMonkeys.CMS.Public.Shared.Services
@using Microsoft.AspNetCore.Authorization
@using Microsoft.AspNetCore.Identity
@inherits AuthenticationBaseComponent<SitesIndex>

@rendermode InteractiveServer
@attribute [Authorize(Roles = "User, Admin")]
```

### **User Interface and Layout**
The `UserViewer` component encapsulates the main content of the page, ensuring it is part of the user-specific view.

```razor
<UserViewer ShowReturnButton=false>
    <div class="admin-container">
        <div class="admin-profile-section">
            <img src="Image/Photo by Amy Santos.png" alt="Profile Picture" class="admin-profile-picture" />
            <p class="admin-profile-description">
                Lorem ipsum dolor sit amet consectetur...
            </p>
            <ul class="admin-profile-details">
                <li>Lorem ipsum</li>
                ...
            </ul>
            <button class="admin-edit-profile-button">Edit profile</button>
        </div>
```

- **Profile Section**: A section displaying the user’s profile picture and description.
- **Edit Profile Button**: A placeholder button for editing the user profile.

#### **Available Templates Carousel**
This section provides a display for available templates.

```razor
<div class="admin-templates-section">
    <h2 class="admin-templates-title">Available Templates</h2>
    <p class="admin-templates-description">...</p>
    <div class="admin-template-carousel">
        <button class="admin-carousel-control prev">&lt;</button>
        <div class="admin-template-cards">
            <div class="admin-template-card"></div>
            ...
        </div>
        <button class="admin-carousel-control next">&gt;</button>
    </div>
</div>
```

- A simple template carousel with navigation controls for showcasing available site templates.

### **Managing User Sites**
The main section for managing user sites is displayed with an option to create, edit, and delete sites.

```razor
<h2 class="admin-templates-title" style=" text-align: center; margin-bottom:-59px;">
    My Sites
</h2>
<div class="admin-action-buttons">
    <button type="button" class="btn btn btn-primary" @onclick="async () => await AddOrUpdateSite()">Create Site!</button>
</div>
```

- **Create Site Button**: A button to trigger the creation of a new site.

#### **Site Cards**
Each site is displayed in a card format, showing the site name, content, and actions such as editing, managing pages, or deleting the site.

```razor
@if (Sites != null && Sites.Any())
{
    <div class="sites-row">
        @foreach (Site site in Sites ?? [])
        {
            <div class="sites-col-md-4 sites-mb-4">
                <div class="sites-card h-100">
                    <div class="sites-card-header text-center font-weight-bold">
                        @site.Name
                    </div>

                    <div class="sites-card-body">
                        <div class="sites-empty-box bg-light">
                            @if (site.LandingPage?.WebPageId != null)
                            {
                                <div class="content">
                                    <SiteContentViewer WebPageId="site.LandingPage.WebPageId" TakeResponsibilityForNavBar="false" />
                                </div>
                            }
                            else
                            {
                                <div class="empty-content-message">
                                    <p>No content available for this site.</p>
                                </div>
                            }
                        </div>
                    </div>
                    <div class="sites-card-actions">
                        <button type="button" class="btn btn-primary sites-btn" @onclick="async () => await AddOrUpdateSite(site.SiteId)">Edit Site Properties</button>
                        <a class="btn btn-secondary sites-btn" href="/sites/@site.SiteId/webpages">Manage Pages</a>
                        @if (site.LandingPage != null)
                        {
                            <a class="btn btn-secondary sites-btn" href="/content/@site.LandingPage.WebPageId">Go To Landing Page</a>
                        }
                        else
                        {
                            <button type="button" class="btn btn-secondary" disabled>No Landing Page</button>
                        }
                        <button type="button" class="btn btn-danger sites-btn" @onclick="async () => await DeleteSite(site.SiteId)">Delete</button>
                    </div>
                    <div class="sites-card-footer text-muted">
                        <div class="container">
                            <div>Visits: @GetSiteVisits(site.SiteId)</div>
                            <div>Last Modified: @site.LastModifiedDate.ToString("yyyy-MM-dd")</div>
                        </div>
                    </div>
                </div>
            </div>
        }
    </div>
}
else
{
    <div class="alert-info">
        <p>There are no sites yet. Click the button above to create a new site.</p>
    </div>
}
```

- **Site Card Content**: 
  - Displays the name, content (if available), actions (edit, manage, delete), and site statistics like visits and last modified date.
  
- **Landing Page Management**: If a site has a configured landing page, the user can navigate to it directly; otherwise, a disabled button is shown.

### **Site Creation/Editing Modal**
A modal is displayed when the user adds or updates a site, with form fields for site name and landing page selection.

```razor
<ConfirmationDialog @ref="Confirmation" Title="@ConfirmationTitle" ConfirmationButtonText="@ConfirmationButtonText" CancelButtonText="@CancelButtonText" ConfirmationMessage="@ConfirmationMessage" OnConfirm="OnConfirm" OnCancel="OnCancel">
    <div class="Content_Layout">
        <EditForm Model="Site" method="post" OnValidSubmit="HandleValidSubmit" FormName="createsite">
            <DataAnnotationsValidator />
            <ValidationSummary />
            <StatusMessage Message="@ErrorMessage" />
            
            <div class="form-floating mb-3">
                <InputText @bind-Value="Site.Name" class="form-control" autocomplete="name" aria-required="true" placeholder="Unique site name" />
                <label for="name" class="form-label">Site Name</label>
                <ValidationMessage For="() => Site.Name" class="text-danger" />
            </div>

            <div class="form-floating mb-3">
                <InputSelect id="landing_page" @bind-Value="Site.LandingPageId" class="form-control">
                    @foreach ((int key, string pageName) in PageOptions)
                    {
                        <option value="@key">@pageName</option>
                    }
                </InputSelect>
                <label for="landing_page" class="form-label">Landing Page</label>
            </div>
        </EditForm>
    </div>
</ConfirmationDialog>
```

- **Site Name**: Input for specifying a unique site name.
- **Landing Page**: Dropdown for selecting the site's landing page from available options.
  
### **Code Section**
In the `@code` block, the logic for handling site management actions such as adding, updating, and deleting sites is implemented.

```razor
@code {
    private async Task AddOrUpdateSite(int? siteId = null)
    {
        // Logic for adding or updating a site
    }

    private async Task DeleteSite(int siteId)
    {
        // Logic for deleting a site
    }

    private int GetSiteVisits(int siteId)
    {
        // Logic to get the site visits
        return 0; // Placeholder for actual logic
    }
}
```

---

### **Summary**
This page provides a full-featured interface for managing user sites, with functionality for creating, editing, and deleting sites. It also includes profile management, template displays, and site content previews.