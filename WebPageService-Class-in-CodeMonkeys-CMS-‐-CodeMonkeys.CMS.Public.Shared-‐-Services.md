#### Overview

The **`WebPageService`** class in **CodeMonkeys CMS** provides the business logic required to manage and manipulate **WebPage** entities. This service interacts with the **`IWebPageRepository`** to perform CRUD (Create, Read, Update, Delete) operations on WebPages and their related content. It also handles various specific tasks such as updating ordinal numbers, moving content up and down, and validating site consistency.

---

### Key Features and Responsibilities

1. **Create Web Page**: 
   - The service allows for the creation of a new **WebPage**. It ensures that the **SiteId** is correctly assigned and that creation and modification timestamps are set.

2. **Update Web Page**: 
   - This method provides functionality to update the details of a web page and push those updates to the repository.

3. **Get Web Pages**:
   - Methods such as `GetSiteWebPagesAsync`, `GetVisitorWebPageAsync`, and `GetWebPageAsync` retrieve web pages for display or management purposes. Pagination and optional content inclusion can be customized.

4. **Move Content Up or Down**:
   - The service includes functionality to reorder content items within a page, either moving them up or down in their order.

5. **Ordinal Number Management**:
   - The ordinal number for each content item within a **WebPage** helps manage the order in which items are displayed. The service adjusts and ensures the correct ordering.

6. **Repository Interaction**:
   - The service interacts with the **`IWebPageRepository`** interface for all database operations, adhering to the Repository pattern to abstract data operations.

---

### Key Methods

#### 1. **CreateWebPageAsync**:
```csharp
public async Task<WebPage> CreateWebPageAsync(int siteId, WebPage webPage, CancellationToken cancellation = default)
{
    if (!webPage.SiteId.HasValue)
    {
        webPage.SiteId = siteId;
    }
    else if (webPage.SiteId != siteId)
    {
        throw new InvalidOperationException($"Site ID does not match. Expected Site ID '{siteId}' Actual Site ID '{webPage.SiteId}'.");
    }

    webPage.CreatedDate = DateTime.Now;
    webPage.LastModifiedDate = DateTime.Now;

    return await Repository.CreateWebPageAsync(webPage);
}
```
- **Description**: This method creates a new **WebPage** associated with a site. It ensures that the **SiteId** is valid and updates the **CreatedDate** and **LastModifiedDate** fields.
- **Parameters**:
   - `siteId`: The ID of the site to which the web page belongs.
   - `webPage`: The web page object to be created.
- **Throws**: Throws an **`InvalidOperationException`** if the `SiteId` of the web page does not match the expected `siteId`.

---

#### 2. **UpdateWebPageAsync**:
```csharp
public async Task UpdateWebPageAsync(WebPage webPage, CancellationToken cancellation = default)
{
    await Repository.UpdateWebPageAsync(webPage);
}
```
- **Description**: Updates the details of an existing **WebPage** and saves the changes through the repository.

---

#### 3. **MoveContentUpAsync**:
```csharp
public async Task<IEnumerable<Content>> MoveContentUpAsync(WebPage page, int ordinalNumber, CancellationToken cancellation = default)
{
    if (page == null) throw new ArgumentNullException(nameof(page));

    var items = page.Contents.OrderBy(c => c.OrdinalNumber).ToArray();
    var currentIndex = items.FindIndex(i => i.OrdinalNumber == ordinalNumber);

    if (currentIndex <= 0)
    {
        return await UpdateOrdinalNumbersAsync(page, true);
    }

    items[currentIndex - 1].OrdinalNumber = ordinalNumber;
    items[currentIndex].OrdinalNumber = ordinalNumber - 1;

    await UpdateOrdinalNumbersAsync(page, true);

    return await Repository.UpdateWebPageContentsAsync(page, [items[currentIndex], items[currentIndex - 1]]);
}
```
- **Description**: Moves a content item up within its order on the page. Adjusts the ordinal number for the selected item and the one above it.
- **Throws**: Throws **`ArgumentNullException`** if the page is null.

---

#### 4. **MoveContentDownAsync**:
```csharp
public async Task<IEnumerable<Content>> MoveContentDownAsync(WebPage page, int ordinalNumber, CancellationToken cancellation = default)
{
    if (page == null) throw new ArgumentNullException(nameof(page));

    var items = page.Contents.OrderBy(c => c.OrdinalNumber).ToArray();
    var currentIndex = items.FindIndex(i => i.OrdinalNumber == ordinalNumber);

    if (currentIndex < 0 || currentIndex >= items.Length - 1)
    {
        return await UpdateOrdinalNumbersAsync(page, true);
    }

    items[currentIndex + 1].OrdinalNumber = ordinalNumber;
    items[currentIndex].OrdinalNumber = ordinalNumber + 1;

    return await Repository.UpdateWebPageContentsAsync(page, [items[currentIndex], items[currentIndex + 1]]);
}
```
- **Description**: Moves a content item down within its order on the page. Adjusts the ordinal numbers accordingly.
- **Throws**: Throws **`ArgumentNullException`** if the page is null.

---

### Additional Responsibilities

- **Pagination Support**: Methods such as `GetSiteWebPagesAsync` use pagination to control how many pages are returned, offering flexibility in UI rendering.
  
- **Validation**: This service includes built-in validation to ensure that inputs such as page indices and site IDs are correct.

- **Content Management**: Handles the creation and updating of content within pages, maintaining the correct ordering of items and ensuring that newly added content is properly assigned an ordinal number.

---

### Conclusion

The **WebPageService** is a vital part of the **CodeMonkeys CMS**, providing core functionality for managing **WebPages** and their content. By abstracting the interactions with the repository, the service helps ensure that the business logic is clean, reusable, and easy to test. The service also provides key methods to handle specific scenarios, such as moving content up and down and validating page and site consistency, making it a crucial component in the CMS's functionality.