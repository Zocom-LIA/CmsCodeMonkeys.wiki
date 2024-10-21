#### Overview

The **`ContentConfiguration`** class in **CodeMonkeys CMS** is responsible for defining how the **`Content`** entity is mapped to the database. This configuration includes the setup for primary keys, required fields, relationships with other entities, and the use of a discriminator for different types of content. It implements the **`IEntityTypeConfiguration<Content>`** interface, which allows it to provide custom configurations.

---

### Class Details

#### `ContentConfiguration` Class

This class provides detailed configuration for the **`Content`** entity, which is a core part of CodeMonkeys CMS. It sets up properties, relationships, and inheritance using discriminators to handle different content types like text, image, video, and more.

##### Class Declaration:

```csharp
public class ContentConfiguration : IEntityTypeConfiguration<Content>
{
    public void Configure(EntityTypeBuilder<Content> builder)
    {
        builder.ToTable("Contents");

        builder.HasKey(content => content.ContentId);

        builder.Property(c => c.ContentType).IsRequired();
        builder.Property(content => content.Title)
            .IsRequired()
            .HasMaxLength(100);

        builder.Property(site => site.CreatedDate)
            .IsRequired()
            .HasDefaultValueSql("GETUTCDATE()");

        builder.Property(site => site.LastModifiedDate)
            .IsRequired()
            .HasDefaultValueSql("GETUTCDATE()");

        builder.Property(content => content.OrdinalNumber)
            .IsRequired();

        builder.Property(content => content.Color)
            .IsRequired()
            .HasMaxLength(7)
            .HasDefaultValue("#1e1e1e");

        builder.HasOne(content => content.Author)
            .WithMany()
            .HasForeignKey(content => content.AuthorId);

        builder.HasOne(content => content.WebPage)
            .WithMany()
            .HasForeignKey(content => content.WebPageId);

        builder.HasDiscriminator<string>("ContentType")
            .HasValue<TextContent>(nameof(TextContent))
            .HasValue<ImageContent>(nameof(ImageContent))
            .HasValue<VideoContent>(nameof(VideoContent))
            .HasValue<LinkContent>(nameof(LinkContent))
            .HasValue<CodeContent>(nameof(CodeContent))
            .HasValue<FileContent>(nameof(FileContent))
            .HasValue<QuoteContent>(nameof(QuoteContent));
    }
}
```

---

### Key Features

1. **Table Mapping**:
   - The **`Content`** entity is mapped to a database table named **`Contents`** using the **`ToTable`** method.

2. **Primary Key**:
   - The **`ContentId`** property is designated as the primary key using the **`HasKey`** method.

3. **Required Properties**:
   - Several properties are marked as required using the **`IsRequired`** method:
     - **`ContentType`**
     - **`Title`** (with a maximum length of 100 characters)
     - **`CreatedDate`** (with a default value of the current UTC date)
     - **`LastModifiedDate`** (with a default value of the current UTC date)
     - **`OrdinalNumber`**
     - **`Color`** (with a default value of `#1e1e1e` and a maximum length of 7 characters)

4. **Relationships**:
   - **`Author`**: A one-to-many relationship is defined between **`Author`** and **`Content`**. Each **`Content`** is associated with a single author.
   - **`WebPage`**: A similar one-to-many relationship is defined between **`WebPage`** and **`Content`**, where each **`Content`** belongs to a specific **`WebPage`**.

5. **Discriminator for Content Types**:
   - The **`HasDiscriminator`** method is used to differentiate between various types of content. This enables inheritance and the mapping of different content types such as:
     - **TextContent**
     - **ImageContent**
     - **VideoContent**
     - **LinkContent**
     - **CodeContent**
     - **FileContent**
     - **QuoteContent**

---

### Property Configurations

#### `ContentId`

- **Type**: **`int`**
- **Primary Key**: Yes
- **Description**: Unique identifier for each content entity.

#### `ContentType`

- **Type**: **`string`**
- **Required**: Yes
- **Description**: Specifies the type of content (text, image, video, etc.).

#### `Title`

- **Type**: **`string`**
- **Required**: Yes
- **Max Length**: 100 characters
- **Description**: The title of the content.

#### `CreatedDate` & `LastModifiedDate`

- **Type**: **`DateTime`**
- **Required**: Yes
- **Default Value**: **`GETUTCDATE()`**
- **Description**: Tracks when the content was created and last modified.

#### `OrdinalNumber`

- **Type**: **`int`**
- **Required**: Yes
- **Description**: Represents the position/order of the content.

#### `Color`

- **Type**: **`string`**
- **Required**: Yes
- **Max Length**: 7 characters
- **Default Value**: **`#1e1e1e`**
- **Description**: Stores the color associated with the content.

---

### Relationships

#### `Author` to `Content` (One-to-Many)

Each **`Content`** is associated with a single **`Author`** entity. This is defined with the **`HasOne`** method:

```csharp
builder.HasOne(content => content.Author)
    .WithMany()
    .HasForeignKey(content => content.AuthorId);
```

#### `WebPage` to `Content` (One-to-Many)

Each **`Content`** belongs to a specific **`WebPage`** entity:

```csharp
builder.HasOne(content => content.WebPage)
    .WithMany()
    .HasForeignKey(content => content.WebPageId);
```

---

### Conclusion

The **`ContentConfiguration`** class defines essential database mappings and constraints for the **`Content`** entity. It ensures proper data structure by setting up required fields, relationships between entities like **`Author`** and **`WebPage`**, and uses a discriminator to handle different content types within CodeMonkeys CMS. This configuration is a critical part of maintaining the integrity of content data within the system.