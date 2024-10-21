#### Overview

This is a **Blazor Modal Dialog** component used to display content inside a modal popup. The modal can be controlled by the `IsVisible` property to show or hide the dialog, and it supports customizable content in the header, body, and footer sections using **RenderFragment** parameters.

---

### Key Features

#### **Modal Structure and Visibility**

The modal is wrapped inside a `div` with the `modal-backdrop` class to provide the background overlay. The visibility of the modal is controlled by the **`IsVisible`** parameter, which determines if the modal is displayed.

- **`IsVisible`**: A boolean parameter that controls whether the modal is visible or hidden. When `IsVisible` is `true`, the modal is displayed, otherwise, it is hidden.

```razor
<div class="modal-backdrop" style="@(IsVisible ? "display: block;" : "display: none;")">
    <div class="modal" tabindex="-1" role="dialog" style="display:block;">
        <!-- Modal content here -->
    </div>
</div>
```

---

#### **Header Section**

The modal's header contains a title, which is customizable through the **`Title`** parameter, and a close button that invokes the `Close` method.

- **`Title`**: A string parameter that defines the modal's title.
- **Close Button**: This button triggers the `Close` method, which calls the **`OnClose`** event callback to notify parent components that the modal should be closed.

```razor
<div class="modal-header">
    <h5 class="modal-title">@Title</h5>
    <button type="button" class="close" aria-label="Close" @onclick="Close">
        <span aria-hidden="true">&times;</span>
    </button>
</div>
```

---

#### **Body Section**

The body of the modal is where the main content is displayed. The **`ChildContent`** parameter allows the developer to pass any content dynamically into the modal's body.

- **`ChildContent`**: A `RenderFragment` that holds the modal's body content.

```razor
<div class="modal-body">
    @ChildContent
</div>
```

---

#### **Footer Section**

The footer section is optional and customizable. If no custom footer content is provided, a default "Close" button is displayed. The developer can supply their own buttons or actions via the **`FooterContent`** parameter.

- **`FooterContent`**: A `RenderFragment` for customizing the modal's footer. If not provided, a default close button is rendered.

```razor
<div class="modal-footer">
    @if (FooterContent != null)
    {
        @FooterContent
    }
    else
    {
        <button type="button" class="btn btn-secondary" @onclick="Close">Close</button>
    }
</div>
```

---

### **Code Behind**

The component logic handles the display state of the modal and the close functionality. It also defines several parameters that can be customized by the parent component.

```razor
@code {
    [Parameter]
    public bool IsVisible { get; set; }

    [Parameter]
    public string Title { get; set; }

    [Parameter]
    public RenderFragment ChildContent { get; set; }

    [Parameter]
    public RenderFragment FooterContent { get; set; }

    [Parameter]
    public EventCallback OnClose { get; set; }

    private void Close()
    {
        OnClose.InvokeAsync(null);
    }
}
```

### Parameters

- **`IsVisible`**: Controls the visibility of the modal (`true` to show, `false` to hide).
- **`Title`**: Defines the title text displayed in the modal header.
- **`ChildContent`**: The content to be displayed inside the modal's body.
- **`FooterContent`**: Optional custom footer content. If not provided, a default close button is used.
- **`OnClose`**: Event callback that is triggered when the modal is closed.

---

### Example Usage

```razor
<ModalDialog IsVisible="showModal" Title="Sample Modal"
             OnClose="@CloseModal">
    <ChildContent>
        <p>This is the body content of the modal.</p>
    </ChildContent>
    <FooterContent>
        <button class="btn btn-primary" @onclick="Submit">Submit</button>
    </FooterContent>
</ModalDialog>

@code {
    private bool showModal = true;

    private void CloseModal()
    {
        showModal = false;
    }

    private void Submit()
    {
        // Submit logic here
        CloseModal();
    }
}
```

In this example, the modal is shown with a custom body and footer. The `OnClose` callback hides the modal when the "Submit" or "Close" button is clicked.

---

### Conclusion

This **Blazor Modal Dialog** component provides a customizable, reusable modal dialog with header, body, and footer sections. It offers flexibility by allowing developers to pass dynamic content into each section, and control the visibility through a simple `IsVisible` flag. This component is ideal for displaying alerts, forms, or any content that requires user interaction in a modal overlay.