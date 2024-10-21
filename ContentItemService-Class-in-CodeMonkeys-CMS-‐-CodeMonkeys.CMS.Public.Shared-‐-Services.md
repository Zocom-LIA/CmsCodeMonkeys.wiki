#### Overview

The **`ContentItemService`** class in **CodeMonkeys CMS** is responsible for managing **`ContentItem`** entities within a web page. It handles operations such as adding, deleting, updating, and moving content items between sections on a web page. Additionally, it supports dragging content items and updating their order and section within the CMS.

---

### Key Responsibilities

1. **ContentItem Management**:
   - Add, delete, update, and retrieve **ContentItem** objects.
   
2. **Section Management**:
   - Retrieves and updates **ContentItem** objects associated with specific sections.

3. **Drag-and-Drop Functionality**:
   - Supports dragging content items and dropping them into new sections on a web page.

4. **Sort Order Management**:
   - Manages the sort order of content items.

---

### Properties

#### 1. **DraggedContentItem**

```csharp
public ContentItem? DraggedContentItem { get; private set; }
```

- **Description**: Stores the content item that is currently being dragged.
- **Returns**: The dragged **ContentItem** or `null` if no item is being dragged.

---

### Methods

#### 1. **AddContentItemAsync**

```csharp
public async Task AddContentItemAsync(ContentItem contentItem)
```

- **Description**: Adds a new **ContentItem** to the repository.
- **Parameters**:
   - `contentItem`: The **ContentItem** to be added.
- **Returns**: A task representing the asynchronous operation.

#### 2. **DeleteContentItemAsync**

```csharp
public async Task DeleteContentItemAsync(ContentItem contentItem)
```

- **Description**: Deletes the specified **ContentItem** from the repository.
- **Parameters**:
   - `contentItem`: The **ContentItem** to be deleted.
- **Returns**: A task representing the asynchronous operation.

#### 3. **UpdateContentItemAsync**

```csharp
public async Task UpdateContentItemAsync(ContentItem contentItem)
```

- **Description**: Updates the specified **ContentItem** in the repository.
- **Parameters**:
   - `contentItem`: The **ContentItem** to be updated.
- **Returns**: A task representing the asynchronous operation.

#### 4. **GetContentItemsAsync**

```csharp
public async Task<IEnumerable<ContentItem>> GetContentItemsAsync(IEnumerable<ContentItem> contentItems)
```

- **Description**: Retrieves a collection of **ContentItem** objects from the repository.
- **Parameters**:
   - `contentItems`: A collection of **ContentItem** objects to retrieve.
- **Returns**: A task that returns an enumerable collection of **ContentItem** objects.

#### 5. **GetContentItemsAsync (by IDs)**

```csharp
public async Task<IEnumerable<ContentItem>> GetContentItemsAsync(IEnumerable<int> contentIds)
```

- **Description**: Retrieves a collection of **ContentItem** objects based on their IDs.
- **Parameters**:
   - `contentIds`: A collection of content IDs.
- **Returns**: A task that returns an enumerable collection of **ContentItem** objects.

#### 6. **GetContentItemsAsync (by Sections)**

```csharp
public async Task<IEnumerable<ContentItem>> GetContentItemsAsync(IEnumerable<Section> sections)
```

- **Description**: Retrieves content items associated with the specified sections.
- **Parameters**:
   - `sections`: A collection of **Section** entities.
- **Returns**: A task that returns an enumerable collection of **ContentItem** objects.

#### 7. **GetSectionContentItemsAsync**

```csharp
public async Task<Dictionary<int, Section>> GetSectionContentItemsAsync(int webPageId, CancellationToken cancellation = default)
```

- **Description**: Retrieves all sections and their associated content items for a specific web page.
- **Parameters**:
   - `webPageId`: The ID of the web page.
   - `cancellation` (optional): A cancellation token.
- **Returns**: A task that returns a dictionary of sections and their content items.

#### 8. **StartDrag**

```csharp
public void StartDrag(ContentItem contentItem, CancellationToken cancellation = default)
```

- **Description**: Marks a **ContentItem** as being dragged.
- **Parameters**:
   - `contentItem`: The **ContentItem** being dragged.
   - `cancellation` (optional): A cancellation token.

#### 9. **MoveContentItemAsync**

```csharp
public async Task MoveContentItemAsync(int newSectionId, CancellationToken cancellation = default)
```

- **Description**: Moves the dragged **ContentItem** to a new section.
- **Parameters**:
   - `newSectionId`: The ID of the new section.
   - `cancellation` (optional): A cancellation token.

#### 10. **RemoveContentItemAsync**

```csharp
public async Task RemoveContentItemAsync(ContentItem contentItem, CancellationToken cancellation = default)
```

- **Description**: Removes the specified **ContentItem** from the repository.
- **Parameters**:
   - `contentItem`: The **ContentItem** to be removed.
   - `cancellation` (optional): A cancellation token.

#### 11. **UpdateSectionIdAsync**

```csharp
public async Task UpdateSectionIdAsync(int ContentId, int newSectionId, CancellationToken cancellation = default)
```

- **Description**: Updates the section ID of the specified **ContentItem**.
- **Parameters**:
   - `ContentId`: The ID of the **ContentItem** to update.
   - `newSectionId`: The new section ID.
   - `cancellation` (optional): A cancellation token.

#### 12. **UpdateSortOrderAsync**

```csharp
public async Task UpdateSortOrderAsync(int contentId, int sortOrder, CancellationToken cancellation = default)
```

- **Description**: Updates the sort order of a **ContentItem**.
- **Parameters**:
   - `contentId`: The ID of the content.
   - `sortOrder`: The new sort order.
   - `cancellation` (optional): A cancellation token.

---

### Conclusion

The **`ContentItemService`** class provides a comprehensive service layer for managing **ContentItem** objects, handling CRUD operations, and managing drag-and-drop functionality. It plays a crucial role in maintaining content organization on web pages and allows for efficient reordering and section management of content items.