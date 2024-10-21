#### Overview

The **`IContentItemService`** interface in **CodeMonkeys CMS** is designed to manage operations related to content items within sections and web pages. It includes functionality for creating, deleting, retrieving, and updating content items, as well as methods for handling content item drag-and-drop operations.

---

### Key Responsibilities

1. **Content Item Management**:
   - Allows adding, deleting, retrieving, and updating content items.

2. **Drag-and-Drop Functionality**:
   - Supports operations to drag, move, and update content items between sections.

3. **Section Management**:
   - Facilitates getting content items by section or updating the section of content items.

4. **Sort Order**:
   - Provides functionality to update the sort order of content items.

---

### Properties

#### 1. **DraggedContentItem**

```csharp
ContentItem? DraggedContentItem { get; }
```

- **Description**: Represents the content item currently being dragged.
- **Returns**: The content item that is being dragged or `null` if no item is being dragged.

---

### Methods

#### 1. **AddContentItemAsync**

```csharp
Task AddContentItemAsync(ContentItem contentItem);
```

- **Description**: Asynchronously adds a new content item.
- **Parameters**:
   - `contentItem`: The **ContentItem** entity to be added.
- **Returns**: A task representing the asynchronous operation.

#### 2. **DeleteContentItemAsync**

```csharp
Task DeleteContentItemAsync(ContentItem contentItem);
```

- **Description**: Asynchronously deletes an existing content item.
- **Parameters**:
   - `contentItem`: The **ContentItem** entity to be deleted.
- **Returns**: A task representing the asynchronous operation.

#### 3. **GetContentItemsAsync**

```csharp
Task<IEnumerable<ContentItem>> GetContentItemsAsync(IEnumerable<ContentItem> contentItems);
```

- **Description**: Asynchronously retrieves a list of content items based on a collection of **ContentItem** entities.
- **Parameters**:
   - `contentItems`: A collection of **ContentItem** entities to retrieve.
- **Returns**: A task that returns an enumerable collection of **ContentItem** entities.

#### 4. **GetContentItemsAsync (Content IDs)**

```csharp
Task<IEnumerable<ContentItem>> GetContentItemsAsync(IEnumerable<int> contentIds);
```

- **Description**: Asynchronously retrieves a list of content items based on their IDs.
- **Parameters**:
   - `contentIds`: A collection of content item IDs.
- **Returns**: A task that returns an enumerable collection of **ContentItem** entities.

#### 5. **GetContentItemsAsync (Sections)**

```csharp
Task<IEnumerable<ContentItem>> GetContentItemsAsync(IEnumerable<Section> sections);
```

- **Description**: Asynchronously retrieves content items for a given set of sections.
- **Parameters**:
   - `sections`: A collection of **Section** entities.
- **Returns**: A task that returns an enumerable collection of **ContentItem** entities.

#### 6. **GetContentItemsAsync (Section ID)**

```csharp
Task<IEnumerable<ContentItem>> GetContentItemsAsync(int sectionId);
```

- **Description**: Asynchronously retrieves content items for a specific section ID.
- **Parameters**:
   - `sectionId`: The ID of the section.
- **Returns**: A task that returns an enumerable collection of **ContentItem** entities.

#### 7. **GetSectionContentItemsAsync**

```csharp
Task<Dictionary<int, Section>> GetSectionContentItemsAsync(int webPageId, CancellationToken cancellation = default);
```

- **Description**: Asynchronously retrieves content items grouped by sections for a specified web page.
- **Parameters**:
   - `webPageId`: The ID of the web page.
   - `cancellation` (optional): A **CancellationToken** to cancel the operation.
- **Returns**: A task that returns a dictionary where the keys are section IDs and the values are **Section** entities with their content items.

#### 8. **MoveContentItemAsync**

```csharp
Task MoveContentItemAsync(int newSectionId, CancellationToken cancellation = default);
```

- **Description**: Asynchronously moves a content item to a new section.
- **Parameters**:
   - `newSectionId`: The ID of the new section.
   - `cancellation` (optional): A **CancellationToken** to cancel the operation.
- **Returns**: A task representing the asynchronous operation.

#### 9. **RemoveContentItemAsync**

```csharp
Task RemoveContentItemAsync(ContentItem contentItem, CancellationToken cancellation = default);
```

- **Description**: Asynchronously removes a content item from a section.
- **Parameters**:
   - `contentItem`: The **ContentItem** entity to remove.
   - `cancellation` (optional): A **CancellationToken** to cancel the operation.
- **Returns**: A task representing the asynchronous operation.

#### 10. **StartDrag**

```csharp
void StartDrag(ContentItem contentItem, CancellationToken cancellation = default);
```

- **Description**: Initiates a drag operation for the specified content item.
- **Parameters**:
   - `contentItem`: The **ContentItem** entity to be dragged.
   - `cancellation` (optional): A **CancellationToken** to cancel the operation.

#### 11. **UpdateContentItemAsync**

```csharp
Task UpdateContentItemAsync(ContentItem contentItem);
```

- **Description**: Asynchronously updates an existing content item.
- **Parameters**:
   - `contentItem`: The **ContentItem** entity to update.
- **Returns**: A task representing the asynchronous operation.

#### 12. **UpdateSectionIdAsync**

```csharp
Task UpdateSectionIdAsync(int contentId, int newSectionId, CancellationToken cancellation = default);
```

- **Description**: Asynchronously updates the section ID for a content item.
- **Parameters**:
   - `contentId`: The ID of the content item.
   - `newSectionId`: The new section ID to assign to the content item.
   - `cancellation` (optional): A **CancellationToken** to cancel the operation.
- **Returns**: A task representing the asynchronous operation.

#### 13. **UpdateSortOrderAsync**

```csharp
Task UpdateSortOrderAsync(int contentId, int sortOrder, CancellationToken cancellation = default);
```

- **Description**: Asynchronously updates the sort order for a content item.
- **Parameters**:
   - `contentId`: The ID of the content item.
   - `sortOrder`: The new sort order to assign.
   - `cancellation` (optional): A **CancellationToken** to cancel the operation.
- **Returns**: A task representing the asynchronous operation.

---

### Conclusion

The **`IContentItemService`** interface provides comprehensive support for managing content items, including creating, updating, deleting, and reordering content within sections. It also offers features for drag-and-drop functionality, allowing for efficient management of content within a web page's layout. This service is essential for dynamic content manipulation within the **CodeMonkeys CMS** platform.