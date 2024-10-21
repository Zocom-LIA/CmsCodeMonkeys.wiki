#### Overview

The **SitesEditor** component in **CodeMonkeys CMS** is a Blazor component designed for editing and managing site content or specific web pages. This component is secured with role-based authorization, ensuring that only authenticated users with specific roles can access the editing functionality.

---

### Key Features

#### **Component Inheritance**

The **SitesEditor** component inherits from the base class `AuthenticationBaseComponent<SitesEditor>`, which provides authentication and authorization mechanisms to ensure that users can only edit pages if they have the appropriate permissions.

```csharp
@inherits AuthenticationBaseComponent<SitesEditor>
```

---

#### **Interactive Server-Side Rendering**

The component uses **`@rendermode InteractiveServer`**, which enables server-side Blazor interactivity. This mode allows real-time updates and interactions between the client and server, ensuring a responsive user experience.

```razor
@rendermode InteractiveServer
```

---

#### **Role-Based Authorization**

The component is secured with role-based authorization, where only users with the roles "User" or "Admin" can access and modify the site or webpage content. This is done by decorating the component with the **`Authorize`** attribute.

```razor
@attribute [Authorize(Roles = "User, Admin")]
```

---

#### **UserViewer Integration**

The **UserViewer** component is used to encapsulate the page editing functionality. This component allows for a consistent layout and structure across all user-related views, providing a seamless user experience when editing pages or sites.

```razor
<UserViewer>
    @if (WebPage != null)
    {
        <h1>Edit Page for @WebPage.Title</h1>
    }
    else if (Site != null)
    {
        <h1>Edit Page for @Site.Name</h1>
    }

    <ConfirmationDialog ... />
</UserViewer>
```

- **WebPage**: If a webpage is being edited, the title of the webpage is displayed.
- **Site**: If a site is being edited, the name of the site is displayed.

---

#### **Confirmation Dialog**

A **ConfirmationDialog** is used to handle confirmation prompts for critical actions such as saving changes. The dialog allows users to confirm or cancel their actions, preventing unintentional modifications.

```razor
<ConfirmationDialog @ref="Confirmation"
                    Title="@ConfirmationTitle"
                    ConfirmationButtonText="@ConfirmationButtonText"
                    CancelButtonText="@CancelButtonText"
                    ConfirmationMessage="@ConfirmationMessage"
                    OnConfirm="OnConfirm"
                    OnCancel="OnCancel">
</ConfirmationDialog>
```

- **`ConfirmationTitle`**: The title of the confirmation dialog.
- **`ConfirmationButtonText`**: The text displayed on the confirmation button.
- **`CancelButtonText`**: The text displayed on the cancel button.
- **`ConfirmationMessage`**: The message shown to the user when confirming an action.
- **`OnConfirm` and `OnCancel`**: Event handlers that manage what happens when the user confirms or cancels their action.

---

### TODO Section

The component includes a TODO section, highlighting improvements that are planned for the future:

- **Cancel Button**: A cancel button should be added to allow users to discard their changes.
- **Deferred Save**: Changes should not be committed automatically. Instead, they should be saved only when the user explicitly clicks the save button.

```razor
@*
    TODO:
    - Add button to cancel the changes.
    - Don't commit the changes before the button to save the changes is clicked
*@
```

---

### Conclusion

The **SitesEditor** component in **CodeMonkeys CMS** is a secure and interactive Blazor component designed for editing sites and web pages. With features such as role-based authorization, real-time server-side rendering, confirmation dialogs, and future plans for enhanced usability, it provides a robust solution for content management within the system. The integration of **UserViewer** ensures a consistent layout and user experience across different views.