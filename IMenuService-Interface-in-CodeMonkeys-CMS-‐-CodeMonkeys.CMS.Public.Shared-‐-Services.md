#### Overview

The **`IMenuService`** interface in **CodeMonkeys CMS** is responsible for handling operations related to menus. It provides methods for creating menus, adding menu items, and retrieving menu data for specific sites or menus by ID.

---

### Key Responsibilities

1. **Menu Creation**:
   - Creates a new menu for a specific site.
   
2. **Adding Menu Items**:
   - Adds individual menu items to a menu.

3. **Menu Retrieval**:
   - Retrieves a specific menu by its ID.
   - Retrieves all menus associated with a specific site.

---

### Methods

#### 1. **AddMenuItemAsync**

```csharp
Task AddMenuItemAsync(int webPageId, int order = 0);
```

- **Description**: Adds a new menu item to a menu, associating it with a specific web page and setting its order within the menu.
- **Parameters**:
   - `webPageId`: The ID of the web page to associate with the menu item.
   - `order` (optional): The order of the menu item in the menu. Defaults to `0`.
- **Returns**: A task representing the asynchronous operation.

#### 2. **CreateMenuAsync**

```csharp
Task CreateMenuAsync(int siteId, string name);
```

- **Description**: Creates a new menu for the specified site.
- **Parameters**:
   - `siteId`: The ID of the site to which the new menu will be added.
   - `name`: The name of the new menu.
- **Returns**: A task representing the asynchronous operation.

#### 3. **GetMenuAsync**

```csharp
Task<Menu?> GetMenuAsync(int menuId);
```

- **Description**: Retrieves a specific menu by its ID.
- **Parameters**:
   - `menuId`: The ID of the menu to retrieve.
- **Returns**: A task that returns the **Menu** entity, or `null` if no menu is found with the specified ID.

#### 4. **GetMenusBySiteIdAsync**

```csharp
Task<IEnumerable<Menu>> GetMenusBySiteIdAsync(int siteId);
```

- **Description**: Retrieves all menus associated with a specific site.
- **Parameters**:
   - `siteId`: The ID of the site whose menus are being retrieved.
- **Returns**: A task that returns an enumerable collection of **Menu** entities associated with the specified site.

---

### Conclusion

The **`IMenuService`** interface plays a key role in managing the menu structure for sites in **CodeMonkeys CMS**. It allows for the creation of menus, the addition of menu items, and the retrieval of menus based on site or menu ID, enabling flexible and organized navigation management across web pages.