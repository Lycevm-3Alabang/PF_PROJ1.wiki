

## Learning Objectives
By the end of this lesson, students will understand:
- Service layer responsibilities in 3-tier architecture
- Data Transfer Objects (DTOs) vs Entity models
- Validation annotations for user input
- Business logic implementation
- Service layer testing and debugging
- Dependency injection and service registration
- Country-based configuration (SQLite vs In-Memory)

---

## Lesson 1: Understanding Service Layer Architecture

### 1.1 Service Layer Purpose

The Service Layer acts as a bridge between:
- **Controllers** (Web Layer) - Handle HTTP requests/responses
- **Repository** (Data Layer) - Handle database operations

**Service Layer Responsibilities:**
- Business logic implementation
- Data validation
- Entity-to-DTO mapping
- Exception handling
- Logging business operations
- Configuration management

### 1.2 Critical Distinction: Repository Entities vs Service DTOs

#### Repository Layer - Entities
**Purpose:** Configure database schema and relationships
**Location:** Repository project (`ShoeShop.Repository/Models/`)
**Annotations:** EF Core annotations for database mapping

```csharp
using System.ComponentModel.DataAnnotations;        // EF Core annotations
using System.ComponentModel.DataAnnotations.Schema; // EF Core annotations

// ENTITY MODEL - Repository Layer (Database mapping)
public class Shoe
{
    [Key] // EF Core: Primary key
    public int Id { get; set; }
    
    [Required] // EF Core: NOT NULL constraint in database
    [MaxLength(100)] // EF Core: VARCHAR(100) in database
    public string Name { get; set; } = string.Empty;
    
    [Column(TypeName = "decimal(18,2)")] // EF Core: Database column type
    public decimal Price { get; set; }
    
    // Navigation properties for EF Core relationships
    public virtual ICollection<ShoeColorVariation> ColorVariations { get; set; } = new List<ShoeColorVariation>();
}
```

#### Service Layer - DTOs
**Purpose:** Validate user input and transfer data between layers
**Location:** Service project (`ShoeShop.Services/DTOs/`)
**Annotations:** Validation annotations for user input

```csharp
using System.ComponentModel.DataAnnotations; // Validation annotations for DTOs

// DTO - Service Layer (User input validation and data transfer)
public class CreateShoeDto
{
    [Required(ErrorMessage = "Shoe name is required")] // Validation: User input validation
    [StringLength(100, ErrorMessage = "Name cannot exceed 100 characters")] // Validation: Input length
    public string Name { get; set; } = string.Empty;
    
    [Range(0.01, double.MaxValue, ErrorMessage = "Price must be greater than 0")] // Validation: Value range
    public decimal Price { get; set; }
    
    [EmailAddress(ErrorMessage = "Invalid email format")] // Validation: Format validation
    public string? ContactEmail { get; set; }
}
```

### 1.3 Key Differences Table

| Aspect | Repository Entities | Service DTOs |
|--------|-------------------|--------------|
| **Purpose** | Database schema mapping | Data validation & transfer |
| **Location** | Repository project | Service project |
| **Annotations** | EF Core (`[Key]`, `[ForeignKey]`, `[Column]`) | Validation (`[Required]`, `[Range]`, `[EmailAddress]`) |
| **Relationships** | Navigation properties | No navigation properties |
| **Usage** | EF Core operations | Controller input/output |

---

## Lesson 2: Project Setup and Dependencies

### 2.1 Create Service Project Structure

```bash
# Navigate to solution root directory
cd ..

# Create Services project (if not exists)
dotnet new classlib -n ShoeShop.Services
cd ShoeShop.Services

# Add reference to Repository project
dotnet add reference ../ShoeShop.Repository/ShoeShop.Repository.csproj
```

### 2.2 Install Required NuGet Packages

```bash
# In ShoeShop.Services directory
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.InMemory
dotnet add package Microsoft.Extensions.Configuration.Abstractions
dotnet add package Microsoft.Extensions.DependencyInjection.Abstractions
dotnet add package Microsoft.Extensions.Logging.Abstractions
```

### 2.3 Create Directory Structure

Create the following directory structure:
```
ShoeShop.Services/
├── DTOs/
├── Interfaces/
└── Services/
```

---

## Lesson 3: Data Transfer Objects (DTOs) with Validation

### 3.1 Understanding Validation Annotations

**Common Validation Annotations:**
- `[Required]` - Field is mandatory
- `[StringLength]` - Text length constraints
- `[Range]` - Numeric value constraints
- `[EmailAddress]` - Email format validation
- `[Url]` - URL format validation
- `[RegularExpression]` - Custom pattern validation

### 3.2 Create ShoeDto.cs

Create `DTOs/ShoeDto.cs`:
```csharp
using System.ComponentModel.DataAnnotations; // Validation annotations for DTOs

namespace ShoeShop.Services.DTOs;

public class ShoeDto
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Brand { get; set; } = string.Empty;
    public decimal Cost { get; set; }
    public decimal Price { get; set; }
    public string? Description { get; set; }
    public string? ImageUrl { get; set; }
    public bool IsActive { get; set; }
    public DateTime CreatedDate { get; set; }
    public List<ShoeColorVariationDto> ColorVariations { get; set; } = new();
    
    // Calculated properties for business logic
    public int TotalStock => ColorVariations.Sum(cv => cv.StockQuantity);
    public bool HasLowStock => ColorVariations.Any(cv => cv.StockQuantity <= cv.ReorderLevel);
    public decimal ProfitMargin => Price - Cost;
}

public class ShoeColorVariationDto
{
    public int Id { get; set; }
    public int ShoeId { get; set; }
    public string ColorName { get; set; } = string.Empty;
    public string? HexCode { get; set; }
    public int StockQuantity { get; set; }
    public int ReorderLevel { get; set; }
    public bool IsActive { get; set; }
    
    // Calculated properties for business logic
    public bool IsLowStock => StockQuantity <= ReorderLevel;
    public string StockStatus => IsLowStock ? "Low Stock" : "In Stock";
}

// DTO for creating new shoes with validation annotations
public class CreateShoeDto
{
    [Required(ErrorMessage = "Shoe name is required")]
    [StringLength(100, MinimumLength = 2, ErrorMessage = "Name must be between 2 and 100 characters")]
    public string Name { get; set; } = string.Empty;
    
    [Required(ErrorMessage = "Brand is required")]
    [StringLength(50, MinimumLength = 2, ErrorMessage = "Brand must be between 2 and 50 characters")]
    public string Brand { get; set; } = string.Empty;
    
    [Required(ErrorMessage = "Cost is required")]
    [Range(0.01, 99999.99, ErrorMessage = "Cost must be between $0.01 and $99,999.99")]
    public decimal Cost { get; set; }
    
    [Required(ErrorMessage = "Price is required")]
    [Range(0.01, 99999.99, ErrorMessage = "Price must be between $0.01 and $99,999.99")]
    public decimal Price { get; set; }
    
    [StringLength(500, ErrorMessage = "Description cannot exceed 500 characters")]
    public string? Description { get; set; }
    
    [Url(ErrorMessage = "Please enter a valid URL")]
    public string? ImageUrl { get; set; }
}

// DTO for updating existing shoes
public class UpdateShoeDto
{
    public int Id { get; set; }
    
    [Required(ErrorMessage = "Shoe name is required")]
    [StringLength(100, MinimumLength = 2, ErrorMessage = "Name must be between 2 and 100 characters")]
    public string Name { get; set; } = string.Empty;
    
    [Required(ErrorMessage = "Brand is required")]
    [StringLength(50, MinimumLength = 2, ErrorMessage = "Brand must be between 2 and 50 characters")]
    public string Brand { get; set; } = string.Empty;
    
    [Required(ErrorMessage = "Cost is required")]
    [Range(0.01, 99999.99, ErrorMessage = "Cost must be between $0.01 and $99,999.99")]
    public decimal Cost { get; set; }
    
    [Required(ErrorMessage = "Price is required")]
    [Range(0.01, 99999.99, ErrorMessage = "Price must be between $0.01 and $99,999.99")]
    public decimal Price { get; set; }
    
    [StringLength(500, ErrorMessage = "Description cannot exceed 500 characters")]
    public string? Description { get; set; }
    
    [Url(ErrorMessage = "Please enter a valid URL")]
    public string? ImageUrl { get; set; }
    
    public bool IsActive { get; set; }
}
```

---

## Lesson 4: Service Interface Definition

### 4.1 Create Service Interface

Create `Interfaces/IShoeService.cs`:
```csharp
using ShoeShop.Services.DTOs;

namespace ShoeShop.Services.Interfaces;

public interface IShoeService
{
    // Basic CRUD operations - These will be used directly by MVC controllers
    Task<IEnumerable<ShoeDto>> GetAllShoesAsync();
    Task<ShoeDto?> GetShoeByIdAsync(int id);
    Task<IEnumerable<ShoeDto>> GetShoesByBrandAsync(string brand);
    Task<IEnumerable<ShoeDto>> SearchShoesAsync(string searchTerm);
    Task<ShoeDto> CreateShoeAsync(CreateShoeDto createShoeDto);
    Task<ShoeDto> UpdateShoeAsync(UpdateShoeDto updateShoeDto);
    Task<bool> DeleteShoeAsync(int id);
    Task<bool> ShoeExistsAsync(int id);
    
    // Color variation operations - Used by MVC controllers
    Task<IEnumerable<ShoeColorVariationDto>> GetColorVariationsAsync(int shoeId);
    Task<ShoeColorVariationDto> CreateColorVariationAsync(int shoeId, string colorName, string hexCode, int stockQuantity, int reorderLevel = 5);
    
    // Inventory management - Used by MVC controllers
    Task<IEnumerable<ShoeColorVariationDto>> GetLowStockVariationsAsync();
    Task<IEnumerable<string>> GetAvailableColorsAsync(int shoeId);
    
    // Configuration methods - Used by MVC controllers
    string GetDataSourceInfo();
    Task<bool> TestConnectionAsync();
}
```

---

## Lesson 5: Service Implementation Structure

### 5.1 Create Service Implementation Template

Create `Services/ShoeService.cs`:
```csharp
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;
using ShoeShop.Repository.Interfaces;
using ShoeShop.Repository.Models;
using ShoeShop.Services.DTOs;
using ShoeShop.Services.Interfaces;

namespace ShoeShop.Services.Services;

public class ShoeService : IShoeService
{
    private readonly IShoeRepository _repository;
    private readonly IConfiguration _configuration;
    private readonly ILogger<ShoeService> _logger;
    private readonly string _currentCountry;
    private readonly string _dataSource;

    public ShoeService(IShoeRepository repository, IConfiguration configuration, ILogger<ShoeService> logger)
    {
        _repository = repository;
        _configuration = configuration;
        _logger = logger;
        _currentCountry = _configuration["AppSettings:Country"] ?? "US";
        _dataSource = GetDataSourceType();
    }

    private string GetDataSourceType()
    {
        return _currentCountry.ToUpper() switch
        {
            "PH" => "SQLite Database",
            "US" => "In-Memory Database",
            _ => "In-Memory Database"
        };
    }

    public async Task<IEnumerable<ShoeDto>> GetAllShoesAsync()
    {
        // TODO: IMPLEMENT THIS METHOD
        // Hint 1: Use _repository.GetAllShoesAsync() to get entities from database/memory
        // Hint 2: Map each Shoe entity to ShoeDto using MapToShoeDto helper method
        // Hint 3: Populate AvailableColors for each shoe using GetAvailableColorsAsync
        throw new NotImplementedException();
    }

    public async Task<ShoeDto?> GetShoeByIdAsync(int id)
    {
        // TODO: IMPLEMENT THIS METHOD
        // Hint: Use repository method, check for null, map to DTO
        throw new NotImplementedException();
    }

    public async Task<IEnumerable<ShoeDto>> GetShoesByBrandAsync(string brand)
    {
        // TODO: IMPLEMENT THIS METHOD
        throw new NotImplementedException();
    }

    public async Task<IEnumerable<ShoeDto>> SearchShoesAsync(string searchTerm)
    {
        // TODO: IMPLEMENT THIS METHOD
        throw new NotImplementedException();
    }

    public async Task<ShoeDto> CreateShoeAsync(CreateShoeDto createShoeDto)
    {
        // TODO: IMPLEMENT THIS METHOD
        // Hint 1: Create new Shoe entity from CreateShoeDto
        // Hint 2: Set CreatedDate = DateTime.UtcNow and IsActive = true
        // Hint 3: Use repository to save, then map back to DTO
        throw new NotImplementedException();
    }

    public async Task<ShoeDto> UpdateShoeAsync(UpdateShoeDto updateShoeDto)
    {
        // TODO: IMPLEMENT THIS METHOD
        // Hint: Get existing shoe, update properties, save, map back to DTO
        throw new NotImplementedException();
    }

    public async Task<bool> DeleteShoeAsync(int id)
    {
        // TODO: IMPLEMENT THIS METHOD
        throw new NotImplementedException();
    }

    public async Task<bool> ShoeExistsAsync(int id)
    {
        // TODO: IMPLEMENT THIS METHOD
        throw new NotImplementedException();
    }

    public async Task<IEnumerable<ShoeColorVariationDto>> GetColorVariationsAsync(int shoeId)
    {
        // TODO: IMPLEMENT THIS METHOD
        throw new NotImplementedException();
    }

    public async Task<ShoeColorVariationDto> CreateColorVariationAsync(int shoeId, string colorName, string hexCode, int stockQuantity, int reorderLevel = 5)
    {
        // TODO: IMPLEMENT THIS METHOD
        // Hint: Create ShoeColorVariation entity, use repository to save, map to DTO
        throw new NotImplementedException();
    }

    public async Task<IEnumerable<ShoeColorVariationDto>> GetLowStockVariationsAsync()
    {
        // TODO: IMPLEMENT THIS METHOD
        throw new NotImplementedException();
    }

    public async Task<IEnumerable<string>> GetAvailableColorsAsync(int shoeId)
    {
        // TODO: IMPLEMENT THIS METHOD
        throw new NotImplementedException();
    }

    public string GetDataSourceInfo()
    {
        return $"Country: {_currentCountry}, Data Source: {_dataSource}";
    }

    public async Task<bool> TestConnectionAsync()
    {
        try
        {
            // Simple test - try to get count of shoes
            var shoes = await _repository.GetAllShoesAsync();
            return true;
        }
        catch
        {
            return false;
        }
    }

    // Helper methods for mapping (students need to implement)
    private ShoeDto MapToShoeDto(Shoe shoe)
    {
        // TODO: IMPLEMENT THIS HELPER METHOD
        // Map all properties from Shoe entity to ShoeDto
        throw new NotImplementedException();
    }

    private ShoeColorVariationDto MapToColorVariationDto(ShoeColorVariation cv)
    {
        // TODO: IMPLEMENT THIS HELPER METHOD
        // Map all properties from ShoeColorVariation entity to ShoeColorVariationDto
        throw new NotImplementedException();
    }
}
```

---

## Lesson 6: Service Registration and Configuration

### 6.1 Register Services in DI Container

In your Web project's `Program.cs`:
```csharp
using ShoeShop.Services.Interfaces;
using ShoeShop.Services.Services;

// Register Service Layer
builder.Services.AddScoped<IShoeService, ShoeService>();
```

### 6.2 Configuration Setup

In `appsettings.json`:
```json
{
  "AppSettings": {
    "Country": "US"
  },
  "ConnectionStrings": {
    "SqliteConnection": "Data Source=shoeshop.db"
  }
}
```

**Configuration Behavior:**
- **Country: "PH"** = Uses SQLite Database (persistent data)
- **Country: "US"** = Uses In-Memory Database (temporary data)

---

## Lesson 7: Implementation Guidelines

### 7.1 Database Configuration Reminder

**For SQLite (PH Country):**
- Use repository methods that work with DbContext
- Data persists between application runs
- Migrations required for schema changes

**For In-Memory (US Country):**
- Use repository methods (same interface)
- Data is lost when application stops
- No migrations needed
- Faster for development/testing

### 7.2 Implementation Steps for Students

1. **Start with mapping methods** - `MapToShoeDto` and `MapToColorVariationDto`
2. **Implement basic CRUD operations** - `GetAllShoesAsync`, `GetShoeByIdAsync`, etc.
3. **Add search functionality** - `GetShoesByBrandAsync`, `SearchShoesAsync`
4. **Implement color variation methods** - `GetColorVariationsAsync`, `CreateColorVariationAsync`
5. **Add inventory features** - `GetLowStockVariationsAsync`
6. **Test each method** as you implement it

### 7.3 Mapping Example Template

```csharp
private ShoeDto MapToShoeDto(Shoe shoe)
{
    return new ShoeDto
    {
        Id = shoe.Id,
        Name = shoe.Name,
        Brand = shoe.Brand,
        Cost = shoe.Cost,
        Price = shoe.Price,
        Description = shoe.Description,
        ImageUrl = shoe.ImageUrl,
        IsActive = shoe.IsActive,
        CreatedDate = shoe.CreatedDate,
        ColorVariations = shoe.ColorVariations.Select(MapToColorVariationDto).ToList()
    };
}
```

---

## Lesson 7.5: Purchase Order DTOs and Service Extension

### 7.5.1 Purchase Order DTOs (Add to existing DTOs folder)

**Add these DTO classes to `DTOs/ShoeDto.cs` (do not create separate files):**

```csharp
// Purchase Order DTOs - Add these to existing ShoeDto.cs file

// DTO for displaying purchase order information
public class PurchaseOrderDto
{
    public int Id { get; set; }
    public string OrderNumber { get; set; } = string.Empty;
    public int SupplierId { get; set; }
    public string SupplierName { get; set; } = string.Empty;
    public DateTime OrderDate { get; set; }
    public DateTime? ExpectedDate { get; set; }
    public string Status { get; set; } = string.Empty; // OrderStatus enum as string
    public decimal TotalAmount { get; set; }
    public List<PurchaseOrderItemDto> Items { get; set; } = new();
    
    // Calculated properties for business logic
    public int TotalItemsOrdered => Items.Sum(item => item.QuantityOrdered);
    public int TotalItemsReceived => Items.Sum(item => item.QuantityReceived);
    public bool IsFullyReceived => Items.All(item => item.QuantityReceived >= item.QuantityOrdered);
    public decimal AverageUnitCost => Items.Any() ? Items.Average(item => item.UnitCost) : 0;
}

public class PurchaseOrderItemDto
{
    public int Id { get; set; }
    public int PurchaseOrderId { get; set; }
    public int ShoeColorVariationId { get; set; }
    public string ShoeName { get; set; } = string.Empty;
    public string ShoeColorName { get; set; } = string.Empty;
    public int QuantityOrdered { get; set; }
    public int QuantityReceived { get; set; }
    public decimal UnitCost { get; set; }
    
    // Calculated properties
    public int QuantityPending => QuantityOrdered - QuantityReceived;
    public decimal LineTotal => QuantityOrdered * UnitCost;
    public bool IsFullyReceived => QuantityReceived >= QuantityOrdered;
}

// DTO for creating new purchase orders with validation
public class CreatePurchaseOrderDto
{
    [Required(ErrorMessage = "Order number is required")]
    [StringLength(20, MinimumLength = 5, ErrorMessage = "Order number must be between 5 and 20 characters")]
    public string OrderNumber { get; set; } = string.Empty;
    
    [Required(ErrorMessage = "Supplier is required")]
    [Range(1, int.MaxValue, ErrorMessage = "Please select a valid supplier")]
    public int SupplierId { get; set; }
    
    public DateTime? ExpectedDate { get; set; }
    
    [Required(ErrorMessage = "At least one item is required")]
    [MinLength(1, ErrorMessage = "Purchase order must have at least one item")]
    public List<CreatePurchaseOrderItemDto> Items { get; set; } = new();
}

public class CreatePurchaseOrderItemDto
{
    [Required(ErrorMessage = "Shoe color variation is required")]
    [Range(1, int.MaxValue, ErrorMessage = "Please select a valid shoe color variation")]
    public int ShoeColorVariationId { get; set; }
    
    [Required(ErrorMessage = "Quantity is required")]
    [Range(1, 9999, ErrorMessage = "Quantity must be between 1 and 9999")]
    public int QuantityOrdered { get; set; }
    
    [Required(ErrorMessage = "Unit cost is required")]
    [Range(0.01, 99999.99, ErrorMessage = "Unit cost must be between $0.01 and $99,999.99")]
    public decimal UnitCost { get; set; }
}
```

### 7.5.2 Extended Service Interface (Add to IShoeService.cs)

**Add these methods to the existing `IShoeService` interface:**

```csharp
// Purchase Order operations - Add these to existing IShoeService interface
Task<IEnumerable<PurchaseOrderDto>> GetAllPurchaseOrdersAsync();
Task<PurchaseOrderDto?> GetPurchaseOrderByIdAsync(int id);
Task<IEnumerable<PurchaseOrderDto>> GetPurchaseOrdersByStatusAsync(string status);
Task<PurchaseOrderDto> CreatePurchaseOrderAsync(CreatePurchaseOrderDto createDto);
Task<bool> UpdatePurchaseOrderStatusAsync(int orderId, string newStatus);
Task<bool> ProcessPurchaseOrderReceiptAsync(int orderId, List<PurchaseOrderItemReceiptDto> receipts);

// Helper DTO for receiving items
public class PurchaseOrderItemReceiptDto
{
    public int OrderItemId { get; set; }
    public int QuantityReceived { get; set; }
}
```

### 7.5.3 Service Implementation Example (Add to ShoeService.cs)

**Add these methods to the existing `ShoeService` class:**

```csharp
// Purchase Order methods - Add these to existing ShoeService class

public async Task<IEnumerable<PurchaseOrderDto>> GetAllPurchaseOrdersAsync()
{
    // TODO: IMPLEMENT THIS METHOD
    // Hint 1: Use DbContext to get all PurchaseOrders with Include for Supplier and Items
    // Hint 2: Use ThenInclude to also load ShoeColorVariation and Shoe for each item
    // Hint 3: Map each PurchaseOrder entity to PurchaseOrderDto using helper method
    throw new NotImplementedException();
}

public async Task<PurchaseOrderDto?> GetPurchaseOrderByIdAsync(int id)
{
    // TODO: IMPLEMENT THIS METHOD
    // Hint: Similar to GetAllPurchaseOrdersAsync but filter by id using FirstOrDefaultAsync
    throw new NotImplementedException();
}

public async Task<PurchaseOrderDto> CreatePurchaseOrderAsync(CreatePurchaseOrderDto createDto)
{
    // TODO: IMPLEMENT THIS METHOD
    // Hint 1: Create new PurchaseOrder entity from CreatePurchaseOrderDto
    // Hint 2: Set OrderDate = DateTime.UtcNow and Status = OrderStatus.Pending
    // Hint 3: Calculate TotalAmount by summing all item costs (QuantityOrdered * UnitCost)
    // Hint 4: Create PurchaseOrderItem entities for each item in the DTO
    // Hint 5: Use DbContext to save, then map back to DTO
    throw new NotImplementedException();
}

public async Task<bool> ProcessPurchaseOrderReceiptAsync(int orderId, List<PurchaseOrderItemReceiptDto> receipts)
{
    // TODO: IMPLEMENT THIS METHOD
    // Hint 1: Load the PurchaseOrder with all Items and ShoeColorVariations
    // Hint 2: For each receipt, update the corresponding OrderItem's QuantityReceived
    // Hint 3: Update the ShoeColorVariation's StockQuantity by adding QuantityReceived
    // Hint 4: If all items are fully received, update PurchaseOrder Status to "Received"
    // Hint 5: Use DbContext transaction for data integrity
    throw new NotImplementedException();
}

// Helper method for mapping (students need to implement)
private PurchaseOrderDto MapToPurchaseOrderDto(PurchaseOrder purchaseOrder)
{
    // TODO: IMPLEMENT THIS HELPER METHOD
    // Map all properties from PurchaseOrder entity to PurchaseOrderDto
    // Include mapping for Supplier name and all Items
    throw new NotImplementedException();
}

private PurchaseOrderItemDto MapToPurchaseOrderItemDto(PurchaseOrderItem item)
{
    // TODO: IMPLEMENT THIS HELPER METHOD
    // Map all properties from PurchaseOrderItem entity to PurchaseOrderItemDto
    // Include ShoeName and ShoeColorName from navigation properties
    throw new NotImplementedException();
}
```

### 7.5.4 Implementation Guidelines

**Key Business Rules for Purchase Orders:**
1. **Order Numbers must be unique** - Check before creating
2. **TotalAmount calculation** - Sum of all (QuantityOrdered × UnitCost)
3. **Status progression** - Pending → Confirmed → Shipped → Received → Cancelled
4. **Stock updates** - Only update stock when items are received, not when ordered
5. **Partial receipts** - Allow receiving partial quantities over multiple transactions

**Mapping Implementation Example:**
```csharp
private PurchaseOrderDto MapToPurchaseOrderDto(PurchaseOrder purchaseOrder)
{
    return new PurchaseOrderDto
    {
        Id = purchaseOrder.Id,
        OrderNumber = purchaseOrder.OrderNumber,
        SupplierId = purchaseOrder.SupplierId,
        SupplierName = purchaseOrder.Supplier?.Name ?? "Unknown Supplier",
        OrderDate = purchaseOrder.OrderDate,
        ExpectedDate = purchaseOrder.ExpectedDate,
        Status = purchaseOrder.Status.ToString(),
        TotalAmount = purchaseOrder.TotalAmount,
        Items = purchaseOrder.Items.Select(MapToPurchaseOrderItemDto).ToList()
    };
}
```

---

## Lesson 8: Testing Your Service Layer

### 8.1 Simple Controller Test

Create a test method in your controller:
```csharp
// In a controller method
public async Task<IActionResult> TestService()
{
    var shoes = await _shoeService.GetAllShoesAsync();
    return Json(new { 
        count = shoes.Count(), 
        dataSource = _shoeService.GetDataSourceInfo(),
        hasLowStock = shoes.Any(s => s.HasLowStock)
    });
}
```

### 8.2 Console Testing Application

Create `ShoeShop.Services.Console/Program.cs`:
```csharp
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using ShoeShop.Services.Interfaces;
using ShoeShop.Services.Services;

class Program
{
    static async Task Main(string[] args)
    {
        Console.WriteLine("=== Service Layer Testing ===");
        
        // Setup DI container
        var services = new ServiceCollection();
        
        // Add configuration
        var configuration = new ConfigurationBuilder()
            .AddInMemoryCollection(new[]
            {
                new KeyValuePair<string, string>("AppSettings:Country", "US")
            })
            .Build();
        
        services.AddSingleton<IConfiguration>(configuration);
        services.AddLogging(builder => builder.AddConsole());
        
        // Add your services here
        // services.AddScoped<IShoeRepository, ShoeRepository>();
        // services.AddScoped<IShoeService, ShoeService>();
        
        var provider = services.BuildServiceProvider();
        
        // Test your service
        var shoeService = provider.GetRequiredService<IShoeService>();
        
        Console.WriteLine($"Data Source: {shoeService.GetDataSourceInfo()}");
        
        var connectionTest = await shoeService.TestConnectionAsync();
        Console.WriteLine($"Connection Test: {(connectionTest ? "Success" : "Failed")}");
        
        Console.WriteLine("Service layer testing completed!");
    }
}
```

---

## Summary & Key Takeaways

### What Students Will Build:
1. **Complete DTO Classes** with validation annotations for user input
2. **Service Interface** defining all business operations
3. **Service Implementation** with proper entity-to-DTO mapping
4. **Configuration Management** for SQLite vs In-Memory databases
5. **Business Logic** calculations and inventory management

### Critical Concepts Mastered:
- **Entity vs DTO Distinction** - Database mapping vs user input validation
- **Validation Annotations** - Proper input validation in DTOs
- **Dependency Injection** - Service registration and configuration
- **Async Patterns** - Proper async/await implementation
- **Business Logic** - Calculated properties and inventory rules

### Real-World Skills:
- Service layer architecture design
- Data validation and error handling
- Configuration-based behavior
- Entity-DTO mapping patterns
- Business logic implementation

**Next**: Move to Web Layer to build controllers that use these services!
