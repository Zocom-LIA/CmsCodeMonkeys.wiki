#### Overview

The **`IPageStatsRepository`** interface in **CodeMonkeys CMS** defines the contract for handling page statistics. It tracks the number of visits to specific pages and provides methods to retrieve and update page statistics. This interface allows the system to gather insights into site traffic and page performance.

---

### Key Responsibilities

1. **Page Statistics Management**:
   - Provides methods to retrieve page visit counts and page statistics for a specific site.
   - Enables updating the page visit count for specific pages, allowing the CMS to track user activity across the site.

2. **Tracking Site Activity**:
   - Supports efficient tracking of how many times a page has been visited, contributing to site performance analytics.

---

### Methods

#### 1. **GetPageStatsAsync**

```csharp
Task<IEnumerable<PageStats>> GetPageStatsAsync(int siteId);
```

- **Description**: Retrieves the statistics for all pages within a specified site.
- **Parameters**:
   - `siteId`: The ID of the site for which the page statistics are being retrieved.
- **Returns**: A **`Task<IEnumerable<PageStats>>`** representing the collection of page statistics.

#### 2. **GetPageVisitsAsync**

```csharp
Task<int> GetPageVisitsAsync(string pageUrl);
```

- **Description**: Retrieves the number of visits for a specific page based on its URL.
- **Parameters**:
   - `pageUrl`: The URL of the page whose visits are being retrieved.
- **Returns**: A **`Task<int>`** representing the number of visits for the specified page.

#### 3. **UpdatePageCountAsync**

```csharp
Task UpdatePageCountAsync(int siteId, int pageId, string pageUrl);
```

- **Description**: Updates the visit count for a specific page by incrementing the visit count or creating a new entry if the page has not been tracked yet.
- **Parameters**:
   - `siteId`: The ID of the site to which the page belongs.
   - `pageId`: The ID of the page whose visit count is being updated.
   - `pageUrl`: The URL of the page whose visit count is being updated.
- **Returns**: A **`Task`** representing the asynchronous operation.

---

### Conclusion

The **`IPageStatsRepository`** interface is an essential component for tracking and managing page statistics within **CodeMonkeys CMS**. It allows for retrieving page visits, tracking site traffic, and updating page visit counts, providing valuable insights into the performance of pages on a website.