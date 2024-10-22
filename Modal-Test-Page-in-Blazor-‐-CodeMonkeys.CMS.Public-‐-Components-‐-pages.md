#### **Overview**

This Blazor page demonstrates the use of modals for editing and managing webpage content, using the Blazor components and services. It leverages the interactive features of Blazor, such as forms, validation, and user interaction through confirmation dialogs.

---

### **Key Components**

#### **Page Declaration**
The page is declared using the Blazor `@page` directive. The `@page` directive makes the component a routable page in Blazor.

```razor
@page "/modal-test"
```

#### **Authorization**
This page is restricted to users with the `User` or `Admin` roles, as defined by the `[Authorize]` attribute. The `InteractiveServer` rendering mode is used to enable interactivity.

```razor
@attribute [Authorize(Roles = "User, Admin")]
@rendermode InteractiveServer
```

#### **UserViewer Component**
The **UserViewer** component wraps the page content and provides a reusable layout for pages that involve user interaction. This component also contains the header and a dynamic content section.

```razor
<UserViewer>
    <UserViewHeader>
        <h1>Edit Page</h1>
    </UserViewHeader>
    <ChildContent>
        <!-- Page Content -->
    </ChildContent>
</UserViewer>
```

#### **Content Table**
The content table displays the list of webpage contents, including properties such as the title, content type, body, author, created and modified dates, and ordinal number. This table also provides actions for editing, deleting, and reordering content (move up/down).

```razor
@if (WebPage?.Contents != null && WebPage.Contents.Any())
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
                        <button type="button" class="btn btn-sm btn-primary" @onclick="() => MoveUp(content.OrdinalNumber)" disabled="@(content.OrdinalNumber == 0)">Up</button>
                        <button type="button" class="btn btn-sm btn-primary" @onclick="() => MoveDown(content.OrdinalNumber)" disabled="@(content.OrdinalNumber == WebPage!.Contents.Max(c => c.OrdinalNumber))">Down</button>
                        <button type="button" class="btn btn-sm btn-primary" @onclick="async () => await  AddOrUpdateContent(content.ContentId)">Edit</button>
                        <button type="button" class="btn btn-sm btn-primary" @onclick="async () => await DeleteContent(content.ContentId)">Delete</button>
                    </td>
                </tr>
            }
        </tbody>
    </table>
}
```

#### **Content Management Buttons**
The page includes a button to add new content, which triggers a modal for creating or updating content.

```razor
<div>
    <button type="button" class="w-100 btn btn-lg btn-primary" @onclick="async () => await AddOrUpdateContent()">Add Content!</button>
</div>
```

#### **Confirmation Dialog**
A **ConfirmationDialog** component is used to wrap the content form for editing or adding content. This modal provides form fields for editing content properties such as the title, type, and body. It uses `EditForm` for validation and data submission.

```razor
<ConfirmationDialog @ref="Confirmation" Title="@ConfirmationTitle"
                    ConfirmationButtonText="@ConfirmationButtonText"
                    CancelButtonText="@CancelButtonText"
                    ConfirmationMessage="@ConfirmationMessage"
                    OnConfirm="OnConfirm"
                    OnCancel="OnCancel">
    <EditForm Model="Input" method="post" OnValidSubmit="() => HandleValidSubmit()" FormName="updatewebpage">
        <DataAnnotationsValidator />
        <ValidationSummary />
        <StatusMessage Message="@ErrorMessage" />
        <div class="form-floating mb-3">
            <InputText @bind-Value="Input.Title" class="form-control" autocomplete="name" aria-required="true" placeholder="Unique site name" hidden="@(Content != null)" />
            <label for="name" class="form-label">Site Name</label>
            <ValidationMessage For="() => Input.Title" class="text-danger" />
        </div>
        @if (Content != null)
        {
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
        }
    </EditForm>
</ConfirmationDialog>
```

---

### **Key Features**

- **Content Table**: Displays the list of contents with options to move, edit, or delete.
- **Modal Dialog**: Used for editing or adding new content with validation.
- **Form Validation**: Includes input fields with validation for content properties.
- **Authorization**: Only users with `User` or `Admin` roles can access the page.

---

### **Code Behind**

```razor
@code {
    [Parameter] public Content? Content { get; set; }
    [Parameter] public WebPage? WebPage { get; set; }
    [Parameter] public EditContentInputModel Input { get; set; } = new EditContentInputModel();
    [Parameter] public string ConfirmationTitle { get; set; } = "Edit Content";
    [Parameter] public string ConfirmationButtonText { get; set; } = "Save";
    [Parameter] public string CancelButtonText { get; set; } = "Cancel";
    [Parameter] public string ConfirmationMessage { get; set; }
    [Parameter] public string ErrorMessage { get; set; }

    private ConfirmationDialog Confirmation { get; set; }

    private async Task AddOrUpdateContent(int? contentId = null)
    {
        if (contentId.HasValue)
        {
            Content = WebPage?.Contents.FirstOrDefault(c => c.ContentId == contentId);
        }
        else
        {
            Content = new Content();
        }

        await Confirmation.ShowAsync();
    }

    private async Task DeleteContent(int contentId)
    {
        // Logic to delete content
    }

    private void MoveUp(int ordinalNumber)
    {
        // Logic to move content up
    }

    private void MoveDown(int ordinalNumber)
    {
        // Logic to move content down
    }

    private async Task HandleValidSubmit()
    {
        // Logic to handle content submission
    }

    private void OnConfirm()
    {
        // Logic to confirm changes
    }

    private void OnCancel()
    {
        // Logic to cancel the changes
    }
}
```

---

### **Conclusion**

This Blazor page demonstrates an efficient way to handle webpage content management through modals, forms, and table listings. The components and services are well-structured, making it easy to integrate content management into other Blazor applications.