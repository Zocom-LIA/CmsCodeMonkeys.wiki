# Namespace CodeMonkeys.CMS.Public.Shared.Entities

## Overview

The `CodeMonkeys.CMS.Public.Shared.Entities` namespace defines the core entity classes used within the CodeMonkeys CMS application.These entities represent the data structures and relationships that form the foundation of the CMS.

## Key Entities

1. Content

Base class for various content types(`TextContent, ImageContent`, etc.).
Defines common properties like `ContentId, Title, ContentType, Body, CreatedDate, LastModifiedDate, OrdinalNumber, Author, WebPage`, and `Color`.
Implements `IEntity` and `IRenderable` interfaces for identification and rendering.
Includes a `RenderContent()` method for rendering content based on the specific content type.

2. ContentItem

Represents individual content items within a section.
Inherits from Content and adds properties like `SortOrder, Text, FontSize, TextColor, TextAlign, IsBold, IsItalic, FontFamily, IsDragging, LinkUrl, LinkDescription,` and `SectionId`.
Overrides `RenderContent()` to render content items with optional link functionality.

3. TextContent, ImageContent, VideoContent, LinkContent, FileContent, CodeContent, QuoteContent

Specific content types that inherit from Content and define additional properties relevant to their type.
For example, `ImageContent` has a `ImageUrl` property, while `LinkContent` has `LinkUrl` and `LinkDescription`.

4. Section

Represents a section within a web page.
Defines properties like `SectionId, Name, Color, WebPageId`, and `ContentItems`.
Implements `IEntity` and `IRenderable` for identification and rendering.
Includes a `RenderContent()` method to render the section and its content items.

5. Site

Represents a website within the CMS.
Defines properties like `SiteId, Name, CreatedDate, LastModifiedDate, Creator, LandingPage, and collections of WebPage, Menu,` and `Content`.
Implements `IEntity` for identification.

6. User

Represents a user within the CMS.
Extends `IdentityUser<Guid>` for user authentication.
Includes a collection of `WebPages` created by the user.

7. WebPage

Represents a web page within a site.
Defines properties like `WebPageId, Title, CreatedDate, LastModifiedDate, Site, Author`, and collections of `Content` and `Section`.
Implements `IEntity` for identification.

8. PageStats

1. Tracks page statistics, including page visits.

9. Menu

Represents a navigation menu within a site.
Defines properties like MenuId, Name, SiteId, and a collection of MenuItem.
Implements `IEntity` for identification.

10. MenuItem

Represents an item within a menu.
Defines properties like `MenuItemId, MenuId, WebPageId, Order`, and `LinkUrl`.
Implements `IEntity` for identification.

## Interfaces

1. IEntity: Defines a common interface for entities within the CMS, providing a `GetIdentifier()` method to retrieve the unique identifier of an entity.
2. `IRenderable`: Defines an interface for entities that can be rendered, providing a `RenderContent()` method to generate the HTML representation of the entity.
3. `IConfigurable`: A marker interface used to indicate that an entity can be configured or customized.

## Relationships

The entity classes have relationships defined to represent how they are connected within the CMS. For example:

- A `Site` can have multiple WebPages.
- A `WebPage` can have multiple Sections and Content items.
- A `Section` can have multiple ContentItems.
- A `ContentItem` can be of various types (e.g., `TextContent, ImageContent`).

## Additional Notes

- The `ContentItem` class includes additional properties for content editing and formatting, such as SortOrder, FontSize, TextColor, TextAlign, IsBold, IsItalic, FontFamily, and IsDragging.
- The `Content` class uses a discriminator to differentiate between different content types.
- The `Section` class includes a RenderContent() method to render its content items.
- The `Menu` and `MenuItem` classes are used for managing navigation menus within the CMS.
