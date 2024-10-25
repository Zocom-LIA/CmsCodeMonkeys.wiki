# CodeMonkeys.CMS.Public.Layout

## **MainLayout**

### **Overview**

The `MainLayout` component provides the foundational layout for your CodeMonkeys CMS application. It establishes the overall structure, incorporating a navigation menu, main content area, and a footer. The component leverages `CascadingAuthenticationState` to manage user authentication throughout the layout.

### **Key Components**

1. **Navigation Menu:**
   * Conditionally rendered based on the `MenuConfiguration.IsEnabled` setting.
   * Displays a dynamic menu based on the user's authentication state.
2. **Main Content:**
   * Renders the primary content of the page within the `<main>` tag.
3. **Footer:**
   * Displays company details on the left side.
   * Shows office locations on the right side.
   * Includes a centered copyright notice.

## **NavMenu**

### **Overview**

The `NavMenu` component provides a navigation bar with dynamic menu entries based on the user's authentication state. It includes a logout button for authenticated users.

### **Key Components**

1. **Dynamic Menu Entries:** The menu displays different entries based on whether the user is authenticated.
2. **Logout Form:** A logout button is available for authenticated users, which submits a form to log out the user.
3. **Customizable Menu:** The menu entries are injected from a `MenuConfigurationService`, allowing for dynamic updates.
