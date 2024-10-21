#### Overview

The **`EntityProfiles`** class in **CodeMonkeys CMS** is responsible for defining object-to-object mappings using **AutoMapper**. This profile maps various entity models, such as **`Content`** and **`WebPage`**, to corresponding Data Transfer Objects (DTOs), such as **`ContentDto`** and **`WebPageDto`**. By configuring these mappings, the **`EntityProfiles`** class ensures that data is correctly transferred between different layers of the application while abstracting complex entity relationships.

---

### Key Responsibilities

1. **Object-to-Object Mapping**:
   - Maps entity models to DTOs using **AutoMapper**.
   - Handles complex object mappings, including nullable properties and nested objects.

2. **AutoMapper Profile**:
   - Inherits from **`Profile`** in **AutoMapper** to define mappings.
   - Encapsulates all the mappings for the **CodeMonkeys CMS** project.

---

### Constructor

The **`EntityProfiles`** class has two constructors:

```csharp
public EntityProfiles() { }
public EntityProfiles(string profileName) : base(profileName) { }
```

- **Default Constructor**: Used when no specific profile name is required.
- **Parameterized Constructor**: Allows for assigning a profile name when initializing the profile.

---

### CreateMappings Method

The `CreateMappings` method defines the mappings between entities and their corresponding DTOs:

```csharp
public void CreateMappings()
{
    // Mapping Content to ContentDto
    CreateMap<Content, ContentDto>()
        .ForMember(
            dest => dest.Author,
            opt => opt.MapFrom(src => src.Author == null ? null : new AuthorDto
            {
                Id = src.AuthorId ?? Guid.Empty,
                Name = src.Author!.UserName ?? string.Empty,
                Email = src.Author!.Email ?? string.Empty
            }));

    // Mapping WebPage to WebPageDto
    CreateMap<WebPage, WebPageDto>()
        .ForMember(
            dest => dest.Author,
            opt => opt.MapFrom(src => src.Author == null ? null : new AuthorDto
            {
                Id = src.AuthorId ?? Guid.Empty,
                Name = src.Author!.UserName ?? string.Empty,
                Email = src.Author!.Email ?? string.Empty
            }))
        .ForMember(
            dest => dest.Contents,
            opt => opt.MapFrom(src => src.Contents));
}
```

---

### Mapping Details

#### 1. **Content to ContentDto Mapping**

```csharp
CreateMap<Content, ContentDto>()
    .ForMember(
        dest => dest.Author,
        opt => opt.MapFrom(src => src.Author == null ? null : new AuthorDto
        {
            Id = src.AuthorId ?? Guid.Empty,
            Name = src.Author!.UserName ?? string.Empty,
            Email = src.Author!.Email ?? string.Empty
        }));
```

- **Purpose**: Maps a **`Content`** entity to a **`ContentDto`** object.
- **Author Mapping**: If the **`Author`** of the **`Content`** is `null`, the **`Author`** in **`ContentDto`** will also be `null`. Otherwise, it maps to **`AuthorDto`**.
- **AuthorDto Mapping**:
   - Maps the **AuthorId** (if available) to the **Id** in **`AuthorDto`**.
   - Maps the **UserName** and **Email** from the **Author** to the corresponding fields in **`AuthorDto`**.

#### 2. **WebPage to WebPageDto Mapping**

```csharp
CreateMap<WebPage, WebPageDto>()
    .ForMember(
        dest => dest.Author,
        opt => opt.MapFrom(src => src.Author == null ? null : new AuthorDto
        {
            Id = src.AuthorId ?? Guid.Empty,
            Name = src.Author!.UserName ?? string.Empty,
            Email = src.Author!.Email ?? string.Empty
        }))
    .ForMember(
        dest => dest.Contents,
        opt => opt.MapFrom(src => src.Contents));
```

- **Purpose**: Maps a **`WebPage`** entity to a **`WebPageDto`** object.
- **Author Mapping**: Similar to **ContentDto**, maps the **Author** of the **WebPage** to **`AuthorDto`**.
- **Contents Mapping**: Maps the **`Contents`** collection from **`WebPage`** to **`WebPageDto`**.

---

### Conclusion

The **`EntityProfiles`** class in **CodeMonkeys CMS** provides the object-to-object mappings needed for the conversion of entities to DTOs and vice versa. Using **AutoMapper**, this class simplifies the process of transforming complex entities with nested properties, such as **Authors** and **Contents**, into lightweight DTOs that can be used for data transfer in the application.