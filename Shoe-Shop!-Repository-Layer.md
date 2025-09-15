# Repository Layer - Shoe Inventory Management System

## Learning Objectives
By the end of this lesson, students will understand:
- Data access layer for inventory management systems
- Entity Framework Core for complex business relationships
- Database design for inventory operations (purchase orders, pull-outs)
- Modern approach: Using DbContext directly (no repository abstraction)
- Domain modeling for inventory entities
- Data annotations vs validation annotations distinction
- LINQ and async/await in inventory operations
- Database migrations and seeding inventory data
- Performance considerations in inventory data access

---

## Lesson 1: Introduction to Data Access Layer

### 1.1 What is a Data Access Layer?

The **Data Access Layer (DAL)** is responsible for all communication between your inventory management application and the database. It handles complex inventory operations including purchase orders, stock pull-outs, and supplier management.

#### Key Responsibilities:
- **Data Persistence**: Saving data to storage
- **Data Retrieval**: Fetching data from storage  
- **Data Mapping**: Converting between database records and application objects
- **Connection Management**: Handling database connections efficiently
- **Transaction Management**: Ensuring data consistency

#### Why Separate Data Access?
```
Without Separation:
Controller → Direct Database Calls → Database
❌ Tight coupling
❌ Hard to test
❌ Code duplication
❌ No abstraction

With Data Access Layer:
Controller → Service → Repository → Database
✅ Loose coupling
✅ Easy to test
✅ Code reuse
✅ Clear abstraction
```

### 1.2 Data Access Patterns

#### 1. Active Record Pattern
```csharp
public class Shoe
{
    public int Id { get; set; }
    public string Name { get; set; }
    
    // Data access methods in the model itself
    public void Save() { /* database save logic */ }
    public static Shoe FindById(int id) { /* database query logic */ }
}
```
**Pros**: Simple for basic CRUD
**Cons**: Tight coupling, hard to test

#### 2. Repository Pattern (Traditional Approach)
```csharp
public interface IShoeRepository
{
    Task<Shoe> GetByIdAsync(int id);
    Task<IEnumerable<Shoe>> GetAllAsync();
    Task<Shoe> CreateAsync(Shoe shoe);
}

public class ShoeRepository : IShoeRepository
{
    // Implementation separates data access from business logic
}
```
**Pros**: Testable, flexible, clean separation
**Cons**: More code to write, additional abstraction layer

#### 3. Direct DbContext Usage ⭐ (Modern Approach - Our Choice)
```csharp
// EF Core's DbContext IS ALREADY A REPOSITORY!
public class ShoeShopDbContext : DbContext
{
    // Inventory entities
    public DbSet<Shoe> Shoes { get; set; }
    public DbSet<ShoeColorVariation> ShoeColorVariations { get; set; }
    public DbSet<PurchaseOrder> PurchaseOrders { get; set; }
    public DbSet<PurchaseOrderItem> PurchaseOrderItems { get; set; }
    public DbSet<StockPullOut> StockPullOuts { get; set; }
    public DbSet<Supplier> Suppliers { get; set; }
    
    // Repository methods built-in: Add(), Update(), Remove(), Find(), Where(), Include(), etc.
    // SaveChanges() = Unit of Work pattern
}

// Service uses DbContext directly for inventory operations
public class InventoryService : IInventoryService
{
    private readonly ShoeShopDbContext _context;
    
    public async Task<IEnumerable<ShoeDto>> GetLowStockShoesAsync()
    {
        var lowStockShoes = await _context.ShoeColorVariations
            .Include(scv => scv.Shoe)
            .Where(scv => scv.StockQuantity <= scv.ReorderLevel)
            .Select(scv => scv.Shoe)
            .ToListAsync();
        return lowStockShoes.Select(MapToDto);
    }
}
```
**Pros**: Less boilerplate, full EF Core features, simpler architecture
**Cons**: Tightly coupled to EF Core (but that's usually fine)

💡 **Modern Recommendation**: Use DbContext directly unless you need to abstract multiple data sources.

#### 3. Data Mapper Pattern
Uses a separate mapper class to convert between domain objects and database records.

---

## Lesson 2: Inventory Management Database Design

### 2.1 Inventory System Requirements

Our inventory management system needs to handle:
- **Shoes & Variations**: Products with different colors and stock levels
- **Purchase Orders**: Ordering new inventory from suppliers
- **Stock Pull-Outs**: Removing inventory with reasons (damaged, returned, promotional)
- **Suppliers**: Managing vendor information
- **Users**: Admin, Manager, Staff roles

### 2.2 Complete Database Schema

```sql
-- Core inventory tables
Shoes: Id, Name, Brand, Cost, Price, Description, ImageUrl, IsActive, CreatedDate

ShoeColorVariations: Id, ShoeId, ColorName, HexCode, StockQuantity, ReorderLevel, IsActive

-- Purchase order system
PurchaseOrders: Id, OrderNumber, SupplierId, OrderDate, ExpectedDate, Status, TotalAmount

PurchaseOrderItems: Id, PurchaseOrderId, ShoeColorVariationId, QuantityOrdered, QuantityReceived, UnitCost

Suppliers: Id, Name, ContactEmail, ContactPhone, Address, IsActive

-- Pull-out system  
StockPullOuts: Id, ShoeColorVariationId, Quantity, Reason, ReasonDetails, RequestedBy, ApprovedBy, PullOutDate, Status

-- User management
Users: AspNetCore Identity tables + FirstName, LastName, Role
```

---

## Lesson 3: Domain Modeling Fundamentals

### 2.1 What are Domain Models?

Domain models represent the **business entities** in your application. They should reflect real-world concepts, not database structure.

```csharp
// This represents a real-world shoe
public class Shoe
{
    // Properties represent attributes of a shoe
    public int Id { get; set; }
    public string Name { get; set; }
    public string Brand { get; set; }
    public decimal Price { get; set; }
    
    // Navigation properties represent relationships
    public ICollection<ShoeColorVariation> ColorVariations { get; set; }
}
```

### 2.2 EF Core Data Annotations vs Validation Annotations

⚠️ **IMPORTANT DISTINCTION**: There are two completely different types of annotations:

#### EF Core Data Annotations (Database Mapping)
These configure how EF Core maps your classes to database tables:

```csharp
using System.ComponentModel.DataAnnotations;        // EF Core annotations
using System.ComponentModel.DataAnnotations.Schema; // EF Core annotations

public class Shoe  // Domain/Entity Model
{
    [Key]  // 🔑 EF Core: This is the primary key
    public int Id { get; set; }
    
    [Required]  // 🔑 EF Core: Creates NOT NULL constraint in database
    [MaxLength(100)]  // 🔑 EF Core: Creates VARCHAR(100) in database
    public string Name { get; set; } = string.Empty;
    
    [Column(TypeName = "decimal(18,2)")]  // 🔑 EF Core: Database column type
    public decimal Price { get; set; }
    
    [ForeignKey("ShoeId")]  // 🔑 EF Core: Foreign key relationship
    public int? CategoryId { get; set; }
}
```

#### Validation Data Annotations (Input Validation)
These validate user input in DTOs and form models:

```csharp
using System.ComponentModel.DataAnnotations;  // Validation annotations

public class CreateShoeDto  // DTO for API input
{
    // ❌ NO [Key] - DTOs don't have primary keys!
    // ❌ NO [ForeignKey] - DTOs don't define database relationships!
    
    [Required(ErrorMessage = "Shoe name is required")]  // ✅ Input validation
    [MaxLength(100, ErrorMessage = "Name too long")]     // ✅ Input validation  
    [MinLength(2, ErrorMessage = "Name too short")]      // ✅ Input validation
    public string Name { get; set; } = string.Empty;
    
    [Range(0.01, 99999.99, ErrorMessage = "Invalid price range")]  // ✅ Input validation
    public decimal Price { get; set; }
    
    [EmailAddress(ErrorMessage = "Invalid email format")]  // ✅ Input validation
    public string? ContactEmail { get; set; }
}
```

#### Key Differences Summary:

| Aspect | EF Core Annotations | Validation Annotations |
|--------|-------------------|----------------------|
| **Purpose** | Database mapping | User input validation |
| **Used On** | Domain/Entity models | DTOs, ViewModels |
| **Examples** | `[Key]`, `[ForeignKey]`, `[Column]` | `[Required]`, `[Range]`, `[EmailAddress]` |
| **When Applied** | Database creation/migration | Request validation |
| **Error Handling** | Database exceptions | ModelState validation errors |

### 2.3 Data Annotations vs Fluent API (EF Core Configuration)

#### Data Annotations Approach
```csharp
public class Shoe
{
    [Key] // Primary key
    public int Id { get; set; }
    
    [Required] // NOT NULL constraint
    [MaxLength(100)] // VARCHAR(100)
    public string Name { get; set; }
    
    [Column(TypeName = "decimal(18,2)")]  // Precise decimal type
    public decimal Price { get; set; }
    
    [MaxLength(500)]
    public string? Description { get; set; }
}
```

**Advantages**:
- Easy to read and understand
- Close to the property definition
- Self-documenting

**Disadvantages**:
- Limited configuration options
- Clutters the model classes
- Hard to do complex configurations

#### Fluent API (Programmatic)
```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Shoe>(entity =>
    {
        entity.HasKey(e => e.Id);
        entity.Property(e => e.Name)
              .IsRequired()
              .HasMaxLength(100);
        entity.Property(e => e.Price)
              .HasPrecision(18, 2);
    });
}
```

**Advantages**:
- More configuration options
- Keeps models clean
- Better for complex scenarios
- Intellisense support

**Disadvantages**:
- Separated from model definition
- More verbose for simple cases

### 2.3 Entity Relationships

#### One-to-Many Relationship
```csharp
public class Shoe
{
    public int Id { get; set; }
    public string Name { get; set; }
    
    // One shoe has many color variations
    public virtual ICollection<ShoeColorVariation> ColorVariations { get; set; }
}

public class ShoeColorVariation
{
    public int Id { get; set; }
    public int ShoeId { get; set; } // Foreign key
    public string ColorName { get; set; }
    
    // Many color variations belong to one shoe
    public virtual Shoe Shoe { get; set; }
}
```

#### Configuring Relationships with Fluent API
```csharp
modelBuilder.Entity<ShoeColorVariation>(entity =>
{
    // Configure the foreign key relationship
    entity.HasOne(cv => cv.Shoe)           // One shoe
          .WithMany(s => s.ColorVariations) // Many variations
          .HasForeignKey(cv => cv.ShoeId)   // Foreign key
          .OnDelete(DeleteBehavior.Cascade); // Delete behavior
});
```

#### Virtual Keyword and Lazy Loading
```csharp
public virtual ICollection<ShoeColorVariation> ColorVariations { get; set; }
//     ↑
//     Enables lazy loading and EF Core proxies
```

**What it does**:
- Allows EF Core to create proxy classes
- Enables lazy loading (loads related data on-demand)
- Can be overridden by EF Core for change tracking

---

## Lesson 3: Entity Framework Core Deep Dive

### 3.1 What is Entity Framework Core?

Entity Framework Core (EF Core) is an **Object-Relational Mapper (ORM)** that:
- Maps C# objects to database tables
- Generates SQL queries from LINQ expressions
- Tracks changes to objects
- Handles database migrations
- Manages database connections

#### How EF Core Works
```
C# Objects ←→ EF Core ←→ Database
   ↑                        ↑
Domain Models            Tables/Rows
```

### 3.2 DbContext - The Heart of EF Core

DbContext represents a **session** with the database and acts as a **Unit of Work**.

```csharp
public class ShoeShopDbContext : DbContext
{
    // Constructor injection of configuration
    public ShoeShopDbContext(DbContextOptions<ShoeShopDbContext> options) : base(options)
    {
    }

    // DbSets represent database tables
    public DbSet<Shoe> Shoes { get; set; } = null!;
    public DbSet<ShoeColorVariation> ShoeColorVariations { get; set; } = null!;

    // Configure the model
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Entity configurations go here
    }
}
```

#### DbContext Lifecycle
```csharp
// 1. Create context
using var context = new ShoeShopDbContext(options);

// 2. Query data (tracked)
var shoes = await context.Shoes.ToListAsync();

// 3. Modify data
shoes.First().Price = 99.99m;

// 4. Save changes (generates SQL)
await context.SaveChangesAsync();

// 5. Context disposed (connections closed)
```

### 3.3 Database Configuration and Connection

#### Connection String Components
```json
{
  "ConnectionStrings": {
    "ShoeShopConnection": "Data Source=shoeshop.db"
  }
}
```

**SQLite Connection String**:
- `Data Source`: Path to database file
- `Cache`: Caching mode
- `Foreign Keys`: Enable/disable foreign key constraints

#### Registering DbContext in DI
```csharp
// In Program.cs
builder.Services.AddDbContext<ShoeShopDbContext>(options =>
{
    options.UseSqlite(connectionString);
    
    // Development options
    if (builder.Environment.IsDevelopment())
    {
        options.EnableSensitiveDataLogging(); // Shows parameter values
        options.EnableDetailedErrors();       // More detailed error messages
    }
});
```

### 3.4 LINQ and Query Translation

EF Core translates LINQ expressions into SQL:

```csharp
// LINQ Expression
var availableShoes = await context.Shoes
    .Where(s => s.IsAvailable && s.Price < 100)
    .OrderBy(s => s.Name)
    .ToListAsync();

// Generated SQL
// SELECT * FROM Shoes 
// WHERE IsAvailable = 1 AND Price < 100 
// ORDER BY Name
```

#### Deferred Execution
```csharp
// Query is built but not executed
var query = context.Shoes.Where(s => s.IsAvailable);

// Query is executed here
var shoes = await query.ToListAsync();
```

#### Eager Loading vs Lazy Loading
```csharp
// Eager Loading - Load related data immediately
var shoesWithColors = await context.Shoes
    .Include(s => s.ColorVariations)
    .ToListAsync();

// Lazy Loading - Load related data when accessed
var shoe = await context.Shoes.FirstAsync();
var colors = shoe.ColorVariations; // Triggers separate query
```

---

## Lesson 4: Repository Pattern Implementation

### 4.1 Repository Pattern Theory

The Repository pattern **encapsulates** the logic needed to access data sources. It abstracts the data layer and provides a more object-oriented view of the persistence layer.

#### Benefits:
1. **Testability**: Easy to mock for unit tests
2. **Flexibility**: Can swap data sources
3. **Maintainability**: Centralized data access logic
4. **Consistency**: Standardized data operations

#### Repository Interface Design
```csharp
public interface IShoeRepository
{
    // Query operations
    Task<IEnumerable<Shoe>> GetAllShoesAsync();
    Task<Shoe?> GetShoeByIdAsync(int id);
    Task<IEnumerable<Shoe>> GetShoesByBrandAsync(string brand);
    Task<IEnumerable<Shoe>> SearchShoesAsync(string searchTerm);
    
    // Command operations
    Task<Shoe> CreateShoeAsync(Shoe shoe);
    Task<Shoe> UpdateShoeAsync(Shoe shoe);
    Task<bool> DeleteShoeAsync(int id);
    
    // Utility operations
    Task<bool> ShoeExistsAsync(int id);
}
```

### 4.2 Implementing the Repository

```csharp
public class ShoeRepository : IShoeRepository
{
    private readonly ShoeShopDbContext _context;

    public ShoeRepository(ShoeShopDbContext context)
    {
        _context = context;
    }

    public async Task<IEnumerable<Shoe>> GetAllShoesAsync()
    {
        return await _context.Shoes
            .Include(s => s.ColorVariations)  // Eager loading
            .Where(s => s.IsAvailable)        // Business rule
            .OrderBy(s => s.Name)             // Consistent ordering
            .ToListAsync();                   // Async execution
    }

    public async Task<Shoe?> GetShoeByIdAsync(int id)
    {
        return await _context.Shoes
            .Include(s => s.ColorVariations)
            .FirstOrDefaultAsync(s => s.Id == id);
    }
}
```

### 4.3 Async/Await in Repository Operations

#### Why Async in Data Access?
```csharp
// Synchronous - Blocks thread
public List<Shoe> GetAllShoes()
{
    return _context.Shoes.ToList(); // Thread blocked until query completes
}

// Asynchronous - Non-blocking
public async Task<List<Shoe>> GetAllShoesAsync()
{
    return await _context.Shoes.ToListAsync(); // Thread freed for other work
}
```

#### Async Best Practices:
1. **Always use async methods** for database operations
2. **Use ConfigureAwait(false)** in library code (not needed in ASP.NET Core)
3. **Don't mix async and sync** code
4. **Use Task<T> for return types**

### 4.4 Error Handling in Repository

```csharp
public async Task<Shoe> CreateShoeAsync(Shoe shoe)
{
    try
    {
        _context.Shoes.Add(shoe);
        await _context.SaveChangesAsync();
        return shoe;
    }
    catch (DbUpdateException ex) when (ex.InnerException?.Message.Contains("UNIQUE constraint") == true)
    {
        throw new InvalidOperationException($"A shoe with name '{shoe.Name}' already exists", ex);
    }
    catch (DbUpdateException ex)
    {
        throw new InvalidOperationException("Failed to save shoe to database", ex);
    }
}
```

---

## Lesson 5: Database Migrations and Seeding

### 5.1 What are Migrations?

Migrations are **version control for your database**. They allow you to:
- Track database schema changes
- Apply changes incrementally
- Roll back changes if needed
- Share schema changes with team members

#### Migration Workflow
```
Code-First Model → Migration → Database Schema
      ↓               ↓            ↓
   Shoe.cs      → 001_Initial  → CREATE TABLE Shoes
   Add Property → 002_AddDesc  → ALTER TABLE ADD Description
```

### 5.2 Creating and Running Migrations

```bash
# Create a migration
dotnet ef migrations add InitialCreate --startup-project ../ShoeShop.Web

# Apply migrations to database
dotnet ef database update --startup-project ../ShoeShop.Web

# Remove last migration (if not applied)
dotnet ef migrations remove --startup-project ../ShoeShop.Web
```

#### Migration File Structure
```csharp
public partial class InitialCreate : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        // Forward changes - what to do when applying migration
        migrationBuilder.CreateTable(
            name: "Shoes",
            columns: table => new
            {
                Id = table.Column<int>(nullable: false)
                    .Annotation("Sqlite:Autoincrement", true),
                Name = table.Column<string>(maxLength: 100, nullable: false)
            });
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        // Reverse changes - what to do when rolling back
        migrationBuilder.DropTable(name: "Shoes");
    }
}
```

### 5.3 Data Seeding

Seeding provides **initial data** for your database:

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    base.OnModelCreating(modelBuilder);
    
    // Configure entities first
    ConfigureEntities(modelBuilder);
    
    // Then seed data
    SeedData(modelBuilder);
}

private void SeedData(ModelBuilder modelBuilder)
{
    var shoes = new[]
    {
        new Shoe
        {
            Id = 1,
            Name = "Air Max 270",
            Brand = "Nike",
            Size = "US 9",
            BaseColor = "White",
            CurrentColor = "White",
            Price = 150.00m,
            Description = "Comfortable running shoes",
            IsAvailable = true,
            CreatedAt = new DateTime(2024, 1, 1, 0, 0, 0, DateTimeKind.Utc)
        }
    };

    modelBuilder.Entity<Shoe>().HasData(shoes);
}
```

---

## Lesson 6: Design-Time Factory Pattern

### 6.1 The Problem with Design-Time Operations

When you run EF Core tools like `dotnet ef migrations add`, there's a **chicken-and-egg problem**:

```
EF Tools need DbContext → But how to create it without DI container?
                       ↑
                  No Program.cs running
                  No configuration loaded
                  No dependency injection
```

### 6.2 What is the Factory Pattern?

The Factory Pattern is a **creational design pattern** that provides an interface for creating objects without specifying their exact class.

#### Traditional Factory Example
```csharp
public interface IShoeFactory
{
    Shoe CreateShoe(string type);
}

public class NikeShoeFactory : IShoeFactory
{
    public Shoe CreateShoe(string type)
    {
        return type switch
        {
            "running" => new NikeRunningShoe(),
            "basketball" => new NikeBasketballShoe(),
            _ => throw new ArgumentException("Unknown shoe type")
        };
    }
}
```

### 6.3 Design-Time Factory Implementation

```csharp
public class ShoeShopDbContextFactory : IDesignTimeDbContextFactory<ShoeShopDbContext>
{
    public ShoeShopDbContext CreateDbContext(string[] args)
    {
        var optionsBuilder = new DbContextOptionsBuilder<ShoeShopDbContext>();
        
        // Hardcoded configuration for design-time
        optionsBuilder.UseSqlite("Data Source=shoeshop_designtime.db");
        
        // Optional: Enable development features
        optionsBuilder.EnableSensitiveDataLogging();
        optionsBuilder.EnableDetailedErrors();
        
        return new ShoeShopDbContext(optionsBuilder.Options);
    }
}
```

### 6.4 When Design-Time Factory is Used

```
dotnet ef migrations add    → Calls CreateDbContext()
dotnet ef database update   → Calls CreateDbContext()
dotnet ef database drop     → Calls CreateDbContext()
dotnet ef dbcontext info    → Calls CreateDbContext()
```

### 6.5 Alternative: Configuration-Aware Factory

```csharp
public class ConfigurationAwareFactory : IDesignTimeDbContextFactory<ShoeShopDbContext>
{
    public ShoeShopDbContext CreateDbContext(string[] args)
    {
        // Read configuration files
        var configuration = new ConfigurationBuilder()
            .SetBasePath(Directory.GetCurrentDirectory())
            .AddJsonFile("appsettings.json", optional: false)
            .AddJsonFile("appsettings.Development.json", optional: true)
            .Build();

        var optionsBuilder = new DbContextOptionsBuilder<ShoeShopDbContext>();
        
        var connectionString = configuration.GetConnectionString("ShoeShopConnection")
                             ?? "Data Source=shoeshop_designtime.db";
                             
        optionsBuilder.UseSqlite(connectionString);
        
        return new ShoeShopDbContext(optionsBuilder.Options);
    }
}
```

---

## Lesson 7: Performance and Best Practices

### 7.1 Query Performance

#### N+1 Query Problem
```csharp
// BAD - Causes N+1 queries
var shoes = await _context.Shoes.ToListAsync();
foreach (var shoe in shoes) // 1 query
{
    var colors = shoe.ColorVariations.Count; // N queries (one per shoe)
}

// GOOD - Single query with eager loading
var shoes = await _context.Shoes
    .Include(s => s.ColorVariations)
    .ToListAsync();
```

#### Projection for Better Performance
```csharp
// BAD - Loads entire entity
var shoeNames = await _context.Shoes
    .ToListAsync()
    .Select(s => s.Name);

// GOOD - Projects only needed data
var shoeNames = await _context.Shoes
    .Select(s => s.Name)
    .ToListAsync();
```

#### Split Queries for Complex Includes
```csharp
var shoes = await _context.Shoes
    .Include(s => s.ColorVariations)
    .AsSplitQuery() // Splits into multiple queries
    .ToListAsync();
```

### 7.2 Change Tracking

```csharp
// Tracked query - EF monitors changes
var shoe = await _context.Shoes.FirstAsync(s => s.Id == 1);
shoe.Price = 99.99m;
await _context.SaveChangesAsync(); // Detects change and updates

// No-tracking query - Better performance when no changes needed
var shoe = await _context.Shoes
    .AsNoTracking()
    .FirstAsync(s => s.Id == 1);
```

### 7.3 Connection Management

```csharp
// BAD - Creates multiple contexts
public async Task<Shoe> GetShoeAndUpdatePrice(int id)
{
    using var context1 = new ShoeShopDbContext(options);
    var shoe = await context1.Shoes.FindAsync(id);
    
    using var context2 = new ShoeShopDbContext(options);
    shoe.Price = 99.99m;
    context2.Update(shoe);
    await context2.SaveChangesAsync(); // May cause issues
    
    return shoe;
}

// GOOD - Single context per operation
public async Task<Shoe> GetShoeAndUpdatePrice(int id)
{
    using var context = new ShoeShopDbContext(options);
    var shoe = await context.Shoes.FindAsync(id);
    shoe.Price = 99.99m;
    await context.SaveChangesAsync();
    return shoe;
}
```

---

## Lesson 8: Testing Repository Layer

### 8.1 Unit Testing with In-Memory Database

```csharp
[Test]
public async Task GetAllShoesAsync_ReturnsAvailableShoes()
{
    // Arrange
    var options = new DbContextOptionsBuilder<ShoeShopDbContext>()
        .UseInMemoryDatabase(databaseName: Guid.NewGuid().ToString())
        .Options;

    using var context = new ShoeShopDbContext(options);
    
    // Seed test data
    context.Shoes.AddRange(
        new Shoe { Id = 1, Name = "Test Shoe 1", IsAvailable = true },
        new Shoe { Id = 2, Name = "Test Shoe 2", IsAvailable = false }
    );
    await context.SaveChangesAsync();

    var repository = new ShoeRepository(context);

    // Act
    var result = await repository.GetAllShoesAsync();

    // Assert
    Assert.AreEqual(1, result.Count()); // Only available shoe returned
    Assert.AreEqual("Test Shoe 1", result.First().Name);
}
```

### 8.2 Integration Testing with Real Database

```csharp
[Test]
public async Task Repository_WorksWithRealDatabase()
{
    var options = new DbContextOptionsBuilder<ShoeShopDbContext>()
        .UseSqlite("Data Source=test_integration.db")
        .Options;

    using var context = new ShoeShopDbContext(options);
    
    // Ensure database is created
    await context.Database.EnsureCreatedAsync();
    
    var repository = new ShoeRepository(context);
    
    // Test with real database
    var shoe = new Shoe { Name = "Integration Test Shoe" };
    var created = await repository.CreateShoeAsync(shoe);
    
    Assert.IsTrue(created.Id > 0);
    
    // Cleanup
    await context.Database.EnsureDeletedAsync();
}
```

---

## Discussion Points and Activities

### Discussion Questions:

1. **Why use Repository Pattern over direct DbContext calls in controllers?**
   - Discuss testability, maintainability, and separation of concerns
   
2. **When would you choose Data Annotations over Fluent API?**
   - Consider complexity, readability, and team preferences

3. **What are the trade-offs between eager loading and lazy loading?**
   - Performance, memory usage, and query complexity

4. **How does the Design-Time Factory solve the EF Core tooling problem?**
   - Understand the factory pattern and its specific application

5. **What performance issues can occur in the data access layer?**
   - N+1 queries, over-fetching, unnecessary tracking

### Practical Activities:

1. **Create a new entity** (e.g., Customer) with relationships
2. **Write repository methods** for complex queries
3. **Set up migrations** and seed data for new entity
4. **Implement design-time factory** with configuration
5. **Write unit tests** for repository methods
6. **Performance testing** with different query approaches

### Advanced Topics for Further Study:

1. **Database Provider Abstraction** - Supporting multiple databases
2. **Specification Pattern** - Encapsulating query logic
3. **CQRS Pattern** - Separating read and write operations
4. **Database Sharding** - Horizontal scaling strategies
5. **Change Data Capture** - Tracking database changes
6. **Connection Resilience** - Handling database failures

---

## Summary

The Repository Layer is the **foundation** of your application's data access strategy. Key takeaways:

1. **Separation of Concerns**: Keep data access logic separate from business logic
2. **Repository Pattern**: Provides abstraction and testability
3. **Entity Framework Core**: Modern ORM with powerful features
4. **Async/Await**: Essential for scalable data operations
5. **Migrations**: Version control for database schema
6. **Design-Time Factory**: Enables EF Core tooling
7. **Performance**: Always consider query efficiency and resource usage

The Repository Layer sets the stage for a clean, maintainable, and performant application architecture.
