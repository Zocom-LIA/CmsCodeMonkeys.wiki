#### Overview

The **`ISiteService`** interface defines the contract for managing site-related operations within the **CodeMonkeys CMS**. This service is responsible for creating, updating, retrieving, and deleting site entities. It also provides functionality for retrieving sites based on user-specific criteria, such as sites owned by a specific user or fetching detailed site information with optional inclusion of related entities like landing pages, sections, and contents.

---

### Key Responsibilities

1. **Creating and Managing Sites**:
   - Handles the creation, updating, and deletion of sites.

2. **Retrieving User-Specific Sites**:
   - Provides functionality to retrieve sites associated with a specific user.

3. **Retrieving Detailed Site Information**:
   - Retrieves site data with optional inclusion of related entities such as landing pages, sections, contents, and authors.

---

### Methods

#### 1. **CreateSiteAsync**

```csharp
Task<Site> CreateSiteAsync(Site site, CancellationToken cancellation = default);
```

- **Description**: Creates a new site in the system.
- **Parameters**:
   - `site`: The **Site** entity to be created.
   - `cancellation`: An optional **CancellationToken** to cancel the operation if needed.
- **Returns**: A task that returns the created **Site** entity.

#### 2. **UpdateSiteAsync**

```csharp
Task UpdateSiteAsync(Site site, CancellationToken cancellation = default);
```

- **Description**: Updates the details of an existing site.
- **Parameters**:
   - `site`: The **Site** entity with updated information.
   - `cancellation`: An optional **CancellationToken** to cancel the operation if needed.
- **Returns**: A task representing the asynchronous update operation.

#### 3. **DeleteSiteAsync**

```csharp
Task DeleteSiteAsync(Site site, CancellationToken cancellation = default);
```

- **Description**: Deletes the specified site from the system.
- **Parameters**:
   - `site`: The **Site** entity to be deleted.
   - `cancellation`: An optional **CancellationToken** to cancel the operation if needed.
- **Returns**: A task representing the asynchronous delete operation.

#### 4. **GetUserSitesAsync**

```csharp
Task<IEnumerable<Site>> GetUserSitesAsync(Guid userId, int pageIndex = 0, int pageSize = 10, CancellationToken cancellation = default);
```

- **Description**: Retrieves a paginated list of sites owned by a specific user.
- **Parameters**:
   - `userId`: The **GUID** of the user whose sites are to be retrieved.
   - `pageIndex`: The index of the page to retrieve (default is 0).
   - `pageSize`: The number of sites to retrieve per page (default is 10).
   - `cancellation`: An optional **CancellationToken** to cancel the operation if needed.
- **Returns**: A task that returns a collection of **Site** entities.

#### 5. **GetUserSiteAsync**

```csharp
Task<Site?> GetUserSiteAsync(Guid userId, int siteId, CancellationToken cancellation = default);
```

- **Description**: Retrieves a specific site owned by a user.
- **Parameters**:
   - `userId`: The **GUID** of the user whose site is to be retrieved.
   - `siteId`: The ID of the site to retrieve.
   - `cancellation`: An optional **CancellationToken** to cancel the operation if needed.
- **Returns**: A task that returns the **Site** entity or `null` if not found.

#### 6. **GetSiteAsync**

```csharp
Task<Site?> GetSiteAsync(int siteId, bool includeLandingPage = false, bool includePages = false, bool includeSections = false, bool includeContents = false, bool includeAuthor = false, CancellationToken cancellation = default);
```

- **Description**: Retrieves a specific site with optional inclusion of related entities such as landing pages, sections, contents, and authors.
- **Parameters**:
   - `siteId`: The ID of the site to retrieve.
   - `includeLandingPage`: A boolean flag indicating whether to include the landing page details.
   - `includePages`: A boolean flag indicating whether to include pages associated with the site.
   - `includeSections`: A boolean flag indicating whether to include sections associated with the site.
   - `includeContents`: A boolean flag indicating whether to include contents associated with the site.
   - `includeAuthor`: A boolean flag indicating whether to include the author information.
   - `cancellation`: An optional **CancellationToken** to cancel the operation if needed.
- **Returns**: A task that returns the **Site** entity or `null` if not found.

---

### Conclusion

The **`ISiteService`** interface provides the essential methods for managing sites within **CodeMonkeys CMS**. It enables the creation, updating, deletion, and retrieval of site-related data, with features such as user-specific site retrieval and detailed site data fetching. This service plays a critical role in managing the site's lifecycle and ensuring the data integrity of related entities like landing pages, sections, and content.