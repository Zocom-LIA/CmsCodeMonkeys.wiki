#### Overview

This code represents the **Startup Configuration** of the **CodeMonkeys CMS** application. It configures services, authentication, database, logging, and more. The configuration is built using ASP.NET Core's **WebApplicationBuilder** class and includes various services like authentication, dependency injection, logging, and database configuration.

---

### Key Components

#### **Logging**
```csharp
builder.Logging.AddConsole();
```
- Logging is configured to use the console. In the future, additional logging options, such as database storage, may be added.

#### **Services Configuration**

##### Razor Components
```csharp
builder.Services.AddRazorComponents()
    .AddInteractiveServerComponents();
```
- Adds Razor components and enables interactive server-side rendering.

##### AutoMapper
```csharp
builder.Services.AddAutoMapper(typeof(EntityProfiles).Assembly);
```
- Configures AutoMapper to use profiles defined in the **`EntityProfiles`** class for mapping entities to DTOs and vice versa.

##### Identity and Authentication
```csharp
builder.Services.AddAuthentication(options =>
{
    options.DefaultScheme = IdentityConstants.ApplicationScheme;
    options.DefaultSignInScheme = IdentityConstants.ExternalScheme;
})
    .AddIdentityCookies();

builder.Services.AddIdentityCore<User>(options => options.SignIn.RequireConfirmedAccount = true)
    .AddRoles<Role>()
    .AddEntityFrameworkStores<ApplicationDbContext>()
    .AddSignInManager()
    .AddRoleManager<RoleManager<Role>>()
    .AddDefaultTokenProviders();
```
- Configures authentication with ASP.NET Core Identity using **`IdentityConstants.ApplicationScheme`** for the main application and **`IdentityConstants.ExternalScheme`** for external authentication.
- Identity is set up for users (`User`) and roles (`Role`). The `SignInManager`, `RoleManager`, and token providers are added.

##### Database Configuration
```csharp
Action<DbContextOptionsBuilder> dbConfigFunction;
if (builder.Configuration["database"] == "inMemory")
{
    string databaseName = builder.Configuration["database_name"] ?? "Something";
    dbConfigFunction = (options) => options.UseInMemoryDatabase(databaseName);
}
else
{
    var connectionString = builder.Configuration.GetConnectionString("DefaultConnection") ?? throw new InvalidOperationException("Connection string 'DefaultConnection' not found.");
    dbConfigFunction = (options) => options.UseSqlServer(connectionString);
}
builder.Services.AddDbContextFactory<ApplicationDbContext>(dbConfigFunction);
```
- Configures the database based on the **`database`** setting. If the value is "inMemory", an in-memory database is used. Otherwise, the application uses SQL Server with a connection string from **`appsettings.json`**.

##### Email Sender
```csharp
builder.Services.AddSingleton<IEmailSender<User>, IdentityNoOpEmailSender>();
```
- Adds a no-operation email sender for handling email-related operations in Identity.

##### Scoped Services
```csharp
builder.Services.AddScoped<IContentItemService, ContentItemService>();
builder.Services.AddScoped<IContentService, ContentService>();
builder.Services.AddScoped<ISectionService, SectionService>();
// More scoped services...
```
- Various services are registered with the **Scoped** lifetime, including services for content management (`IContentService`, `IContentItemService`, etc.), sections (`ISectionService`), and site management (`ISiteService`).

##### Dependency Injection for Repositories
```csharp
builder.Services.AddScoped<IWebPageRepository, WebPageRepository>();
builder.Services.AddScoped<ISiteRepository, SiteRepository>();
builder.Services.AddScoped<IContentRepository, ContentRepository>();
builder.Services.AddScoped<IContentItemRepository, ContentItemRepository>();
builder.Services.AddScoped<ISectionRepository, SectionRepository>();
```
- Repositories for handling database operations are registered, including repositories for web pages (`IWebPageRepository`), sites (`ISiteRepository`), content (`IContentRepository`), and more.

---

### Middleware

#### Exception Handling
```csharp
if (app.Environment.IsDevelopment())
{
    app.UseMigrationsEndPoint();
}
else
{
    app.UseExceptionHandler("/Error", createScopeForErrors: true);
    app.UseHsts();
}
```
- In development, **Migrations EndPoint** is used for database migrations.
- In production, a custom error handler (`/Error`) is set up, and **HTTP Strict Transport Security (HSTS)** is enabled for added security.

#### HTTPS and Static Files
```csharp
app.UseHttpsRedirection();
app.UseStaticFiles();
```
- **HTTPS Redirection** forces all requests to use HTTPS.
- **Static Files Middleware** serves static files (CSS, JavaScript, images, etc.) to the client.

#### Authentication and Authorization
```csharp
app.UseAuthentication();
app.UseAuthorization();
```
- Configures the middleware for handling **Authentication** and **Authorization** throughout the application.

#### Razor Components and Identity
```csharp
app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode();

app.MapAdditionalIdentityEndpoints();
```
- Maps Razor components with interactive server-side rendering.
- Configures endpoints for **Identity** (such as login, logout, registration, etc.) using **`MapAdditionalIdentityEndpoints`**.

---

### Database Developer Page Exception Filter
```csharp
builder.Services.AddDatabaseDeveloperPageExceptionFilter();
```
- Adds detailed database-related exception handling during development to help with debugging database issues.

---

### Conclusion

This **Startup Configuration** for **CodeMonkeys CMS** sets up a robust foundation for a Blazor application with server-side Razor components, authentication, content management services, and more. It integrates various services, including identity management, database handling, and component rendering, to provide a fully functional web application environment.