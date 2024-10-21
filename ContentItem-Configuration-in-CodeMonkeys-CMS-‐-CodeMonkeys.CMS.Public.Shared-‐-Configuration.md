#### Overview

The **`ContentItemConfiguration`** class in **CodeMonkeys CMS** defines how the **`ContentItem`** entity is mapped to the database schema. This class implements the **`IEntityTypeConfiguration<ContentItem>`** interface, providing custom configurations for the **`ContentItem`** entity to ensure proper database structure and relationships.

---

### Class Details

#### `ContentItemConfiguration` Class

This class configures essential properties and relationships for the **`ContentItem`** entity, including primary key setup and required fields.

##### Class Declaration:

```csharp
public class ContentItemConfiguration : IEntityTypeConfiguration<ContentItem>
{
    public void Configure(EntityTypeBuilder<ContentItem> builder)
    {
        builder.HasKey(ci => ci.ContentId);
        builder.Property(ci => ci.ContentType).IsRequired();
        builder.HasOne(ci => ci.Section).WithMany(s => s.ContentItems).HasForeignKey(ci => ci.SectionId);
    }
}
```

---

### Key Features

1. **Primary Key Configuration**:
   - The **`ContentId`** is set as the primary key for the **`ContentItem`** entity using the **`HasKey`** method.

2. **Required Fields**:
   - The **`ContentType`** property is marked as required using the **`IsRequired`** method.

3. **Relationships**:
   - A **one-to-many** relationship is configured between **`Section`** and **`ContentItem`**. Each **`Section`** can have multiple **`ContentItems`**, while each **`ContentItem`** belongs to a single **`Section`**.

---

### Property Configurations

#### `ContentId`

- **Type**: **`int`**
- **Primary Key**: Yes
- **Description**: Represents the unique identifier for each **`ContentItem`** entity.

#### `ContentType`

- **Type**: **`string`**
- **Required**: Yes
- **Description**: Specifies the type of content (e.g., text, image, video, etc.) for the **`ContentItem`** entity.

---

### Relationships

#### `Section` to `ContentItem` (One-to-Many)

Each **`Section`** can have multiple **`ContentItems`**, while each **`ContentItem`** belongs to a single **`Section`**. The **`SectionId`** is the foreign key in the **`ContentItem`** entity.

```csharp
builder.HasOne(ci => ci.Section)
    .WithMany(s => s.ContentItems)
    .HasForeignKey(ci => ci.SectionId);
```

This relationship ensures that **`ContentItem`** entities are linked to their respective **`Section`**, facilitating navigation between the two entities.

---

### Conclusion

The **`ContentItemConfiguration`** class is responsible for configuring how **`ContentItem`** entities are represented in the database. It defines the primary key, required properties, and the relationship between **`ContentItem`** and **`Section`**. This configuration ensures proper data structure and relationships in the database, helping to maintain data integrity within the CodeMonkeys CMS system.