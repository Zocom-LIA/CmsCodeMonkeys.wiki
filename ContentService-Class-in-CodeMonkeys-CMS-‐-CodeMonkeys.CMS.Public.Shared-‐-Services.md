#### Overview

The **`ContentService`** class in **CodeMonkeys CMS** is a service layer that facilitates operations related to content entities on web pages. It interacts with the **`IContentRepository`** to perform CRUD (Create, Read, Update, Delete) operations and ensures that content is managed properly within the web page structure. Additionally, it supports updating ordinal numbers for ordering content.

---

### Key Responsibilities

1. **Content Creation**:
   - Handles the creation of new content entities.

2. **Content Deletion**:
   - Provides functionality to delete content by its ID.

3. **Content Retrieval**:
   - Retrieves content items for a specified web page, with pagination support.

4. **Ordinal Number Management**:
   - Supports updating the ordinal numbers to manage the order of content items.

---

### Properties

#### 1. **Repository**

```csharp
public IContentRepository Repository { get; }
```

- **Description**: The **`IContentRepository`** instance used to perform the actual data operations.
- **Returns**: The **`IContentRepository`**.

---

### Methods

#### 1. **CreateContentAsync**

```csharp
public async Task<Content> CreateContentAsync(Content content)
```

- **Description**: Asynchronously creates a new content entity.
- **Parameters**:
   - `content`: The **Content** entity to be created.
- **Returns**: A task that returns the created **Content** entity.

#### 2. **DeleteContentAsync**

```csharp
public Task DeleteContentAsync(int contentId)
```

- **Description**: Asynchronously deletes a content entity by its ID.
- **Parameters**:
   - `contentId`: The ID of the content entity to be deleted.
- **Returns**: A task representing the asynchronous operation.

#### 3. **GetWebPageContentsAsync**

```csharp
public async Task<IEnumerable<Content>> GetWebPageContentsAsync(int pageId, int pageIndex = 0, int pageSize = 10)
```

- **Description**: Asynchronously retrieves content items for a specified web page with pagination.
- **Parameters**:
   - `pageId`: The ID of the web page for which to retrieve content.
   - `pageIndex` (optional): The index of the page to retrieve (default is 0).
   - `pageSize` (optional): The number of items per page (default is 10).
- **Returns**: A task that returns an enumerable collection of **Content** entities.
- **Exceptions**:
   - Throws `ArgumentOutOfRangeException` if `pageIndex` is negative or `pageSize` is less than or equal to zero.

#### 4. **UpdateOrdinalNumberAsync**

```csharp
public async Task<IEnumerable<Content>> UpdateOrdinalNumberAsync(ICollection<Content> contents, bool persist = true)
```

- **Description**: Asynchronously updates the ordinal numbers of content items, which are used to define their display order.
- **Parameters**:
   - `contents`: A collection of **Content** entities to update.
   - `persist` (optional): A boolean indicating whether to persist the changes (default is `true`).
- **Returns**: A task that returns an enumerable collection of **Content** entities with updated ordinal numbers.

---

### Conclusion

The **`ContentService`** class provides essential services for managing content within the **CodeMonkeys CMS**. It abstracts away the underlying repository details and allows for easy content manipulation, including creating, deleting, retrieving, and updating content items. The service ensures that content is managed efficiently with proper pagination and ordinal number support for maintaining content order within web pages.