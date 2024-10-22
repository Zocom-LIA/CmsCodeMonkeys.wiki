This page defines the layout for your application, incorporating a navigation menu, main content, and a footer. It makes use of `CascadingAuthenticationState` to manage user authentication throughout the layout.

### **Key Components**
1. **Navigation Menu**: The menu is conditionally rendered if `MenuConfiguration.IsEnabled` is set to `true`.
2. **Main Content**: The main content of the page (`@Body`) is rendered inside the `main` tag.
3. **Footer**: A structured footer is displayed at the bottom with company details on the left and contact information on the right. Additionally, there's a copyright notice centered at the bottom.

### **Razor Markup**
The page uses a simple flex-based footer design and includes an event handler to update the state whenever the menu configuration changes.

### **Razor Code**
```razor
@using CodeMonkeys.CMS.Public.Services
@using Microsoft.AspNetCore.Components.Authorization
@inherits LayoutComponentBase
@implements IDisposable

<CascadingAuthenticationState>
    <div class="page">
        @if (MenuConfiguration.IsEnabled)
        {
            <NavMenu />
        }
        <main class="mt-5">
            <article class="content">
                @Body
            </article>
        </main>
    </div>

    @if (MenuConfiguration.IsEnabled)
    {
        <footer class="footer">
            <!-- Flex container for the two sections -->
            <div class="footer-content">
                <!-- Left side of the footer -->
                <div class="footer-left">
                    <p>ZoCom AB</p>
                    <p>Telefon nummer: 08 45 631 71</p>
                    <p>Org.nr. 556861-3318</p>
                    <a href="https://www.zocom.com">Zocom</a>
                </div>

                <!-- Right side of the footer -->
                <div class="footer-right">
                    <p>Kom & Besök oss på något av våra kontor:</p>
                    <p>Stockholmskontoret:</p>
                    <p>Birger Jarlsgatan 58, 114 29 Stockholm</p>
                    <p>Göteborgskontoret:</p>
                    <p>Vallgatan 25, 411 16 Göteborg</p>
                </div>
            </div>

            <!-- Copyright centered at the bottom -->
            <div class="footer-copyright">
                <p>&copy; 2024 Code Monkeys</p>
            </div>
        </footer>
    }
</CascadingAuthenticationState>

@inject NavigationManager Navigation
@inject MenuConfigurationService MenuConfiguration

@code {
    protected override void OnInitialized()
    {
        MenuConfiguration.DataUpdated += StateHasChanged;
        base.OnInitialized();
    }

    public void Dispose()
    {
        MenuConfiguration.DataUpdated -= StateHasChanged;
    }
}
```

### **Explanation**
1. **`CascadingAuthenticationState`**: This wraps the entire layout to manage the authentication state for child components.
2. **Navigation and Footer**: If the `MenuConfiguration.IsEnabled` flag is true, the navigation menu and footer are displayed.
3. **Event Handling**: The `MenuConfigurationService` emits an event whenever the menu configuration changes (`DataUpdated`). The `StateHasChanged` method is called to update the layout. On component disposal, the event handler is removed to prevent memory leaks.
4. **Flex Layout for Footer**: The footer is designed using flexbox to separate the company details and office locations into two distinct sections.

This layout provides a solid structure for your application, combining dynamic menu rendering and a well-organized footer for a professional web experience.