#### Overview

The **`PageStatsRepository`** class in **CodeMonkeys CMS** is responsible for handling the persistence and retrieval of page statistics such as page visits. It interacts with the **`ApplicationDbContext`** to manage database operations for **`PageStats`** entities. The repository ensures accurate tracking and updating of page visit counts for specific pages on a site and provides functionality to retrieve page statistics.

---

### Key Responsibilities

1. **Page Visit Tracking**:
   - Handles updating the visit count for a specific page URL and page ID.
   - Increments the count or adds a new **`PageStats`** record if it doesn't exist.

2. **Transaction Management**:
   - Uses transactions to ensure data consistency when updating page visit counts.

3. **Retrieving Page Statistics**:
   - Provides methods to retrieve page visit statistics either for a specific page URL or for all pages associated with a site.

4. **Logging**:
   - Uses **ILogger** to log important actions and errors that occur during the data operations.

---

### Constructor

```csharp
public PageStatsRepository(
    IDbContextFactory<ApplicationDbContext> contextFactory,
    ILogger<PageStatsRepository> logger)
```

- **Parameters**:
   - `contextFactory`: Factory that creates instances of **ApplicationDbContext**.
   - `logger`: **ILogger** instance for logging operations and errors.

- **Throws**:
   - `ArgumentNullException` if `contextFactory` or `logger` is null.

---

### Methods

#### 1. **UpdatePageCountAsync**

```csharp
public async Task UpdatePageCountAsync(int siteId, int pageId, string pageUrl)
```

- **Description**: Updates the visit count for a specific page. If no record exists for the page, it adds a new entry.
- **Parameters**:
   - `siteId`: The ID of the site that the page belongs to.
   - `pageId`: The ID of the page for which the visit count is being updated.
   - `pageUrl`: The URL of the page whose visits are being tracked.
- **Transaction Management**: The method wraps the database operation in a transaction to ensure data integrity.
- **Logging**: Logs the updated page visits count after the operation.
- **Exceptions**:
   - `RepositoryException`: Thrown if an error occurs while updating the page count.

#### 2. **GetPageVisitsAsync**

```csharp
public async Task<int> GetPageVisitsAsync(string pageUrl)
```

- **Description**: Retrieves the total number of visits for a specific page identified by its URL.
- **Parameters**:
   - `pageUrl`: The URL of the page for which the visit count is being fetched.
- **Returns**: An integer representing the total number of visits for the page, or 0 if no entry exists.

#### 3. **GetPageStatsAsync**

```csharp
public async Task<IEnumerable<PageStats>> GetPageStatsAsync(int siteId)
```

- **Description**: Retrieves the statistics (visit counts) for all pages associated with a specific site.
- **Parameters**:
   - `siteId`: The ID of the site for which page statistics are being retrieved.
- **Returns**: A collection of **`PageStats`** objects representing the visit statistics for the site's pages.

---

### How It Works

The **`PageStatsRepository`** class handles the tracking and retrieval of page visit counts for a CMS. It uses **Entity Framework Core** to manage database interactions, and **IDbContextFactory** to create instances of **ApplicationDbContext** for handling data operations.

For example, to update the page visit count, the **`UpdatePageCountAsync`** method is called with the page's URL and ID. If no visit count exists for the page, a new **`PageStats`** entry is created. If the page already has a visit count, the count is incremented, and the updated record is saved.

To fetch the visit count for a particular page, the **`GetPageVisitsAsync`** method is used. It returns the visit count or `0` if the page has not been visited.

---

### Example Usage

Here is how you might use the **`PageStatsRepository`** class to track and fetch page statistics:

```csharp
public async Task TrackPageVisit(int siteId, int pageId, string pageUrl)
{
    var repository = new PageStatsRepository(contextFactory, logger);

    // Update the page visit count
    await repository.UpdatePageCountAsync(siteId, pageId, pageUrl);

    // Get the total visits for the page
    int visits = await repository.GetPageVisitsAsync(pageUrl);

    Console.WriteLine($"The page {pageUrl} has been visited {visits} times.");
}
```

In this example:
- The page's visit count is updated using **`UpdatePageCountAsync`**.
- The total number of visits for the page is retrieved using **`GetPageVisitsAsync`**.

---

### Conclusion

The **`PageStatsRepository`** class is a crucial part of the **CodeMonkeys CMS**, responsible for tracking and managing page visit statistics. With transaction management and proper logging, it ensures data integrity and provides a clear, simple API for developers to track page visits and retrieve statistical information for site pages.