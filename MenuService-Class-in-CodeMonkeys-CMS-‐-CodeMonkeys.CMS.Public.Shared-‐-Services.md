#### Overview

The **`MenuService`** class in **CodeMonkeys CMS** is responsible for managing menus and menu items associated with a site. It interacts with the **`IMenuRepository`** interface to perform operations like creating a menu, adding menu items, and retrieving menus. This class is a key component for handling navigation and organizing content within the CMS.

---

### Key Responsibilities

1. **Create Menu**:
   - Provides functionality to create a new menu for a specific site.

2. **Add Menu Item**:
   - Allows the addition of items to an existing menu, specifying the order in which they appear.

3. **Retrieve Menus**:
   - Supports fetching a menu by its ID and retrieving all menus associated with a site by its **siteId**.

4. **Persistence**:
   - All changes to menus or menu items are saved to the database using the **`IMenuRepository`** interface, which abstracts the data access layer.

---

### Key Features

- **`CreateMenuAsync`**:
   - Creates a new menu for a specific site by its **siteId** and saves it to the database.

- **`AddMenuItemAsync`**:
   - Adds a new menu item associated with a specific webpage to a menu, allowing control over the order of items.

- **`GetMenuAsync`**:
   - Retrieves a menu by its **menuId**.

- **`GetMenusBySiteIdAsync`**:
   - Retrieves all menus associated with a specific site using the **siteId**.

---

### Constructor

```csharp
public MenuService(IMenuRepository repository)
{
    _repository = repository ?? throw new ArgumentNullException(nameof(repository));
}
```

- **Parameters**:
  - `repository`: An instance of **`IMenuRepository`** that provides access to the underlying database operations related to menus and menu items.

The constructor ensures that the repository is not null by throwing an **`ArgumentNullException`** if it's missing.

---

### Methods

#### 1. **CreateMenuAsync**

```csharp
public async Task CreateMenuAsync(int siteId, string name)
{
    var menu = new Menu { SiteId = siteId, Name = name };
    await _repository.AddAsync(menu);
    await _repository.SaveChangesAsync();
}
```

- **Description**: Creates a new menu associated with a site, using the **siteId** and a **name** for the menu.
- **Parameters**:
   - `siteId`: The ID of the site to which the menu will be linked.
   - `name`: The name of the new menu.
- **Returns**: An asynchronous task that completes after the menu has been created and saved in the database.

#### 2. **AddMenuItemAsync**

```csharp
public async Task AddMenuItemAsync(int webPageId, int order = 0)
{
    var menuItem = new MenuItem { WebPageId = webPageId, Order = order };
    await _repository.AddMenuItemAsync(menuItem);
    await _repository.SaveChangesAsync();
}
```

- **Description**: Adds a new menu item associated with a webpage to a menu, specifying the order in which it should appear.
- **Parameters**:
   - `webPageId`: The ID of the webpage to be added as a menu item.
   - `order`: The order of the menu item within the menu. Defaults to 0.
- **Returns**: An asynchronous task that completes after the menu item is added and saved to the database.

#### 3. **GetMenuAsync**

```csharp
public async Task<Menu?> GetMenuAsync(int menuId)
{
    var menu = await _repository.GetMenuAsync(menuId);
    return menu;
}
```

- **Description**: Retrieves a menu by its **menuId**.
- **Parameters**:
   - `menuId`: The ID of the menu to retrieve.
- **Returns**: An asynchronous task that yields the requested **Menu** object, or `null` if not found.

#### 4. **GetMenusBySiteIdAsync**

```csharp
public async Task<IEnumerable<Menu>> GetMenusBySiteIdAsync(int siteId)
{
    return await _repository.GetMenusBySiteIdAsync(siteId);
}
```

- **Description**: Retrieves all menus associated with a site by the site's **siteId**.
- **Parameters**:
   - `siteId`: The ID of the site whose menus are being retrieved.
- **Returns**: An asynchronous task that yields an **`IEnumerable<Menu>`** containing the site's menus.

---

### Repository Interaction

The **`MenuService`** class interacts with the **`IMenuRepository`**, which provides an abstraction for data access related to menus and menu items. This design follows the **Repository Pattern**, ensuring separation between business logic and data access, making the service more maintainable and testable.

- **`IMenuRepository`** methods used include:
  - **`AddAsync(Menu menu)`**: Adds a new menu to the repository.
  - **`AddMenuItemAsync(MenuItem menuItem)`**: Adds a menu item to a menu.
  - **`SaveChangesAsync()`**: Saves the changes made to the repository.
  - **`GetMenuAsync(int menuId)`**: Retrieves a menu by its ID.
  - **`GetMenusBySiteIdAsync(int siteId)`**: Retrieves all menus associated with a site.

---

### Example Usage

Here is an example of how the **`MenuService`** might be used in a controller to manage menus:

```csharp
public class MenuController : ControllerBase
{
    private readonly IMenuService _menuService;

    public MenuController(IMenuService menuService)
    {
        _menuService = menuService;
    }

    [HttpPost("api/menus/create")]
    public async Task<IActionResult> CreateMenu(int siteId, string name)
    {
        await _menuService.CreateMenuAsync(siteId, name);
        return Ok("Menu created successfully.");
    }

    [HttpPost("api/menus/add-item")]
    public async Task<IActionResult> AddMenuItem(int webPageId, int order)
    {
        await _menuService.AddMenuItemAsync(webPageId, order);
        return Ok("Menu item added successfully.");
    }

    [HttpGet("api/menus/{menuId}")]
    public async Task<IActionResult> GetMenu(int menuId)
    {
        var menu = await _menuService.GetMenuAsync(menuId);
        return Ok(menu);
    }

    [HttpGet("api/menus/site/{siteId}")]
    public async Task<IActionResult> GetMenusBySiteId(int siteId)
    {
        var menus = await _menuService.GetMenusBySiteIdAsync(siteId);
        return Ok(menus);
    }
}
```

---

### Conclusion

The **`MenuService`** class in **CodeMonkeys CMS** provides essential services for managing menus and menu items within a site. It interacts with the **`IMenuRepository`** to perform CRUD operations on menus and saves changes persistently. By decoupling business logic from data access, the service is designed to be maintainable, testable, and scalable for future changes.