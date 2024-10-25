# Namespace: CodeMonkeys.CMS.Public.Components

## Overview

The CodeMonkeys.CMS.Public.Components namespace within the CodeMonkeys.CMS.Public project houses a collection of reusable Blazor components that form the building blocks of the content management system. These components provide essential functionalities and UI elements for creating and managing various aspects of the CMS.

## Key Components and Their Functions

- [Account UI](https://github.com/Zocom-LIA/CmsCodeMonkeys/wiki/Namespace-CodeMonkeys.CMS.Public.Components.Account):
  - Account.Manage: Handles user account management tasks such as profile editing, password changes, and two-factor authentication.
  - Account.Pages: Contains Blazor pages related to user accounts, including login, registration, and password recovery.
  - Account.Shared: Provides shared components or services used across user account management features.

- [Layout Components](Namespace-CodeMonkeys.CMS.Public.Components.Layout):
  Defines the overall structure and layout of the CMS application, including headers, navigation menus, and footers.

- [Shared Components](Namespace-CodeMonkeys.CMS.Public.Components.Shared):
Reusable components that are shared across different parts of the CMS, providing common UI elements or functionalities.
- [Shared UI Components](Namespace-CodeMonkeys.CMS.Public.Components.Shared.Ui):
Components that focus on user interface elements, including modal dialogs, confirmation popups, and other interactive elements.

## CMS-Specific Pages

Contains Blazor pages that implement specific CMS functionalities, such as creating new sites, editing web pages, and managing content.
- [HTML Template with Bootstrap and Blazor Integration](HTML-Template-with-Bootstrap-and-Blazor-Integration-in-CodeMonkeys-CMS-‐-CodeMonkeys.CMS.Public-‐-App.razor)
- [Blazor Router Configuration with Authorization](Blazor-Router-Configuration-with-Authorization-in-CodeMonkeys-CMS-‐-CodeMonkeys.CMS.Public-‐-Routes)

## How to Use Components

1. Import the Namespace: In your Blazor component, import the CodeMonkeys.CMS.Public.Components namespace using the @using directive.
   Reference Components: Use the component's tag to reference it in your Razor markup. For example, to use the Login component:
2. Razor CSHTML

```blazor
<Login />
```

3. Pass Parameters: If the component requires parameters, pass them using attributes within the tag. For example:

```blazor
<ModalDialog Title="Confirmation" Message="Are you sure you want to delete this item?" />
```

## Customization and Extension

Many components in this namespace can be customized or extended to suit specific requirements. You can:

- **Override Methods**: Override virtual or abstract methods in the component to provide custom behavior.
- **Modify Properties**: Change the values of properties to alter the component's appearance or functionality.
- **Create Custom Components**: Build new components based on existing ones to add new features or functionality.

## Best Practices

Follow the naming conventions and guidelines provided in the CodeMonkeys.CMS.Public documentation.
Use components effectively to avoid code duplication and maintain a consistent user experience.
Test your components thoroughly to ensure they function as expected.

## Additional Resources

- Refer to the official [CodeMonkeys.CMS.Public](https://github.com/Zocom-LIA/CmsCodeMonkeys/wiki/Overview-CodeMonkeys.CMS.Public) documentation for detailed information and examples.
- Explore the source code of the components to understand their implementation and customization possibilities.

By leveraging the components in CodeMonkeys.CMS.Public.Components, you can efficiently build and customize your CMS applications, creating a seamless and user-friendly experience.