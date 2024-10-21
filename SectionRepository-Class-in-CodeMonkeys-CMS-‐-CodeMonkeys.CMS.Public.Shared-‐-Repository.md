#### Overview

The **`SectionRepository`** class in **CodeMonkeys CMS** handles all database operations related to the **`Section`** entity. It implements the **`ISectionRepository`** interface and provides functionality for adding, updating, retrieving, and deleting sections. Additionally, it supports operations on section colors and section contents.

---

### Key Responsibilities

1. **Section Management**:
   - Create, update, delete, and retrieve **Section** entities and their associated content.

2. **Batch Operations**:
   - Supports adding and deleting multiple sections at once.

3. **Efficient Data Handling**:
   - Utilizes **Entity Framework** and **AutoMapper** for efficient data manipulation and database interactions.

---

### Constructor

```csharp
public SectionRepository(IDbContextFactory<ApplicationDbContext> contextFactory, IMapper mapper, ILogger<SectionRepository> logger)
    : base(contextFactory, mapper, logger)
{ }
```

- **Parameters**:
   - `contextFactory`: Factory for creating **DbContext** instances.
   - `mapper`: Used for mapping entities and DTOs (Data Transfer Objects).
   - `logger`: Logs events and errors related to **SectionRepository** operations.

---

### Methods

#### 1. **AddAsync**

```csharp
public Task AddAsync(IEnumerable<Section> sections, CancellationToken cancellation)
```

- **Description**: Adds multiple sections to the database.
- **Parameters**:
   - `sections`: A collection of **Section** entities to add.
   - `cancellation`: A cancellation token.
- **Returns**: A task that represents the asynchronous operation.

---

#### 2. **CreateSectionAsync (Overload 1)**

```csharp
public async Task<Section?> CreateSectionAsync(int webPageId, string name, CancellationToken cancellation = default)
```

- **Description**: Creates a new **Section** associated with a specific web page.
- **Parameters**:
   - `webPageId`: The ID of the web page to associate with the section.
   - `name`: The name of the section.
   - `cancellation` (optional): A cancellation token.
- **Returns**: The created **Section** entity.

---

#### 3. **CreateSectionAsync (Overload 2)**

```csharp
public async Task<Section?> CreateSectionAsync(Section section, CancellationToken cancellation = default)
```

- **Description**: Creates a new **Section**.
- **Parameters**:
   - `section`: The **Section** entity to create.
   - `cancellation` (optional): A cancellation token.
- **Returns**: The created **Section** entity.

---

#### 4. **DeleteSectionAsync**

```csharp
public async Task DeleteSectionAsync(int id, CancellationToken cancellation = default)
```

- **Description**: Deletes a section by its ID.
- **Parameters**:
   - `id`: The ID of the section to delete.
   - `cancellation` (optional): A cancellation token.

---

#### 5. **DeleteSectionsAsync**

```csharp
public Task DeleteSectionsAsync(IEnumerable<Section> sections, CancellationToken cancellation)
```

- **Description**: Deletes multiple sections from the database.
- **Parameters**:
   - `sections`: A collection of **Section** entities to delete.
   - `cancellation`: A cancellation token.

---

#### 6. **GetSectionAsync**

```csharp
public async Task<Section?> GetSectionAsync(int sectionId, CancellationToken cancellation = default)
```

- **Description**: Retrieves a section by its ID.
- **Parameters**:
   - `sectionId`: The ID of the section to retrieve.
   - `cancellation` (optional): A cancellation token.
- **Returns**: The retrieved **Section** entity, or null if not found.

---

#### 7. **GetSectionByNameAsync**

```csharp
public async Task<Section?> GetSectionByNameAsync(int webPageId, string name, CancellationToken cancellation)
```

- **Description**: Retrieves a section by its name and associated web page ID.
- **Parameters**:
   - `webPageId`: The ID of the web page associated with the section.
   - `name`: The name of the section.
   - `cancellation`: A cancellation token.
- **Returns**: The **Section** entity if found, otherwise null.

---

#### 8. **GetSectionsAsync**

```csharp
public async Task<Dictionary<int, Section>> GetSectionsAsync(int webPageId, CancellationToken cancellation = default)
```

- **Description**: Retrieves all sections for a specific web page.
- **Parameters**:
   - `webPageId`: The ID of the web page.
   - `cancellation` (optional): A cancellation token.
- **Returns**: A dictionary mapping section IDs to **Section** entities.

---

#### 9. **SaveSectionColorAsync**

```csharp
public async Task SaveSectionColorAsync(int sectionId, string color, CancellationToken cancellation)
```

- **Description**: Updates the color of a section.
- **Parameters**:
   - `sectionId`: The ID of the section.
   - `color`: The new color for the section.
   - `cancellation`: A cancellation token.

---

#### 10. **UpdateSectionAsync**

```csharp
public async Task<Section?> UpdateSectionAsync(Section section, CancellationToken cancellation = default)
```

- **Description**: Updates an existing section.
- **Parameters**:
   - `section`: The **Section** entity to update.
   - `cancellation` (optional): A cancellation token.
- **Returns**: The updated **Section** entity.

---

### Conclusion

The **`SectionRepository`** class in **CodeMonkeys CMS** provides an efficient and robust implementation for managing **Section** entities. It supports a range of operations including creating, updating, deleting, and retrieving sections, along with handling associated content. Through the use of **Entity Framework** and **AutoMapper**, the repository ensures optimal performance and ease of use in interacting with the database.