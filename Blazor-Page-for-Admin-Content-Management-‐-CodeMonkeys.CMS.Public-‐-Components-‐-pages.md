This Razor page demonstrates how to add a modal for creating new content, with form validation and user interaction, accessible under the `/admins` route. Below is a detailed breakdown and explanation of the implementation.

---

### **Blazor Page for Admin Content Management**

#### **Route and Setup**
- The `@page "/admins"` directive sets the route for the page.
- The `UserViewer` component encapsulates the main content of the page, ensuring that it is part of a user-specific view.

```razor
@page "/admins"
@using CodeMonkeys.CMS.Public.Components.Shared.UI
```

#### **User Interaction with Modal**
A button labeled "Add Content" is provided, and clicking it triggers a modal where new content can be added. This modal includes a form that is validated on submission.

```razor
<UserViewer>
    <button @onclick="ShowAddContentModal">Add Content</button>
```

### **Modal for Adding New Content**
The modal, triggered by the button, contains a form where users can input the title and body of the content. The modal is controlled by the `isAddContentModalVisible` boolean, which shows or hides the modal based on its value.

#### **Modal Structure**
The `Modal` component is used to display the form, with the title “Add New Content” and the modal visibility controlled by `isAddContentModalVisible`. When the form is validly submitted, the `HandleValidSubmit` method is called.

```razor
<Modal Title="Add New Content" IsVisible="@isAddContentModalVisible" OnClose="@HideAddContentModal">
    <EditForm Model="@newContent" OnValidSubmit="@HandleValidSubmit">
        <DataAnnotationsValidator />
        <ValidationSummary />
        <div>
            <label for="title">Title:</label>
            <InputText id="title" class="form-control" @bind-Value="newContent.Title" />
        </div>
        <div>
            <label for="body">Content:</label>
            <InputTextArea id="body" class="form-control" @bind-Value="newContent.Body" />
        </div>
        <div class="modal-footer">
            <button type="submit" class="btn btn-primary">Save</button>
            <button type="button" class="btn btn-secondary" @onclick="HideAddContentModal">Cancel</button>
        </div>
    </EditForm>
</Modal>
```

- **Form Fields**: There are two input fields:
  - `Title`: A text input for the content title.
  - `Body`: A text area for the content body.
  
- **Validation**: 
  - The `DataAnnotationsValidator` component ensures that validation attributes on the model are enforced.
  - `ValidationSummary` displays validation errors.

#### **Code Section**
In the `@code` block, logic for managing the modal state and handling form submission is defined.

```razor
@code {
    private bool isAddContentModalVisible = false;
    private ContentModel newContent = new ContentModel();

    private void ShowAddContentModal()
    {
        isAddContentModalVisible = true;
    }

    private void HideAddContentModal()
    {
        isAddContentModalVisible = false;
    }

    private void HandleValidSubmit()
    {
        HideAddContentModal();
        // Logic to save the content can be added here.
    }

    private class ContentModel
    {
        public string Title { get; set; }
        public string Body { get; set; }
    }
}
```

- **Modal Visibility**: 
  - `ShowAddContentModal` sets the modal to visible by changing `isAddContentModalVisible` to `true`.
  - `HideAddContentModal` hides the modal.
  
- **Form Submission**: 
  - `HandleValidSubmit` is called when the form is validly submitted, hiding the modal and allowing further processing of the form data.

---

### **Summary**
This page is a simple content management interface for admins. It includes a modal dialog where new content can be added via a form. The form includes validation and a button to submit the content or cancel the action.