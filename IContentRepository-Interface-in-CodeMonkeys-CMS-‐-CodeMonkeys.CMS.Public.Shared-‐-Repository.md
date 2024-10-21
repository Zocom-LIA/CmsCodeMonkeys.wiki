#### Overview

The **`IContentRepository`** interface in **CodeMonkeys CMS** provides methods for managing the **`Content`** entities within a web page. It defines the essential operations for creating, deleting, retrieving, and updating content blocks, which are essential components for managing web page data and layout.

---

### Key Responsibilities

1. **Content Management**:
   - This repository handles operations related to managing content within web pages.
   - It supports creating, deleting, retrieving, and updating content, which can include text, media, and other elements on a web page.

2. **Repository Pattern**:
   - Follows the repository pattern to encapsulate data access logic, providing a clean and abstract interface for content operations.

---

### `IContentRepository` Interface

The **`IContentRepository`** interface provides several methods to manage content, which can be implemented by a concrete class. Below are the core methods available:

#### Methods

1. **CreateContentAsync(Content content)**

```csharp
Task<Content> CreateContentAsync(Content content);
```

- **Description**: Adds a new **`Content`** entity to the database.
- **Parameters**:
   - `content`: The **`Content`** object to be created.
- **Returns**: A **`Task<Content>`** representing the created content object.

---

2. **DeleteContentAsync(int contentId)**

```csharp
Task<Content?> DeleteContentAsync(int contentId);
```

- **Description**: Deletes a specific **`Content`** entity by its ID.
- **Parameters**:
   - `contentId`: The ID of the content to delete.
- **Returns**: A **`Task<Content?>`** representing the deleted content object or `null` if not found.

---

3. **GetWebPageContentsAsync(int pageId, int pageIndex = 0, int pageSize = 10)**

```csharp
Task<IEnumerable<Content>> GetWebPageContentsAsync(int pageId, int pageIndex = 0, int pageSize = 10);
```

- **Description**: Retrieves a paginated list of content associated with a specific web page.
- **Parameters**:
   - `pageId`: The ID of the web page to retrieve contents for.
   - `pageIndex`: The index of the current page of contents (used for pagination).
   - `pageSize`: The number of content items to retrieve per page.
- **Returns**: A **`Task<IEnumerable<Content>>`** representing the list of contents for the specified web page.

---

4. **UpdateContentsAsync(WebPage webPage, IEnumerable<Content> contents)**

```csharp
Task<IEnumerable<Content>> UpdateContentsAsync(WebPage webPage, IEnumerable<Content> contents);
```

- **Description**: Updates a collection of content for a specific web page.
- **Parameters**:
   - `webPage`: The **`WebPage`** object that owns the contents being updated.
   - `contents`: A collection of **`Content`** objects to update.
- **Returns**: A **`Task<IEnumerable<Content>>`** representing the updated content objects.

---

5. **UpdateOrdinalNumbersAsync(ICollection<Content> contents, bool persist)**

```csharp
Task<IEnumerable<Content>> UpdateOrdinalNumbersAsync(ICollection<Content> contents, bool persist);
```

- **Description**: Updates the ordinal numbers (order) of a collection of content items.
- **Parameters**:
   - `contents`: A collection of **`Content`** objects whose order needs to be updated.
   - `persist`: A boolean flag indicating whether the changes should be saved to the database.
- **Returns**: A **`Task<IEnumerable<Content>>`** representing the collection of reordered content items.

---

### Conclusion

The **`IContentRepository`** interface provides a comprehensive set of methods for managing **`Content`** in **CodeMonkeys CMS**. It allows for easy creation, deletion, retrieval, and updating of content, enabling dynamic management of web page elements. This interface is critical for maintaining flexibility and structure within web page content.