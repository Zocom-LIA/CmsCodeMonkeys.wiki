#### Overview

The **ContentBaseComponent** in **CodeMonkeys CMS** is an abstract Blazor component that provides a base for managing content pages. It handles loading page statistics, managing web page data, and integrating content services. This component is designed to be inherited by other content-specific components in the system, allowing for a consistent and reusable structure.

---

### Key Features

#### **Generic Component Design**

The `ContentBaseComponent` is defined as a generic component that can be used with different types of content pages by specifying a type parameter `T`. This allows the component to be flexible and reusable across various content types within the system.

```csharp
public abstract partial class ContentBaseComponent<T> : BaseComponent<T> where T : class
{
    // Component implementation
}
```

---

#### **Injected Services**

The component relies on several services to manage page statistics, web page data, and content management. These services are injected into the component using Blazor's **dependency injection** mechanism:

- **`IPageStatsService`**: Handles page visit statistics.
- **`IWebPageService`**: Manages web page data.
- **`IContentService`**: Provides functionality for content management.

```csharp
[Inject] protected IPageStatsService PageStatsService { get; set; }
[Inject] protected IWebPageService WebPageService { get; set; }
[Inject] protected IContentService ContentService { get; set; }
```

---

#### **Handling Page Visits**

The component tracks the number of visits to a page by leveraging the **`IPageStatsService`**. When a user first visits the page, it increments the page visit count using the HTTP context to determine the path of the page.

- **First Visit Check**: The component ensures that the page visit is only incremented on the first visit by checking the `_firstVisit` flag.
- **Page Visits Count**: It uses the `GetPageVisitsAsync` method from `IPageStatsService` to fetch the current number of visits and increments it by one.

```csharp
private bool _firstVisit = true;
private int _pageVisits;
protected int PageVisits => _pageVisits;

protected override async Task OnInitializedAsync()
{
    if (_firstVisit)
    {
        _firstVisit = false;
        await base.OnInitializedAsync();

        HttpContext httpContext = HttpContextAccessor?.HttpContext!;
        if (httpContext != null)
        {
            await ExecuteWithLoadingAsync(async () =>
            {
                _pageVisits = await PageStatsService.GetPageVisitsAsync(httpContext.Request.Path.Value!) + 1;
            });
        }
    }
}
```

This logic ensures that page statistics are updated dynamically as users visit the page, providing real-time tracking of page views.

---

#### **Protected Methods for Initialization**

The component utilizes the **`OnInitializedAsync`** method to handle asynchronous initialization tasks such as loading data. It also uses an `ExecuteWithLoadingAsync` method to execute the logic while displaying a loading state, ensuring a smooth user experience.

---

#### **Error Handling and Suppressing Warnings**

The component uses `#pragma` directives to suppress nullability warnings for fields that are guaranteed to be initialized by dependency injection. This ensures that the code complies with C# nullable reference types without producing false warnings.

```csharp
#pragma warning disable CS8618 // Non-nullable field must contain a non-null value when exiting constructor. Consider declaring as nullable.
#pragma warning restore CS8618 // Non-nullable field must contain a non-null value when exiting constructor. Consider declaring as nullable.
```

---

### Conclusion

The **ContentBaseComponent** in **CodeMonkeys CMS** is a flexible, reusable base component that handles core functionality like page statistics tracking and content management. By injecting key services and tracking user interactions, it provides a solid foundation for building content-related components in the CMS. The generic structure allows it to be extended to different content types, making it a powerful tool in managing content across the CMS.