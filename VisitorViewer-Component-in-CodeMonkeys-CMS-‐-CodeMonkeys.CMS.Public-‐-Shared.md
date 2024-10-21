#### Overview

The **VisitorViewer** component is a reusable component within the **CodeMonkeys CMS** system that is used to display content dynamically based on visitor interactions. It inherits from the **BaseComponent**, which allows for generic functionalities, and it provides loading feedback as well as the ability to display customizable content using the `ChildContent` feature in Blazor.

---

### Key Features

#### **Component Inheritance**

The component inherits from `BaseComponent<T>`, where `T` is defined as `VisitorViewer`. This inheritance provides the component with shared properties, methods, and functionalities from the base component, ensuring code reuse and consistency across similar components.

```csharp
@inherits BaseComponent<VisitorViewer>
```

---

#### **Page Title**

The component includes a feature to set a page title dynamically using the `@Title` property. If the `Title` string is not empty or null, it will display the `PageTitle`:

```razor
@if (!string.IsNullOrEmpty(Title))
{
    <PageTitle>@Title</PageTitle>
}
```

- **`@Title`**: A property that holds the title of the page. If this property is set, the page title will be displayed.

---

#### **Loading Indicator**

A loading state is implemented to provide user feedback when the component is performing some asynchronous task. If the `IsLoading` flag is set to `true`, a loading spinner will appear:

```razor
@if (IsLoading)
{
    <div class="loading">
        <div class="spinner">Loading...</div>
    </div>
}
```

- **`IsLoading`**: A boolean property that triggers the display of the loading spinner. When set to `true`, the spinner is shown; otherwise, the content is displayed.
- **Loading Spinner**: It uses simple HTML and CSS to display the spinner animation while the content is loading.

---

#### **Dynamic Visitor View Content**

Once the component has finished loading (i.e., `IsLoading` is `false`), the visitor's view will be rendered. The `ChildContent` is used to inject content within this component dynamically:

```razor
else
{
    <div class="visitor-view">
        <div class="visitor-body">
            @ChildContent
        </div>
    </div>
}
```

- **`@ChildContent`**: This Blazor feature allows developers to pass additional content into the component, which will be rendered in the defined `visitor-body` section.

---

### Conclusion

The **VisitorViewer Component** in **CodeMonkeys CMS** is a flexible and reusable Blazor component designed to handle dynamic content with loading state management. It can set a page title dynamically, display a loading spinner during asynchronous operations, and render content using Blazor's `ChildContent` feature. This component helps maintain a consistent user experience by providing feedback during loading and flexible content rendering capabilities.