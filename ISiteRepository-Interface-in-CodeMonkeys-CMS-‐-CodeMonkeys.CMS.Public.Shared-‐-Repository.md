#### Overview

The **`ISiteRepository`** interface in **CodeMonkeys CMS** defines the contract for the repository responsible for managing site entities within the CMS. This repository allows for creating, updating, retrieving, and deleting sites, as well as managing site-related content.

---

### Key Responsibilities

1. **Site Creation and Management**:
   - Provides methods to create, update, and delete site entities.
   - Supports retrieval of sites based on various criteria such as user ID or site ID.

2. **Site Content Handling**:
   - Allows retrieval of sites along with related content, such as pages, sections, and content items.

3. **User-Specific Sites**:
   - Provides methods to retrieve sites owned or created by specific users, supporting pagination.

---

### Methods

#### 1. **CreateAsync**

```csharp
Task<Site> CreateAsync(Site site, Guid? creatorId = null, CancellationToken cancellation = default);
```

- **Description**: Creates a new site in the system, optionally specifying the creator of the site.
- **Parameters**:
   - `site`: The **`Site`** entity to be created.
   - `creatorId`: Optional **`Guid`** specifying the creator of the site.
   - `cancellation`: A **`CancellationToken`** that can be used to cancel the operation.
- **Returns**: A **`Task<Site>`** representing the created site.

#### 2. **UpdateSiteAsync**

```csharp
Task UpdateSiteAsync(Site site, CancellationToken cancellation = default);
```

- **Description**: Updates an existing site with new or modified data.
- **Parameters**:
   - `site`: The **`Site`** entity to be updated.
   - `cancellation`: A **`CancellationToken`** to cancel the operation.

#### 3. **GetUserSiteAsync**

```csharp
Task<Site?> GetUserSiteAsync(Guid userId, int siteId, CancellationToken cancellation = default);
```

- **Description**: Retrieves a specific site that belongs to a user.
- **Parameters**:
   - `userId`: The **`Guid`** of the user who owns the site.
   - `siteId`: The ID of the site to retrieve.
   - `cancellation`: A **`CancellationToken`** to cancel the operation.
- **Returns**: A **`Task<Site?>`** representing the retrieved site or `null` if not found.

#### 4. **GetSiteWithContentsAsync**

```csharp
Task<Site?> GetSiteWithContentsAsync(int siteId, CancellationToken cancellation = default);
```

- **Description**: Retrieves a site along with its related contents, such as pages and sections.
- **Parameters**:
   - `siteId`: The ID of the site to retrieve.
   - `cancellation`: A **`CancellationToken`** to cancel the operation.
- **Returns**: A **`Task<Site?>`** representing the site with its contents or `null` if not found.

#### 5. **GetUserSitesAsync**

```csharp
Task<IEnumerable<Site>> GetUserSitesAsync(Guid userId, int pageIndex = 0, int pageSize = 10, CancellationToken cancellation = default);
```

- **Description**: Retrieves a paginated list of sites created or owned by a specific user.
- **Parameters**:
   - `userId`: The **`Guid`** of the user who owns the sites.
   - `pageIndex`: The index of the current page for pagination (default is 0).
   - `pageSize`: The number of sites to retrieve per page (default is 10).
   - `cancellation`: A **`CancellationToken`** to cancel the operation.
- **Returns**: A **`Task<IEnumerable<Site>>`** representing the list of sites for the user.

#### 6. **DeleteSiteAsync**

```csharp
Task DeleteSiteAsync(Site site, CancellationToken cancellation = default);
```

- **Description**: Deletes a site from the system.
- **Parameters**:
   - `site`: The **`Site`** entity to be deleted.
   - `cancellation`: A **`CancellationToken`** to cancel the operation.

#### 7. **GetSiteAsync**

```csharp
Task<Site?> GetSiteAsync(int siteId, bool includeLandingPage = false, bool includePages = false, bool includeSections = false, bool includeContents = false, bool includeAuthor = false, CancellationToken cancellation = default);
```

- **Description**: Retrieves a site with optional inclusion of related data, such as landing pages, sections, contents, and author information.
- **Parameters**:
   - `siteId`: The ID of the site to retrieve.
   - `includeLandingPage`: Whether to include the site's landing page.
   - `includePages`: Whether to include the site's pages.
   - `includeSections`: Whether to include sections within the pages.
   - `includeContents`: Whether to include content items.
   - `includeAuthor`: Whether to include the site's author information.
   - `cancellation`: A **`CancellationToken`** to cancel the operation.
- **Returns**: A **`Task<Site?>`** representing the retrieved site with its related data, or `null` if not found.

---

### Conclusion

The **`ISiteRepository`** interface defines the operations required for managing sites in the **CodeMonkeys CMS**. It provides the flexibility to create, update, retrieve, and delete site entities, along with handling related content like pages, sections, and author information. By supporting asynchronous operations and cancellation tokens, this interface ensures efficient and scalable management of sites in the CMS.