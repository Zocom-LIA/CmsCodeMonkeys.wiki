# Namespace CodeMonkeys.CMS.Public.Shared.Configuration

## Overview

The CodeMonkeys.CMS.Public.Shared.Configuration namespace in the CodeMonkeys CMS project defines configurations for various entities used within the CMS application.  These configurations map entity classes to their corresponding database tables and specify data type constraints, relationships, and default values.

## Key Configurations

1. [Content Entity Configuration](Content-Entity-Configuration-in-CodeMonkeys-CMS-‐-CodeMonkeys.CMS.Public.Shared-‐-Configuration)

   - Configures the Content entity for the "Contents" table, defining properties like ContentType, Title, CreatedDate, LastModifiedDate, OrdinalNumber, and Color.
   - Establishes relationships between Content and Author and WebPage entities.
   - Implements a discriminator to handle different content types such as TextContent, ImageContent, and more.

2. [Content Item Entity Configuration](ContentItem-Configuration-in-CodeMonkeys-CMS-‐-CodeMonkeys.CMS.Public.Shared-‐-Configuration)

   - Configures the ContentItem entity, primarily focusing on the ContentId and ContentType properties.
   - Defines a relationship between ContentItem and Section entities, allowing content items to be associated with a specific section.

3. [Section Entity Configuration](Section-Configuration-in-CodeMonkeys-CMS-‐-CodeMonkeys.CMS.Public.Shared-‐-Configuration)

   - Configures the Section entity for the "Sections" table, defining properties like Name and WebPageId.
   - Establishes relationships:
   - Between Section and WebPage, allowing sections to belong to a specific web page.
   - Between Section and ContentItem, allowing sections to hold multiple content items.

4. [Web Page Entity Configuration](WebPage-Configuration-in-CodeMonkeys-CMS-‐-CodeMonkeys.CMS.Public.Shared-‐-Configuration)

   - Configures the WebPage entity for the "WebPages" table, defining properties like Title, CreatedDate, LastModifiedDate, and AuthorId.

## Entity Framework Integration

These configurations are likely used by Entity Framework Core, an Object-Relational Mapper (ORM), to map the entity classes to their corresponding database tables.  They specify how data is stored and retrieved from the database.

## Benefits of Configuration

- Declarative Approach: Configurations provide a clear and concise way to define entity mappings, improving code maintainability and readability.
- Data Validation: Configurations enforce data type constraints and default values, ensuring data consistency within the database.
- Relationships: Configurations define relationships between entities, simplifying data retrieval and manipulation in the application.

## Additional Resources

- Refer to the official Entity Framework Core documentation for more information on entity configurations: https://learn.microsoft.com/en-us/ef/core/
- Explore the source code of the CodeMonkeys.CMS.Public.Shared.Entities namespace for details on the defined entity classes.

This wiki page provides a basic understanding of the entity configurations within the CodeMonkeys.CMS.Public.Shared.Configuration namespace.  For a deeper understanding, consult the project's documentation and source code.