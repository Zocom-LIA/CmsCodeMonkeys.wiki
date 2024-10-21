#### Overview

The **UserViewer** component in **CodeMonkeys CMS** is a Blazor component that extends the base functionality of the system to handle user-related operations and views. It is built with interactivity in mind, as indicated by the **`InteractiveServer`** rendering mode, which allows real-time updates and interactions between the client and server.

This component manages the display of user-related content and includes a loading state, a return button, status messages, a user view header, and dynamic content rendering.

---

### Key Features

#### **Component Inheritance**

The **UserViewer** component inherits from `BaseComponent<UserViewer>`, allowing it to reuse functionalities provided by the base class and interact with the specific `UserViewer` class.

```csharp
@inherits BaseComponent<UserViewer>
```

---

#### **Interactive Server-Side Rendering**

The component uses **`@rendermode InteractiveServer`**, which enables server-side Blazor interactivity. This means that the component will be rendered on the server, and any user interactions will be processed on the server-side, ensuring real-time communication between the client and server.

```razor
@rendermode InteractiveServer
```

---

#### **Loading Indicator**

Similar to the **VisitorViewer** component, **UserViewer** includes a loading spinner that appears when the `IsLoading` property is set to `true`. This enhances the user experience by providing feedback while the page is being processed or data is being loaded.

```razor
@if (IsLoading)
{
    <div class="loading">
        <div class="spinner">Loading...</div>
    </div>
}
```

- **`IsLoading`**: A boolean flag that controls the display of the loading spinner.

---

#### **Return Button**

A return or back button is provided in the user view. This button allows the user to navigate back to the previous page using the browser's history. The button is displayed only if the **`ShowReturnButton`** property is `true`.

```razor
@if (ShowReturnButton)
{
    <div class="backbutton">
        <a href="javascript:history.back()"><button>Gå tillbaka</button></a>
    </div>
}
```

- **`ShowReturnButton`**: A boolean property that controls whether the back button is displayed.
- **Return Navigation**: The button utilizes JavaScript to navigate back in the browser's history with `history.back()`.

---

#### **Status Message**

The component includes a **`StatusMessage`** component, which is rendered inside the `user-view`. This is useful for displaying any system or user-related messages, such as success or error notifications.

```razor
<StatusMessage />
```

- **`StatusMessage`**: A placeholder for displaying status messages related to the user's actions or information.

---

#### **User View Header**

The **UserViewer** component has a customizable header section, displayed if **`UserViewHeader`** is not null. This allows specific pages or sections to display a custom header that can vary depending on the current user view.

```razor
@if (UserViewHeader != null)
{
    <div class="user-view-header px-4">
        @UserViewHeader
    </div>
}
```

- **`UserViewHeader`**: A customizable header that can be injected and displayed at the top of the user view.

---

#### **Dynamic Content Rendering**

Finally, the component uses **`ChildContent`** to render dynamic content inside the `user-view` body. This makes the component flexible, as different content can be passed into it, depending on the context.

```razor
@ChildContent
```

---

### Conclusion

The **UserViewer** component is a versatile and interactive Blazor component designed for user-related operations in **CodeMonkeys CMS**. With features such as a loading state, a return button, status message handling, and customizable headers, it provides a seamless user experience. By leveraging **InteractiveServer** rendering, the component ensures real-time interactivity and responsive content delivery.