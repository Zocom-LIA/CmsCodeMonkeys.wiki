#### **Overview**

This is a **Blazor Confirmation Dialog** component, designed to provide a reusable confirmation popup that prompts the user to either confirm or cancel an action. The component can be customized with various content, including a title, message, and buttons, while being controlled by the `IsVisible` property to show or hide it.

---

### **Key Features**

#### **Dialog Visibility**

The dialog visibility is controlled by the **`IsVisible`** property. If `IsVisible` is `true`, the dialog appears, and if `false`, it remains hidden.

- **`IsVisible`**: Boolean property that toggles the display of the confirmation dialog.

```razor
<div class="confirmation-backdrop" style="display:@(IsVisible ? "block" : "none")">
    <!-- Confirmation content here -->
</div>
```

---

#### **Header Section**

The header contains a **title** and a close button. The close button invokes the **`Cancel`** method to handle when the user dismisses the dialog.

- **`Title`**: String parameter that displays the title of the confirmation dialog.
- **Close Button**: A button that triggers the `Cancel` method to close the dialog.

```razor
<div class="confirmation-header">
    <button type="button" class="btn-close" aria-label="Close" @onclick="Cancel">
        <span aria-hidden="true"></span>
    </button>
    <h5 class="confirmation-title">@Title</h5>
</div>
```

---

#### **Body Section**

The body section displays either a **confirmation message** or custom content passed via the **`ChildContent`** parameter.

- **`ConfirmationMessage`**: Optional string message shown inside the dialog.
- **`ChildContent`**: A `RenderFragment` to display custom content if the `ConfirmationMessage` is not provided.

```razor
<div class="confirmation-body">
    @if (!string.IsNullOrEmpty(ConfirmationMessage))
    {
        <p>@ConfirmationMessage</p>
    }
    else if (ChildContent != null)
    {
        @ChildContent
    }
</div>
```

---

#### **Footer Section**

The footer contains **Confirm** and **Cancel** buttons. Both buttons trigger their respective actions: `Confirm` to execute the desired action, and `Cancel` to close the dialog.

- **`ConfirmationButtonText`**: Text displayed on the confirm button (e.g., "Confirm").
- **`CancelButtonText`**: Text displayed on the cancel button (e.g., "Cancel").

```razor
<div class="confirmation-footer">
    <button type="button" class="btn btn-sm btn-secondary" @onclick="Confirm">@ConfirmationButtonText</button>
    <button type="button" class="btn btn-sm btn-danger" @onclick="Cancel">@CancelButtonText</button>
</div>
```

---

### **Code Behind**

The component logic includes the handling of dialog visibility and button actions. The `Confirm` and `Cancel` methods are invoked when respective buttons are clicked, and event callbacks allow parent components to handle these actions.

```razor
@code {
    [Parameter]
    public bool IsVisible { get; set; }

    [Parameter]
    public string Title { get; set; } = "Confirmation";

    [Parameter]
    public string ConfirmationMessage { get; set; }

    [Parameter]
    public string ConfirmationButtonText { get; set; } = "Confirm";

    [Parameter]
    public string CancelButtonText { get; set; } = "Cancel";

    [Parameter]
    public RenderFragment ChildContent { get; set; }

    [Parameter]
    public EventCallback OnConfirm { get; set; }

    [Parameter]
    public EventCallback OnCancel { get; set; }

    private void Confirm()
    {
        OnConfirm.InvokeAsync(null);
    }

    private void Cancel()
    {
        OnCancel.InvokeAsync(null);
    }
}
```

### **Parameters**

- **`IsVisible`**: Controls the visibility of the dialog.
- **`Title`**: Title of the confirmation dialog.
- **`ConfirmationMessage`**: Optional message shown in the dialog body.
- **`ConfirmationButtonText`**: Text for the confirm button (defaults to "Confirm").
- **`CancelButtonText`**: Text for the cancel button (defaults to "Cancel").
- **`ChildContent`**: Custom content to replace the confirmation message if needed.
- **`OnConfirm`**: Event callback for handling the confirmation action.
- **`OnCancel`**: Event callback for handling the cancel action.

---

### **Example Usage**

```razor
<ConfirmationDialog IsVisible="showConfirmation"
                    Title="Delete Confirmation"
                    ConfirmationMessage="Are you sure you want to delete this item?"
                    ConfirmationButtonText="Yes, Delete"
                    CancelButtonText="No"
                    OnConfirm="@ConfirmDelete"
                    OnCancel="@CancelDelete">
</ConfirmationDialog>

@code {
    private bool showConfirmation = true;

    private void ConfirmDelete()
    {
        // Logic to delete the item
        showConfirmation = false;
    }

    private void CancelDelete()
    {
        showConfirmation = false;
    }
}
```

In this example, the confirmation dialog is shown when `showConfirmation` is `true`. Clicking the confirm or cancel button triggers the respective callbacks to handle the actions.

---

### **Conclusion**

This **Blazor Confirmation Dialog** component provides a clean and reusable way to prompt users for confirmation before executing critical actions. It supports customizable titles, messages, and actions, making it highly flexible for various use cases in your Blazor applications.