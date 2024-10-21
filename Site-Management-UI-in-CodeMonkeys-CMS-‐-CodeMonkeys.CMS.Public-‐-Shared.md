#### Overview

This **Site Management UI** component is a Blazor component in **CodeMonkeys CMS** that enables users with the appropriate roles to view, edit, and delete site entries. The component uses a server-side rendering mode and is secured with role-based authorization to ensure that only users with specific roles can manage the sites.

---

### Key Features

#### **Interactive Server-Side Rendering**

The component uses the **`@rendermode InteractiveServer`** directive, which allows real-time interactions between the client and server, providing a responsive and interactive experience for site management. This enables dynamic updates to be reflected without needing a full page refresh.

```razor
@rendermode InteractiveServer
```

---

#### **Role-Based Authorization**

The component is secured by an authorization attribute, ensuring that only users with the roles "User" or "Admin" can access and manage site data. The **`[Authorize]`** attribute restricts access based on roles defined within the application.

```razor
@attribute [Authorize(Roles = "User, Admin")]
```

---

#### **UserView Integration**

The **UserView** component wraps the site's management UI, ensuring consistent layout and structure. This component encapsulates the content related to the site's display, providing a standardized way of showing the user's relevant data.

```razor
<UserView>
    ...
</UserView>
```

---

#### **Site Cards**

Each site is represented as a card inside a grid layout. The card includes the following sections:

- **Site Name**: Displayed at the top in bold, centralized text.
- **Placeholder Image**: A placeholder where an image will eventually be displayed.
- **Action Buttons**: Buttons to edit, view the overview, and delete the site.
- **Last Modified Date**: A footer section showing the last modification date of the site.

The layout adapts to different screen sizes, making it responsive and ensuring the data is displayed clearly regardless of the device.

```razor
<div class="sites-card h-100">
    <div class="sites-card-header text-center font-weight-bold">@Site.Name</div>
    <div class="sites-card-body">
        <div class="sites-empty-box bg-light" style="height: 150px;">
            <!-- Image placeholder -->
        </div>
    </div>
    <div class="sites-card-actions">
        <a class="btn btn-primary sites-btn sites-btn-edit" href="/sites/@Site.SiteId/edit">Edit</a>
        <a class="btn btn-secondary sites-btn sites-btn-overview" href="/sites/@Site.SiteId/webpages">Overview</a>
        <a class="btn btn-danger sites-btn sites-btn-delete" href="/sites/@Site.SiteId/delete">Delete</a>
    </div>
    <div class="sites-card-footer text-muted">
        Last Modified: @Site.LastModifiedDate.ToString("yyyy-MM-dd")
    </div>
</div>
```

---

#### **Styling**

The component uses a series of custom CSS classes prefixed with `sites-` to maintain consistency across the site's design. These styles help structure the layout, ensuring that elements like the cards, buttons, and text align properly. Some of the important custom classes used include:

- **`sites-card`**: The main container for each site's details.
- **`sites-btn-edit`, `sites-btn-overview`, `sites-btn-delete`**: Button styles to differentiate between actions like editing, viewing, and deleting.

---

#### **Dynamic Data Binding**

The component accepts a list of `Site` objects as a parameter and iterates over them to dynamically generate the site cards. The list is displayed in a grid, and each site's details, such as name, actions, and last modified date, are displayed.

```csharp
[Parameter] public IEnumerable<Site> Sites { get; set; } = [];
```

The cards are created dynamically using the `foreach` loop:

```razor
@foreach (var Site in Sites)
{
    <div class="sites-col-md-4 sites-mb-4">
        <div class="sites-card h-100">
            <!-- Card content goes here -->
        </div>
    </div>
}
```

---

### Conclusion

This **Site Management UI** component in **CodeMonkeys CMS** provides a clear, interactive, and secure way for users to manage site data. By using server-side Blazor rendering and integrating custom styling, it ensures a responsive user experience. The component's role-based authorization, coupled with dynamic site cards and user actions, makes it a robust solution for site administration.