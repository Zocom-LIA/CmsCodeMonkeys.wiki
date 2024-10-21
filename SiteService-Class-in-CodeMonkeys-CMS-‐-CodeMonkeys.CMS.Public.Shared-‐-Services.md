#### Overview

The **`SiteService`** class is responsible for managing **Site** entities within the **CodeMonkeys CMS**. It provides a range of methods for creating, updating, deleting, and retrieving sites from the repository. This service follows the Repository Pattern and interacts with the **`ISiteRepository`** interface to perform database operations on **Site** entities. Additionally, it includes specific methods to retrieve user-associated sites and to load site data with optional details such as pages, sections, and content.

---

### Key Features and Responsibilities

1. **Create a Site**:
   - The service allows the creation of a new **Site** entity through the `CreateSiteAsync` method, which saves the new site to the repository.

2. **Update a Site**:
   - The `UpdateSiteAsync` method updates the existing details of a **Site** entity in the repository.

3. **Delete a Site**:
   - The service provides functionality to delete a **Site** entity from the repository using the `DeleteSiteAsync` method.

4. **Get Sites for a User**:
   - The `GetUserSitesAsync` method retrieves a paginated list of sites that are associated with a specific user, based on their **UserId**.

5. **Retrieve a Specific Site**:
   - Methods like `GetUserSiteAsync` and `GetSiteAsync` retrieve detailed information about a site, with optional inclusion of related data like pages, sections, and contents.

---

### Key Methods

#### 1. **CreateSiteAsync**:
```csharp
public async Task<Site> CreateSiteAsync(Site site, CancellationToken cancellation = default)
{
    return await Repository.CreateAsync(site);
}
```
- **Description**: This method creates a new **Site** entity and saves it in the repository.
- **Parameters**:
   - `site`: The **Site** object to be created.
   - `cancellation`: Optional cancellation token.
- **Returns**: The created **Site** entity.

---

#### 2. **UpdateSiteAsync**:
```csharp
public async Task UpdateSiteAsync(Site site, CancellationToken cancellation = default)
{
    await Repository.UpdateSiteAsync(site);
}
```
- **Description**: Updates an existing **Site** entity in the repository.
- **Parameters**:
   - `site`: The **Site** object containing updated information.
   - `cancellation`: Optional cancellation token.

---

#### 3. **DeleteSiteAsync**:
```csharp
public async Task DeleteSiteAsync(Site site, CancellationToken cancellation = default)
{
    await Repository.DeleteSiteAsync(site);
}
```
- **Description**: Deletes a **Site** entity from the repository.
- **Parameters**:
   - `site`: The **Site** object to be deleted.
   - `cancellation`: Optional cancellation token.

---

#### 4. **GetUserSitesAsync**:
```csharp
public async Task<IEnumerable<Site>> GetUserSitesAsync(Guid userId, int pageIndex = 0, int pageSize = 10, CancellationToken cancellation = default)
{
    return await Repository.GetUserSitesAsync(userId, pageIndex, pageSize);
}
```
- **Description**: Retrieves a list of **Site** entities that belong to a specific user. Supports pagination using `pageIndex` and `pageSize`.
- **Parameters**:
   - `userId`: The ID of the user whose sites are to be retrieved.
   - `pageIndex`: The index of the current page (default is 0).
   - `pageSize`: The size of each page (default is 10).
   - `cancellation`: Optional cancellation token.
- **Returns**: A list of **Site** entities associated with the user.

---

#### 5. **GetUserSiteAsync**:
```csharp
public async Task<Site?> GetUserSiteAsync(Guid userId, int siteId, CancellationToken cancellation = default)
{
    return await Repository.GetUserSiteAsync(userId, siteId);
}
```
- **Description**: Retrieves a specific **Site** for a given user, identified by **siteId**.
- **Parameters**:
   - `userId`: The ID of the user who owns the site.
   - `siteId`: The ID of the site to be retrieved.
   - `cancellation`: Optional cancellation token.
- **Returns**: The **Site** entity if found, otherwise `null`.

---

#### 6. **GetSiteAsync**:
```csharp
public async Task<Site?> GetSiteAsync(int siteId, bool includeLandingPage = false, bool includePages = false, bool includeSections = false, bool includeContents = false, bool includeAuthor = false, CancellationToken cancellation = default)
{
    return await Repository.GetSiteAsync(siteId, includeLandingPage, includePages, includeSections, includeContents, includeAuthor, cancellation);
}
```
- **Description**: Retrieves a site by **siteId**, with options to include related data like the landing page, pages, sections, contents, and author information.
- **Parameters**:
   - `siteId`: The ID of the site to be retrieved.
   - `includeLandingPage`: Whether to include the landing page.
   - `includePages`: Whether to include pages.
   - `includeSections`: Whether to include sections.
   - `includeContents`: Whether to include content.
   - `includeAuthor`: Whether to include author information.
   - `cancellation`: Optional cancellation token.
- **Returns**: The **Site** entity with the requested additional data if found, otherwise `null`.

---

### Repository Interaction

The **SiteService** relies on the **`ISiteRepository`** interface to perform database operations. By adhering to the repository pattern, the service ensures that the business logic is separated from the data access layer, promoting cleaner code and easier testing.

### Usage Example

Below is an example of how the **SiteService** can be used in an application to manage sites:

```csharp
public class SiteController
{
    private readonly ISiteService _siteService;

    public SiteController(ISiteService siteService)
    {
        _siteService = siteService;
    }

    public async Task<IActionResult> CreateSite(Site site)
    {
        var createdSite = await _siteService.CreateSiteAsync(site);
        return Ok(createdSite);
    }

    public async Task<IActionResult> GetUserSites(Guid userId)
    {
        var sites = await _siteService.GetUserSitesAsync(userId);
        return Ok(sites);
    }
}
```

### Conclusion

The **SiteService** class is a key component of the **CodeMonkeys CMS**, responsible for handling operations related to **Site** entities. It provides essential functionality to create, update, delete, and retrieve sites, supporting flexible queries with optional related data. By leveraging the **`ISiteRepository`**, the service ensures a clean separation between business logic and data access, making the system more maintainable and testable.