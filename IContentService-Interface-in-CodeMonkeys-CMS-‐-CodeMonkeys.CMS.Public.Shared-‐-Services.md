#### Overview

The **`IContentService`** interface in **CodeMonkeys CMS** is designed to manage content-related operations within the CMS. It allows for creating, deleting, retrieving, and updating content associated with specific web pages.

---

### Key Responsibilities

1. **Content Creation**:
   - Facilitates the creation of new content.

2. **Content Deletion**:
   - Handles the deletion of content by its unique ID.

3. **Content Retrieval**:
   - Retrieves content for a specific web page with pagination support.

4. **Content Ordering**:
   - Updates the ordinal numbers of content items, which typically define their order of display.

---

### Properties

#### 1. **Repository**

```csharp
IContentRepository Repository { get; }
```

- **Description**: Exposes the repository used to interact with content data storage.
- **Returns**: The **`IContentRepository`** instance responsible for the actual data operations.

---

### Methods

#### 1. **CreateContentAsync**

```csharp
Task<Content> CreateContentAsync(Content content);
```

- **Description**: Asynchronously creates a new content entry.
- **Parameters**:
   - `content`: The **Content** entity to be created.
- **Returns**: A task that returns the newly created **Content** entity upon completion.

#### 2. **DeleteContentAsync**

```csharp
Task DeleteContentAsync(int contentId);
```

- **Description**: Asynchronously deletes a content entry by its ID.
- **Parameters**:
   - `contentId`: The ID of the content to delete.
- **Returns**: A task representing the asynchronous operation.

#### 3. **GetWebPageContentsAsync**

```csharp
Task<IEnumerable<Content>> GetWebPageContentsAsync(int pageId, int pageIndex = 0, int pageSize = 10);
```

- **Description**: Asynchronously retrieves the content associated with a specific web page, with support for pagination.
- **Parameters**:
   - `pageId`: The ID of the web page whose contents are being retrieved.
   - `pageIndex` (optional): The index of the current page (for pagination). Defaults to `0`.
   - `pageSize` (optional): The size of the page (number of contents per page). Defaults to `10`.
- **Returns**: A task that returns an enumerable collection of **Content** entities associated with the specified web page.

#### 4. **UpdateOrdinalNumberAsync**

```csharp
Task<IEnumerable<Content>> UpdateOrdinalNumberAsync(ICollection<Content> contents, bool persist = false);
```

- **Description**: Asynchronously updates the ordinal numbers (i.e., order) of a collection of content items. Optionally persists these changes.
- **Parameters**:
   - `contents`: A collection of **Content** entities whose ordinal numbers need to be updated.
   - `persist` (optional): If `true`, persists the changes to the data store. Defaults to `false`.
- **Returns**: A task that returns the updated collection of **Content** entities with updated ordinal numbers.

---

### Conclusion

The **`IContentService`** interface in **CodeMonkeys CMS** provides the necessary methods for managing content associated with web pages. It offers a streamlined approach to creating, deleting, retrieving, and updating content, with the ability to reorder content items based on their ordinal numbers. The service is built on top of the **`IContentRepository`**, ensuring proper data handling and persistence.