# Service Layer - Complete Lesson Plan & Discussion

## Learning Objectives
By the end of this lesson, students will understand:
- Service layer fundamentals and responsibilities
- Business logic encapsulation and separation
- Data Transfer Objects (DTOs) design and implementation
- Service pattern theory and practical application
- Input validation and business rule enforcement
- Orchestration of multiple data operations
- Error handling and exception management
- Configuration injection and environment-aware logic
- Polymorphism in service implementations
- Testing strategies for business logic

---

## Lesson 1: Introduction to Service Layer

### 1.1 What is a Service Layer?

The **Service Layer** acts as a **facade** that encapsulates business logic and provides a simplified interface for the presentation layer. It sits between the controllers and the data access layer.

#### Key Responsibilities:
- **Business Logic**: Implementation of business rules and calculations
- **Validation**: Input validation and business rule enforcement
- **Orchestration**: Coordinating multiple repository operations
- **Data Transformation**: Converting between DTOs and domain models
- **Transaction Management**: Ensuring business operations are atomic
- **Security**: Authorization and business-level security checks

#### Why Need a Service Layer?
```
Without Service Layer:
Controller → Repository → Database
❌ Business logic scattered in controllers
❌ Hard to reuse business operations
❌ Difficult to test business rules
❌ Controllers become fat and complex

With Service Layer:
Controller → Service → Repository → Database
✅ Business logic centralized
✅ Reusable business operations
✅ Easy to test business rules
✅ Thin controllers, focused services
```

### 1.2 Service Layer Patterns

#### 1. Domain Service Pattern
```csharp
public class ShoeService
{
    // Business operations specific to shoes
    public decimal CalculateDiscount(Shoe shoe, Customer customer)
    {
        // Complex business logic for discount calculation
    }
    
    public bool CanChangeColor(Shoe shoe, string newColor)
    {
        // Business rules for color changing
    }
}
```

#### 2. Application Service Pattern ⭐ (Our Choice)
```csharp
public interface IShoeService
{
    Task<ShoeDto> GetShoeByIdAsync(int id);
    Task<ShoeDto> CreateShoeAsync(CreateShoeDto createDto);
    Task<bool> ChangeShoeColorAsync(ChangeColorDto changeDto);
}

public class ShoeService : IShoeService
{
    // Orchestrates domain objects and repositories
    // Handles DTOs and business workflows
}
```

#### 3. CQRS Service Pattern
Separates Command (write) and Query (read) services:
```csharp
public interface IShoeQueryService
{
    Task<ShoeDto> GetShoeByIdAsync(int id);
    Task<IEnumerable<ShoeDto>> SearchShoesAsync(string term);
}

public interface IShoeCommandService
{
    Task<ShoeDto> CreateShoeAsync(CreateShoeDto dto);
    Task<ShoeDto> UpdateShoeAsync(UpdateShoeDto dto);
}
```

### 1.3 Service Layer Benefits

1. **Testability**: Business logic can be unit tested independently
2. **Reusability**: Services can be used by multiple controllers or applications
3. **Maintainability**: Business rules centralized in one place
4. **Transaction Control**: Can manage complex transactions across repositories
5. **Security**: Centralized authorization logic
6. **Performance**: Can implement caching and optimization strategies

---

## Lesson 2: Data Transfer Objects (DTOs) Deep Dive

### 2.1 What are DTOs and Why Use Them?

DTOs are **simple objects** that carry data between different layers or services. They act as **contracts** between layers.

#### Purpose of DTOs:
- **Decoupling**: Separate internal models from external APIs
- **Versioning**: Support multiple API versions
- **Security**: Control data exposure and prevent over-posting
- **Performance**: Transfer only necessary data
- **Validation**: Layer-specific validation rules

### 2.2 DTO Design Patterns

#### 1. Input DTOs (Commands)

⚠️ **CRITICAL**: DTOs use **VALIDATION annotations**, NOT EF Core annotations!

```csharp
using System.ComponentModel.DataAnnotations;  // For validation, NOT EF Core mapping

public class CreateShoeDto  // DTO = Data Transfer Object (API input)
{
    // ❌ NO [Key] - DTOs are not database entities!
    // ❌ NO [ForeignKey] - DTOs don't define database relationships!
    // ❌ NO [Column] - DTOs are not mapped to database tables!
    
    [Required(ErrorMessage = "Shoe name is required")]           // ✅ Validation only
    [MaxLength(100, ErrorMessage = "Name cannot exceed 100 characters")]  // ✅ Input length check
    [MinLength(2, ErrorMessage = "Name must be at least 2 characters")]   // ✅ Input length check
    public string Name { get; set; } = string.Empty;
    
    [Required(ErrorMessage = "Brand is required")]              // ✅ Validation only
    [MaxLength(100, ErrorMessage = "Brand cannot exceed 100 characters")] // ✅ Input length check
    public string Brand { get; set; } = string.Empty;
    
    [Range(0.01, double.MaxValue, ErrorMessage = "Price must be greater than 0")] // ✅ Value validation
    public decimal Price { get; set; }
    
    // Optional properties
    [MaxLength(500, ErrorMessage = "Description too long")]     // ✅ Input length check
    public string? Description { get; set; }
    
    [Url(ErrorMessage = "Invalid URL format")]                 // ✅ Format validation
    public string? ImageUrl { get; set; }
    
    [RegularExpression(@"^[A-Za-z\s]+$", ErrorMessage = "Only letters and spaces allowed")] // ✅ Pattern validation
    public string? Category { get; set; }
}
```

**Remember**: 
- **Entity Models** (Shoe, ShoeColorVariation) = EF Core annotations for database mapping
- **DTOs** (CreateShoeDto, UpdateShoeDto) = Validation annotations for input validation

#### 2. Output DTOs (Queries)

💡 **Output DTOs typically have NO validation annotations** - they're for sending data TO the client.

```csharp
public class ShoeDto  // DTO for API output (no validation needed)
{
    // ❌ NO validation annotations - this is OUTPUT data
    // ❌ NO [Key] - DTOs are not database entities!
    // ✅ Plain properties for data transfer
    
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Brand { get; set; } = string.Empty;
    public string Size { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string? Description { get; set; }
    public bool IsAvailable { get; set; }
    public DateTime CreatedAt { get; set; }
    
    // Computed properties (calculated by service layer)
    public List<string> AvailableColors { get; set; } = new();
    public int ColorVariationsCount => ColorVariations.Count;
    public string FormattedPrice => Price.ToString("C");
    public string DisplayName => $"{Brand} {Name}";
    
    // Nested DTOs (also no validation - output only)
    public List<ShoeColorVariationDto> ColorVariations { get; set; } = new();
}

// Nested DTO - also output only
public class ShoeColorVariationDto
{
    public int Id { get; set; }
    public string ColorName { get; set; } = string.Empty;
    public string HexCode { get; set; } = string.Empty;
    public bool IsAvailable { get; set; }
    public int StockQuantity { get; set; }
}
```

#### 3. Operation-Specific DTOs
```csharp
public class ChangeColorDto
{
    [Required]
    [Range(1, int.MaxValue, ErrorMessage = "Invalid shoe ID")]
    public int ShoeId { get; set; }
    
    [Required(ErrorMessage = "Color name is required")]
    [MaxLength(30)]
    public string ColorName { get; set; } = string.Empty;
}

public class ShoeSearchDto
{
    public string? SearchTerm { get; set; }
    public string? Brand { get; set; }
    public decimal? MinPrice { get; set; }
    public decimal? MaxPrice { get; set; }
    public List<string>? Colors { get; set; }
    public int PageNumber { get; set; } = 1;
    public int PageSize { get; set; } = 10;
}
```

### 2.3 DTO Validation Strategies

#### 1. Data Annotations
```csharp
public class CreateShoeDto
{
    [Required]
    [StringLength(100, MinimumLength = 2)]
    public string Name { get; set; } = string.Empty;
    
    [Range(0.01, 99999.99)]
    [DisplayFormat(DataFormatString = "{0:C}")]
    public decimal Price { get; set; }
    
    [EmailAddress]
    public string? ContactEmail { get; set; }
    
    [RegularExpression(@"^[A-Z]{2}[0-9]{6}$")]
    public string? ProductCode { get; set; }
}
```

#### 2. Custom Validation Attributes
```csharp
public class ValidShoeColorAttribute : ValidationAttribute
{
    private readonly string[] _validColors = { "White", "Black", "Red", "Blue", "Green" };
    
    public override bool IsValid(object value)
    {
        if (value is string color)
        {
            return _validColors.Contains(color, StringComparer.OrdinalIgnoreCase);
        }
        return false;
    }
    
    public override string FormatErrorMessage(string name)
    {
        return $"{name} must be one of: {string.Join(", ", _validColors)}";
    }
}

public class CreateShoeDto
{
    [Required]
    public string Name { get; set; } = string.Empty;
    
    [ValidShoeColor]
    public string BaseColor { get; set; } = string.Empty;
}
```

#### 3. FluentValidation (Alternative Approach)
```csharp
public class CreateShoeDtoValidator : AbstractValidator<CreateShoeDto>
{
    public CreateShoeDtoValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Name is required")
            .Length(2, 100).WithMessage("Name must be between 2 and 100 characters");
            
        RuleFor(x => x.Price)
            .GreaterThan(0).WithMessage("Price must be greater than 0")
            .LessThan(10000).WithMessage("Price cannot exceed $10,000");
            
        RuleFor(x => x.BaseColor)
            .Must(BeValidColor).WithMessage("Invalid color specified");
    }
    
    private bool BeValidColor(string color)
    {
        var validColors = new[] { "White", "Black", "Red", "Blue", "Green" };
        return validColors.Contains(color, StringComparer.OrdinalIgnoreCase);
    }
}
```

---

## Lesson 3: Business Logic Implementation

### 3.1 What Constitutes Business Logic?

Business logic represents the **real-world rules** and **processes** that govern how your application behaves.

#### Types of Business Logic:

1. **Validation Rules**: What data is considered valid?
2. **Calculation Logic**: How are derived values computed?
3. **Workflow Logic**: What steps must occur in what order?
4. **Authorization Logic**: Who can perform what actions?
5. **Business Rules**: What constraints apply to operations?

### 3.2 Business Logic in Service Layer

```csharp
public class ShoeService : IShoeService
{
    private readonly ShoeShopDbContext _context;  // Direct DbContext usage (modern approach)
    private readonly ILogger<ShoeService> _logger;

    public async Task<ShoeDto> CreateShoeAsync(CreateShoeDto createDto)
    {
        _logger.LogInformation("Creating new shoe: {ShoeName}", createDto.Name);
        
        // 1. Business Validation
        await ValidateCreateShoeBusinessRulesAsync(createDto);
        
        // 2. Apply Business Logic
        var shoe = MapToBusinessEntity(createDto);
        ApplyBusinessDefaults(shoe);
        
        // 3. Persist Data
        var createdShoe = await _repository.CreateShoeAsync(shoe);
        
        // 4. Business Rule: Create Default Color Variation
        await CreateDefaultColorVariationAsync(createdShoe.Id, createDto.BaseColor);
        
        // 5. Apply Post-Creation Logic
        await NotifyShoeCreatedAsync(createdShoe);
        
        return MapToDto(createdShoe);
    }
}
```

### 3.3 Business Validation Implementation

```csharp
private async Task ValidateCreateShoeBusinessRulesAsync(CreateShoeDto createDto)
{
    // Rule 1: No duplicate names within same brand
    var existingShoes = await _repository.GetShoesByBrandAsync(createDto.Brand);
    if (existingShoes.Any(s => s.Name.Equals(createDto.Name, StringComparison.OrdinalIgnoreCase)))
    {
        throw new BusinessValidationException(
            $"A shoe with name '{createDto.Name}' already exists for brand '{createDto.Brand}'");
    }
    
    // Rule 2: Price must be within business acceptable range
    if (createDto.Price > 5000)
    {
        throw new BusinessValidationException("Shoe price cannot exceed $5,000");
    }
    
    // Rule 3: Brand-specific validation
    if (createDto.Brand.ToLower() == "nike" && !createDto.Name.ToLower().Contains("nike"))
    {
        throw new BusinessValidationException("Nike shoes must include 'Nike' in the name");
    }
    
    // Rule 4: Seasonal restrictions (example)
    var currentSeason = GetCurrentSeason();
    if (currentSeason == "Summer" && createDto.BaseColor == "Black")
    {
        _logger.LogWarning("Creating black shoe in summer season");
    }
}

private Season GetCurrentSeason()
{
    var month = DateTime.Now.Month;
    return month switch
    {
        12 or 1 or 2 => Season.Winter,
        3 or 4 or 5 => Season.Spring,
        6 or 7 or 8 => Season.Summer,
        9 or 10 or 11 => Season.Fall,
        _ => Season.Unknown
    };
}
```

### 3.4 Business Calculations and Logic

```csharp
public class ShoeService : IShoeService
{
    public async Task<ShoeDto> CalculateDynamicPricingAsync(int shoeId)
    {
        var shoe = await _repository.GetShoeByIdAsync(shoeId);
        if (shoe == null) throw new EntityNotFoundException($"Shoe {shoeId} not found");
        
        // Business Logic: Dynamic pricing based on multiple factors
        var basePrice = shoe.Price;
        var finalPrice = basePrice;
        
        // Factor 1: Demand-based pricing
        var popularityScore = await CalculatePopularityScoreAsync(shoeId);
        if (popularityScore > 0.8m)
        {
            finalPrice *= 1.15m; // 15% markup for popular shoes
        }
        
        // Factor 2: Inventory-based pricing
        var stockLevel = await GetStockLevelAsync(shoeId);
        if (stockLevel < 5)
        {
            finalPrice *= 1.1m; // 10% markup for low stock
        }
        
        // Factor 3: Seasonal adjustments
        var seasonalMultiplier = GetSeasonalPriceMultiplier(shoe.BaseColor);
        finalPrice *= seasonalMultiplier;
        
        // Factor 4: Brand premium
        var brandMultiplier = GetBrandPremiumMultiplier(shoe.Brand);
        finalPrice *= brandMultiplier;
        
        // Business Rule: Round to nearest $0.99
        finalPrice = Math.Floor(finalPrice) + 0.99m;
        
        var shoeDto = MapToDto(shoe);
        shoeDto.Price = finalPrice;
        shoeDto.OriginalPrice = basePrice;
        shoeDto.PriceAdjustmentReason = BuildPriceAdjustmentReason(popularityScore, stockLevel);
        
        return shoeDto;
    }
}
```

---

## Lesson 4: Service Orchestration and Workflows

### 4.1 What is Service Orchestration?

Service orchestration involves **coordinating multiple operations** across different repositories or services to complete a complex business workflow.

### 4.2 Transaction Management

```csharp
public class ShoeService : IShoeService
{
    private readonly IShoeRepository _shoeRepository;
    private readonly IInventoryRepository _inventoryRepository;
    private readonly INotificationService _notificationService;

    public async Task<ShoeDto> CreateShoeWithInventoryAsync(CreateShoeWithInventoryDto createDto)
    {
        // Use transaction to ensure all operations succeed or none do
        using var transaction = await _context.Database.BeginTransactionAsync();
        
        try
        {
            // Step 1: Create the shoe
            var shoe = MapToShoe(createDto.ShoeData);
            var createdShoe = await _shoeRepository.CreateShoeAsync(shoe);
            
            // Step 2: Create color variations
            foreach (var colorDto in createDto.ColorVariations)
            {
                var colorVariation = new ShoeColorVariation
                {
                    ShoeId = createdShoe.Id,
                    ColorName = colorDto.ColorName,
                    HexCode = colorDto.HexCode,
                    StockQuantity = colorDto.InitialStock
                };
                await _shoeRepository.CreateColorVariationAsync(colorVariation);
            }
            
            // Step 3: Create inventory records
            foreach (var inventoryDto in createDto.InventoryData)
            {
                var inventoryRecord = new InventoryRecord
                {
                    ShoeId = createdShoe.Id,
                    Location = inventoryDto.Location,
                    Quantity = inventoryDto.Quantity
                };
                await _inventoryRepository.CreateInventoryRecordAsync(inventoryRecord);
            }
            
            // Step 4: Send notifications (non-critical, don't fail transaction)
            try
            {
                await _notificationService.NotifyNewShoeCreatedAsync(createdShoe);
            }
            catch (Exception ex)
            {
                _logger.LogWarning(ex, "Failed to send notification for shoe {ShoeId}", createdShoe.Id);
                // Don't fail the transaction for notification issues
            }
            
            // Commit transaction
            await transaction.CommitAsync();
            
            _logger.LogInformation("Successfully created shoe {ShoeId} with inventory", createdShoe.Id);
            return MapToDto(createdShoe);
        }
        catch (Exception)
        {
            // Rollback transaction on any failure
            await transaction.RollbackAsync();
            throw;
        }
    }
}
```

### 4.3 Complex Business Workflows

```csharp
public async Task<ShoeColorChangeResultDto> ProcessColorChangeRequestAsync(ChangeColorDto changeDto)
{
    _logger.LogInformation("Processing color change request for shoe {ShoeId} to {Color}", 
        changeDto.ShoeId, changeDto.ColorName);
    
    // Step 1: Validate the request
    var validationResult = await ValidateColorChangeRequestAsync(changeDto);
    if (!validationResult.IsValid)
    {
        return new ShoeColorChangeResultDto 
        { 
            Success = false, 
            ErrorMessage = validationResult.ErrorMessage 
        };
    }
    
    // Step 2: Check color availability and stock
    var availabilityCheck = await CheckColorAvailabilityAsync(changeDto.ShoeId, changeDto.ColorName);
    if (!availabilityCheck.IsAvailable)
    {
        return new ShoeColorChangeResultDto 
        { 
            Success = false, 
            ErrorMessage = "Selected color is not available",
            SuggestedColors = availabilityCheck.AlternativeColors
        };
    }
    
    // Step 3: Apply business rules for color change
    var businessRuleCheck = await ApplyColorChangeBusinessRulesAsync(changeDto);
    if (!businessRuleCheck.CanProceed)
    {
        return new ShoeColorChangeResultDto 
        { 
            Success = false, 
            ErrorMessage = businessRuleCheck.ReasonCode,
            RequiresApproval = businessRuleCheck.RequiresManagerApproval
        };
    }
    
    // Step 4: Execute the color change
    var changeSuccess = await _repository.ChangeShoeColorAsync(changeDto.ShoeId, changeDto.ColorName);
    
    if (changeSuccess)
    {
        // Step 5: Update related systems
        await UpdateInventorySystemAsync(changeDto.ShoeId, changeDto.ColorName);
        await LogColorChangeAsync(changeDto);
        await NotifyStakeholdersAsync(changeDto);
        
        // Step 6: Return success result
        var updatedShoe = await GetShoeByIdAsync(changeDto.ShoeId);
        return new ShoeColorChangeResultDto 
        { 
            Success = true, 
            UpdatedShoe = updatedShoe,
            ChangeId = Guid.NewGuid().ToString()
        };
    }
    
    return new ShoeColorChangeResultDto 
    { 
        Success = false, 
        ErrorMessage = "Color change operation failed" 
    };
}
```

---

## Lesson 5: Configuration and Environment-Aware Logic

### 5.1 Configuration Injection in Services

```csharp
public class ShoeService : IShoeService
{
    private readonly IShoeRepository _repository;
    private readonly IConfiguration _configuration;
    private readonly ILogger<ShoeService> _logger;
    private readonly string _currentCountry;
    private readonly ShoeServiceOptions _options;

    public ShoeService(
        IShoeRepository repository, 
        IConfiguration configuration,
        IOptions<ShoeServiceOptions> options,
        ILogger<ShoeService> logger)
    {
        _repository = repository;
        _configuration = configuration;
        _logger = logger;
        _currentCountry = _configuration["AppSettings:Country"] ?? "US";
        _options = options.Value;
    }
}

// Configuration options class
public class ShoeServiceOptions
{
    public const string SectionName = "ShoeService";
    
    public decimal MaxPrice { get; set; } = 1000;
    public bool EnableDynamicPricing { get; set; } = false;
    public string DefaultCurrency { get; set; } = "USD";
    public List<string> ValidColors { get; set; } = new();
    public Dictionary<string, decimal> BrandMultipliers { get; set; } = new();
}
```

### 5.2 Environment-Aware Business Logic

```csharp
public class ShoeService : IShoeService
{
    public async Task<ShoeDto> CreateShoeAsync(CreateShoeDto createDto)
    {
        // Apply country-specific business rules
        ApplyCountrySpecificValidation(createDto);
        
        var shoe = MapToShoe(createDto);
        
        // Apply country-specific defaults
        ApplyCountrySpecificDefaults(shoe);
        
        var createdShoe = await _repository.CreateShoeAsync(shoe);
        
        // Country-specific post-processing
        await ApplyCountrySpecificPostProcessingAsync(createdShoe);
        
        return MapToDto(createdShoe);
    }

    private void ApplyCountrySpecificValidation(CreateShoeDto createDto)
    {
        switch (_currentCountry.ToUpper())
        {
            case "PH": // Philippines
                if (createDto.Price > 20000) // PHP 20,000
                    throw new BusinessValidationException("Price exceeds Philippines maximum");
                break;
                
            case "US": // United States
                if (createDto.Price > 5000) // USD 5,000
                    throw new BusinessValidationException("Price exceeds US maximum");
                break;
                
            case "EU": // European Union
                ValidateEUCompliance(createDto);
                break;
        }
    }
    
    private void ApplyCountrySpecificDefaults(Shoe shoe)
    {
        // Apply tax rates based on country
        shoe.TaxRate = _currentCountry.ToUpper() switch
        {
            "PH" => 0.12m, // 12% VAT
            "US" => 0.08m, // Average sales tax
            "EU" => 0.20m, // 20% VAT
            _ => 0.0m
        };
        
        // Apply currency
        shoe.Currency = _currentCountry.ToUpper() switch
        {
            "PH" => "PHP",
            "US" => "USD",
            "EU" => "EUR",
            _ => "USD"
        };
        
        // Apply size system
        shoe.SizeSystem = _currentCountry.ToUpper() switch
        {
            "PH" => "US",
            "US" => "US",
            "EU" => "EU",
            _ => "US"
        };
    }

    public string GetDataSourceInfo()
    {
        var dataSourceType = _currentCountry.ToUpper() switch
        {
            "PH" => "SQLite (Persistent Storage)",
            "US" => "In-Memory (Fast Development)",
            _ => "In-Memory (Default)"
        };
        
        var environment = _configuration["ASPNETCORE_ENVIRONMENT"] ?? "Unknown";
        
        return $"Country: {_currentCountry}, Environment: {environment}, Data Source: {dataSourceType}";
    }
}
```

---

## Lesson 6: Service Layer Polymorphism

### 6.1 Interface-Based Service Design

```csharp
public interface IShoeService
{
    Task<IEnumerable<ShoeDto>> GetAllShoesAsync();
    Task<ShoeDto?> GetShoeByIdAsync(int id);
    Task<ShoeDto> CreateShoeAsync(CreateShoeDto createDto);
    Task<bool> DeleteShoeAsync(int id);
    
    // Business operations
    Task<bool> ChangeShoeColorAsync(ChangeColorDto changeDto);
    Task<decimal> CalculatePriceAsync(int shoeId);
    Task<bool> IsShoeAvailableAsync(int shoeId);
    
    // Configuration operations
    string GetDataSourceInfo();
    Task<bool> TestConnectionAsync();
}
```

### 6.2 Multiple Service Implementations

#### 1. Base Service Implementation
```csharp
public class ShoeService : IShoeService
{
    protected readonly IShoeRepository _repository;
    protected readonly ILogger<ShoeService> _logger;

    public ShoeService(IShoeRepository repository, ILogger<ShoeService> logger)
    {
        _repository = repository;
        _logger = logger;
    }

    public virtual async Task<IEnumerable<ShoeDto>> GetAllShoesAsync()
    {
        _logger.LogInformation("Getting all shoes");
        var shoes = await _repository.GetAllShoesAsync();
        return shoes.Select(MapToDto);
    }
    
    // Other base implementations...
}
```

#### 2. Cached Service Implementation (Decorator Pattern)
```csharp
public class CachedShoeService : IShoeService
{
    private readonly IShoeService _innerService;
    private readonly IMemoryCache _cache;
    private readonly ILogger<CachedShoeService> _logger;

    public CachedShoeService(
        IShoeService innerService, 
        IMemoryCache cache,
        ILogger<CachedShoeService> logger)
    {
        _innerService = innerService;
        _cache = cache;
        _logger = logger;
    }

    public async Task<IEnumerable<ShoeDto>> GetAllShoesAsync()
    {
        const string cacheKey = "all-shoes";
        
        if (_cache.TryGetValue(cacheKey, out IEnumerable<ShoeDto>? cachedShoes))
        {
            _logger.LogInformation("Returning shoes from cache");
            return cachedShoes!;
        }
        
        _logger.LogInformation("Shoes not in cache, fetching from service");
        var shoes = await _innerService.GetAllShoesAsync();
        
        var cacheOptions = new MemoryCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(15),
            SlidingExpiration = TimeSpan.FromMinutes(5),
            Priority = CacheItemPriority.Normal
        };
        
        _cache.Set(cacheKey, shoes, cacheOptions);
        return shoes;
    }

    public async Task<ShoeDto> CreateShoeAsync(CreateShoeDto createDto)
    {
        // Clear cache when data changes
        _cache.Remove("all-shoes");
        _cache.Remove($"shoes-brand-{createDto.Brand}");
        
        return await _innerService.CreateShoeAsync(createDto);
    }
    
    // Delegate other operations to inner service...
}
```

#### 3. Audited Service Implementation
```csharp
public class AuditedShoeService : IShoeService
{
    private readonly IShoeService _innerService;
    private readonly IAuditLogger _auditLogger;
    private readonly IHttpContextAccessor _httpContextAccessor;

    public AuditedShoeService(
        IShoeService innerService,
        IAuditLogger auditLogger,
        IHttpContextAccessor httpContextAccessor)
    {
        _innerService = innerService;
        _auditLogger = auditLogger;
        _httpContextAccessor = httpContextAccessor;
    }

    public async Task<ShoeDto> CreateShoeAsync(CreateShoeDto createDto)
    {
        var userId = GetCurrentUserId();
        
        await _auditLogger.LogOperationAsync(new AuditEntry
        {
            Operation = "CreateShoe",
            UserId = userId,
            Timestamp = DateTime.UtcNow,
            Data = JsonSerializer.Serialize(createDto)
        });
        
        try
        {
            var result = await _innerService.CreateShoeAsync(createDto);
            
            await _auditLogger.LogOperationAsync(new AuditEntry
            {
                Operation = "CreateShoe_Success",
                UserId = userId,
                EntityId = result.Id.ToString(),
                Timestamp = DateTime.UtcNow
            });
            
            return result;
        }
        catch (Exception ex)
        {
            await _auditLogger.LogOperationAsync(new AuditEntry
            {
                Operation = "CreateShoe_Failed",
                UserId = userId,
                Timestamp = DateTime.UtcNow,
                ErrorMessage = ex.Message
            });
            throw;
        }
    }
    
    private string GetCurrentUserId()
    {
        return _httpContextAccessor.HttpContext?.User?.Identity?.Name ?? "Anonymous";
    }
}
```

### 6.3 Service Registration with Decoration

```csharp
// Program.cs - Registering services with decoration
public static void ConfigureServices(this IServiceCollection services, IConfiguration configuration)
{
    // Register base service
    services.AddScoped<ShoeService>();
    
    // Register repository
    services.AddScoped<IShoeRepository, ShoeRepository>();
    
    // Create decorated service chain
    services.AddScoped<IShoeService>(provider =>
    {
        var baseService = provider.GetRequiredService<ShoeService>();
        var cache = provider.GetRequiredService<IMemoryCache>();
        var auditLogger = provider.GetRequiredService<IAuditLogger>();
        var httpContextAccessor = provider.GetRequiredService<IHttpContextAccessor>();
        var logger = provider.GetRequiredService<ILogger<CachedShoeService>>();
        
        // Chain decorators: Audit -> Cache -> Base
        IShoeService service = baseService;
        
        if (configuration.GetValue<bool>("Features:EnableCaching"))
        {
            service = new CachedShoeService(service, cache, logger);
        }
        
        if (configuration.GetValue<bool>("Features:EnableAuditing"))
        {
            service = new AuditedShoeService(service, auditLogger, httpContextAccessor);
        }
        
        return service;
    });
}
```

---

## Lesson 7: Error Handling and Exception Management

### 7.1 Service-Level Exception Handling

```csharp
public class ShoeService : IShoeService
{
    public async Task<ShoeDto> CreateShoeAsync(CreateShoeDto createDto)
    {
        try
        {
            _logger.LogInformation("Creating shoe {ShoeName} for brand {Brand}", 
                createDto.Name, createDto.Brand);
            
            // Business validation
            await ValidateCreateShoeAsync(createDto);
            
            // Business logic
            var shoe = MapToShoe(createDto);
            var createdShoe = await _repository.CreateShoeAsync(shoe);
            
            _logger.LogInformation("Successfully created shoe {ShoeId}", createdShoe.Id);
            return MapToDto(createdShoe);
        }
        catch (BusinessValidationException ex)
        {
            _logger.LogWarning(ex, "Business validation failed for shoe creation");
            throw; // Re-throw business exceptions as-is
        }
        catch (InvalidOperationException ex) when (ex.Message.Contains("duplicate"))
        {
            _logger.LogWarning(ex, "Duplicate shoe detected");
            throw new BusinessValidationException($"A shoe with this name already exists in {createDto.Brand}", ex);
        }
        catch (DbUpdateException ex)
        {
            _logger.LogError(ex, "Database error while creating shoe");
            throw new ServiceException("Unable to create shoe due to database error", ex);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Unexpected error creating shoe {ShoeName}", createDto.Name);
            throw new ServiceException("An unexpected error occurred while creating the shoe", ex);
        }
    }
}
```

### 7.2 Custom Exception Types

```csharp
// Base service exception
public class ServiceException : Exception
{
    public ServiceException(string message) : base(message) { }
    public ServiceException(string message, Exception innerException) : base(message, innerException) { }
}

// Business validation exception
public class BusinessValidationException : ServiceException
{
    public Dictionary<string, string[]> ValidationErrors { get; }

    public BusinessValidationException(string message) : base(message)
    {
        ValidationErrors = new Dictionary<string, string[]>();
    }

    public BusinessValidationException(string message, Dictionary<string, string[]> errors) : base(message)
    {
        ValidationErrors = errors;
    }
}

// Entity not found exception
public class EntityNotFoundException : ServiceException
{
    public EntityNotFoundException(string entityName, object id) 
        : base($"{entityName} with ID {id} was not found")
    {
    }
}

// Business rule violation exception
public class BusinessRuleViolationException : ServiceException
{
    public string RuleCode { get; }
    
    public BusinessRuleViolationException(string ruleCode, string message) : base(message)
    {
        RuleCode = ruleCode;
    }
}
```

---

## Lesson 8: Testing Service Layer

### 8.1 Unit Testing Services

```csharp
[TestFixture]
public class ShoeServiceTests
{
    private Mock<IShoeRepository> _mockRepository;
    private Mock<ILogger<ShoeService>> _mockLogger;
    private Mock<IConfiguration> _mockConfiguration;
    private ShoeService _service;

    [SetUp]
    public void SetUp()
    {
        _mockRepository = new Mock<IShoeRepository>();
        _mockLogger = new Mock<ILogger<ShoeService>>();
        _mockConfiguration = new Mock<IConfiguration>();
        
        _mockConfiguration.Setup(c => c["AppSettings:Country"]).Returns("US");
        
        _service = new ShoeService(_mockRepository.Object, _mockConfiguration.Object, _mockLogger.Object);
    }

    [Test]
    public async Task GetShoeByIdAsync_ExistingShoe_ReturnsShoeDto()
    {
        // Arrange
        var shoeId = 1;
        var shoe = new Shoe 
        { 
            Id = shoeId, 
            Name = "Test Shoe", 
            Brand = "Test Brand",
            Price = 99.99m,
            ColorVariations = new List<ShoeColorVariation>()
        };

        _mockRepository.Setup(r => r.GetShoeByIdAsync(shoeId))
                      .ReturnsAsync(shoe);
        
        _mockRepository.Setup(r => r.GetAvailableColorsAsync(shoeId))
                      .ReturnsAsync(new List<string> { "White", "Black" });

        // Act
        var result = await _service.GetShoeByIdAsync(shoeId);

        // Assert
        Assert.That(result, Is.Not.Null);
        Assert.That(result.Id, Is.EqualTo(shoeId));
        Assert.That(result.Name, Is.EqualTo("Test Shoe"));
        Assert.That(result.AvailableColors.Count, Is.EqualTo(2));
        
        _mockRepository.Verify(r => r.GetShoeByIdAsync(shoeId), Times.Once);
    }

    [Test]
    public async Task CreateShoeAsync_ValidInput_ReturnsCreatedShoe()
    {
        // Arrange
        var createDto = new CreateShoeDto
        {
            Name = "New Shoe",
            Brand = "Test Brand",
            BaseColor = "White",
            Price = 99.99m
        };

        var createdShoe = new Shoe
        {
            Id = 1,
            Name = createDto.Name,
            Brand = createDto.Brand,
            BaseColor = createDto.BaseColor,
            Price = createDto.Price
        };

        _mockRepository.Setup(r => r.GetShoesByBrandAsync(createDto.Brand))
                      .ReturnsAsync(new List<Shoe>());
        
        _mockRepository.Setup(r => r.CreateShoeAsync(It.IsAny<Shoe>()))
                      .ReturnsAsync(createdShoe);
        
        _mockRepository.Setup(r => r.CreateColorVariationAsync(It.IsAny<ShoeColorVariation>()))
                      .ReturnsAsync(new ShoeColorVariation());

        // Act
        var result = await _service.CreateShoeAsync(createDto);

        // Assert
        Assert.That(result, Is.Not.Null);
        Assert.That(result.Name, Is.EqualTo(createDto.Name));
        Assert.That(result.Brand, Is.EqualTo(createDto.Brand));
        
        _mockRepository.Verify(r => r.CreateShoeAsync(It.IsAny<Shoe>()), Times.Once);
        _mockRepository.Verify(r => r.CreateColorVariationAsync(It.IsAny<ShoeColorVariation>()), Times.Once);
    }

    [Test]
    public void CreateShoeAsync_DuplicateName_ThrowsBusinessValidationException()
    {
        // Arrange
        var createDto = new CreateShoeDto
        {
            Name = "Existing Shoe",
            Brand = "Test Brand",
            BaseColor = "White",
            Price = 99.99m
        };

        var existingShoes = new List<Shoe>
        {
            new Shoe { Name = "Existing Shoe", Brand = "Test Brand" }
        };

        _mockRepository.Setup(r => r.GetShoesByBrandAsync(createDto.Brand))
                      .ReturnsAsync(existingShoes);

        // Act & Assert
        var ex = Assert.ThrowsAsync<BusinessValidationException>(
            () => _service.CreateShoeAsync(createDto));
        
        Assert.That(ex.Message, Does.Contain("already exists"));
    }
}
```

### 8.2 Integration Testing Services

```csharp
[TestFixture]
public class ShoeServiceIntegrationTests
{
    private ShoeService _service;
    private ShoeShopDbContext _context;
    private ILogger<ShoeService> _logger;
    private IConfiguration _configuration;

    [SetUp]
    public async Task SetUp()
    {
        // Setup in-memory database
        var options = new DbContextOptionsBuilder<ShoeShopDbContext>()
            .UseInMemoryDatabase(databaseName: Guid.NewGuid().ToString())
            .Options;

        _context = new ShoeShopDbContext(options);
        await _context.Database.EnsureCreatedAsync();

        // Setup dependencies
        var repository = new ShoeRepository(_context);
        _logger = new NullLogger<ShoeService>();
        
        var configurationBuilder = new ConfigurationBuilder()
            .AddInMemoryCollection(new Dictionary<string, string>
            {
                {"AppSettings:Country", "US"}
            });
        _configuration = configurationBuilder.Build();

        _service = new ShoeService(repository, _configuration, _logger);
    }

    [TearDown]
    public async Task TearDown()
    {
        await _context.Database.EnsureDeletedAsync();
        await _context.DisposeAsync();
    }

    [Test]
    public async Task CreateAndRetrieveShoe_WorksEndToEnd()
    {
        // Arrange
        var createDto = new CreateShoeDto
        {
            Name = "Integration Test Shoe",
            Brand = "Test Brand",
            BaseColor = "Blue",
            Size = "US 9",
            Price = 125.50m,
            Description = "A shoe for integration testing"
        };

        // Act
        var createdShoe = await _service.CreateShoeAsync(createDto);
        var retrievedShoe = await _service.GetShoeByIdAsync(createdShoe.Id);

        // Assert
        Assert.That(retrievedShoe, Is.Not.Null);
        Assert.That(retrievedShoe.Name, Is.EqualTo(createDto.Name));
        Assert.That(retrievedShoe.ColorVariations.Count, Is.EqualTo(1));
        Assert.That(retrievedShoe.AvailableColors, Contains.Item("Blue"));
    }
}
```

---

## Discussion Points and Activities

### Discussion Questions:

1. **Why separate business logic into a service layer instead of putting it in controllers?**
   - Discuss reusability, testability, and separation of concerns

2. **What are the trade-offs between using DTOs vs. directly exposing domain models?**
   - Consider API stability, security, performance, and development overhead

3. **How do you decide what constitutes business logic vs. data access logic?**
   - Explore the boundaries and responsibilities of each layer

4. **When would you use multiple service implementations (polymorphism)?**
   - Discuss caching, auditing, testing, and feature flags

5. **How do you handle complex business workflows that span multiple services?**
   - Explore orchestration, saga patterns, and distributed transactions

### Practical Activities:

1. **Implement business validation** for complex rules (e.g., seasonal pricing)
2. **Create DTOs** for different operations (create, update, search)
3. **Build service orchestration** for complex workflows
4. **Implement caching decorator** for performance optimization
5. **Write comprehensive unit tests** for business logic
6. **Add configuration-based features** (country-specific logic)

### Advanced Topics for Further Study:

1. **CQRS Pattern** - Separating command and query responsibilities
2. **Mediator Pattern** - Decoupling service calls
3. **Specification Pattern** - Encapsulating business rules
4. **Saga Pattern** - Managing distributed transactions
5. **Event Sourcing** - Storing business events instead of current state
6. **Domain-Driven Design** - Advanced business logic organization

---

## Summary

The Service Layer is the **brain** of your application where business logic lives. Key takeaways:

1. **Business Logic Centralization**: All business rules in one place
2. **DTO Pattern**: Control data flow and API contracts
3. **Service Orchestration**: Coordinate complex business workflows
4. **Polymorphism**: Multiple implementations for different scenarios
5. **Configuration Awareness**: Environment-specific business logic
6. **Error Handling**: Proper exception management and business rule violations
7. **Testability**: Easy to unit test business logic in isolation

The Service Layer provides the business intelligence that makes your application valuable and differentiates it from a simple CRUD application.
