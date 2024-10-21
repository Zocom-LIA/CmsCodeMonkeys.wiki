#### Overview

The **`ContentItemRepository`** class in **CodeMonkeys CMS** is responsible for managing **`ContentItem`** entities, which represent individual content items within sections of a web page. This repository provides CRUD operations and manages the relationships between **`ContentItem`** objects and their associated sections and web pages.

---

### Key Responsibilities

1. **Content Item Management**:
   - Handles adding, updating, deleting, and retrieving **`ContentItem`** entities.
   - Manages content item relationships with sections on a web page.
   - Supports content sorting and ordering within sections.

2. **Repository Pattern**:
   - Follows the repository pattern to abstract and encapsulate the data access logic related to content items.
   - Ensures efficient transaction handling and data consistency.

---

### Constructor

The **`ContentItemRepository`** class is constructed using dependency injection and inherits from **`RepositoryBase`**:

```csharp
public ContentItemRepository(IDbContextFactory<ApplicationDbContext> contextFactory, IMapper mapper, ILogger<ContentItemRepository> logger) 
    : base(contextFactory, mapper, logger) 
{ }
```

- **Parameters**:
   - `contextFactory`: Factory to create database context instances.
   - `mapper`: The **AutoMapper** object used for entity mapping.
   - `logger`: Logger used for logging information and errors.

---

### Methods

#### 1. **AddContentItemAsync(ContentItem contentItem)**

```csharp
public async Task AddContentItemAsync(ContentItem contentItem, CancellationToken cancellation = default)
```

- **Description**: Adds a new **`ContentItem`** to the database.
- **Parameters**:
   - `contentItem`: The **`ContentItem`** object to be created.
   - `cancellation`: The cancellation token for task cancellation.
- **Exceptions**: Throws an exception if an error occurs during the content item creation.

---

#### 2. **UpdateContentItemAsync(ContentItem contentItem)**

```csharp
public async Task UpdateContentItemAsync(ContentItem contentItem, CancellationToken cancellation = default)
```

- **Description**: Updates an existing **`ContentItem`** in the database.
- **Parameters**:
   - `contentItem`: The **`ContentItem`** object to be updated.
   - `cancellation`: The cancellation token for task cancellation.
- **Exceptions**: Throws an exception if an error occurs during the content item update.

---

#### 3. **DeleteContentItemAsync(ContentItem contentItem)**

```csharp
public async Task DeleteContentItemAsync(ContentItem contentItem, CancellationToken cancellation = default)
```

- **Description**: Deletes a specific **`ContentItem`** from the database.
- **Parameters**:
   - `contentItem`: The **`ContentItem`** object to be deleted.
   - `cancellation`: The cancellation token for task cancellation.
- **Exceptions**: Throws an exception if an error occurs during the content item deletion.

---

#### 4. **GetSectionContentItemsAsync(int webPageId)**

```csharp
public async Task<Dictionary<int, Section>> GetSectionContentItemsAsync(int webPageId, CancellationToken cancellation = default)
```

- **Description**: Retrieves the sections and their corresponding content items for a given web page.
- **Parameters**:
   - `webPageId`: The ID of the web page.
   - `cancellation`: The cancellation token for task cancellation.
- **Returns**: A dictionary where the key is the section ID, and the value is the section object containing its content items.

---

#### 5. **GetContentItemAsync(int contentId)**

```csharp
public async Task<ContentItem?> GetContentItemAsync(int contentId, CancellationToken cancellation = default)
```

- **Description**: Retrieves a specific **`ContentItem`** by its ID.
- **Parameters**:
   - `contentId`: The ID of the content item to retrieve.
   - `cancellation`: The cancellation token for task cancellation.
- **Returns**: The retrieved **`ContentItem`**, or null if not found.
- **Exceptions**: Throws an exception if an error occurs during retrieval.

---

#### 6. **GetContentItemsAsync(IEnumerable<int> contentIds)**

```csharp
public async Task<IEnumerable<ContentItem>> GetContentItemsAsync(IEnumerable<int> contentIds, CancellationToken cancellation = default)
```

- **Description**: Retrieves a list of **`ContentItem`** objects based on their IDs.
- **Parameters**:
   - `contentIds`: The collection of content IDs to retrieve.
   - `cancellation`: The cancellation token for task cancellation.
- **Returns**: A list of **`ContentItem`** objects.

---

#### 7. **GetContentItemsAsync(IEnumerable<Section> sections)**

```csharp
public async Task<IEnumerable<ContentItem>> GetContentItemsAsync(IEnumerable<Section> sections, CancellationToken cancellation = default)
```

- **Description**: Retrieves all **`ContentItem`** objects associated with the provided sections.
- **Parameters**:
   - `sections`: The collection of sections.
   - `cancellation`: The cancellation token for task cancellation.
- **Returns**: A list of **`ContentItem`** objects.

---

#### 8. **UpdateSortOrderAsync(int contentId, int sortOrder)**

```csharp
public async Task UpdateSortOrderAsync(int contentId, int sortOrder, CancellationToken cancellation = default)
```

- **Description**: Updates the sort order of a specific **`ContentItem`**.
- **Parameters**:
   - `contentId`: The ID of the content item to update.
   - `sortOrder`: The new sort order value.
   - `cancellation`: The cancellation token for task cancellation.
- **Exceptions**: Throws an exception if an error occurs during the update.

---

### Conclusion

The **`ContentItemRepository`** class in **CodeMonkeys CMS** manages the CRUD operations for **`ContentItem`** entities within sections of web pages. By handling the creation, updating, deletion, and retrieval of content items, this repository serves as a key component in organizing and displaying content on dynamic web pages.