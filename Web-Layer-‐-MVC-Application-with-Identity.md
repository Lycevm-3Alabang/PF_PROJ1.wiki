# Web Layer - MVC Application with Identity

## Learning Objectives
By the end of this lesson, students will understand:
- MVC Web Application architecture and project setup
- ASP.NET Core Identity integration and configuration
- Authentication vs Authorization concepts
- DbContext separation strategies (Business vs Identity)
- Identity UI scaffolding and customization
- Authorization attributes and security implementation
- Project references and dependency injection
- Static file management (CSS, JavaScript)
- Creative freedom in UI/UX design

---

## Lesson 1: Understanding Authentication vs Authorization

### 1.1 Core Security Concepts

#### Authentication ("Who are you?")
**Definition:** The process of verifying user identity
**Examples:**
- Login with username/password
- Two-factor authentication
- OAuth (Google, Facebook login)
- JWT tokens

#### Authorization ("What can you do?")
**Definition:** The process of determining user permissions
**Examples:**
- Admin can create/edit/delete shoes
- Regular users can only view shoes
- Managers can approve purchase orders
- Staff can only create pull-out requests

### 1.2 Authorization Attributes in ASP.NET Core

```csharp
[AllowAnonymous]        // Anyone can access (no login required)
public IActionResult Index() { }

[Authorize]             // Must be logged in
public IActionResult Create() { }

[Authorize(Roles = "Admin")]     // Must be logged in AND have Admin role
public IActionResult Delete() { }

[Authorize(Policy = "CanEditInventory")]  // Custom policy-based authorization
public IActionResult EditStock() { }
```

**Common Usage Patterns:**
- **Public Pages**: Product catalog, shoe details (`[AllowAnonymous]`)
- **User Actions**: Create, Edit shoes (`[Authorize]`)
- **Admin Functions**: Delete, User management (`[Authorize(Roles = "Admin")]`)
- **Manager Functions**: Inventory reports, Purchase orders (`[Authorize(Roles = "Admin,Manager")]`)

---

## Lesson 2: Project Setup and References

### 2.1 Project Reference Chain

Your Web project needs to reference the Services project:

```bash
# In ShoeShop.Web directory
dotnet add reference ../ShoeShop.Services/ShoeShop.Services.csproj
```

**Dependency Chain:**
```
Web Project (Controllers, Views, Identity)
    ↓ references
Services Project (Business Logic, DTOs)
    ↓ references  
Repository Project (Data Access, Entities)
```

**Why This Structure:**
- Web layer gets access to Services (DTOs, business logic)
- Services layer gets access to Repository (entities, data access)
- Clean separation of concerns
- Repository and Services remain reusable

### 2.2 Required NuGet Packages for Identity

```bash
# Add Identity packages to Web project
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore
dotnet add package Microsoft.AspNetCore.Identity.UI
dotnet add package Microsoft.EntityFrameworkCore.Tools
```

---

## Lesson 3: DbContext Separation Strategy

### 3.1 Why Separate DbContexts?

**ShoeShopDbContext (Business Data) - Repository Project:**
- Purpose: Business entities (Shoes, Suppliers, Purchase Orders)
- Location: Repository project
- Scope: Domain-specific operations
- Data: Product catalog, inventory, business transactions

**ApplicationDbContext (Identity Data) - Web Project:**
- Purpose: User authentication and authorization
- Location: Web project
- Scope: Security and user management
- Data: Users, roles, claims, login information

### 3.2 Can They Be Combined?

**Technically Yes, but NOT Recommended:**
```csharp
// DON'T DO THIS - Mixed concerns
public class CombinedDbContext : IdentityDbContext<IdentityUser>
{
    // Identity tables (authentication)
    public DbSet<IdentityUser> Users { get; set; }
    
    // Business tables (business logic)
    public DbSet<Shoe> Shoes { get; set; }
}
```

**Better Approach - Separation of Concerns:**
- Keep Identity in Web project (authentication concerns)
- Keep Business data in Repository project (domain concerns)
- Different connection strings possible
- Independent scaling and maintenance
- Clear responsibility boundaries

### 3.3 ApplicationDbContext Setup

Create `Data/ApplicationDbContext.cs` in Web project:
- Inherit from `IdentityDbContext<IdentityUser>`
- Configure Identity tables
- Seed default roles (Admin, Manager, Staff)
- Handle user authentication only

---

## Lesson 4: Identity Configuration

### 4.1 Program.cs Configuration

**Key Points to Configure:**
- Two separate DbContexts with different connection strings
- Identity services with password policies
- Role-based authorization
- Cookie authentication
- Proper middleware order (Authentication before Authorization)

**Important Middleware Order:**
```csharp
app.UseAuthentication();  // WHO are you? (Must come first)
app.UseAuthorization();   // WHAT can you do? (Must come second)
```

### 4.2 Configuration Options

**Password Policies:**
- Minimum length, character requirements
- Lockout settings for security
- User settings (unique email, allowed characters)

**Connection Strings:**
- `IdentityConnection` - For user authentication data
- `SqliteConnection` or In-Memory - For business data
- Country-based switching (PH = SQLite, US = In-Memory)

---

## Lesson 5: Identity UI Customization

### 5.1 Understanding Identity Scaffolding

**Problem:** Identity pages are compiled into DLLs
**Solution:** Scaffold the pages you want to customize

```bash
# Install scaffolding tool globally
dotnet tool install -g dotnet-aspnet-codegenerator

# Scaffold specific Identity pages
dotnet aspnet-codegenerator identity -dc ShoeShop.Web.Data.ApplicationDbContext --files "Account.Register;Account.Login;Account.Logout"
```

### 5.2 File Structure After Scaffolding

```
Areas/
└── Identity/
    └── Pages/
        └── Account/
            ├── Login.cshtml          (Customizable)
            ├── Login.cshtml.cs       (Customizable)
            ├── Register.cshtml       (Customizable)
            └── Register.cshtml.cs    (Customizable)
```

### 5.3 Customization Opportunities

**Students Can Customize:**
- Page layouts and styling
- Form validation messages
- Registration fields (add FirstName, LastName)
- Login page branding
- Email confirmation flows
- Password reset pages

**Design Freedom:**
- Use Bootstrap classes for styling
- Add custom CSS for branding
- Include JavaScript for enhanced UX
- Custom logos and color schemes

---

## Lesson 6: Controller Security Implementation

### 6.1 Authorization Patterns

**Public Access (No Login Required):**
```csharp
[AllowAnonymous]
public async Task<IActionResult> Index() // Anyone can view shoes
public async Task<IActionResult> Details(int id) // Anyone can see details
```

**Authenticated Users Only:**
```csharp
[Authorize]
public IActionResult Create() // Must be logged in to create
public async Task<IActionResult> Edit(int id) // Must be logged in to edit
```

**Role-Based Access:**
```csharp
[Authorize(Roles = "Admin")]
public async Task<IActionResult> Delete(int id) // Only admins can delete

[Authorize(Roles = "Admin,Manager")]
public async Task<IActionResult> LowStock() // Admins or Managers can view inventory reports
```

### 6.2 Controller Best Practices

**Error Handling:**
- Try-catch blocks for all service calls
- Proper logging with ILogger
- User-friendly error messages via TempData

**Security:**
- ValidateAntiForgeryToken on POST actions
- Proper authorization attributes
- Input validation using DTOs

---

## Lesson 7: View and UI Development

### 7.1 Layout Structure

**_Layout.cshtml Features:**
- Bootstrap navigation with role-based menus
- Authentication status display
- Success/Error message handling
- Responsive design
- Font Awesome icons

**Navigation Logic:**
- Public links visible to everyone
- "Add Shoe" link for authenticated users
- "Inventory" dropdown for Admin/Manager roles
- User profile dropdown with logout

### 7.2 Partial Views

**_LoginPartial.cshtml:**
- Shows user name when logged in
- Login/Register links when anonymous
- Profile management links
- Logout functionality

**Benefits:**
- Reusable across pages
- Clean separation of concerns
- Easy maintenance

---

## Lesson 8: Static File Management

### 8.1 CSS Organization (wwwroot/css/)

**site.css Structure:**
- Base styles and responsive design
- Component-specific styles (cards, buttons, forms)
- Theme colors and branding
- Utility classes for common patterns

**Customization Opportunities:**
- Brand colors and fonts
- Card hover effects
- Form styling
- Alert and notification styles

### 8.2 JavaScript Organization (wwwroot/js/)

**site.js Features:**
- Form validation helpers
- AJAX functionality for dynamic content
- Stock level indicators
- Color picker integration
- Toast notifications

**Student Additions:**
- Custom form interactions
- Data visualization (charts for inventory)
- Enhanced search functionality
- Modal dialogs for confirmations

### 8.3 Static File Best Practices

**File Organization:**
```
wwwroot/
├── css/
│   ├── site.css (custom styles)
│   └── lib/ (third-party CSS)
├── js/
│   ├── site.js (custom JavaScript)
│   └── lib/ (third-party JavaScript)
├── images/
│   └── shoes/ (product images)
└── favicon.ico
```

**CDN vs Local Files:**
- Use CDN for Bootstrap, Font Awesome (faster, cached)
- Local files for custom styles and scripts
- Version-specific CDN links for consistency

---

## Lesson 9: Team Collaboration Guidelines

### 9.1 Role Separation

**UI/Design Developer:**
- Focus on Views, CSS, JavaScript
- Design user experience and visual elements
- Ensure responsive design across devices
- Create consistent styling patterns

**Integration Developer:**
- Focus on Controllers and service integration
- Implement authorization and security
- Handle form processing and validation
- API endpoints for AJAX calls

### 9.2 Collaboration Points

**Shared Responsibilities:**
- DTO usage in views (Design needs to understand structure)
- Form field naming (Integration needs to match view models)
- JavaScript function naming (Both developers use same functions)
- CSS class naming conventions

**Communication Required:**
- View model structures
- AJAX endpoint URLs
- Form validation requirements
- Navigation and routing decisions

---

## Lesson 10: Development Freedom and Creativity

### 10.1 Areas for Creative Expression

**Visual Design:**
- Color schemes and branding
- Typography and layout choices
- Icon usage and imagery
- Animation and transitions

**User Experience:**
- Navigation flow and structure
- Form design and validation feedback
- Search and filtering interfaces
- Dashboard and reporting layouts

**Technical Enhancements:**
- JavaScript interactions
- AJAX-powered features
- Data visualization
- Performance optimizations

### 10.2 Encouraged Experiments

**Advanced Features:**
- Image upload for shoe photos
- Advanced search with filters
- Real-time stock updates
- Data export functionality
- Dark/light theme toggle

**UI Enhancements:**
- Drag-and-drop interfaces
- Progressive web app features
- Mobile-first responsive design
- Accessibility improvements

---

## Summary & Key Takeaways

### What Students Will Build:
1. **Complete MVC Application** with authentication and authorization
2. **Custom Identity Integration** with role-based access control
3. **Responsive UI Design** with Bootstrap and custom CSS
4. **Interactive JavaScript Features** for enhanced user experience
5. **Secure Controller Implementation** with proper authorization

### Critical Concepts Mastered:
- **Authentication vs Authorization** - Identity verification vs permission checking
- **DbContext Separation** - Business data vs identity data isolation
- **Security Implementation** - Proper use of authorization attributes
- **Project Architecture** - Clean separation between Web, Services, and Repository
- **UI/UX Development** - Modern web interface design principles

### Creative Opportunities:
- **Design Freedom** - Students can express creativity in UI/UX design
- **Feature Enhancement** - Add advanced functionality beyond requirements
- **Technical Innovation** - Experiment with modern web technologies
- **User Experience** - Focus on usability and accessibility

### Team Collaboration Skills:
- **Role Separation** - Clear division between design and integration work
- **Communication** - Coordination between team members
- **Version Control** - Proper Git workflow with feature branches
- **Code Integration** - Merging work from multiple developers

**Final Result:** A complete, secure, and visually appealing shoe inventory management system with authentication, authorization, and modern web features!
