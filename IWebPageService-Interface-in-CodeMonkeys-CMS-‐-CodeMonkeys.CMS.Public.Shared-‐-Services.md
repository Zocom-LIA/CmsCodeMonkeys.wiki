#### Overview

The **`IWebPageService`** interface defines a set of methods for managing web pages and their associated content in **CodeMonkeys CMS**. This service is responsible for creating, updating, retrieving, and deleting web pages as well as managing their contents. It interacts with the **`IWebPageRepository`** to perform data access operations, adhering to the repository pattern, ensuring a clear separation between the service logic and data persistence.

---

### Key Responsibilities

1. **Creating and Managing Web Pages**:
   - Handles the creation, updating, and deletion of web pages within a site.

2. **Managing Web Page Content**:
   - Provides functionality to create, update, and reorder content on web pages.

3. **Retrieving Web Pages**:
   - Retrieves web pages by site ID, page ID, or visitor view, with options to include associated data like content, authors, and sections.

4. **Content Movement**:
   - Allows for moving content items up or down within the web page's content structure.

5. **Ordinal Number Management**:
   - Updates the ordinal numbers (order) of content items on a web page to ensure proper sequence.

---

### Methods

#### 1. **CreateWebPageAsync**

```csharp
Task<WebPage> CreateWebPageAsync(int siteId, WebPage webPage, CancellationToken cancellation = default);
```

- **Description**: Creates a new web page for a given site, associating it with the specified **siteId**.
- **Parameters**:
   - `siteId`: The ID of the site to which the web page belongs.
   - `webPage`: The web page entity to be created.
   - `cancellation`: An optional cancellation token to cancel the operation.
- **Returns**: A task that returns the created **WebPage** entity.

#### 2. **CreateWebPageContentAsync**

```csharp
Task<IEnumerable<Content>> CreateWebPageContentAsync(WebPage webPage, Content content, CancellationToken cancellation = default);
```

- **Description**: Adds content to a web page and adjusts its ordinal number accordingly.
- **Parameters**:
   - `webPage`: The web page entity where the content will be added.
   - `content`: The content entity to be added to the web page.
   - `cancellation`: An optional cancellation token to cancel the operation.
- **Returns**: A task that returns the updated collection of **Content** for the web page.

#### 3. **DeleteWebPageAsync**

```csharp
Task DeleteWebPageAsync(WebPage page, CancellationToken cancellation = default);
```

- **Description**: Deletes a specified web page.
- **Parameters**:
   - `page`: The web page entity to be deleted.
   - `cancellation`: An optional cancellation token to cancel the operation.
- **Returns**: A task representing the asynchronous delete operation.

#### 4. **GetSiteWebPageAsync**

```csharp
Task<WebPage?> GetSiteWebPageAsync(int siteId, int pageId, bool includeContents = false, bool includeAuthor = false, bool includeSite = false, CancellationToken cancellation = default);
```

- **Description**: Retrieves a web page for a given **siteId** and **pageId**, with optional inclusion of contents, author, or site details.
- **Parameters**:
   - `siteId`: The ID of the site.
   - `pageId`: The ID of the web page.
   - `includeContents`: Whether to include content items on the page.
   - `includeAuthor`: Whether to include the author of the page.
   - `includeSite`: Whether to include site-related details.
   - `cancellation`: An optional cancellation token.
- **Returns**: A task that returns the **WebPage** entity, or `null` if not found.

#### 5. **GetSiteWebPagesAsync**

```csharp
Task<IEnumerable<WebPage>> GetSiteWebPagesAsync(int siteId, int pageIndex = 0, int pageSize = 10, CancellationToken cancellation = default);
```

- **Description**: Retrieves a list of web pages for a given **siteId**, with pagination options.
- **Parameters**:
   - `siteId`: The ID of the site.
   - `pageIndex`: The index of the page to retrieve (for pagination).
   - `pageSize`: The number of web pages to retrieve per page.
   - `cancellation`: An optional cancellation token.
- **Returns**: A task that returns a collection of **WebPage** entities.

#### 6. **GetVisitorPageAsync**

```csharp
Task<IEnumerable<WebPageDto>> GetVisitorPageAsync(int? pageId = null, CancellationToken cancellation = default);
```

- **Description**: Retrieves pages in the visitor view mode.
- **Parameters**:
   - `pageId`: An optional page ID for specific retrieval, or `null` to retrieve all visitor pages.
   - `cancellation`: An optional cancellation token.
- **Returns**: A task that returns a collection of **WebPageDto** objects.

#### 7. **GetVisitorWebPageAsync**

```csharp
Task<WebPage?> GetVisitorWebPageAsync(int webPageId, bool includeSite = false, bool includeAuthor = false, bool includeSections = false, bool includeContents = false, CancellationToken cancellation = default);
```

- **Description**: Retrieves a specific visitor view web page, with optional inclusion of associated data.
- **Parameters**:
   - `webPageId`: The ID of the web page to retrieve.
   - `includeSite`: Whether to include the site details.
   - `includeAuthor`: Whether to include the author details.
   - `includeSections`: Whether to include sections.
   - `includeContents`: Whether to include content items.
   - `cancellation`: An optional cancellation token.
- **Returns**: A task that returns the **WebPage** entity, or `null` if not found.

#### 8. **GetWebPageAsync**

```csharp
Task<WebPageIncludeDto?> GetWebPageAsync(int webPageId, bool includeSite = false, bool includeAuthor = false, bool includeSections = false, bool includeContents = false, CancellationToken cancellation = default);
```

- **Description**: Retrieves a web page with associated data such as site, author, sections, and content.
- **Parameters**:
   - `webPageId`: The ID of the web page to retrieve.
   - `includeSite`: Whether to include the site details.
   - `includeAuthor`: Whether to include the author details.
   - `includeSections`: Whether to include sections.
   - `includeContents`: Whether to include content items.
   - `cancellation`: An optional cancellation token.
- **Returns**: A task that returns the **WebPageIncludeDto** object, or `null` if not found.

#### 9. **MoveContentUpAsync**

```csharp
Task<IEnumerable<Content>> MoveContentUpAsync(WebPage page, int ordinalNumber, CancellationToken cancellation = default);
```

- **Description**: Moves a content item up within the content structure of the page, based on its ordinal number.
- **Parameters**:
   - `page`: The web page entity containing the content.
   - `ordinalNumber`: The ordinal number of the content to be moved.
   - `cancellation`: An optional cancellation token.
- **Returns**: A task that returns the updated collection of content items after the move.

#### 10. **MoveContentDownAsync**

```csharp
Task<IEnumerable<Content>> MoveContentDownAsync(WebPage page, int ordinalNumber, CancellationToken cancellation = default);
```

- **Description**: Moves a content item down within the content structure of the page, based on its ordinal number.
- **Parameters**:
   - `page`: The web page entity containing the content.
   - `ordinalNumber`: The ordinal number of the content to be moved.
   - `cancellation`: An optional cancellation token.
- **Returns**: A task that returns the updated collection of content items after the move.

#### 11. **UpdateOrdinalNumbersAsync**

```csharp
Task<IEnumerable<Content>> UpdateOrdinalNumbersAsync(WebPage webPage, bool persist = true, CancellationToken cancellation = default);
```

- **Description**: Recalculates and updates the ordinal numbers of all content items on the web page.
- **Parameters**:
   - `webPage`: The web page entity containing the content.
   - `persist`: A flag indicating whether to persist the changes to the database.
   - `cancellation`: An optional cancellation token.
- **Returns**: A task that returns the updated collection of content items after reordering.

#### 12. **UpdateWebPageAsync**

```csharp
Task UpdateWebPageAsync(WebPage webPage, CancellationToken cancellation = default);
```

- **Description**: Updates the details of a web page.
- **Parameters**:
   - `webPage`: The web page entity with updated data.
   - `cancellation`: An optional cancellation token.
- **Returns**: A task representing the asynchronous update operation.

#### 13. **UpdateWebPageContentsAsync**

```csharp
Task<IEnumerable<Content>> UpdateWebPageContentsAsync(WebPage webPage, IEnumerable<Content> contents, CancellationToken cancellation = default);
```

- **Description**: Updates multiple content items on a web page.
- **Parameters**:
   - `webPage`: The web page entity containing the content.
   - `contents`: A collection of content items to be updated.
   - `cancellation`: An optional cancellation token.
- **Returns**: A task that returns the updated collection of content items after the

 update.

---

### Conclusion

The **`IWebPageService`** interface provides comprehensive functionality for managing web pages and their content in **CodeMonkeys CMS**. By abstracting the operations for page creation, updating, deletion, and content management, the service ensures a modular and scalable way to handle web page interactions in the system.