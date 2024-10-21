#### Overview

The **`IPageStatsService`** interface is responsible for handling page statistics in the **CodeMonkeys CMS**. It provides methods for retrieving data related to page visits and statistics, such as how many visits a page has received and detailed stats for a particular site.

---

### Key Responsibilities

1. **Retrieving Page Visits**:
   - Fetches the number of visits a specific page has received based on its URL.

2. **Retrieving Page Statistics**:
   - Provides detailed statistics related to the web pages of a site, such as page visits and other analytics.

---

### Methods

#### 1. **GetPageVisitsAsync**

```csharp
Task<int> GetPageVisitsAsync(string pageUrl);
```

- **Description**: Retrieves the number of visits for a specific web page based on its URL.
- **Parameters**:
   - `pageUrl`: A string representing the URL of the web page.
- **Returns**: A task that returns an integer value representing the number of visits the page has received.

#### 2. **GetPageStatsAsync**

```csharp
Task<IEnumerable<PageStats>> GetPageStatsAsync(int siteId);
```

- **Description**: Retrieves a collection of page statistics for a particular site, such as visits and engagement metrics.
- **Parameters**:
   - `siteId`: The ID of the site for which the statistics are being retrieved.
- **Returns**: A task that returns an enumerable collection of **PageStats** entities containing the statistics for the specified site.

---

### Conclusion

The **`IPageStatsService`** interface is essential for tracking and managing page-level statistics in the **CodeMonkeys CMS**. It helps administrators or users of the CMS gain insights into the performance of their web pages by providing data on page visits and detailed statistics at the site level.