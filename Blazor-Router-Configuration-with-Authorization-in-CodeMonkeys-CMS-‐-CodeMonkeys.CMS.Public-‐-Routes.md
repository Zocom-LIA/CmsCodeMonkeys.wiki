#### Overview

This code snippet configures a **Blazor Router** with authorization checks and navigation focus behavior in **CodeMonkeys CMS**. It ensures that routes are properly guarded by authentication mechanisms and improves accessibility by focusing on the primary heading (`h1`) element upon navigation.

---

### Key Features

#### **Blazor Router Configuration**

The router is responsible for handling the routing in a Blazor web application. The **`Router`** component in Blazor is used to match incoming requests with the correct components and pages.

```razor
<Router AppAssembly="typeof(Program).Assembly">
```

- **`AppAssembly`**: Specifies the assembly where the application's components are located. Here, the `typeof(Program).Assembly` is used to reference the application's assembly.

---

#### **Route Authorization with AuthorizeRouteView**

The **`AuthorizeRouteView`** component is used to protect certain routes based on the user's authentication status. It wraps the route views to enforce authorization, ensuring that only authorized users can access specific routes.

```razor
<AuthorizeRouteView RouteData="routeData" DefaultLayout="typeof(Layout.MainLayout)">
    <NotAuthorized>
        <RedirectToLogin />
    </NotAuthorized>
</AuthorizeRouteView>
```

- **`RouteData`**: The **`RouteData`** provides information about the current route, and this is passed to the **`AuthorizeRouteView`** to render the appropriate component.
- **`DefaultLayout`**: Specifies the default layout component for the routes, in this case, **`Layout.MainLayout`**.
- **`<NotAuthorized>`**: If the user is not authorized to access the route, this section is triggered.
- **`<RedirectToLogin>`**: This component redirects unauthorized users to the login page if they attempt to access a restricted route.

---

#### **Focus Management on Route Navigation**

The **`FocusOnNavigate`** component is included to improve the accessibility of the application. It focuses on a specified element (in this case, the `<h1>` element) whenever the user navigates to a new route.

```razor
<FocusOnNavigate RouteData="routeData" Selector="h1" />
```

- **`Selector`**: Specifies the CSS selector to focus on when navigation occurs. Here, it targets the `h1` element on the page.
- **`RouteData`**: The current route data is passed to this component to trigger the focus behavior when the route changes.

This improves accessibility by ensuring that screen readers and keyboard users can quickly navigate to the page's main heading, enhancing the overall user experience.

---

### **Components in Use**

1. **`Router`**: Handles client-side routing in Blazor.
2. **`AuthorizeRouteView`**: Ensures routes are protected by authorization policies.
3. **`NotAuthorized`**: Defines behavior for unauthorized users.
4. **`RedirectToLogin`**: Redirects unauthorized users to the login page.
5. **`FocusOnNavigate`**: Automatically focuses on the specified element (e.g., `<h1>`) after navigation, enhancing accessibility.

---

### Conclusion

This **Blazor Router Configuration** in **CodeMonkeys CMS** provides an organized way to manage routing, enforce route-based authorization, and enhance accessibility. By combining the **`AuthorizeRouteView`** and **`FocusOnNavigate`** components, the application ensures that only authorized users can access specific routes while maintaining a smooth and accessible navigation experience for all users.