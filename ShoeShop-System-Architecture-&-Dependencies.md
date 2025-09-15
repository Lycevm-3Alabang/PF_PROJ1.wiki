# 🏗️ ShoeShop System Architecture & Dependencies

## Overview

This document illustrates the complete architectural design of the ShoeShop Inventory Management System, highlighting:
- **3-Tier Architecture** with clear separation of concerns
- **Interface-based design** for loose coupling and testability
- **Inheritance patterns** with ASP.NET Core Identity
- **DbContext separation** for business and authentication data
- **Dependency injection** and inversion of control
- **Polymorphism** through interface implementations

---

## 🎯 Complete System Architecture Diagram

```mermaid
graph TB
    %% Styling
    classDef webLayer fill:#e1f5fe,stroke:#0277bd,stroke-width:2px
    classDef serviceLayer fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    classDef repositoryLayer fill:#e8f5e8,stroke:#388e3c,stroke-width:2px
    classDef interface fill:#fff3e0,stroke:#f57c00,stroke-width:3px
    classDef dbContext fill:#ffebee,stroke:#d32f2f,stroke-width:3px
    classDef identity fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    classDef entity fill:#e0f2f1,stroke:#00796b,stroke-width:2px

    %% Web Layer (Presentation)
    subgraph "🌐 Web Layer (ShoeShop.Web)"
        WC["`**ShoesController**
        - Depends on: IShoeService
        - Handles: HTTP requests/responses
        - Authorization: [Authorize] attributes
        - ViewBag data for views`"]
        
        WV["`**Views & Razor Pages**
        - Shoe management UI
        - Purchase order forms
        - Identity pages (Login/Register)
        - Bootstrap + custom CSS`"]
        
        WM["`**View Models & DTOs**
        - Receive DTOs from Service layer
        - Display data binding
        - Client-side validation`"]
        
        WP["`**Program.cs**
        - DI container configuration
        - Service registrations
        - Middleware pipeline
        - DbContext configurations`"]
    end

    %% Service Layer (Business Logic)
    subgraph "🎯 Service Layer (ShoeShop.Services)"
        SI["`**IShoeService**
        📋 INTERFACE
        - GetAllShoesAsync()
        - CreateShoeAsync()
        - GetLowStockVariationsAsync()
        - GetAllPurchaseOrdersAsync()
        - ProcessPurchaseOrderReceiptAsync()`"]
        
        SS["`**ShoeService**
        🔧 CONCRETE IMPLEMENTATION
        - Implements: IShoeService
        - Depends on: IShoeRepository
        - Business logic validation
        - Entity ↔ DTO mapping
        - Country-based configuration`"]
        
        SDTO["`**Service DTOs**
        - ShoeDto, CreateShoeDto
        - PurchaseOrderDto
        - Validation annotations
        - Calculated properties
        - No navigation properties`"]
    end

    %% Repository Layer (Data Access)
    subgraph "🗄️ Repository Layer (ShoeShop.Repository)"
        RI["`**IShoeRepository**
        📋 INTERFACE
        - GetAllShoesAsync()
        - CreateShoeAsync()
        - UpdateShoeAsync()
        - DeleteShoeAsync()
        - SaveChangesAsync()`"]
        
        SR["`**ShoeRepository**
        🔧 CONCRETE IMPLEMENTATION
        - Implements: IShoeRepository
        - Depends on: ShoeShopDbContext
        - EF Core operations
        - LINQ queries
        - Async/await patterns`"]
        
        RENT["`**Repository Entities**
        - Shoe, ShoeColorVariation
        - PurchaseOrder, PurchaseOrderItem
        - Supplier, StockPullOut
        - EF Core annotations
        - Navigation properties`"]
    end

    %% Database Contexts
    subgraph "🔗 DbContext Layer"
        SSDB[("`**ShoeShopDbContext**
        🏢 BUSINESS DATA
        Located: Repository Layer
        Purpose: Domain entities
        - DbSet<Shoe>
        - DbSet<PurchaseOrder>  
        - DbSet<Supplier>
        - Fluent API configuration
        - Business relationships`")]
        
        APPDB[("`**ApplicationDbContext**
        👥 IDENTITY DATA  
        Located: Web Layer
        Inherits: IdentityDbContext<IdentityUser>
        Purpose: Authentication
        - User management
        - Role management
        - Claims & tokens
        - Login/logout functionality`")]
    end

    %% Identity System
    subgraph "🔐 ASP.NET Core Identity (Inheritance)"
        IUSER["`**IdentityUser**
        👤 BASE CLASS
        - Id, UserName, Email
        - PasswordHash, SecurityStamp
        - PhoneNumber, EmailConfirmed
        - LockoutEnd, AccessFailedCount`"]
        
        APPUSER["`**ApplicationUser**
        👤 DERIVED CLASS
        Inherits: IdentityUser
        - FirstName (custom property)
        - LastName (custom property) 
        - Role (custom property)
        - CreatedDate (custom property)`"]
        
        IDBCONTEXT["`**IdentityDbContext<TUser>**
        📊 BASE CONTEXT
        - Users DbSet
        - Roles DbSet  
        - UserClaims DbSet
        - Identity table configuration`"]
    end

    %% External Dependencies
    subgraph "📦 External Dependencies"
        EF["`**Entity Framework Core**
        - Microsoft.EntityFrameworkCore
        - Microsoft.EntityFrameworkCore.Sqlite
        - Microsoft.EntityFrameworkCore.InMemory
        - Migration and seeding support`"]
        
        ASP["`**ASP.NET Core**
        - Microsoft.AspNetCore.Identity
        - Microsoft.AspNetCore.Mvc
        - Dependency injection
        - Configuration system`"]
        
        VAL["`**Validation**
        - System.ComponentModel.DataAnnotations
        - Client-side validation
        - Server-side validation
        - Custom validation attributes`"]
    end

    %% Dependencies (Interface-based)
    WC -.->|depends on| SI
    SS -.->|depends on| RI
    SR -.->|depends on| SSDB
    
    %% Concrete implementations
    SS -.->|implements| SI
    SR -.->|implements| RI
    
    %% DbContext relationships
    APPDB -.->|inherits| IDBCONTEXT
    APPUSER -.->|inherits| IUSER
    
    %% Data flow
    WC -->|HTTP Request| SS
    SS -->|Business Logic| SR
    SR -->|EF Core| SSDB
    WC -->|Identity| APPDB
    
    %% DTO mapping
    SS <-->|Entity ↔ DTO| SDTO
    SS <-->|Entity operations| RENT
    
    %% Apply styles
    class WC,WV,WM,WP webLayer
    class SI,SS,SDTO serviceLayer
    class RI,SR,RENT repositoryLayer
    class SI,RI interface
    class SSDB,APPDB,IDBCONTEXT dbContext
    class IUSER,APPUSER,APPDB identity
    class RENT entity
```

---

## 🔄 Interface Usage & Polymorphism Patterns

```mermaid
graph LR
    %% Styling
    classDef interface fill:#fff3e0,stroke:#f57c00,stroke-width:3px
    classDef concrete fill:#e8f5e8,stroke:#388e3c,stroke-width:2px
    classDef client fill:#e1f5fe,stroke:#0277bd,stroke-width:2px

    %% Interface Pattern
    subgraph "🎭 Polymorphism in Action"
        CONTROLLER["ShoesController<br/>👤 CLIENT CODE<br/>Depends on: IShoeService<br/>Uses: Dependency Injection<br/>Benefit: Polymorphism"]
        
        ISERVICE["IShoeService<br/>📋 CONTRACT/INTERFACE<br/>GetAllShoesAsync<br/>CreateShoeAsync<br/>CreatePurchaseOrderAsync"]
        
        SERVICE1["ShoeService<br/>🔧 IMPLEMENTATION 1<br/>Production Code<br/>Uses: IShoeRepository<br/>Maps: Entity to DTO"]
        
        SERVICE2["MockShoeService<br/>🧪 IMPLEMENTATION 2<br/>Testing Code<br/>Returns: Mock Data<br/>No Database Dependency"]
        
        IREPO["IShoeRepository<br/>📋 CONTRACT/INTERFACE<br/>GetAllShoesAsync<br/>CreateShoeAsync<br/>Data Access Layer"]
        
        REPO1["ShoeRepository<br/>🔧 IMPLEMENTATION 1<br/>EF Core<br/>Uses: ShoeShopDbContext<br/>LINQ Queries"]
        
        REPO2["InMemoryShoeRepository<br/>🧪 IMPLEMENTATION 2<br/>Testing<br/>Uses: List of Shoe<br/>No Database"]
    end
    
    %% Dependencies showing polymorphism
    CONTROLLER -.->|"depends on interface<br/>(not concrete class)"| ISERVICE
    ISERVICE <-.->|"implements<br/>(polymorphism)"| SERVICE1
    ISERVICE <-.->|"implements<br/>(polymorphism)"| SERVICE2
    
    SERVICE1 -.->|"depends on interface<br/>(not concrete class)"| IREPO
    IREPO <-.->|"implements<br/>(polymorphism)"| REPO1
    IREPO <-.->|"implements<br/>(polymorphism)"| REPO2
    
    %% Apply styles
    class ISERVICE,IREPO interface
    class SERVICE1,SERVICE2,REPO1,REPO2 concrete
    class CONTROLLER client
```

### **Polymorphism Code Examples:**

**Controller Implementation:**
```csharp
public class ShoesController : Controller
{
    private readonly IShoeService _service; // Interface dependency
    
    public ShoesController(IShoeService service)
    {
        _service = service; // Polymorphism in action!
    }
    
    public async Task<IActionResult> Index()
    {
        var shoes = await _service.GetAllShoesAsync();
        return View(shoes);
    }
}
```

**Interface Definition:**
```csharp
public interface IShoeService
{
    Task<IEnumerable<ShoeDto>> GetAllShoesAsync();
    Task<ShoeDto> CreateShoeAsync(CreateShoeDto dto);
    Task<PurchaseOrderDto> CreatePurchaseOrderAsync(CreatePurchaseOrderDto dto);
}
```

**Production Implementation:**
```csharp
public class ShoeService : IShoeService
{
    private readonly IShoeRepository _repo;
    
    public async Task<IEnumerable<ShoeDto>> GetAllShoesAsync()
    {
        var entities = await _repo.GetAllShoesAsync();
        return entities.Select(MapToDto);
    }
}
```

**Test Implementation:**
```csharp
public class MockShoeService : IShoeService
{
    public async Task<IEnumerable<ShoeDto>> GetAllShoesAsync()
    {
        return await Task.FromResult(GetMockShoes());
    }
}
```

---

## 🏛️ Inheritance Hierarchy - ASP.NET Core Identity

```mermaid
classDiagram
    %% Identity inheritance hierarchy
    class IdentityUser {
        <<Base Class>>
        +string Id
        +string UserName
        +string Email
        +string PasswordHash
        +string SecurityStamp
        +string PhoneNumber
        +bool EmailConfirmed
        +DateTimeOffset LockoutEnd
        +int AccessFailedCount
        +bool TwoFactorEnabled
    }
    
    class ApplicationUser {
        <<Derived Class>>
        +string FirstName
        +string LastName
        +string Role
        +DateTime CreatedDate
        +GetFullName() string
        +IsInRole(role) bool
    }
    
    class IdentityDbContext~TUser~ {
        <<Generic Base Context>>
        +DbSet~TUser~ Users
        +DbSet~IdentityRole~ Roles
        +DbSet~IdentityUserClaim~ UserClaims
        +DbSet~IdentityUserRole~ UserRoles
        +DbSet~IdentityUserLogin~ UserLogins
        +DbSet~IdentityRoleClaim~ RoleClaims
        +DbSet~IdentityUserToken~ UserTokens
        #OnModelCreating(ModelBuilder) void
    }
    
    class ApplicationDbContext {
        <<Concrete Context>>
        +ApplicationDbContext(DbContextOptions options)
        #OnModelCreating(ModelBuilder) void
        +SeedRoles() async Task
        +SeedDefaultAdmin() async Task
    }
    
    class DbContext {
        <<EF Core Base>>
        +SaveChanges() int
        +SaveChangesAsync() Task~int~
        +Set~TEntity~() DbSet~TEntity~
        +Entry~TEntity~(entity) EntityEntry~TEntity~
        #OnModelCreating(ModelBuilder) void
        #OnConfiguring(DbContextOptionsBuilder) void
    }
    
    %% Business DbContext (separate hierarchy)
    class ShoeShopDbContext {
        <<Business Data Context>>
        +DbSet~Shoe~ Shoes
        +DbSet~ShoeColorVariation~ ShoeColorVariations
        +DbSet~PurchaseOrder~ PurchaseOrders
        +DbSet~PurchaseOrderItem~ PurchaseOrderItems
        +DbSet~Supplier~ Suppliers
        +DbSet~StockPullOut~ StockPullOuts
        #OnModelCreating(ModelBuilder) void
    }
    
    %% Inheritance relationships
    IdentityUser <|-- ApplicationUser : inherits
    DbContext <|-- IdentityDbContext~TUser~ : inherits
    IdentityDbContext~TUser~ <|-- ApplicationDbContext : inherits
    DbContext <|-- ShoeShopDbContext : inherits
    
    %% Generic relationship
    ApplicationDbContext --> ApplicationUser : uses as TUser
    
    %% Notes
    note for ApplicationUser "Custom properties extend\nbase IdentityUser functionality"
    note for ApplicationDbContext "Handles authentication data\nLocated in Web Layer"
    note for ShoeShopDbContext "Handles business data\nLocated in Repository Layer"
```

---

## 🔧 Dependency Injection Configuration

```mermaid
graph TD
    %% Styling
    classDef config fill:#fff8e1,stroke:#ff8f00,stroke-width:2px
    classDef registration fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    classDef lifetime fill:#e8f5e8,stroke:#388e3c,stroke-width:2px

    subgraph "⚙️ DI Container Setup (Program.cs)"
        CONFIG["Configuration Setup<br/>Country-based DbContext<br/>PH = SQLite<br/>US = In-Memory<br/>Environment-specific"]
        
        IDENTITY["Identity Configuration<br/>ApplicationDbContext<br/>ApplicationUser<br/>Password Policies<br/>Role Management"]
        
        SERVICES["Service Registration<br/>Interface-based DI<br/>IShoeService → ShoeService<br/>IShoeRepository → ShoeRepository<br/>Enables Polymorphism"]
        
        LIFETIME["Service Lifetimes<br/>Scoped: Per HTTP Request<br/>Singleton: Application Life<br/>Transient: Per Injection<br/>DbContext Management"]
    end
    
    CONFIG --> IDENTITY
    IDENTITY --> SERVICES
    SERVICES --> LIFETIME
    
    class CONFIG config
    class IDENTITY,SERVICES registration
    class LIFETIME lifetime
```

### **Dependency Injection Code Examples:**

**Configuration Setup:**
```csharp
var builder = WebApplication.CreateBuilder(args);

// Country-based DbContext configuration
var country = builder.Configuration["AppSettings:Country"];

if (country == "PH")
{
    builder.Services.AddDbContext<ShoeShopDbContext>(options =>
        options.UseSqlite(connectionString));
}
else
{
    builder.Services.AddDbContext<ShoeShopDbContext>(options =>
        options.UseInMemoryDatabase("ShoeShopInMemory"));
}
```

**Identity Configuration:**
```csharp
// Identity DbContext (separate from business data)
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlite(identityConnectionString));
    
builder.Services.AddDefaultIdentity<ApplicationUser>(options => {
    options.Password.RequireDigit = true;
    options.Password.RequiredLength = 6;
}).AddEntityFrameworkStores<ApplicationDbContext>();
```

**Service Registration:**
```csharp
// Interface-based registration (enables polymorphism)
builder.Services.AddScoped<IShoeRepository, ShoeRepository>();
builder.Services.AddScoped<IShoeService, ShoeService>();

// Alternative implementations for testing:
// builder.Services.AddScoped<IShoeService, MockShoeService>();
// builder.Services.AddScoped<IShoeRepository, InMemoryShoeRepository>();
```

---

## 🎯 Key Architectural Benefits

### **🔹 Interface-Based Design (Polymorphism)**
- **Loose Coupling**: Controllers depend on `IShoeService`, not concrete `ShoeService`
- **Testability**: Easy to inject mock implementations for unit testing
- **Flexibility**: Can swap implementations without changing client code
- **SOLID Principles**: Dependency Inversion Principle (depend on abstractions)

### **🔹 Inheritance & Extension**
- **Identity Extension**: `ApplicationUser` inherits from `IdentityUser`
- **DbContext Hierarchy**: Both contexts inherit from `DbContext`
- **Custom Properties**: Add business-specific fields to Identity entities
- **Override Methods**: Customize behavior through virtual method overrides

### **🔹 Separation of Concerns**
- **Business Data**: `ShoeShopDbContext` (Repository layer)
- **Identity Data**: `ApplicationDbContext` (Web layer)  
- **Different Purposes**: Domain logic vs. authentication logic
- **Independent Evolution**: Each context can evolve separately

### **🔹 Configuration-Driven Behavior**
- **Country-Based DB**: PH = SQLite, US = In-Memory
- **Environment-Specific**: Development vs. Production settings
- **Feature Toggles**: Enable/disable functionality via configuration
- **Connection Strings**: Flexible database targeting

---

## 🔄 Data Flow & Layer Communication

```mermaid
sequenceDiagram
    participant U as 👤 User
    participant C as 🎮 Controller
    participant IS as 📋 IShoeService
    participant SS as 🔧 ShoeService
    participant IR as 📋 IShoeRepository
    participant SR as 🔧 ShoeRepository
    participant DB as 🗄️ ShoeShopDbContext
    participant ID as 👥 ApplicationDbContext
    
    Note over U,ID: Create New Shoe Flow
    
    U->>+C: POST /Shoes/Create
    Note over C: [Authorize] - Check authentication
    C->>+ID: Verify user identity
    ID-->>-C: User authenticated
    
    C->>+IS: CreateShoeAsync(CreateShoeDto)
    Note over IS: Interface call (polymorphism)
    IS->>+SS: Concrete implementation
    
    SS->>SS: Validate DTO
    SS->>SS: Map DTO → Entity
    
    SS->>+IR: CreateShoeAsync(Shoe entity)
    Note over IR: Interface call (polymorphism)  
    IR->>+SR: Concrete implementation
    
    SR->>+DB: context.Shoes.Add(shoe)
    SR->>+DB: context.SaveChangesAsync()
    DB-->>-SR: Shoe saved
    SR-->>-IR: Shoe entity
    IR-->>-SS: Shoe entity
    
    SS->>SS: Map Entity → DTO
    SS-->>-IS: ShoeDto
    IS-->>-C: ShoeDto
    
    C->>C: TempData["Success"] = "Shoe created!"
    C-->>-U: Redirect to Index
    
    Note over U,ID: Polymorphism enables easy testing & swapping of implementations
```

---

## 🧪 Testing Architecture Benefits

### **Interface Mocking for Unit Tests**
```csharp
// Easy to test controllers with interface mocking
[Test]
public async Task CreateShoe_ValidDto_ReturnsRedirectToIndex()
{
    // Arrange
    var mockService = new Mock<IShoeService>();
    var controller = new ShoesController(mockService.Object);
    var createDto = new CreateShoeDto { Name = "Test Shoe" };
    
    // Act
    var result = await controller.Create(createDto);
    
    // Assert
    var redirectResult = Assert.IsType<RedirectToActionResult>(result);
    Assert.Equal("Index", redirectResult.ActionName);
}
```

### **Multiple Implementation Support**
```csharp
// Easy to switch implementations in Program.cs
#if TESTING
    builder.Services.AddScoped<IShoeService, MockShoeService>();
    builder.Services.AddScoped<IShoeRepository, InMemoryShoeRepository>();
#else
    builder.Services.AddScoped<IShoeService, ShoeService>();
    builder.Services.AddScoped<IShoeRepository, ShoeRepository>();
#endif
```

---

## 📊 Summary

This architecture demonstrates several key software engineering principles:

1. **🎭 Polymorphism**: Interface implementations allow runtime behavior switching
2. **🧬 Inheritance**: Identity system extension with custom properties
3. **🔄 Dependency Inversion**: High-level modules depend on abstractions
4. **🎯 Single Responsibility**: Each layer has a distinct purpose
5. **🔧 Open/Closed**: Open for extension, closed for modification
6. **🧪 Testability**: Interface-based design enables comprehensive unit testing
7. **⚙️ Configuration**: Behavior driven by external configuration
8. **🏗️ Separation**: Business logic separate from infrastructure concerns

The result is a maintainable, testable, and flexible system that can evolve with changing requirements while maintaining clean architectural boundaries.
