This Blazor page allows authenticated users to manage pages within a site, including creating, editing, and deleting pages. The page is restricted to users with the "User" or "Admin" roles. Below is a detailed breakdown of its structure and functionality:

---

### **Blazor Page for Managing Site Pages**

#### **Route and Authorization**
- The `@page "/sites/{siteId:int}/webpages"` directive defines the route for this page.
- The `[Authorize(Roles = "User, Admin")]` attribute ensures that only authenticated users with the "User" or "Admin" roles can access this page.

```razor
@page "/sites/{siteId:int}/webpages"
@using CodeMonkeys.CMS.Public.Components.Account.Shared
@using CodeMonkeys.CMS.Public.Components.Shared
@using CodeMonkeys.CMS.Public.Components.Shared.UI
@using CodeMonkeys.CMS.Public.Shared.Services
@using Microsoft.AspNetCore.Identity
@using Microsoft.AspNetCore.Components
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.AspNetCore.Components.Authorization
@inherits AuthenticationBaseComponent<WebPagesIndex>
@rendermode InteractiveServer
@attribute [Authorize(Roles = "User, Admin")]
```

### **User Interface and Layout**
The page layout is wrapped in a `UserViewer` component that ensures the user is authenticated and authorized. The content is dynamically rendered based on the site's existence and the availability of pages.

```razor
<UserViewer>
    <div class="Page_Layout">
        <StatusMessage Message="@ErrorMessage" />

        <div>
            <h3>Page Overview for @Site?.Name</h3>
            <button type="button" class="btn btn-primary" @onclick="async() => await AddOrUpdatePageAsync()">Create new page</button>
        </div>
        
        @if (Site == null)
        {
            <div class="alert-danger">
                <p>There seems to be no site that matches your request. If this error persists, please, contact the webmaster at ...</p>
            </div>
        }
        else
        {
            if (!Site.Pages.Any())
            {
                <div class="alert-info">
                    <p>There are no pages for this site yet. Click the button above to create a new page.</p>
                </div>
            }
            else
            {
                <div class="webpages-row mt-4">
                    @foreach (var webPage in Site.Pages)
                    {
                        <div class="webpages-col-md-4 webpages-mb-4">
                            <div class="webpages-card h-100">
                                <div class="webpages-card-header text-center font-weight-bold">
                                    @webPage.Title
                                </div>
                                <div class="webpages-card-body">
                                    <div class="webpages-empty-box bg-light" style="height: 150px;">
                                        <!-- Additional content can go here -->
                                    </div>
                                </div>
                                <div class="webpages-card-actions">
                                    <button class="btn btn-primary" @onclick="async () => await AddOrUpdatePageAsync(webPage.WebPageId)">Edit page title</button>
                                    <button class="btn btn-secondary" @onclick="async () => await EditContentsAsync(webPage.WebPageId)">Edit contents</button>
                                    <button class="btn btn-danger" @onclick="async () => await DeletePageAsync(webPage.WebPageId)">Delete</button>
                                    <a class="btn btn-secondary" href="/content/@(webPage.WebPageId)">Go to page</a>
                                </div>
                                <div class="webpages-card-footer text-muted">
                                    <div class="container">
                                        <div>Visits: @PageVisitCount(webPage.WebPageId)</div>
                                        <div>Last Modified: @webPage.LastModifiedDate.ToString("yyyy-MM-dd")</div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    }
                </div>
            }
            <div>
                <button type="button" class="w-100 btn btn btn-primary" @onclick="async () => await AddOrUpdatePageAsync()">Create new Page!</button>
            </div>
        }
    </div>

    <ConfirmationDialog @ref="Confirmation" Title="@ConfirmationTitle"
                        ConfirmationButtonText="@ConfirmationButtonText"
                        CancelButtonText="@CancelButtonText"
                        ConfirmationMessage="@ConfirmationMessage"
                        OnConfirm="OnConfirm"
                        OnCancel="OnCancel">
        @if (_pageModel == null)
        {
            <EditForm Model="Input" method="post" OnValidSubmit="async () => await HandleValidSubmit()" FormName="updatesite">
                <DataAnnotationsValidator />
                <ValidationSummary />
                <StatusMessage Message="@ErrorMessage" />
                <div class="form-floating mb-3">
                    <InputText @bind-Value="Input.Name" class="form-control" autocomplete="name" aria-required="true" placeholder="Unique site name" />
                    <label for="name" class="form-label">Site Name</label>
                    <ValidationMessage For="() => Input.Name" class="text-danger" />
                </div>
            </EditForm>
        }
        else
        {
            <EditForm Model="_pageModel" method="post" OnValidSubmit="async () => await HandleValidSubmit()" FormName="updatepage">
                <DataAnnotationsValidator />
                <ValidationSummary />
                <StatusMessage Message="@ErrorMessage" />
                <div class="form-floating mb-3">
                    <InputText @bind-Value="_pageModel.Title" class="form-control" autocomplete="name" aria-required="true" placeholder="Unique site name" />
                    <label for="name" class="form-label">Site Name</label>
                    <ValidationMessage For="() => _pageModel.Title" class="text-danger" />
                </div>
            </EditForm>
        }
    </ConfirmationDialog>
</UserViewer>
```

#### **Key UI Components**
- **Page Overview**: Displays an overview of all the pages in the current site, with buttons to create new pages or manage existing ones.
- **Page Management Buttons**: Each page card has buttons to:
  - Edit the page title.
  - Edit the page contents.
  - Delete the page.
  - Navigate to the live page view.
  
#### **Form Components**
- **EditForm**: Used for updating site or page information. Depending on the context, it either updates the site name or the page title.
- **ConfirmationDialog**: A modal dialog that shows confirmation prompts when adding or updating a site or page.

### **Code Logic**
The logic for handling page management, form submission, and initialization is defined in the `@code` block.

```razor
@code {
    private Site? Site { get; set; }
    private PageModel? _pageModel { get; set; }
    private IEnumerable<WebPage> WebPages { get; set; } = Enumerable.Empty<WebPage>();
    [Parameter] public int siteId { get; set; }

    protected override async Task OnInitializedAsync()
    {
        await base.OnInitializedAsync();
        Site = await SiteService.GetSiteWithContentsAsync(siteId);
        if (Site == null)
        {
            Logger.LogWarning("Site not found");
            ErrorMessage = "There is no such site available.";
        }
    }

    private async Task AddOrUpdatePageAsync(int? webPageId = null)
    {
        if (webPageId.HasValue)
        {
            _pageModel = await WebPageService.GetWebPageAsync(webPageId.Value);
        }
        else
        {
            _pageModel = new PageModel();
        }

        ConfirmationTitle = webPageId.HasValue ? "Edit Page" : "Create Page";
        ConfirmationMessage = "Please enter the page title.";
        await Confirmation.Show();
    }

    private async Task EditContentsAsync(int webPageId)
    {
        Navigation.NavigateTo($"/sites/{siteId}/webpages/{webPageId}/contents");
    }

    private async Task DeletePageAsync(int webPageId)
    {
        await WebPageService.DeleteWebPageAsync(webPageId);
        Site = await SiteService.GetSiteWithContentsAsync(siteId);
    }

    private async Task HandleValidSubmit()
    {
        if (string.IsNullOrEmpty(_pageModel?.Title))
        {
            ErrorMessage = "Title is required.";
            return;
        }

        if (_pageModel.WebPageId == 0)
        {
            _pageModel.SiteId = siteId;
            await WebPageService.CreateWebPageAsync(_pageModel);
        }
        else
        {
            await WebPageService.UpdateWebPageAsync(_pageModel);
        }

        Site = await SiteService.GetSiteWithContentsAsync(siteId);
        await Confirmation.Hide();
    }

    private int PageVisitCount(int webPageId)
    {
        return Site?.Pages.FirstOrDefault(p => p.WebPageId == webPageId)?.PageVisits ?? 0;
    }
}
```

### **Key Code Elements**
- **OnInitializedAsync**: This method fetches the site and its associated pages during initialization.
- **AddOrUpdatePageAsync**: This method handles adding or updating a page. If a `webPageId` is provided, it fetches the page for editing; otherwise, it prepares a new page for creation.
- **EditContentsAsync**: Redirects the user to the page content editing interface.
- **DeletePageAsync**: Deletes the specified page and refreshes the list of pages for the site.
- **HandleValidSubmit**: Handles form submission for either creating or updating a page. It ensures that the page title is provided and updates the site accordingly.

---

### **Summary**
This page allows authenticated users with the necessary permissions to manage the pages

 of a site. It provides functionality to create, edit, delete, and view pages, with form validation and error handling built-in. The user interface is dynamic, adjusting based on the availability of pages for the site.