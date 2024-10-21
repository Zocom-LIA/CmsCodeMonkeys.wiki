#### Overview

The **`IContentItemRepository`** interface in **CodeMonkeys CMS** defines the methods needed to manage **`ContentItem`** entities. These items represent discrete content blocks within sections on a web page. The repository encapsulates all data access logic related to these content items, supporting operations such as adding, deleting, retrieving, and updating content items.

---

### Key Responsibilities

1. **Content Item Management**:
   - Provides methods for managing content items that are parts of sections in a web page.
   - Handles CRUD (Create, Read, Update, Delete) operations and maintains the order of content items.

2. **Repository Pattern**:
   - Implements a repository pattern for abstracting and organizing data access related to content items in sections.

---

### `IContentItemRepository` Interface

The **`IContentItemRepository`** interface defines methods for managing content items. Below is a breakdown of its functionality.

#### Methods

1. **AddContentItemAsync(ContentItem contentItem, CancellationToken cancellation = default)**

```csharp
Task AddContentItemAsync(ContentItem contentItem, CancellationToken cancellation = default);
```

- **Description**: Adds a new **`ContentItem`** to the database.
- **Parameters**:
   - `contentItem`: The **`ContentItem`** object to add.
   - `cancellation`: An optional cancellation token.
- **Returns**: A **`Task`** representing the asynchronous operation.

---

2. **DeleteContentItemAsync(ContentItem contentItem, CancellationToken cancellation = default)**

```csharp
Task DeleteContentItemAsync(ContentItem contentItem, CancellationToken cancellation = default);
```

- **Description**: Deletes a specific **`ContentItem`** from the database.
- **Parameters**:
   - `contentItem`: The **`ContentItem`** object to delete.
   - `cancellation`: An optional cancellation token.
- **Returns**: A **`Task`** representing the asynchronous operation.

---

3. **GetContentItemAsync(int contentId, CancellationToken cancellation = default)**

```csharp
Task<ContentItem?> GetContentItemAsync(int contentId, CancellationToken cancellation = default);
```

- **Description**: Retrieves a specific **`ContentItem`** by its ID.
- **Parameters**:
   - `contentId`: The ID of the **`ContentItem`** to retrieve.
   - `cancellation`: An optional cancellation token.
- **Returns**: A **`Task<ContentItem?>`** representing the retrieved content item or `null` if not found.

---

4. **GetContentItemByIdAsync(int contentId, CancellationToken cancellation = default)**

```csharp
Task<ContentItem?> GetContentItemByIdAsync(int contentId, CancellationToken cancellation = default);
```

- **Description**: Retrieves a specific **`ContentItem`** by its ID (alternative to `GetContentItemAsync`).
- **Parameters**:
   - `contentId`: The ID of the **`ContentItem`** to retrieve.
   - `cancellation`: An optional cancellation token.
- **Returns**: A **`Task<ContentItem?>`** representing the retrieved content item or `null` if not found.

---

5. **GetContentItemsAsync(IEnumerable<ContentItem> contentItems, CancellationToken cancellation = default)**

```csharp
Task<IEnumerable<ContentItem>> GetContentItemsAsync(IEnumerable<ContentItem> contentItems, CancellationToken cancellation = default);
```

- **Description**: Retrieves a collection of **`ContentItem`** objects.
- **Parameters**:
   - `contentItems`: A collection of **`ContentItem`** objects to retrieve.
   - `cancellation`: An optional cancellation token.
- **Returns**: A **`Task<IEnumerable<ContentItem>>`** representing the list of retrieved content items.

---

6. **GetContentItemsAsync(IEnumerable<int> contentIds, CancellationToken cancellation = default)**

```csharp
Task<IEnumerable<ContentItem>> GetContentItemsAsync(IEnumerable<int> contentIds, CancellationToken cancellation = default);
```

- **Description**: Retrieves a collection of **`ContentItem`** objects by their IDs.
- **Parameters**:
   - `contentIds`: A collection of content IDs to retrieve.
   - `cancellation`: An optional cancellation token.
- **Returns**: A **`Task<IEnumerable<ContentItem>>`** representing the list of retrieved content items.

---

7. **GetContentItemsAsync(IEnumerable<Section> sections, CancellationToken cancellation = default)**

```csharp
Task<IEnumerable<ContentItem>> GetContentItemsAsync(IEnumerable<Section> sections, CancellationToken cancellation = default);
```

- **Description**: Retrieves a collection of **`ContentItem`** objects from specific sections.
- **Parameters**:
   - `sections`: A collection of **`Section`** objects.
   - `cancellation`: An optional cancellation token.
- **Returns**: A **`Task<IEnumerable<ContentItem>>`** representing the list of retrieved content items.

---

8. **GetContentItemsAsync(int sectionId, CancellationToken cancellation = default)**

```csharp
Task<IEnumerable<ContentItem>> GetContentItemsAsync(int sectionId, CancellationToken cancellation = default);
```

- **Description**: Retrieves content items associated with a specific section.
- **Parameters**:
   - `sectionId`: The ID of the section to retrieve content items from.
   - `cancellation`: An optional cancellation token.
- **Returns**: A **`Task<IEnumerable<ContentItem>>`** representing the list of content items for the specified section.

---

9. **GetSectionContentItemsAsync(int webPageId, CancellationToken cancellation = default)**

```csharp
Task<Dictionary<int, Section>> GetSectionContentItemsAsync(int webPageId, CancellationToken cancellation = default);
```

- **Description**: Retrieves content items and their associated sections for a specific web page.
- **Parameters**:
   - `webPageId`: The ID of the web page.
   - `cancellation`: An optional cancellation token.
- **Returns**: A **`Task<Dictionary<int, Section>>`** representing a dictionary of section IDs and their associated content items.

---

10. **UpdateContentItemAsync(ContentItem contentItem, CancellationToken cancellation = default)**

```csharp
Task UpdateContentItemAsync(ContentItem contentItem, CancellationToken cancellation = default);
```

- **Description**: Updates a specific **`ContentItem`**.
- **Parameters**:
   - `contentItem`: The **`ContentItem`** object to update.
   - `cancellation`: An optional cancellation token.
- **Returns**: A **`Task`** representing the asynchronous operation.

---

11. **UpdateSortOrderAsync(int contentId, int sortOrder, CancellationToken cancellation = default)**

```csharp
Task UpdateSortOrderAsync(int contentId, int sortOrder, CancellationToken cancellation = default);
```

- **Description**: Updates the sort order of a specific **`ContentItem`**.
- **Parameters**:
   - `contentId`: The ID of the content to update.
   - `sortOrder`: The new sort order value.
   - `cancellation`: An optional cancellation token.
- **Returns**: A **`Task`** representing the asynchronous operation.

---

### Conclusion

The **`IContentItemRepository`** interface is a critical part of the **CodeMonkeys CMS** architecture, providing essential methods for managing **`ContentItem`** entities. It supports comprehensive CRUD operations and ordering, ensuring that content is managed efficiently within web page sections.