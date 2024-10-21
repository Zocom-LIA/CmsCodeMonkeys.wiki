#### Overview

The **`ContentRepository`** class in **CodeMonkeys CMS** is responsible for managing **`Content`** entities, which represent the individual content blocks that appear on web pages. This repository provides functionality for creating, updating, deleting, and retrieving content. Additionally, it supports updating the ordinal numbers of content blocks to maintain their display order on a page.

---

### Key Responsibilities

1. **Content Management**:
   - Provides methods to create, delete, and update **`Content`** entities for web pages.
   - Retrieves collections of content associated with specific pages.

2. **Repository Pattern**:
   - Implements the repository pattern to abstract and encapsulate data access logic related to content.
   - Handles persistence and ensures proper transaction management for content updates.

---

### Constructor

The **`ContentRepository`** class is constructed using dependency injection and inherits from **`RepositoryBase`**:

```csharp
public ContentRepository(IDbContextFactory<ApplicationDbContext> contextFactory, IMapper mapper, ILogger<ContentRepository> logger) 
    : base(contextFactory, mapper, logger) { }
```

- **Parameters**:
   - `contextFactory`: Factory to create database context instances.
   - `mapper`: The **AutoMapper** object used for entity mapping.
   - `logger`: The logger used for logging information and errors.

---

### Methods

#### 1. **CreateContentAsync(Content content)**

```csharp
public async Task<Content> CreateContentAsync(Content content)
```

- **Description**: Creates a new **`Content`** entry in the database.
- **Parameters**:
   - `content`: The **`Content`** object to be created.
- **Returns**: The created **`Content`** object.
- **Exceptions**: Throws **`ArgumentNullException`** if the content is null, and **`InvalidOperationException`** if an error occurs during the creation process.

---

#### 2. **DeleteContentAsync(int contentId)**

```csharp
public async Task<Content?> DeleteContentAsync(int contentId)
```

- **Description**: Deletes a specific **`Content`** entry from the database based on its ID.
- **Parameters**:
   - `contentId`: The ID of the content to delete.
- **Returns**: The deleted **`Content`** object, or null if not found.
- **Exceptions**: Throws **`ArgumentOutOfRangeException`** if the content ID is less than or equal to zero, and **`InvalidOperationException`** if the content is not found or an error occurs.

---

#### 3. **GetWebPageContentsAsync(int pageId, int pageIndex = 0, int pageSize = 10)**

```csharp
public async Task<IEnumerable<Content>> GetWebPageContentsAsync(int pageId, int pageIndex = 0, int pageSize = 10)
```

- **Description**: Retrieves all content items associated with a specific web page.
- **Parameters**:
   - `pageId`: The ID of the web page.
   - `pageIndex`: The index of the first page of results (default is 0).
   - `pageSize`: The number of items to retrieve per page (default is 10).
- **Returns**: A collection of **`Content`** objects.
- **Exceptions**: Throws **`ArgumentOutOfRangeException`** if the page index or page size is invalid, and **`InvalidOperationException`** if an error occurs during retrieval.

---

#### 4. **UpdateContentsAsync(WebPage webPage, IEnumerable<Content> contents)**

```csharp
public async Task<IEnumerable<Content>> UpdateContentsAsync(WebPage webPage, IEnumerable<Content> contents)
```

- **Description**: Updates the list of content items for a specific web page.
- **Parameters**:
   - `webPage`: The web page to which the content belongs.
   - `contents`: The collection of content items to update.
- **Returns**: The updated collection of **`Content`** objects.
- **Exceptions**: Throws **`InvalidOperationException`** if an error occurs during the update.

---

#### 5. **UpdateOrdinalNumbersAsync(ICollection<Content> contents, bool persist)**

```csharp
public async Task<IEnumerable<Content>> UpdateOrdinalNumbersAsync(ICollection<Content> contents, bool persist)
```

- **Description**: Updates the ordinal numbers (order) of the content items. If the `persist` flag is set to true, the changes will be saved to the database.
- **Parameters**:
   - `contents`: The collection of content items to update.
   - `persist`: If true, persists changes to the database.
- **Returns**: The updated collection of **`Content`** objects.
- **Exceptions**: Throws **`InvalidOperationException`** if an error occurs during the update.

---

### Conclusion

The **`ContentRepository`** class is a key part of the **CodeMonkeys CMS** architecture, handling the management of individual content blocks (represented by **`Content`** entities). This repository supports core CRUD operations and ensures content items are retrieved and persisted correctly, with proper logging and transaction management for data consistency.