# Namespace: CodeMonkeys.CMS.Public.Components.Shared

## Overview

The CodeMonkeys.CMS.Public.Components.Shared namespace houses a collection of reusable Blazor components that provide essential functionalities and UI elements for the CodeMonkeys CMS. These components offer shared functionality across the application and can be easily integrated into other parts of the CMS.

## Key Components

- [AuthenticationBaseComponent](AuthenticationBaseComponent-in-CodeMonkeys-CMS-‐-CodeMonkeys.CMS.Public-‐-Shared)
- [BaseComponent](BaseComponent-in-CodeMonkeys-CMS-‐-CodeMonkeys.CMS.Public-‐-Shared)
- [ContentBaseComponent](ContentBaseComponent-in-CodeMonkeys-CMS-‐-CodeMonkeys.CMS.Public-‐-Shared)
- [SitesEditor Component](SitesEditor-Component-in-CodeMonkeys-CMS-‐-CodeMonkeys.CMS.Public-‐-Shared)
- [UserViewer Component](UserViewer-Component-in-CodeMonkeys-CMS-‐-CodeMonkeys.CMS.Public-‐-Shared)
- [VisitorViewer Component](VisitorViewer-Component-in-CodeMonkeys-CMS-‐-CodeMonkeys.CMS.Public-‐-Shared)

## How to Use

To use these components in your Blazor applications, you can import the namespace and reference the components in your Razor markup. For example:

```Razor
@using CodeMonkeys.CMS.Public.Components.Shared

<AuthenticationBaseComponent>
    <AuthorizedContext>
        <ComponentA />
    </AuthorizedContext>
</AuthenticationBaseComponent>
```

## Customization

Many of these components can be customized to suit specific requirements. You can override methods, modify properties, or create custom components based on the existing ones.

## Best Practices

- Follow the naming conventions and guidelines provided in the CodeMonkeys.CMS.Public documentation.
- Use components effectively to avoid code duplication and maintain a consistent user experience.
- Test your components thoroughly to ensure they function as expected.

## Additional Resources

- Refer to the official CodeMonkeys.CMS.Public documentation for detailed information and examples.
- Explore the source code of the components to understand their implementation and customization possibilities.