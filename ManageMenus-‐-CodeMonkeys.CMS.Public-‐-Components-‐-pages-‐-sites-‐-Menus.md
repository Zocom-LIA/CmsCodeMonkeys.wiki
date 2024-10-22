This page focuses on managing menus for a specific site. The page includes a user viewer that displays menus associated with a site, allowing authorized users to view and manage menus linked to the site.

### **Key Components**
1. **Site Information**: Displays the site name if the site is loaded.
2. **Menus**: Retrieves and displays a list of menus associated with the site.

### **Razor Markup**
The page displays the name of the site and allows the authenticated user to manage menus. If the site is not found or if the user doesn't have access, appropriate warnings will be logged.

### **Code Breakdown**
- **`siteId` Parameter**: The page receives a `siteId` from the URL, used to fetch the site and its menus.
- **`Site` Property**: Holds the current site object after loading.
- **`Menus` Property**: Holds the menus for the site.
- **`OnInitializedAsync()`**: Loads the site and menus asynchronously when the component is initialized.

### **Razor Code**
```razor
@page "/sites/{siteId:int}/menus"
@inherits AuthenticationBaseComponent<ManageMenus>
@using CodeMonkeys.CMS.Public.Shared.Entities
@using CodeMonkeys.CMS.Public.Shared.Services
@inject IMenuService MenuService
@rendermode InteractiveServer

<UserViewer>
    <div>
        @if (Site != null)
        {
            <h2>Manage Menus for "@Site.Name"</h2>
        }
    </div>
</UserViewer>

@code {
    [Parameter]
    public int siteId { get; set; }
    public Site? Site { get; set; }
    public IEnumerable<Menu>? Menus { get; set; }

    protected override async Task OnInitializedAsync()
    {
        await base.OnInitializedAsync();
        Site = await SiteService.GetUserSiteAsync(User!.Id, siteId);
         
        if (Site == null)
        {
            Logger.LogWarning($"Site for user with ID '{User!.Id}' not found");
        }
        Menus = await MenuService.GetMenusBySiteIdAsync(siteId);
    }
}
```

### **Explanation**
1. **Site Management**: If the `Site` is loaded, the page displays the title "Manage Menus for '[Site Name]'". If the site is `null`, the log will warn the user.
2. **Menu Retrieval**: The menus for the specific site are fetched using the `MenuService`.
3. **Error Handling**: If the site is not found, the logger will display a warning that the site for the user with the specific ID is not found.

### **Enhancements**
You can extend this page by adding:
- A table or list to display menus.
- Edit, delete, and add menu options for improved functionality.
