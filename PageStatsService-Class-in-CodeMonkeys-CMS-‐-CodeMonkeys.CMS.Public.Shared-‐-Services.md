#### Overview

The **`PageStatsService`** class in **CodeMonkeys CMS** is responsible for managing page statistics, such as the number of visits to specific pages and gathering site-level page stats. It serves as an intermediary between the **`IPageStatsRepository`** (which handles data access) and the application logic that requires access to page statistics.

---

### Key Responsibilities

1. **Retrieve Page Statistics**:
   - The service provides a method for retrieving page statistics for a specific site through the `GetPageStatsAsync` method.

2. **Retrieve Page Visits**:
   - It offers the capability to retrieve the total number of visits for a specific page URL using the `GetPageVisitsAsync` method.

3. **Logging and Exception Handling**:
   - The service uses **`ILogger`** for logging purposes to track application behavior and diagnose potential issues.

---

### Key Features

- **`GetPageStatsAsync`**:
   - Fetches the statistics for all pages associated with a particular site, identified by the **siteId**.
  
- **`GetPageVisitsAsync`**:
   - Retrieves the number of visits for a specific page by its URL.

---

### Constructor

```csharp
public PageStatsService(IPageStatsRepository repository, ILogger<PageStatsService> logger)
{
    _repository = repository ?? throw new ArgumentNullException(nameof(repository));
    _logger = logger ?? throw new ArgumentNullException(nameof(logger));
}
```

- **Parameters**:
  - `repository`: An instance of **`IPageStatsRepository`** used to access the database for page statistics.
  - `logger`: An instance of **`ILogger<PageStatsService>`** used to log actions, errors, and information.

The constructor ensures both the repository and logger are provided and throws an **`ArgumentNullException`** if either is `null`.

---

### Methods

#### 1. **GetPageStatsAsync**

```csharp
public async Task<IEnumerable<PageStats>> GetPageStatsAsync(int siteId)
{
    return await _repository.GetPageStatsAsync(siteId);
}
```

- **Description**: Retrieves statistics for all pages associated with a specific site.
- **Parameters**:
   - `siteId`: The ID of the site whose page statistics are being requested.
- **Returns**: An asynchronous task that yields an enumerable list of **PageStats** objects containing page statistics.

---

#### 2. **GetPageVisitsAsync**

```csharp
public async Task<int> GetPageVisitsAsync(string pageUrl)
{
    return await _repository.GetPageVisitsAsync(pageUrl);
}
```

- **Description**: Retrieves the total number of visits for a specific page identified by its **pageUrl**.
- **Parameters**:
   - `pageUrl`: The URL of the page whose visit count is being requested.
- **Returns**: An asynchronous task that yields an integer representing the number of visits.

---

### Repository Interaction

The **`PageStatsService`** interacts with the database via the **`IPageStatsRepository`** interface. This design adheres to the **Repository Pattern**, which decouples data access logic from business logic, making the service easy to maintain and test.

- **`IPageStatsRepository`** contains methods for accessing and managing page statistics, such as:
  - **`GetPageStatsAsync(int siteId)`**
  - **`GetPageVisitsAsync(string pageUrl)`**

---

### Example Usage

Here’s an example of how the **`PageStatsService`** might be used in a controller to fetch and display page statistics:

```csharp
public class PageStatsController : ControllerBase
{
    private readonly IPageStatsService _pageStatsService;

    public PageStatsController(IPageStatsService pageStatsService)
    {
        _pageStatsService = pageStatsService;
    }

    [HttpGet("api/stats/{siteId}")]
    public async Task<IActionResult> GetPageStats(int siteId)
    {
        var stats = await _pageStatsService.GetPageStatsAsync(siteId);
        return Ok(stats);
    }

    [HttpGet("api/stats/visits")]
    public async Task<IActionResult> GetPageVisits([FromQuery] string pageUrl)
    {
        var visits = await _pageStatsService.GetPageVisitsAsync(pageUrl);
        return Ok(visits);
    }
}
```

---

### Logging

The **`ILogger<PageStatsService>`** instance is used for logging important information or errors. For instance, logging can be performed when there is an error accessing page statistics or when certain milestones in the service's workflow are reached.

Example of a logged action:

```csharp
_logger.LogInformation("Fetching page statistics for site ID: {SiteId}", siteId);
```

This ensures better monitoring of application behavior and aids in diagnosing issues.

---

### Conclusion

The **`PageStatsService`** class in **CodeMonkeys CMS** is responsible for providing access to page statistics and visit counts. It interacts with the **`IPageStatsRepository`** to fetch relevant data and uses logging to record important events. By following the **Repository Pattern**, it ensures a clean separation between business logic and data access, facilitating maintainability and testability of the application.