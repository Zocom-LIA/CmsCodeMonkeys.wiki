This Blazor page, with the route set to `/`, displays different content based on whether a user is authorized or not. It makes use of `AuthorizeView` to conditionally render content for both authorized and unauthorized users.

---

### **Blazor Home Page: Role-Based Content Display**

---

#### **Page Setup**

- The `@page "/"` directive sets this as the root page of the application.
- The page uses `BaseComponent<Home>` as its base class to inherit shared functionalities.
- The page also uses server-side rendering through `InteractiveServer` render mode.

```razor
@page "/"
@using CodeMonkeys.CMS.Public.Components.Shared
@inherits BaseComponent<Home>
@rendermode InteractiveServer
```

#### **Page Title**

- The `<PageTitle>Hem</PageTitle>` sets the title of the page to "Hem," which will be displayed in the browser tab.

```razor
<PageTitle>Hem</PageTitle>
```

#### **AuthorizeView**

- The `AuthorizeView` component is used to conditionally display content based on the user's authentication status.
- If the user is **not authorized** (not logged in), it renders the `VisitorViewer` component, which contains the `StartPage` component, providing a welcome or promotional view for unauthenticated visitors.
- If the user is **authorized** (logged in), it renders the `UserViewer` component, showing a detailed view with information about creating web environments and an introduction to CMS systems.

```razor
<AuthorizeView>
    <NotAuthorized>
        <VisitorViewer>
            <StartPage />
        </VisitorViewer>
    </NotAuthorized>

    <Authorized>
        <UserViewer ShowReturnButton="false">
            <div class="container mt-5 content-layout">
                <!-- Content for authorized users here -->
            </div>
        </UserViewer>
    </Authorized>
</AuthorizeView>
```

#### **Authorized User Content**

For users who are authorized, the page displays the following content inside the `UserViewer`:

1. **Left Section**: Provides a title and description of how the product helps developers create exceptional web environments. It mentions that the platform offers the tools to design, customize, and launch responsive pages.

```razor
<div class="left-section">
    <h1>Skapa Fantastiska Webbmiljöer</h1>
    <p>Vår produkt ger utvecklare möjligheten att enkelt skapa exceptionella webbmiljöer...</p>
</div>
```

2. **Right Section**: Includes an image that is responsive and aligned with the content.

```razor
<div class="right-section">
    <img src="/CMS2.png" alt="Min Bild" class="responsive-image">
</div>
```

3. **Bottom Section**: Describes what a CMS (Content Management System) is and explains its benefits, focusing on the separation of content from design and its advantages for developers and content creators.

```razor
<div class="bottom-section">
    <h2>Vad är ett CMS-system?</h2>
    <p>Ett Content Management System (CMS) är ett verktyg som låter användare skapa, hantera och ändra innehåll på en webbplats...</p>
</div>
```

---

### **Summary**

This page is a role-based home page that adjusts its content based on whether the user is logged in or not:

- **Unauthorized visitors**: See a simple welcome or promotional page (`StartPage`).
- **Authorized users**: See more detailed content about the platform, its features, and a description of CMS systems. This page effectively guides both new visitors and returning users, providing them with relevant content based on their access level.