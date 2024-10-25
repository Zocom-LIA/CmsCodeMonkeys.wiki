# Namespace CodeMonkeys.CMS.Public.Shared.Data

## Overview

The CodeMonkeys.CMS.Public.Shared.Data namespace encapsulates the core data access layer for the CodeMonkeys CMS application. This namespace houses two key classes:

- `ApplicationDbContext`: Provides the primary interface between the application and the underlying database.
- `ApplicationDbContextFactory` (New!): Facilitates database context creation during development and migrations.

## ApplicationDbContext Class

The ApplicationDbContext class inherits from IdentityDbContext<User, Role, Guid>, indicating its integration with ASP.NET Core Identity for user authentication.  It implements the IDisposable interface for proper resource management.

### Key Responsibilities

- **Database Connection**: Establishes a connection to the database using the provided DbContextOptions.
- **Logging**: Leverages an injected ILogger instance for potential database-related logging.
- **Database Schema Definition**: Defines database tables through exposed DbSet properties, corresponding to various entities within the CMS.
- **Entity Sets**: Provides access to database tables for entities like PageStats, Site, WebPage, Content, Menu, ContentItem, Section, and different content type entities (TextContent, ImageContent, etc.).
- **Relationship Configuration**: Establishes data relationships between entities using OnModelCreating. For example, it configures one-to-many and one-to-one relationships between Site and WebPage entities.
- **Identity Integration**: Manages user authentication data through the inherited IdentityDbContext functionality.
- **Resource Management**: Implements Dispose for proper cleanup of database connections and resources.

### Benefits of Using ApplicationDbContext

- **Centralized Data Access**: Provides a central point for interacting with the database, simplifying data access logic throughout the application.
- **Entity Framework Integration**: Leveraging Entity Framework Core simplifies database interactions and object-relational mapping.
- **Data Relationship Management**: Clearly defines relationships between entities, ensuring data consistency and integrity.
- **Identity Integration**: Integrates seamlessly with ASP.NET Core Identity for user authentication management.

## ApplicationDbContextFactory Class

The `ApplicationDbContextFactory` class implements the IDesignTimeDbContextFactory<ApplicationDbContext> interface. This interface is specifically used during development (e.g., with migrations) to create instances of the ApplicationDbContext class.

## Key Responsibilities

- **Development-Time Context Creation**: Provides a mechanism to create ApplicationDbContext instances during development activities like running migrations or interacting with the database through tools.
- **Configuration Retrieval**: Uses ConfigurationBuilder to read configuration settings from the appsettings.json file located two folders above the current working directory (assuming a typical project structure).
- **Connection String Handling**:
Attempts to retrieve the connection string from the environment variable "DB_CONNECTION_STRING".
If the environment variable is not set, it falls back to reading the connection string named "DefaultConnection" from appsettings.json.
Throws an InvalidOperationException if no connection string is found.
- **Database Provider Setup**: Uses the retrieved connection string to configure the DbContextOptionsBuilder to use SQL Server as the database provider.
Logger Creation: Creates a logger instance using LoggerFactory for potential database-related logging during development activities.
- **DbContext Instance Creation**: Returns a newly created ApplicationDbContext instance using the configured options and logger.

## Benefits of Using ApplicationDbContextFactory

- **Development-Friendly**: Simplifies database context creation during development, especially when working with migrations.
- **Centralized Configuration**: Allows managing database connection strings in a central location (appsettings.json).
- **Robust Error Handling**: Ensures a valid connection string is available for database operations.

## Additional Resources

- Refer to the official Entity Framework Core documentation for more information on `IDesignTimeDbContextFactory`: [DbContext Creation](https://learn.microsoft.com/en-us/ef/core/cli/dbcontext-creation)
- Consult the ASP.NET Core documentation for details on configuration and environment variables: [Learn ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/?view=aspnetcore-8.0)