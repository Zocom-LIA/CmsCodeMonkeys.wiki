#### Overview

The **`WebPageRepository`** class in **CodeMonkeys CMS** is responsible for managing operations related to the **`WebPage`** entity, such as creating, updating, deleting, and retrieving web pages. It also manages content associated with web pages and includes advanced querying capabilities to retrieve related entities such as **Site**, **Author**, **Sections**, and **Contents**. The repository implements **`IWebPageRepository`** and serves as the data access layer for web pages.

---

### Key Responsibilities

1. **Web Page Management**:
   - Create, update, delete, and retrieve **WebPage** entities from the database.
   
2. **Content Management**:
   - Create, update, and retrieve **Content** associated with web pages.
   
3. **Handling Complex Queries**:
   - Supports advanced querying, including the inclusion of related entities such as **Site**, **Author**, **Sections**, and **Contents**.

4. **Efficient Data Handling**:
   - Utilizes projections and optimizations to load only the required data and improve performance.

---

### Constructor

```csharp
public WebPageRepository(IDbContextFactory<ApplicationDbContext> contextFactory, IMapper mapper, ILogger<WebPageRepository> logger)
    : base(contextFactory, mapper, logger)
{ }
```

- **Parameters**:
   - `contextFactory`: Provides the **DbContext** used for database operations.
   - `mapper`: Maps entities and DTOs (Data Transfer Objects) for efficient data handling.
   - `logger`: Logs events and errors related to **WebPageRepository** operations.

---

### Methods

#### 1. **CreateWebPageAsync**

```csharp
public async Task<WebPage> CreateWebPageAsync(WebPage webPage, CancellationToken cancellationToken = default)
```

- **Description**: Creates a new **WebPage** in the database.
- **Parameters**:
   - `webPage`: The **WebPage** entity to be created.
   - `cancellationToken` (optional): A cancellation token.
- **Returns**: The created **WebPage** entity.

---

#### 2. **GetVisitorWebPageAsync**

```csharp
public async Task<WebPage?> GetVisitorWebPageAsync(int webPageId, bool includeSite, bool includeAuthor, bool includeSections, bool includeContents, CancellationToken cancellation = default)
```

- **Description**: Retrieves a **WebPage** for a visitor, including optional related entities.
- **Parameters**:
   - `webPageId`: The ID of the web page.
   - `includeSite`: Whether to include the **Site** entity.
   - `includeAuthor`: Whether to include the **Author** entity.
   - `includeSections`: Whether to include **Sections** and their related **ContentItems**.
   - `includeContents`: Whether to include **Contents**.
   - `cancellation` (optional): A cancellation token.
- **Returns**: The **WebPage** entity with optional related entities.

---

#### 3. **GetWebPageAsync**

```csharp
public async Task<WebPageIncludeDto?> GetWebPageAsync(int webPageId, bool includeSite, bool includeAuthor, bool includeSections, bool includeContents, CancellationToken cancellation = default)
```

- **Description**: Retrieves a **WebPage** along with related entities and maps it to a **WebPageIncludeDto**.
- **Parameters**:
   - `webPageId`: The ID of the web page.
   - `includeSite`: Whether to include the **Site** entity.
   - `includeAuthor`: Whether to include the **Author** entity.
   - `includeSections`: Whether to include **Sections**.
   - `includeContents`: Whether to include **Contents**.
   - `cancellation` (optional): A cancellation token.
- **Returns**: A **WebPageIncludeDto** with optional related entities.

---

#### 4. **GetSiteWebPageAsync**

```csharp
public async Task<WebPage?> GetSiteWebPageAsync(int siteId, int pageId, bool includeContents = false, bool includeAuthor = false, bool includeSite = false, CancellationToken cancellationToken = default)
```

- **Description**: Retrieves a **WebPage** by site and page ID, with optional related entities.
- **Parameters**:
   - `siteId`: The ID of the site.
   - `pageId`: The ID of the page.
   - `includeContents`: Whether to include **Contents**.
   - `includeAuthor`: Whether to include the **Author**.
   - `includeSite`: Whether to include the **Site**.
   - `cancellationToken` (optional): A cancellation token.
- **Returns**: The **WebPage** entity with optional related entities.

---

#### 5. **UpdateWebPageAsync**

```csharp
public async Task UpdateWebPageAsync(WebPage webPage, CancellationToken cancellationToken = default)
```

- **Description**: Updates an existing **WebPage** in the database.
- **Parameters**:
   - `webPage`: The **WebPage** entity to be updated.
   - `cancellationToken` (optional): A cancellation token.

---

#### 6. **DeleteWebPageAsync**

```csharp
public async Task DeleteWebPageAsync(WebPage page, CancellationToken cancellationToken = default)
```

- **Description**: Deletes a **WebPage** from the database.
- **Parameters**:
   - `page`: The **WebPage** entity to be deleted.
   - `cancellationToken` (optional): A cancellation token.

---

#### 7. **CreateWebPageContentsAsync**

```csharp
public async Task<IEnumerable<Content>> CreateWebPageContentsAsync(WebPage webPage, Content content, CancellationToken cancellationToken = default)
```

- **Description**: Adds a new content to the specified **WebPage**.
- **Parameters**:
   - `webPage`: The **WebPage** entity to which the content belongs.
   - `content`: The **Content** entity to be added.
   - `cancellationToken` (optional): A cancellation token.
- **Returns**: A list of **Content** entities for the web page.

---

#### 8. **GetWebPageContentsAsync**

```csharp
public async Task<IEnumerable<ContentDto>> GetWebPageContentsAsync(int pageId, bool sortContent = false, CancellationToken cancellationToken = default)
```

- **Description**: Retrieves the contents of a specific web page.
- **Parameters**:
   - `pageId`: The ID of the web page.
   - `sortContent`: Whether to sort the contents.
   - `cancellationToken` (optional): A cancellation token.
- **Returns**: A list of **ContentDto** objects.

---

#### 9. **UpdateWebPageContentsAsync**

```csharp
public async Task<IEnumerable<Content>> UpdateWebPageContentsAsync(WebPage webPage, IEnumerable<Content> contents, CancellationToken cancellationToken = default)
```

- **Description**: Updates the contents of a specific **WebPage**.
- **Parameters**:
   - `webPage`: The **WebPage** entity whose contents are being updated.
   - `contents`: A collection of **Content** entities to update.
   - `cancellationToken` (optional): A cancellation token.
- **Returns**: The updated contents.

---

### Conclusion

The **`WebPageRepository`** class in **CodeMonkeys CMS** provides an efficient and comprehensive approach to managing **WebPage** entities and their related content. It is optimized for performance with the use of projections, conditional includes, and asynchronous operations, ensuring that only necessary data is retrieved and modified during operations.