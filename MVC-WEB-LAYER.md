# Web Layer - Complete Lesson Plan & Discussion

## Learning Objectives
By the end of this lesson, students will understand:
- ASP.NET Core MVC fundamentals and architecture
- Controller design patterns and responsibilities
- View engine concepts and Razor syntax
- Routing and URL generation
- Middleware pipeline and request processing
- Dependency injection in web applications
- Authentication and authorization
- Model binding and validation
- API development vs MVC development
- Configuration and environment management
- Testing web applications

---

## Lesson 1: Introduction to Web Layer

### 1.1 What is the Web Layer?

The **Web Layer** is the **presentation layer** that handles HTTP requests and responses. It's the interface between users and your application.

#### Key Responsibilities:
- **HTTP Request Handling**: Processing incoming requests
- **Routing**: Mapping URLs to controller actions
- **Model Binding**: Converting HTTP data to C# objects
- **Validation**: Checking user input (using DTO validation annotations)
- **Response Generation**: Creating HTML, JSON, or other responses
- **Authentication/Authorization**: Security and access control
- **Error Handling**: Managing exceptions and error responses

#### MVC vs API Architecture:
```
Traditional MVC (HTML responses):
Browser → Controller → Service → DbContext → Database
       ← View ← DTO ←         ←         ←

Web API (JSON responses):
Client → API Controller → Service → DbContext → Database
      ← JSON ← DTO ←          ←         ←
```

### 1.2 ASP.NET Core Request Pipeline

```csharp
// Program.cs - Request pipeline configuration
var app = builder.Build();

// Middleware pipeline (order matters!)
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();  // 1. Development error handling
}
else
{
    app.UseExceptionHandler("/Home/Error");  // 1. Production error handling
    app.UseHsts();  // HTTP Strict Transport Security
}

app.UseHttpsRedirection();    // 2. Redirect HTTP to HTTPS
app.UseStaticFiles();         // 3. Serve static files (CSS, JS, images)

app.UseRouting();             // 4. Route matching
app.UseAuthentication();      // 5. Who are you?
app.UseAuthorization();       // 6. What can you do?

app.MapControllerRoute(       // 7. Execute controller actions
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");

app.Run();
```

### 1.3 Controller Responsibilities

Controllers should be **thin** - they coordinate between the web layer and business layer:

```csharp
[Route("api/[controller]")]  // API-style routing
[ApiController]              // Enables automatic model validation
public class ShoesController : ControllerBase
{
    private readonly IShoeService _shoeService;
    private readonly ILogger<ShoesController> _logger;

    public ShoesController(IShoeService shoeService, ILogger<ShoesController> logger)
    {
        _shoeService = shoeService;
        _logger = logger;
    }

    [HttpGet("{id}")]
    public async Task<ActionResult<ShoeDto>> GetShoe(int id)
    {
        // Controller responsibilities:
        // 1. Validate input (automatic with [ApiController])
        // 2. Call service layer
        // 3. Handle exceptions
        // 4. Return appropriate HTTP response

        try
        {
            var shoe = await _shoeService.GetShoeByIdAsync(id);
            if (shoe == null)
            {
                return NotFound($"Shoe with ID {id} not found");
            }
            
            return Ok(shoe);  // 200 OK with JSON data
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error getting shoe {ShoeId}", id);
            return StatusCode(500, "Internal server error");
        }
    }
}
```

---

## Lesson 2: Controllers and Actions

### 2.1 Controller Types

#### 1. API Controllers (Web API)
```csharp
[ApiController]  // Automatic model validation, returns JSON
[Route("api/[controller]")]
public class ShoesController : ControllerBase  // No view support
{
    [HttpGet]
    public async Task<ActionResult<IEnumerable<ShoeDto>>> GetAllShoes()
    {
        var shoes = await _shoeService.GetAllShoesAsync();
        return Ok(shoes);  // Returns JSON
    }

    [HttpPost]
    public async Task<ActionResult<ShoeDto>> CreateShoe([FromBody] CreateShoeDto createDto)
    {
        // [ApiController] automatically validates createDto using data annotations
        var shoe = await _shoeService.CreateShoeAsync(createDto);
        return CreatedAtAction(nameof(GetShoe), new { id = shoe.Id }, shoe);
    }
}
```

#### 2. MVC Controllers (Traditional Web)
```csharp
public class ShoesController : Controller  // Supports views
{
    [HttpGet]
    public async Task<IActionResult> Index()
    {
        var shoes = await _shoeService.GetAllShoesAsync();
        return View(shoes);  // Returns HTML view
    }

    [HttpGet]
    public IActionResult Create()
    {
        return View();  // Show create form
    }

    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Create(CreateShoeDto model)
    {
        if (!ModelState.IsValid)
        {
            return View(model);  // Return form with validation errors
        }

        var shoe = await _shoeService.CreateShoeAsync(model);
        return RedirectToAction(nameof(Index));
    }
}
```

### 2.2 Action Result Types

```csharp
public class ShoesController : ControllerBase
{
    // Success responses
    [HttpGet]
    public ActionResult<ShoeDto> GetShoe(int id)
    {
        return Ok(shoe);           // 200 OK
        return Created("", shoe);  // 201 Created
        return Accepted();         // 202 Accepted
    }

    // Error responses
    public ActionResult HandleErrors()
    {
        return BadRequest("Invalid data");     // 400 Bad Request
        return Unauthorized();                 // 401 Unauthorized
        return Forbid();                      // 403 Forbidden
        return NotFound("Shoe not found");    // 404 Not Found
        return Conflict("Shoe already exists"); // 409 Conflict
        return StatusCode(500, "Server error"); // 500 Internal Server Error
    }

    // Redirects (MVC only)
    public ActionResult HandleRedirects()
    {
        return RedirectToAction("Index");               // Redirect to action
        return RedirectToRoute("ShoeDetails", new { id = 1 }); // Redirect to route
        return Redirect("/shoes");                      // Redirect to URL
    }
}
```

### 2.3 Model Binding and Validation

#### Automatic Model Binding Sources:
```csharp
[ApiController]
public class ShoesController : ControllerBase
{
    // From URL route: /api/shoes/5
    [HttpGet("{id}")]
    public ActionResult GetShoe([FromRoute] int id) { }

    // From query string: /api/shoes?brand=nike&color=red
    [HttpGet]
    public ActionResult GetShoes([FromQuery] string? brand, [FromQuery] string? color) { }

    // From request body (JSON)
    [HttpPost]
    public ActionResult CreateShoe([FromBody] CreateShoeDto dto) { }

    // From form data
    [HttpPost]
    public ActionResult UploadImage([FromForm] IFormFile image) { }

    // From header
    [HttpGet]
    public ActionResult GetUserPreferences([FromHeader] string userAgent) { }
}
```

#### Model Validation with Data Annotations:
```csharp
public class CreateShoeDto
{
    [Required(ErrorMessage = "Name is required")]
    [MaxLength(100, ErrorMessage = "Name cannot exceed 100 characters")]
    public string Name { get; set; } = string.Empty;

    [Range(0.01, 99999.99, ErrorMessage = "Price must be between $0.01 and $99,999.99")]
    public decimal Price { get; set; }

    [EmailAddress(ErrorMessage = "Invalid email format")]
    public string? ContactEmail { get; set; }
}

[ApiController]
public class ShoesController : ControllerBase
{
    [HttpPost]
    public async Task<ActionResult<ShoeDto>> CreateShoe([FromBody] CreateShoeDto dto)
    {
        // [ApiController] automatically validates dto and returns 400 Bad Request if invalid
        // Manual validation check (if not using [ApiController]):
        if (!ModelState.IsValid)
        {
            return BadRequest(ModelState);
        }

        var shoe = await _shoeService.CreateShoeAsync(dto);
        return CreatedAtAction(nameof(GetShoe), new { id = shoe.Id }, shoe);
    }
}
```

---

## Lesson 3: Routing and URL Generation

### 3.1 Routing Patterns

#### 1. Conventional Routing (MVC)
```csharp
// Program.cs
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");

// Maps to:
// /Shoes/Index      → ShoesController.Index()
// /Shoes/Details/5  → ShoesController.Details(5)
// /               → HomeController.Index() (default)
```

#### 2. Attribute Routing (Preferred for APIs)
```csharp
[Route("api/shoes")]  // Controller-level route
[ApiController]
public class ShoesController : ControllerBase
{
    [HttpGet]              // GET /api/shoes
    public ActionResult<IEnumerable<ShoeDto>> GetAllShoes() { }

    [HttpGet("{id}")]      // GET /api/shoes/5
    public ActionResult<ShoeDto> GetShoe(int id) { }

    [HttpGet("search")]    // GET /api/shoes/search?term=nike
    public ActionResult<IEnumerable<ShoeDto>> SearchShoes([FromQuery] string term) { }

    [HttpPost]             // POST /api/shoes
    public ActionResult<ShoeDto> CreateShoe([FromBody] CreateShoeDto dto) { }

    [HttpPut("{id}")]      // PUT /api/shoes/5
    public ActionResult<ShoeDto> UpdateShoe(int id, [FromBody] UpdateShoeDto dto) { }

    [HttpDelete("{id}")]   // DELETE /api/shoes/5
    public ActionResult DeleteShoe(int id) { }
}
```

#### 3. Advanced Routing Patterns
```csharp
[Route("api/shoes")]
public class ShoesController : ControllerBase
{
    // Route constraints
    [HttpGet("{id:int:min(1)}")]  // Only accept positive integers
    public ActionResult GetShoe(int id) { }

    // Optional parameters
    [HttpGet("brand/{brand}/page/{page:int?}")]  // page is optional
    public ActionResult GetShoesByBrand(string brand, int page = 1) { }

    // Multiple route templates
    [HttpGet("popular")]
    [HttpGet("trending")]  // Both routes map to same action
    public ActionResult GetPopularShoes() { }

    // Route with multiple parameters
    [HttpGet("brand/{brand}/color/{color}")]  // /api/shoes/brand/nike/color/red
    public ActionResult GetShoesByBrandAndColor(string brand, string color) { }
}
```

### 3.2 URL Generation

```csharp
public class ShoesController : ControllerBase
{
    [HttpPost]
    public async Task<ActionResult<ShoeDto>> CreateShoe([FromBody] CreateShoeDto dto)
    {
        var shoe = await _shoeService.CreateShoeAsync(dto);

        // Generate URL for the created resource
        var location = Url.Action(nameof(GetShoe), new { id = shoe.Id });
        
        // Or use CreatedAtAction (preferred)
        return CreatedAtAction(nameof(GetShoe), new { id = shoe.Id }, shoe);
    }

    // In MVC controllers, you can generate URLs in views:
    public IActionResult Index()
    {
        // ViewBag can pass URL generation helper to view
        ViewBag.CreateUrl = Url.Action("Create");
        return View();
    }
}
```

---

## Lesson 4: Dependency Injection in Web Layer

### 4.1 Service Registration

```csharp
// Program.cs - Dependency Injection Container Setup
var builder = WebApplication.CreateBuilder(args);

// Add services to the container
builder.Services.AddControllers();

// Database context
builder.Services.AddDbContext<ShoeShopDbContext>(options =>
{
    if (builder.Configuration.GetValue<string>("AppSettings:Country") == "PH")
    {
        options.UseSqlite(builder.Configuration.GetConnectionString("SqliteConnection"));
    }
    else
    {
        options.UseInMemoryDatabase("ShoeShopInMemoryDb");
    }
});

// Business services
builder.Services.AddScoped<IShoeService, ShoeService>();

// External services
builder.Services.AddHttpClient();  // For making HTTP requests
builder.Services.AddMemoryCache(); // For caching

// Logging
builder.Services.AddLogging(logging =>
{
    logging.ClearProviders();
    logging.AddConsole();
    logging.AddDebug();
});

// Configuration options
builder.Services.Configure<ShoeServiceOptions>(
    builder.Configuration.GetSection(ShoeServiceOptions.SectionName));

var app = builder.Build();
```

### 4.2 Controller Injection

```csharp
[ApiController]
[Route("api/[controller]")]
public class ShoesController : ControllerBase
{
    private readonly IShoeService _shoeService;
    private readonly ILogger<ShoesController> _logger;
    private readonly IConfiguration _configuration;

    // Constructor injection - all dependencies injected automatically
    public ShoesController(
        IShoeService shoeService,
        ILogger<ShoesController> logger,
        IConfiguration configuration)
    {
        _shoeService = shoeService;
        _logger = logger;
        _configuration = configuration;
    }

    [HttpGet("info")]
    public ActionResult<object> GetSystemInfo()
    {
        return Ok(new
        {
            DataSource = _shoeService.GetDataSourceInfo(),
            Environment = _configuration["ASPNETCORE_ENVIRONMENT"],
            Country = _configuration["AppSettings:Country"]
        });
    }
}
```

### 4.3 Service Lifetimes

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// Transient: New instance every time (stateless services)
builder.Services.AddTransient<IEmailService, EmailService>();

// Scoped: One instance per HTTP request (database contexts, business services)
builder.Services.AddScoped<IShoeService, ShoeService>();
builder.Services.AddScoped<ShoeShopDbContext>();

// Singleton: One instance for entire application lifetime (configuration, caching)
builder.Services.AddSingleton<IMemoryCache, MemoryCache>();
builder.Services.AddSingleton<IConfiguration>(builder.Configuration);
```

---

## Lesson 5: Authentication and Authorization

### 5.1 Basic Authentication Setup

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// Add Identity services
builder.Services.AddDbContext<ShoeShopDbContext>(options =>
    options.UseSqlite(connectionString));

builder.Services.AddDefaultIdentity<IdentityUser>(options =>
{
    // Password requirements
    options.Password.RequireDigit = true;
    options.Password.RequireLowercase = true;
    options.Password.RequireUppercase = true;
    options.Password.RequiredLength = 8;
    
    // User requirements
    options.User.RequireUniqueEmail = true;
    
    // Lockout settings
    options.Lockout.MaxFailedAccessAttempts = 5;
    options.Lockout.DefaultLockoutTimeSpan = TimeSpan.FromMinutes(15);
})
.AddEntityFrameworkStores<ShoeShopDbContext>();

var app = builder.Build();

// Add authentication/authorization to pipeline
app.UseAuthentication();  // Who are you?
app.UseAuthorization();   // What can you do?
```

### 5.2 Protecting Controllers and Actions

```csharp
[ApiController]
[Route("api/[controller]")]
[Authorize]  // Require authentication for all actions in this controller
public class ShoesController : ControllerBase
{
    [HttpGet]
    [AllowAnonymous]  // Override controller-level authorization
    public ActionResult<IEnumerable<ShoeDto>> GetAllShoes()
    {
        // Anyone can view shoes
    }

    [HttpPost]
    [Authorize(Roles = "Admin,Manager")]  // Only specific roles
    public async Task<ActionResult<ShoeDto>> CreateShoe([FromBody] CreateShoeDto dto)
    {
        // Only admins and managers can create shoes
        var currentUser = User.Identity?.Name;
        _logger.LogInformation("User {User} creating shoe {ShoeName}", currentUser, dto.Name);
        
        var shoe = await _shoeService.CreateShoeAsync(dto);
        return CreatedAtAction(nameof(GetShoe), new { id = shoe.Id }, shoe);
    }

    [HttpDelete("{id}")]
    [Authorize(Policy = "DeletePolicy")]  // Custom policy
    public async Task<ActionResult> DeleteShoe(int id)
    {
        // Custom policy determines access
        await _shoeService.DeleteShoeAsync(id);
        return NoContent();
    }
}
```

### 5.3 Custom Authorization Policies

```csharp
// Program.cs
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("DeletePolicy", policy =>
        policy.RequireRole("Admin")
              .RequireClaim("Department", "IT", "Management"));

    options.AddPolicy("CountrySpecific", policy =>
        policy.RequireAssertion(context =>
            context.User.HasClaim("Country", "PH") || 
            context.User.IsInRole("GlobalAdmin")));
});

// Usage in controller
[HttpPut("{id}")]
[Authorize(Policy = "CountrySpecific")]
public async Task<ActionResult<ShoeDto>> UpdateShoe(int id, [FromBody] UpdateShoeDto dto)
{
    // Only users from PH or global admins can update
}
```

---

## Lesson 6: Error Handling and Middleware

### 6.1 Global Exception Handling

```csharp
// Custom exception handling middleware
public class GlobalExceptionMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<GlobalExceptionMiddleware> _logger;

    public GlobalExceptionMiddleware(RequestDelegate next, ILogger<GlobalExceptionMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "An unhandled exception occurred");
            await HandleExceptionAsync(context, ex);
        }
    }

    private async Task HandleExceptionAsync(HttpContext context, Exception exception)
    {
        context.Response.ContentType = "application/json";

        var response = new
        {
            message = "An error occurred while processing your request",
            details = context.RequestServices.GetService<IWebHostEnvironment>()?.IsDevelopment() == true 
                ? exception.Message 
                : "Internal server error"
        };

        context.Response.StatusCode = exception switch
        {
            BusinessValidationException => 400,
            EntityNotFoundException => 404,
            UnauthorizedAccessException => 401,
            _ => 500
        };

        var jsonResponse = JsonSerializer.Serialize(response);
        await context.Response.WriteAsync(jsonResponse);
    }
}

// Register middleware in Program.cs
app.UseMiddleware<GlobalExceptionMiddleware>();
```

### 6.2 Controller-Level Error Handling

```csharp
[ApiController]
[Route("api/[controller]")]
public class ShoesController : ControllerBase
{
    [HttpPost]
    public async Task<ActionResult<ShoeDto>> CreateShoe([FromBody] CreateShoeDto dto)
    {
        try
        {
            var shoe = await _shoeService.CreateShoeAsync(dto);
            return CreatedAtAction(nameof(GetShoe), new { id = shoe.Id }, shoe);
        }
        catch (BusinessValidationException ex)
        {
            // Return validation errors as bad request
            return BadRequest(new { message = ex.Message, errors = ex.ValidationErrors });
        }
        catch (InvalidOperationException ex) when (ex.Message.Contains("duplicate"))
        {
            // Handle specific business rule violations
            return Conflict(new { message = "A shoe with this name already exists" });
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error creating shoe");
            return StatusCode(500, new { message = "Internal server error" });
        }
    }
}
```

### 6.3 Model Validation Handling

```csharp
[ApiController]  // Automatically handles model validation
[Route("api/[controller]")]
public class ShoesController : ControllerBase
{
    [HttpPost]
    public async Task<ActionResult<ShoeDto>> CreateShoe([FromBody] CreateShoeDto dto)
    {
        // [ApiController] automatically validates dto and returns 400 if invalid
        // But you can customize the response:
        
        if (!ModelState.IsValid)
        {
            var errors = ModelState
                .Where(x => x.Value.Errors.Count > 0)
                .ToDictionary(
                    kvp => kvp.Key,
                    kvp => kvp.Value.Errors.Select(e => e.ErrorMessage).ToArray()
                );

            return BadRequest(new { message = "Validation failed", errors });
        }

        var shoe = await _shoeService.CreateShoeAsync(dto);
        return CreatedAtAction(nameof(GetShoe), new { id = shoe.Id }, shoe);
    }
}
```

---

## Lesson 7: Configuration and Environments

### 7.1 Configuration Sources

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// Configuration is automatically loaded from:
// 1. appsettings.json
// 2. appsettings.{Environment}.json
// 3. User secrets (in Development)
// 4. Environment variables
// 5. Command-line arguments

// Access configuration
var connectionString = builder.Configuration.GetConnectionString("DefaultConnection");
var country = builder.Configuration["AppSettings:Country"];
var maxPrice = builder.Configuration.GetValue<decimal>("ShoeService:MaxPrice");
```

### 7.2 Environment-Specific Behavior

```json
// appsettings.json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  },
  "AppSettings": {
    "Country": "US"
  },
  "ConnectionStrings": {
    "SqliteConnection": "Data Source=shoes.db"
  }
}

// appsettings.Development.json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AppSettings": {
    "Country": "PH"  // Override for development
  }
}

// appsettings.Production.json
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning"
    }
  },
  "ConnectionStrings": {
    "DefaultConnection": "Server=prod-server;Database=ShoeShop;..."
  }
}
```

### 7.3 Environment-Aware Controller Logic

```csharp
[ApiController]
[Route("api/[controller]")]
public class SystemController : ControllerBase
{
    private readonly IWebHostEnvironment _environment;
    private readonly IConfiguration _configuration;

    public SystemController(IWebHostEnvironment environment, IConfiguration configuration)
    {
        _environment = environment;
        _configuration = configuration;
    }

    [HttpGet("info")]
    public ActionResult<object> GetSystemInfo()
    {
        var info = new
        {
            Environment = _environment.EnvironmentName,
            IsDevelopment = _environment.IsDevelopment(),
            IsProduction = _environment.IsProduction(),
            Country = _configuration["AppSettings:Country"],
            DatabaseType = _configuration["AppSettings:Country"] == "PH" ? "SQLite" : "In-Memory"
        };

        // Don't expose sensitive info in production
        if (_environment.IsProduction())
        {
            return Ok(new { Environment = info.Environment, Country = info.Country });
        }

        return Ok(info);
    }

    [HttpGet("debug")]
    public ActionResult<object> GetDebugInfo()
    {
        // Only available in development
        if (!_environment.IsDevelopment())
        {
            return NotFound();
        }

        return Ok(new
        {
            ConnectionStrings = _configuration.GetSection("ConnectionStrings").AsEnumerable(),
            AllSettings = _configuration.AsEnumerable()
        });
    }
}
```

---

## Lesson 8: API Development Best Practices

### 8.1 RESTful API Design

```csharp
[Route("api/shoes")]
[ApiController]
public class ShoesController : ControllerBase
{
    // GET /api/shoes - Get all shoes
    [HttpGet]
    public async Task<ActionResult<IEnumerable<ShoeDto>>> GetShoes(
        [FromQuery] int page = 1,
        [FromQuery] int pageSize = 10,
        [FromQuery] string? brand = null,
        [FromQuery] string? color = null)
    {
        var shoes = await _shoeService.GetShoesAsync(page, pageSize, brand, color);
        
        // Add pagination headers
        Response.Headers.Add("X-Total-Count", shoes.TotalCount.ToString());
        Response.Headers.Add("X-Page", page.ToString());
        Response.Headers.Add("X-Page-Size", pageSize.ToString());
        
        return Ok(shoes.Items);
    }

    // GET /api/shoes/5 - Get specific shoe
    [HttpGet("{id}")]
    public async Task<ActionResult<ShoeDto>> GetShoe(int id)
    {
        var shoe = await _shoeService.GetShoeByIdAsync(id);
        if (shoe == null)
        {
            return NotFound();
        }
        return Ok(shoe);
    }

    // POST /api/shoes - Create new shoe
    [HttpPost]
    public async Task<ActionResult<ShoeDto>> CreateShoe([FromBody] CreateShoeDto dto)
    {
        var shoe = await _shoeService.CreateShoeAsync(dto);
        return CreatedAtAction(nameof(GetShoe), new { id = shoe.Id }, shoe);
    }

    // PUT /api/shoes/5 - Update entire shoe
    [HttpPut("{id}")]
    public async Task<ActionResult<ShoeDto>> UpdateShoe(int id, [FromBody] UpdateShoeDto dto)
    {
        var shoe = await _shoeService.UpdateShoeAsync(id, dto);
        if (shoe == null)
        {
            return NotFound();
        }
        return Ok(shoe);
    }

    // PATCH /api/shoes/5 - Partial update
    [HttpPatch("{id}")]
    public async Task<ActionResult<ShoeDto>> PatchShoe(int id, [FromBody] JsonPatchDocument<UpdateShoeDto> patch)
    {
        var existingShoe = await _shoeService.GetShoeByIdAsync(id);
        if (existingShoe == null)
        {
            return NotFound();
        }

        var dto = new UpdateShoeDto(); // Map from existing shoe
        patch.ApplyTo(dto, ModelState);

        if (!ModelState.IsValid)
        {
            return BadRequest(ModelState);
        }

        var updatedShoe = await _shoeService.UpdateShoeAsync(id, dto);
        return Ok(updatedShoe);
    }

    // DELETE /api/shoes/5 - Delete shoe
    [HttpDelete("{id}")]
    public async Task<ActionResult> DeleteShoe(int id)
    {
        var success = await _shoeService.DeleteShoeAsync(id);
        if (!success)
        {
            return NotFound();
        }
        return NoContent(); // 204 No Content
    }
}
```

### 8.2 API Versioning

```csharp
// Install: Microsoft.AspNetCore.Mvc.Versioning

// Program.cs
builder.Services.AddApiVersioning(options =>
{
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.ApiVersionReader = ApiVersionReader.Combine(
        new QueryStringApiVersionReader("version"),
        new HeaderApiVersionReader("X-API-Version"),
        new UrlSegmentApiVersionReader()
    );
});

// Controllers
[Route("api/v{version:apiVersion}/shoes")]
[ApiVersion("1.0")]
[ApiController]
public class ShoesV1Controller : ControllerBase
{
    [HttpGet]
    public ActionResult<IEnumerable<ShoeDto>> GetShoes()
    {
        // Version 1.0 implementation
    }
}

[Route("api/v{version:apiVersion}/shoes")]
[ApiVersion("2.0")]
[ApiController]
public class ShoesV2Controller : ControllerBase
{
    [HttpGet]
    public ActionResult<IEnumerable<ShoeV2Dto>> GetShoes()
    {
        // Version 2.0 with enhanced DTO
    }
}
```

### 8.3 Content Negotiation

```csharp
[ApiController]
[Route("api/[controller]")]
public class ShoesController : ControllerBase
{
    [HttpGet("{id}")]
    public async Task<ActionResult<ShoeDto>> GetShoe(int id)
    {
        var shoe = await _shoeService.GetShoeByIdAsync(id);
        if (shoe == null)
        {
            return NotFound();
        }

        // Content negotiation based on Accept header:
        // Accept: application/json -> Returns JSON (default)
        // Accept: application/xml  -> Returns XML (if configured)
        // Accept: text/plain      -> Returns plain text
        return Ok(shoe);
    }

    // Force specific content type
    [HttpGet("{id}/json")]
    [Produces("application/json")]
    public async Task<ActionResult<ShoeDto>> GetShoeAsJson(int id)
    {
        // Always returns JSON regardless of Accept header
    }

    [HttpGet("{id}/summary")]
    [Produces("text/plain")]
    public async Task<ActionResult<string>> GetShoeSummary(int id)
    {
        var shoe = await _shoeService.GetShoeByIdAsync(id);
        if (shoe == null)
        {
            return NotFound();
        }
        
        return Ok($"{shoe.Brand} {shoe.Name} - ${shoe.Price}");
    }
}
```

---

## Lesson 9: Testing Web Layer

### 9.1 Controller Unit Testing

```csharp
[TestFixture]
public class ShoesControllerTests
{
    private Mock<IShoeService> _mockShoeService;
    private Mock<ILogger<ShoesController>> _mockLogger;
    private ShoesController _controller;

    [SetUp]
    public void SetUp()
    {
        _mockShoeService = new Mock<IShoeService>();
        _mockLogger = new Mock<ILogger<ShoesController>>();
        _controller = new ShoesController(_mockShoeService.Object, _mockLogger.Object);
    }

    [Test]
    public async Task GetShoe_ExistingId_ReturnsOkResult()
    {
        // Arrange
        var shoeId = 1;
        var expectedShoe = new ShoeDto { Id = shoeId, Name = "Test Shoe", Brand = "Test Brand" };
        _mockShoeService.Setup(s => s.GetShoeByIdAsync(shoeId))
                       .ReturnsAsync(expectedShoe);

        // Act
        var result = await _controller.GetShoe(shoeId);

        // Assert
        var actionResult = Assert.IsType<ActionResult<ShoeDto>>(result);
        var okResult = Assert.IsType<OkObjectResult>(actionResult.Result);
        var returnedShoe = Assert.IsType<ShoeDto>(okResult.Value);
        
        Assert.That(returnedShoe.Id, Is.EqualTo(shoeId));
        Assert.That(returnedShoe.Name, Is.EqualTo("Test Shoe"));
    }

    [Test]
    public async Task GetShoe_NonExistentId_ReturnsNotFound()
    {
        // Arrange
        var shoeId = 999;
        _mockShoeService.Setup(s => s.GetShoeByIdAsync(shoeId))
                       .ReturnsAsync((ShoeDto?)null);

        // Act
        var result = await _controller.GetShoe(shoeId);

        // Assert
        var actionResult = Assert.IsType<ActionResult<ShoeDto>>(result);
        Assert.IsType<NotFoundObjectResult>(actionResult.Result);
    }

    [Test]
    public async Task CreateShoe_ValidDto_ReturnsCreatedResult()
    {
        // Arrange
        var createDto = new CreateShoeDto { Name = "New Shoe", Brand = "Nike", Price = 99.99m };
        var createdShoe = new ShoeDto { Id = 1, Name = "New Shoe", Brand = "Nike", Price = 99.99m };
        
        _mockShoeService.Setup(s => s.CreateShoeAsync(createDto))
                       .ReturnsAsync(createdShoe);

        // Act
        var result = await _controller.CreateShoe(createDto);

        // Assert
        var actionResult = Assert.IsType<ActionResult<ShoeDto>>(result);
        var createdResult = Assert.IsType<CreatedAtActionResult>(actionResult.Result);
        var returnedShoe = Assert.IsType<ShoeDto>(createdResult.Value);
        
        Assert.That(returnedShoe.Name, Is.EqualTo(createDto.Name));
        Assert.That(createdResult.ActionName, Is.EqualTo(nameof(ShoesController.GetShoe)));
    }
}
```

### 9.2 Integration Testing

```csharp
public class ShoesControllerIntegrationTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;
    private readonly HttpClient _client;

    public ShoesControllerIntegrationTests(WebApplicationFactory<Program> factory)
    {
        _factory = factory;
        _client = factory.CreateClient();
    }

    [Test]
    public async Task GetAllShoes_ReturnsSuccessAndCorrectContentType()
    {
        // Act
        var response = await _client.GetAsync("/api/shoes");

        // Assert
        response.EnsureSuccessStatusCode();
        Assert.That(response.Content.Headers.ContentType?.ToString(), 
                   Is.EqualTo("application/json; charset=utf-8"));
    }

    [Test]
    public async Task CreateShoe_ValidData_ReturnsCreated()
    {
        // Arrange
        var newShoe = new CreateShoeDto
        {
            Name = "Integration Test Shoe",
            Brand = "Test Brand",
            Price = 99.99m
        };

        var json = JsonSerializer.Serialize(newShoe);
        var content = new StringContent(json, Encoding.UTF8, "application/json");

        // Act
        var response = await _client.PostAsync("/api/shoes", content);

        // Assert
        Assert.That(response.StatusCode, Is.EqualTo(HttpStatusCode.Created));
        
        var responseContent = await response.Content.ReadAsStringAsync();
        var createdShoe = JsonSerializer.Deserialize<ShoeDto>(responseContent, new JsonSerializerOptions
        {
            PropertyNamingPolicy = JsonNamingPolicy.CamelCase
        });
        
        Assert.That(createdShoe?.Name, Is.EqualTo(newShoe.Name));
    }

    [Test]
    public async Task CreateShoe_InvalidData_ReturnsBadRequest()
    {
        // Arrange
        var invalidShoe = new { Name = "", Price = -1 }; // Invalid data

        var json = JsonSerializer.Serialize(invalidShoe);
        var content = new StringContent(json, Encoding.UTF8, "application/json");

        // Act
        var response = await _client.PostAsync("/api/shoes", content);

        // Assert
        Assert.That(response.StatusCode, Is.EqualTo(HttpStatusCode.BadRequest));
    }
}
```

---

## Lesson 10: Performance and Optimization

### 10.1 Response Caching

```csharp
// Program.cs
builder.Services.AddResponseCaching();
builder.Services.AddMemoryCache();

var app = builder.Build();
app.UseResponseCaching();

// Controller
[ApiController]
[Route("api/[controller]")]
public class ShoesController : ControllerBase
{
    [HttpGet]
    [ResponseCache(Duration = 300)] // Cache for 5 minutes
    public async Task<ActionResult<IEnumerable<ShoeDto>>> GetAllShoes()
    {
        var shoes = await _shoeService.GetAllShoesAsync();
        return Ok(shoes);
    }

    [HttpGet("{id}")]
    [ResponseCache(Duration = 600, VaryByQueryKeys = new[] { "id" })]
    public async Task<ActionResult<ShoeDto>> GetShoe(int id)
    {
        // Cache varies by id parameter
        var shoe = await _shoeService.GetShoeByIdAsync(id);
        return shoe == null ? NotFound() : Ok(shoe);
    }

    [HttpPost]
    [ResponseCache(NoStore = true)] // Never cache POST responses
    public async Task<ActionResult<ShoeDto>> CreateShoe([FromBody] CreateShoeDto dto)
    {
        var shoe = await _shoeService.CreateShoeAsync(dto);
        return CreatedAtAction(nameof(GetShoe), new { id = shoe.Id }, shoe);
    }
}
```

### 10.2 Compression

```csharp
// Program.cs
builder.Services.AddResponseCompression(options =>
{
    options.EnableForHttps = true;
    options.Providers.Add<GzipCompressionProvider>();
    options.Providers.Add<BrotliCompressionProvider>();
});

builder.Services.Configure<GzipCompressionProviderOptions>(options =>
{
    options.Level = CompressionLevel.Fastest;
});

var app = builder.Build();
app.UseResponseCompression(); // Add before static files
```

### 10.3 Async Patterns

```csharp
[ApiController]
[Route("api/[controller]")]
public class ShoesController : ControllerBase
{
    [HttpGet("parallel-example")]
    public async Task<ActionResult<object>> GetShoeStatistics()
    {
        // Run multiple async operations in parallel
        var totalCountTask = _shoeService.GetTotalShoeCountAsync();
        var averagePriceTask = _shoeService.GetAveragePriceAsync();
        var topBrandsTask = _shoeService.GetTopBrandsAsync();

        // Wait for all tasks to complete
        await Task.WhenAll(totalCountTask, averagePriceTask, topBrandsTask);

        return Ok(new
        {
            TotalShoes = await totalCountTask,
            AveragePrice = await averagePriceTask,
            TopBrands = await topBrandsTask
        });
    }

    [HttpGet("stream")]
    public async IAsyncEnumerable<ShoeDto> GetShoesStream()
    {
        // Stream results for large datasets
        await foreach (var shoe in _shoeService.GetShoesStreamAsync())
        {
            yield return shoe;
        }
    }
}
```

---

## Discussion Points and Activities

### Discussion Questions:

1. **When should you choose API controllers vs MVC controllers?**
   - Consider client types, data formats, and application architecture

2. **How do you handle versioning in APIs without breaking existing clients?**
   - Explore versioning strategies and backward compatibility

3. **What's the difference between authentication and authorization?**
   - Discuss identity verification vs permission checking

4. **How do you decide what to put in controllers vs services?**
   - Explore separation of concerns and controller responsibilities

5. **What are the trade-offs between different caching strategies?**
   - Compare response caching, memory caching, and distributed caching

### Practical Activities:

1. **Build RESTful API** with full CRUD operations
2. **Implement authentication** with role-based authorization  
3. **Add input validation** with custom validation attributes
4. **Create integration tests** for API endpoints
5. **Add response caching** and measure performance improvements
6. **Implement error handling** middleware for consistent error responses

### Advanced Topics for Further Study:

1. **GraphQL** - Alternative to REST APIs
2. **gRPC** - High-performance RPC framework
3. **Rate Limiting** - API throttling and abuse prevention
4. **API Documentation** - OpenAPI/Swagger integration
5. **Real-time Communication** - SignalR for WebSocket connections
6. **Microservices** - Distributed web application architecture

---

## Summary

The Web Layer is the **front door** of your application. Key takeaways:

1. **Thin Controllers**: Controllers coordinate, services contain business logic
2. **Clear Separation**: DTOs for validation, entities for EF Core, responses for output
3. **Proper HTTP Usage**: Use correct status codes and HTTP verbs
4. **Security First**: Always consider authentication and authorization
5. **Error Handling**: Consistent error responses and proper logging
6. **Configuration**: Environment-aware behavior and externalized configuration
7. **Testing**: Unit tests for logic, integration tests for workflows
8. **Performance**: Caching, compression, and async patterns

The Web Layer makes your business logic accessible to users while maintaining security, performance, and maintainability.
