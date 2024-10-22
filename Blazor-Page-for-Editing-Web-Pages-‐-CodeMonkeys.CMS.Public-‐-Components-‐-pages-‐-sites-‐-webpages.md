This Blazor page is designed to allow authenticated users with "User" or "Admin" roles to edit an existing webpage within a specific site, including its contents. Below is a detailed breakdown of the structure and functionality:

---

### **Blazor Page for Editing Web Pages**

#### **Route and Authorization**
- The `@page "/sites/{siteId:int}/webpages/{webPageId:int}/edit"` directive defines the route for this page.
- The `[Authorize(Roles = "User, Admin")]` attribute ensures that only authenticated users with the necessary roles can access this page.

```razor
@page "/sites/{siteId:int}/webpages/{webPageId:int}/edit"

@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.AspNetCore.Components
@using CodeMonkeys.CMS.Public.Components.Shared
@using CodeMonkeys.CMS.Public.Components.Shared.UI
@using System.ComponentModel.DataAnnotations
@using CodeMonkeys.CMS.Public.Components.Account.Shared
@using CodeMonkeys.CMS.Public.Shared.Entities
@using CodeMonkeys.CMS.Public.Shared.Services
@using Microsoft.AspNetCore.Authorization
@using Microsoft.AspNetCore.Identity
@inherits AuthenticationBaseComponent<WebPagesEdit>
@rendermode InteractiveServer
@attribute [Authorize(Roles = "User, Admin")]
```

### **User Interface and Layout**
The page content is rendered inside a `UserViewer` component, ensuring that the authenticated user interface is displayed correctly. 

- **Page Header**: Displays the page's title being edited.
- **Page Content Overview**: Displays the list of content items in the page, allowing users to move, edit, or delete content.

```razor
<UserViewer>
    <UserViewHeader>
        @if (WebPage != null)
        {
            <h1>Edit Page for @WebPage.Title</h1>
        }
    </UserViewHeader>
    <ChildContent>
        @if (Site == null)
        {
            <div class="alert-danger">
                <p>There seems to be no site that matches your request. If this error persists, please, contact the webmaster at ...</p>
            </div>
        }
        else if (WebPage == null)
        {
            <div class="alert-danger">
                <p>There seems to be no webpage that matches your request. If this error persists, please, contact the webmaster at ...</p>
            </div>
        }
        else {
            @if (!WebPage.Contents.Any())
            {
                <div class="alert-info">
                    <p>There are no pages for this site yet. Click the button below to create a new page.</p>
                </div>
            }
            else
            {
                <h4>Content</h4>
                <table>
                    <thead>
                        <tr>
                            <td>Content Title</td>
                            <td>Content Type</td>
                            <td>Content Body</td>
                            <td>Created by</td>
                            <td>Created Date</td>
                            <td>LastModified</td>
                            <td>Ordinal number</td>
                            <td></td>
                        </tr>
                    </thead>
                    <tbody>
                        @foreach (Content content in WebPage?.Contents ?? [])
                        {
                            <tr>
                                <td>@content.Title</td>
                                <td>@content.ContentType</td>
                                <td>@content.Body</td>
                                <td>@content.Author?.Email</td>
                                <td>@content.CreatedDate.ToString("yyyy-MM-dd")</td>
                                <td>@content.LastModifiedDate.ToString("yyyy-MM-dd")</td>
                                <td>@content.OrdinalNumber</td>
                                <td>
                                    <button type="button" class="btn btn-sm btn-primary"
                                            @onclick="() => MoveUpAsync(content.OrdinalNumber)"
                                            disabled="@(content.OrdinalNumber == 0)">
                                        Up
                                    </button>
                                    <button type="button" class="btn btn-sm btn-primary"
                                            @onclick="() => MoveDownAsync(content.OrdinalNumber)"
                                            disabled="@(content.OrdinalNumber == WebPage!.Contents?.Max(c => c.OrdinalNumber))">
                                        Down
                                    </button>
                                    <button type="button" class="btn btn-sm btn-primary" @onclick="async () => await AddOrUpdateContentAsync(content.ContentId)">Edit</button>
                                    <button type="button" class="btn btn-sm btn-primary" @onclick="async () => await DeleteContentAsync(content.ContentId)">Delete</button>
                                </td>
                            </tr>
                        }
                    </tbody>
                </table>
            }
            <div>
                <button type="button" class="w-100 btn btn btn-primary" @onclick="async () => await AddOrUpdateContentAsync()">Add Content!</button>
            </div>
        }
    </ChildContent>
</UserViewer>
```

### **Key Components**

#### **Content Table**
The content table displays existing content within the webpage. Each row has buttons to move the content up or down, edit it, or delete it.

- **Move Up / Move Down**: Adjusts the order of the content on the page.
- **Edit**: Opens a modal dialog to edit the content.
- **Delete**: Deletes the selected content from the page.

#### **Add/Edit Content Modal**
The `ConfirmationDialog` component is used for adding or updating content. The form inside the dialog allows users to edit the content's title, type, and body.

```razor
<ConfirmationDialog @ref="Confirmation" 
                    Title="@ConfirmationTitle"
                    ConfirmationButtonText="@ConfirmationButtonText"
                    CancelButtonText="@CancelButtonText"
                    ConfirmationMessage="@ConfirmationMessage"
                    OnConfirm="OnConfirm"
                    OnCancel="OnCancel">
    @if (Content != null)
    {
        <EditForm Model="Content" method="post" OnValidSubmit="async () => await HandleValidSubmit()" FormName="updatecontent">
            <div class="form-floating mb-3">
                <InputText @bind-Value="Content.Title" class="form-control" autocomplete="name" aria-required="true" placeholder="Content Title" />
                <label for="name" class="form-label">Content Title</label>
                <ValidationMessage For="() => Content.Title" class="text-danger" />
            </div>
            <div class="form-floating mb-3">
                <select class="form-select" @bind="Content.ContentType">
                    @foreach (var type in Enum.GetValues(typeof(ContentTypes)))
                    {
                        <option Value="@type">@type.ToString()</option>
                    }
                </select>
                <label for="contentType" class="form-label">Content Type</label>
                <ValidationMessage For="() => Content.ContentType" class="text-danger" />
            </div>
            <div class="form-floating mb-3">
                <InputTextArea @bind-Value="Content.Body" class="form-control" autocomplete="name" aria-required="true" placeholder="Content Body" />
                <label for="name" class="form-label">Content Body</label>
                <ValidationMessage For="() => Content.Body" class="text-danger" />
            </div>
        </EditForm>
    }
    else
    {
        <EditForm Model="Input" method="post" OnValidSubmit="async () => await HandleValidSubmit()" FormName="updatewebpage">
            <DataAnnotationsValidator />
            <ValidationSummary />
            <StatusMessage Message="@ErrorMessage" />

            <div class="form-floating mb-3">
                <InputText @bind-Value="Input.Title" class="form-control" autocomplete="name" aria-required="true" placeholder="Unique site name" hidden="@(Content != null)" />
                <label for="name" class="form-label">Site Name</label>
                <ValidationMessage For="() => Input.Title" class="text-danger" />
            </div>
        </EditForm>
    }
</ConfirmationDialog>
```

### **Key Code Elements**
- **OnInitializedAsync**: Fetches the site and webpage during initialization.
- **MoveUpAsync / MoveDownAsync**: Adjusts the order of content on the page.
- **AddOrUpdateContentAsync**: Opens the modal for editing or adding new content.
- **HandleValidSubmit**: Submits the content changes and updates the database.

```razor
@code {
    private Site? Site { get; set; }
    private WebPage? WebPage { get; set; }
    private Content? Content { get; set; }

    [Parameter] public int siteId { get; set; }
    [Parameter] public int webPageId { get; set; }

    protected override async Task OnInitializedAsync()
    {
        await base.OnInitializedAsync();
        Site = await SiteService.GetUserSiteAsync(siteId);
        WebPage = await WebPageService.GetWebPageAsync(webPageId);
    }

    private async Task MoveUpAsync(int ordinalNumber)
    {
        // Logic for moving content up
    }

    private async Task MoveDownAsync(int ordinalNumber)
    {
        // Logic for moving content down
    }

    private async Task AddOrUpdateContentAsync(int? contentId = null)
    {
        if (contentId.HasValue)
        {
            Content = await ContentService.GetContentByIdAsync(contentId.Value);
        }
        else
        {
            Content = new Content();
        }
        await Confirmation.Show();
    }

    private async Task DeleteContentAsync(int contentId)
    {
        await ContentService.DeleteContentAsync(contentId);
        WebPage = await WebPageService.GetWebPageAsync(webPageId); // Refresh the page contents
    }

    private async Task HandleValidSubmit()
    {
        if (Content == null)

 return;

        await ContentService.UpdateContentAsync(Content);
        WebPage = await WebPageService.GetWebPageAsync(webPageId); // Refresh the page contents
        await Confirmation.Hide();
    }
}
```

This page combines user authentication, content management, and form validation to provide an intuitive way for users to manage webpages and their contents.