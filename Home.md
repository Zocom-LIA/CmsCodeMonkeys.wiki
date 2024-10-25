# CodeMonkeys.CMS.Public: Your Blazor-Powered CMS Solution

Welcome to the CodeMonkeys CMS wiki, your central hub for all project-related documentation and reference materials. The CodeMonkeys CMS is a modular, scalable content management system designed to streamline web development with Blazor and .NET technologies. It features a variety of components and services aimed at offering flexibility and ease of use for developers building modern web applications.

This wiki will guide you through the core namespaces and components of the CodeMonkeys CMS, explaining the structure, functionality, and how to integrate each part into your project. Below is an overview of the key namespaces and their corresponding sections, with links to detailed documentation for each.

## Overview

### Key Features

- **Component-Based Architecture**: Organized into clearly defined namespaces, CodeMonkeys CMS offers pre-built Blazor components, including page templates, user management components, and layout elements, allowing developers to plug and play or modify components as needed.
- **User Account Management**: Includes features for authentication, account creation, and profile management with customizable Blazor components under the Account namespace, which can be easily integrated or extended for user-specific needs.
- **Layout and Design Options**: Provides various layout components to simplify UI structuring, ensuring a consistent look and feel while maintaining customization flexibility for different sections of the application.
- **Shared Resources and Services**: Includes reusable services and shared components, such as authentication and data services, enabling developers to maintain clean, organized code and reduce redundancy.
- **Modularity and Scalability**: Built with modularity in mind, the CMS can serve as a starting point for small projects or be scaled up for larger applications, adapting to evolving business needs.

## Project Structure and Documentation Links

- [Overview CodeMonkeys.CMS.Public](Overview-CodeMonkeys.CMS.Public)

This is the primary namespace for the public-facing elements of the CMS. It includes various components, services, and shared resources that form the foundation of the system.

- [CodeMonkeys.CMS.Public.Components](Namespace-CodeMonkeys.CMS.Public.Components)

  - [CodeMonkeys.CMS.Public.Components.Account](Namespace-CodeMonkeys.CMS.Public.Components.Account)

    This namespace contains Blazor components used for managing user accounts, such as login, registration, and profile management. It is modified from Blazor components that was scaffolded with ASP.NET Core Identity. 

  - [CodeMonkeys.CMS.Public.Components.Layout](Namespace-CodeMonkeys.CMS.Public.Components.Layout)

    Contains Blazor layout components responsible for the overall application layout, such as headers, navigation bars, and footers.
Pages: This namespace likely contains Blazor pages specific to the CMS functionality (e.g., page for creating new sites, editing existing pages).

  - [CodeMonkeys.CMS.Public.Components.Pages](Namespace-CodeMonkeys.CMS.Public.Components.Pages)

    Contains Blazor pages designed for page-level functionalities within the CMS (e.g., page for creating new sites, editing existing pages).

  - [CodeMonkeys.CMS.Public.Components.Shared](Namespace-CodeMonkeys.CMS.Public.Components.Shared)

    Common reusable Blazor components across the system, such as headers, footers, or other UI elements.

- [CodeMonkeys.CMS.Public.Shared](Namespace-CodeMonkeys.CMS.Public.Shared)

Shared utilities, constants, and helper methods used across the CMS.

  - [CodeMonkeys.CMS.Public.Shared.Configuration](Namespace-CodeMonkeys.CMS.Public.Shared.Configuration): Contains configuration files for the application or database.
  - [CodeMonkeys.CMS.Public.Shared.DTOs](Namespace-CodeMonkeys.CMS.Public.Shared.DTOs): Contains Data Transfer Objects used to transfer data between different parts of the application.
  - [CodeMonkeys.CMS.Public.Shared.Data](Namespace-CodeMonkeys.CMS.Public.Shared.Data): Contains classes or methods for data access or manipulation.
  - [CodeMonkeys.CMS.Public.Shared.Entities](Namespace-CodeMonkeys.CMS.Public.Shared.Entities): Contains entity classes that represent data models (e.g., User, Site, Content).
  - [CodeMonkeys.CMS.Public.Shared.Extensions](Namespace-CodeMonkeys.CMS.Public.Shared.Extensions): Contains custom extensions to existing classes or libraries for added functionality.
  - [CodeMonkeys.CMS.Public.Shared.Migrations](Namespace-CodeMonkeys.CMS.Public.Shared.Migrations): Contains files for database migrations if the CMS uses a database for storage.
  - [CodeMonkeys.CMS.Public.Shared.Profiles](Namespace-CodeMonkeys.CMS.Public.Shared.Profiles): Contains AutoMapper profiles for mapping data between different representations (e.g., DTOs to Entities).
  - [CodeMonkeys.CMS.Public.Shared.Repository](Namespace-CodeMonkeys.CMS.Public.Shared.Repository): Contains classes responsible for interacting with the data source (e.g., database).
  - [CodeMonkeys.CMS.Public.Shared.Services](Namespace-CodeMonkeys.CMS.Public.Shared.Services): Contains services used throughout the CMS application (e.g., site service, content service).
