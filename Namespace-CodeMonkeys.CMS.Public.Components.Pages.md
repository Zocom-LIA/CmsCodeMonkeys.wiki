# Namespace: CodeMonkeys.CMS.Public.Components.Pages

## Overview

The CodeMonkeys.CMS.Public.Components.Pages namespace contains a collection of Blazor pages that provide the user interface for various CMS functionalities. These pages are designed to be used within the CodeMonkeys CMS application and are often secured, requiring user authentication and authorization.

## Key Pages and Their Functions

- [Home Page](Blazor-Home-Page-‐-Role‐Based-Content-Display-‐-CodeMonkeys.CMS.Public-‐-Components-‐-pages)

  - Displays different content based on user authentication status.
  - For unauthorized users: Shows a welcome message or promotional content.
  - For authorized users: Provides information about the platform, its features, and CMS systems.

- [Create New Site Page](Blazor-Page-for-Creating-a-New-Site-‐-CodeMonkeys.CMS.Public-‐-Components-‐-pages-‐-sites)

  - Allows authorized users to create a new site.
  - Includes validation and error handling.
  - Redirects the user to the site's management page upon successful creation.

- [Create New Webpage Page](Blazor-Page-for-Creating-a-New-Webpage-‐-CodeMonkeys.CMS.Public-‐-Components-‐-pages-‐-sites-‐-webpages)

  - Allows authorized users to create a new webpage within a specific site.
  - Includes validation and error handling.
  - Redirects the user to the newly created webpage's edit page.

- [Delete Site Page](Blazor-Page-for-Deleting-a-Site-‐-CodeMonkeys.CMS.Public-‐-Components-‐-pages-‐-sites)

  - Allows authorized users to delete an existing site.
  - Requires confirmation and validation to prevent accidental deletion.
  - Redirects the user to the main sites overview page after deletion.

- [Delete Webpage Page](Blazor-Page-for-Deleting-a-Webpage-‐-CodeMonkeys.CMS.Public-‐-Components-‐-pages-‐-sites-‐-webpages)

  - Allows authorized users to delete an existing webpage.
  - Requires confirmation and validation to prevent accidental deletion.

- [Edit Site Page](Blazor-Page-for-Editing-a-Site-‐-CodeMonkeys.CMS.Public-‐-Components-‐-pages-‐-sites)

  - Allows authorized users to edit the details of an existing site.
  - Includes form validation and error handling.
  - Redirects the user to the site's webpage editing view after updating.

- [Edit Webpage Page](Blazor-Page-for-Editing-Web-Pages-‐-CodeMonkeys.CMS.Public-‐-Components-‐-pages-‐-sites-‐-webpages)

  - Allows authorized users to edit the content of an existing webpage.
  - Includes content management features like adding, editing, and deleting content items.

- [Manage Site Pages Page](Blazor-Page-for-Managing-Site-Pages-‐-CodeMonkeys.CMS.Public-‐-Components-‐-pages-‐-sites-‐-webpages)

  - Provides a list of webpages within a site, allowing users to create, edit, and delete pages.
  - Includes a user-friendly interface with dynamic content based on the available pages.

- [Manage Sites Page](Blazor-Page-for-Managing-Sites-‐-CodeMonkeys.CMS.Public-‐-Components-‐-pages-‐-sites)

  - Allows authorized users to manage all sites within the CMS.
  - Provides features for creating, editing, deleting, and previewing sites.
  - Includes profile management and template selection.

- [Display Page Visits Page](Blazor-Page:-Display-Page-Visits-‐-CodeMonkeys.CMS.Public-‐-Components-‐-pages)

  - Displays statistics about the number of visits to different pages.
  - Fetches data from the PageStatsService and renders it in a table format.

## Conclusion

The CodeMonkeys.CMS.Public.Components.Pages namespace houses a collection of essential Blazor pages that form the core user interface for managing and interacting with the CodeMonkeys CMS. These pages provide a user-friendly and efficient way to create, edit, and manage various aspects of the CMS, including sites, webpages, and content.

The pages are designed to be secure, robust, and user-friendly, with features like:

- Role-based access control: Ensures that only authorized users can perform specific actions.
- Data validation and error handling: Prevents invalid data entry and provides informative error messages.
- Dynamic content rendering: Adapts the UI based on the user's authentication state and the current context.
- Integration with backend services: Communicates with backend services to retrieve and update data.

By leveraging the power of Blazor, these pages provide a seamless and responsive user experience, enabling efficient content management and administration of the CodeMonkeys CMS.