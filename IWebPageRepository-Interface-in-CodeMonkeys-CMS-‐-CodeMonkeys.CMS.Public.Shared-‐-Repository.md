#### Overview

The **`IWebPageRepository`** interface in **CodeMonkeys CMS** defines the contract for the repository responsible for managing web pages and their contents in the CMS system. This interface provides methods for creating, updating, deleting, and retrieving web pages, as well as managing content within those pages.

---

### Key Responsibilities

1. **Web Page Creation and Management**:
   - Provides methods to create, update, and delete web pages.
   - Supports the retrieval of specific web pages, including options to include related content like authors, sections, and site information.

2. **Content Management**:
   - Manages content items associated with web pages.
   - Allows for creating new content and updating the order of content within a page.

3. **Visitor Pages**:
   - Enables the retrieval of web pages and their details for visitors, which may include optional information such as site data, authors, and page contents.

---

### Methods

#### 1. **CreateWebPageAsync**

```csharp
Task<WebPage> CreateWebPageAsync(WebPage webPage, CancellationToken cancellation = default);
```

- **Description**: Creates a new web page in the system.
- **Parameters**:
   - `webPage`: The **`WebPage`** entity to be created.
   - `cancellation`: A **`CancellationToken`** that can be used to cancel the operation.
- **Returns**: A **`Task<WebPage>`** representing the created web page.

#### 2. **CreateWebPageContentsAsync**

```csharp
Task<IEnumerable<Content>> CreateWebPageContentsAsync(WebPage webPage, Content content, CancellationToken cancellation = default);
```

- **Description**: Creates content items for a specific web page.
- **Parameters**:
   - `webPage`: The **`WebPage`** entity to which the content will be added.
   - `content`: The **`Content`** entity representing the content to be added.
   - `cancellation`: A **`CancellationToken`** to cancel the operation.
- **Returns**: A **`Task<IEnumerable<Content>>`** representing the list of content items for the web page.

#### 3. **DeleteWebPageAsync**

```csharp
Task DeleteWebPageAsync(WebPage page, CancellationToken cancellation = default);
```

- **Description**: Deletes a web page from the system.
- **Parameters**:
   - `page`: The **`WebPage`** entity to be deleted.
   - `cancellation`: A **`CancellationToken`** to cancel the operation.

#### 4. **GetSiteWebPageAsync**

```csharp
Task<WebPage?> GetSiteWebPageAsync(int siteId, int pageId, bool includeContents = false, bool includeAuthor = false, bool includeSite = false, CancellationToken cancellation = default);
```

- **Description**: Retrieves a specific web page associated with a site, with options to include additional details like contents, author, or site information.
- **Parameters**:
   - `siteId`: The ID of the site to which the web page belongs.
   - `pageId`: The ID of the web page to retrieve.
   - `includeContents`: Whether to include the page's contents.
   - `includeAuthor`: Whether to include the page's author.
   - `includeSite`: Whether to include the site information.
   - `cancellation`: A **`CancellationToken`** to cancel the operation.
- **Returns**: A **`Task<WebPage?>`** representing the retrieved web page, or `null` if not found.

#### 5. **GetSiteWebPagesAsync**

```csharp
Task<IEnumerable<WebPage>> GetSiteWebPagesAsync(int siteId, int pageIndex = 0, int pageSize = 10, CancellationToken cancellation = default);
```

- **Description**: Retrieves a list of web pages for a specific site, with pagination support.
- **Parameters**:
   - `siteId`: The ID of the site.
   - `pageIndex`: The index of the current page for pagination.
   - `pageSize`: The number of web pages to retrieve per page.
   - `cancellation`: A **`CancellationToken`** to cancel the operation.
- **Returns**: A **`Task<IEnumerable<WebPage>>`** representing the list of web pages.

#### 6. **GetVisitorWebPageAsync**

```csharp
Task<WebPage?> GetVisitorWebPageAsync(int webPageId, bool includeSite, bool includeAuthor, bool includeSections, bool includeContents, CancellationToken cancellation = default);
```

- **Description**: Retrieves a web page intended for visitor display, with options to include site, author, sections, and content details.
- **Parameters**:
   - `webPageId`: The ID of the web page to retrieve.
   - `includeSite`: Whether to include the site information.
   - `includeAuthor`: Whether to include the author information.
   - `includeSections`: Whether to include sections within the page.
   - `includeContents`: Whether to include content items.
   - `cancellation`: A **`CancellationToken`** to cancel the operation.
- **Returns**: A **`Task<WebPage?>`** representing the visitor's view of the web page.

#### 7. **GetVisitorWebPageAsync (Overload)**

```csharp
Task<IEnumerable<WebPageDto>> GetVisitorWebPageAsync(int? pageId, CancellationToken cancellation = default);
```

- **Description**: Retrieves the details of a specific visitor page.
- **Parameters**:
   - `pageId`: Optional parameter for the page ID to retrieve.
   - `cancellation`: A **`CancellationToken`** to cancel the operation.
- **Returns**: A **`Task<IEnumerable<WebPageDto>>`** representing the visitor's web page details.

#### 8. **GetWebPageAsync**

```csharp
Task<WebPageIncludeDto?> GetWebPageAsync(int webPageId, bool includeSite = false, bool includeAuthor = false, bool includeSections = false, bool includeContents = false, CancellationToken cancellation = default);
```

- **Description**: Retrieves detailed information about a web page, including optional related data such as site, author, sections, and contents.
- **Parameters**:
   - `webPageId`: The ID of the web page to retrieve.
   - `includeSite`: Whether to include site details.
   - `includeAuthor`: Whether to include author details.
   - `includeSections`: Whether to include sections.
   - `includeContents`: Whether to include content items.
   - `cancellation`: A **`CancellationToken`** to cancel the operation.
- **Returns**: A **`Task<WebPageIncludeDto?>`** representing the detailed web page information.

#### 9. **UpdateWebPageAsync**

```csharp
Task UpdateWebPageAsync(WebPage webPage, CancellationToken cancellation = default);
```

- **Description**: Updates an existing web page with new or modified data.
- **Parameters**:
   - `webPage`: The **`WebPage`** entity to be updated.
   - `cancellation`: A **`CancellationToken`** to cancel the operation.

#### 10. **UpdateWebPageContentsAsync**

```csharp
Task<IEnumerable<Content>> UpdateWebPageContentsAsync(WebPage webPage, IEnumerable<Content> contents, CancellationToken cancellation = default);
```

- **Description**: Updates the contents of a specific web page.
- **Parameters**:
   - `webPage`: The **`WebPage`** entity whose contents are being updated.
   - `contents`: A collection of **`Content`** entities representing the updated contents.
   - `cancellation`: A **`CancellationToken`** to cancel the operation.
- **Returns**: A **`Task<IEnumerable<Content>>`** representing the updated content items.

---

### Conclusion

The **`IWebPageRepository`** interface defines the core operations required to manage web pages and their content within the **CodeMonkeys CMS**. It provides a flexible and extensible API for handling web page creation, updating, deletion, and retrieval, while allowing developers to include optional details like content, sections, and author information. By supporting asynchronous operations and cancellation tokens, it ensures efficient and scalable data management in the CMS.