#### Overview

The **`SiteRepository`** class in **CodeMonkeys CMS** is responsible for managing operations related to the **`Site`** entity. It handles the creation, updating, deletion, and retrieval of site information, along with its associated landing pages, contents, and related entities. This class implements the **`ISiteRepository`** interface and provides robust data access for site management within the application.

---

### Key Responsibilities

1. **Site Management**:
   - Create, update, delete, and retrieve **Site** entities and their associated data.
   
2. **User-Specific Data Retrieval**:
   - Retrieve **Site** entities based on user ID, including associated landing pages, pages, and content.

3. **Efficient Data Handling**:
   - Utilizes **Entity Framework** and **AutoMapper** for efficient database interactions and data mapping.

---

### Constructor

```csharp
public SiteRepository(IDbContextFactory<ApplicationDbContext> contextFactory, IMapper mapper, ILogger<SiteRepository> logger)
    : base(contextFactory, mapper, logger)
{ }
```

- **Parameters**:
   - `contextFactory`: Provides the **DbContext** used for database operations.
   - `mapper`: Used for mapping entities and DTOs (Data Transfer Objects).
   - `logger`: Logs events and errors related to **SiteRepository** operations.

---

### Methods

#### 1. **CreateAsync**

```csharp
public async Task<Site> CreateAsync(Site site, Guid? creatorId = null, CancellationToken cancellation = default)
```

- **Description**: Creates a new **Site** entity and assigns a creator if not already specified.
- **Parameters**:
   - `site`: The **Site** entity to be created.
   - `creatorId` (optional): The ID of the user creating the site.
   - `cancellation` (optional): A cancellation token.
- **Returns**: The created **Site** entity.

---

#### 2. **UpdateSiteAsync**

```csharp
public async Task UpdateSiteAsync(Site site, CancellationToken cancellation = default)
```

- **Description**: Updates an existing **Site** entity in the database.
- **Parameters**:
   - `site`: The **Site** entity to be updated.
   - `cancellation` (optional): A cancellation token.

---

#### 3. **DeleteSiteAsync**

```csharp
public async Task DeleteSiteAsync(Site site, CancellationToken cancellation = default)
```

- **Description**: Deletes a **Site** entity from the database.
- **Parameters**:
   - `site`: The **Site** entity to be deleted.
   - `cancellation` (optional): A cancellation token.

---

#### 4. **GetSiteWithContentsAsync**

```csharp
public async Task<Site?> GetSiteWithContentsAsync(int siteId, CancellationToken cancellation = default)
```

- **Description**: Retrieves a **Site** along with its associated landing page and contents.
- **Parameters**:
   - `siteId`: The ID of the site.
   - `cancellation` (optional): A cancellation token.
- **Returns**: The **Site** entity with its landing page and contents.

---

#### 5. **GetUserSitesAsync**

```csharp
public async Task<IEnumerable<Site>> GetUserSitesAsync(Guid userId, int pageIndex = 0, int pageSize = 10, CancellationToken cancellation = default)
```

- **Description**: Retrieves a paginated list of sites created by a specific user.
- **Parameters**:
   - `userId`: The ID of the user.
   - `pageIndex`: The page index for pagination.
   - `pageSize`: The number of sites per page.
   - `cancellation` (optional): A cancellation token.
- **Returns**: A list of **Site** entities created by the user.

---

#### 6. **GetUserSiteAsync**

```csharp
public async Task<Site?> GetUserSiteAsync(Guid userId, int siteId, CancellationToken cancellation = default)
```

- **Description**: Retrieves a specific **Site** created by a user, with optional inclusion of landing pages and contents.
- **Parameters**:
   - `userId`: The ID of the user.
   - `siteId`: The ID of the site.
   - `cancellation` (optional): A cancellation token.
- **Returns**: The **Site** entity if found.

---

#### 7. **GetSiteAsync**

```csharp
public async Task<Site?> GetSiteAsync(int siteId, bool includeLandingPage = false, bool includePages = false, bool includeSections = false, bool includeContents = false, bool includeCreator = false, CancellationToken cancellation = default)
```

- **Description**: Retrieves a **Site** with optional inclusion of landing pages, pages, sections, contents, and creator.
- **Parameters**:
   - `siteId`: The ID of the site.
   - `includeLandingPage`: Whether to include the landing page.
   - `includePages`: Whether to include the site's pages.
   - `includeSections`: Whether to include sections within the pages.
   - `includeContents`: Whether to include contents in sections and pages.
   - `includeCreator`: Whether to include the creator of the site.
   - `cancellation` (optional): A cancellation token.
- **Returns**: The **Site** entity with optional related entities.

---

### Conclusion

The **`SiteRepository`** class in **CodeMonkeys CMS** provides a comprehensive solution for managing **Site** entities. It supports creating, updating, deleting, and retrieving sites along with their associated pages, sections, and contents. It also includes specialized methods for fetching user-specific sites and optimizes queries for performance by including only necessary related entities when requested.