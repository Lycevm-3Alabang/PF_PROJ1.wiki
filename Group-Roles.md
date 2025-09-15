# 👥 Shoe Inventory Management System - Group Assignment Instructions

## 📋 Assignment Overview

This is a **collaborative group project** where **4 students** work together to build a **Shoe Inventory Management System**. Each student will work on **their own branch** in a **single shared repository** and use **Pull Requests** for code integration.

---

## 🎯 Group Formation & Roles

### **Form Groups of 4 Students**
Each group will have **one shared repository** with the naming convention:
```
PF_PROJ1_BSIT_32xx_ShoeShop
```
*Example: `PF_PROJ1_BSIT_3201_ShoeShop`*

### **Role Distribution:**

| Role | Layer | Branch Name | Primary Focus |
|------|-------|-------------|---------------|
| **Student A** | **Repository Layer** | `dev-[firstname-lastname]` | Data access, EF Core, database |
| **Student B** | **Service Layer** | `dev-[firstname-lastname]` | Business logic, DTOs, validation |
| **Student C** | **Web MVC Layer (UI/Design)** | `dev-[firstname-lastname]` | Views, styling, user experience |
| **Student D** | **Web MVC Layer (Controllers)** | `dev-[firstname-lastname]` | Controllers, integration, business flow |

### **Example Group:**
- **Alice Smith** → `dev-alice-smith` (Repository Layer)
- **Bob Jones** → `dev-bob-jones` (Service Layer)
- **Carol Brown** → `dev-carol-brown` (MVC UI/Design Layer)
- **David Wilson** → `dev-david-wilson` (MVC Controllers Layer)

### **Repository Manager:**
- **One student** (usually Student A) will be the **Github Repository Manager (Git Master)**
- **Only the Git Master** can merge to `main/master` branch
- **All other students** work on their individual `dev-[firstname-lastname]` branches
- **Pull Requests required** for all merges to main/master

### **MS Teams Submission:**
- **All 4 team members** submit the **SAME repository URL**: `PF_PROJ1_BSIT_32xx_ShoeShop`
- **Each member works** on their own `dev-[firstname-lastname]` branch
- **Total 5 branches**: `main/master` + 4 developer branches

⚠️ **IMPORTANT**: **No zipped files allowed!** All work must be committed to Git branches.

---

## 🔄 Git Workflow & Branch Management

### **Branch Strategy:**
```
PF_PROJ1_BSIT_32xx_ShoeShop (Repository)
└── Branches:
    ├── main/master (protected) 
    ├── dev-alice-smith (Repository Layer)
    ├── dev-bob-jones (Service Layer)
    ├── dev-carol-brown (MVC UI/Design Layer)
    └── dev-david-wilson (MVC Controllers Layer)

Total: 5 branches (1 main + 4 developer branches)
```

### **Setting Up Repository Protection Rules:**

1. **Go to Repository Settings → Branches**
2. **Add Protection Rule for `master` branch:**
   - ✅ **Require pull request reviews before merging**
   - ✅ **Require status checks to pass before merging**
   - ✅ **Require branches to be up to date before merging**
   - ✅ **Restrict pushes that create files larger than 100MB**
   - ✅ **Do not allow bypassing the above settings**

### **Pull Request Workflow:**

1. **Create your developer branch:**
   ```bash
   git checkout -b dev-alice-smith
   git push -u origin dev-alice-smith
   ```

2. **Work on your branch:**
   ```bash
   git add .
   git commit -m "[Repository] Add shoe entity model with EF Core annotations"
   git push origin dev-alice-smith
   ```

3. **Create Pull Request:**
   - Go to GitHub repository
   - Click "New Pull Request"
   - **Base**: `main` ← **Compare**: `dev-alice-smith`
   - **Title**: `[Repository] Add Shoe Entity and DbContext`
   - **Description**: Detailed explanation of changes
   - **Request Review** from Repository Manager

4. **Repository Manager Reviews & Merges:**
   - Review code changes
   - Test functionality
   - Approve and merge PR
   - Delete feature branch after merge

---

## 📁 Single Repository Structure & Testing Strategy

### 🗄️ **Repository Layer Student** (Student A)
**Branch**: `dev-[firstname-lastname]`

**Folder Structure in Shared Repository:**
```
PF_PROJ1_BSIT_32xx_ShoeShop/
├── src/
│   ├── ShoeShop.Data/                # Class library (Student A)
│   │   ├── Entities/
│   │   │   ├── Shoe.cs
│   │   │   └── ShoeColorVariation.cs
│   │   ├── DbContext/
│   │   │   └── ShoeShopDbContext.cs
│   │   └── Migrations/
│   └── ShoeShop.Repository.Console/   # Console testing (Student A)
│       ├── Program.cs
│       └── TestScenarios.cs
├── docs/
│   └── repository-layer-docs.md
├── README.md
└── .gitignore
```

**Testing Approach:**
```csharp
// ShoeShop.Repository.Console/Program.cs
class Program
{
    static async Task Main(string[] args)
    {
        Console.WriteLine("=== Repository Layer Testing ===");
        
        // Test database connection
        await TestDatabaseConnection();
        
        // Test CRUD operations
        await TestCreateShoe();
        await TestGetShoes();
        await TestUpdateShoe();
        await TestDeleteShoe();
        
        // Test relationships
        await TestColorVariations();
        
        Console.WriteLine("All repository tests completed!");
    }
}
```

---

### ⚙️ **Service Layer Student** (Student B)
**Branch**: `dev-[firstname-lastname]`

**Folder Structure in Shared Repository:**
```
PF_PROJ1_BSIT_32xx_ShoeShop/
├── src/
│   ├── ShoeShop.Services/             # Class library (Student B)
│   │   ├── DTOs/
│   │   │   ├── CreateShoeDto.cs
│   │   │   ├── ShoeDto.cs
│   │   │   └── UpdateShoeDto.cs
│   │   ├── Interfaces/
│   │   │   └── IShoeService.cs
│   │   ├── Services/
│   │   │   └── ShoeService.cs
│   │   └── Exceptions/
│   │       └── BusinessValidationException.cs
│   └── ShoeShop.Services.Console/     # Console testing (Student B)
│       ├── Program.cs
│       └── ServiceTestRunner.cs
├── docs/
│   └── service-layer-docs.md
└── ...
```

**Testing Approach:**
```csharp
// ShoeShop.Services.Console/Program.cs
class Program
{
    static async Task Main(string[] args)
    {
        Console.WriteLine("=== Service Layer Testing ===");
        
        // Test DTO validation
        TestDtoValidation();
        
        // Test business logic
        await TestBusinessRules();
        
        // Test service operations
        await TestCreateShoeService();
        await TestPriceCalculation();
        
        // Test error handling
        await TestExceptionHandling();
        
        Console.WriteLine("All service tests completed!");
    }
}
```

---

### 🌐 **Web Layer (MVC) Student** (Student C)
**Branch**: `dev-[firstname-lastname]`

**Folder Structure in Shared Repository:**
```
PF_PROJ1_BSIT_32xx_ShoeShop/
├── src/
│   └── ShoeShop.Web.MVC/              # ASP.NET Core MVC (Student C)
│       ├── Controllers/
│       │   ├── HomeController.cs
│       │   └── ShoeController.cs
│       ├── Models/                    # ViewModels
│       ├── Views/
│       │   ├── Home/
│       │   ├── Shoe/
│       │   └── Shared/
│       ├── wwwroot/                   # Static files
│       ├── Program.cs
│       └── appsettings.json
├── docs/
│   └── web-mvc-layer-docs.md
└── ...
```

### 🌐 **Web Layer (API) Student** (Student D)
**Branch**: `dev-[firstname-lastname]`

**Folder Structure in Shared Repository:**
```
PF_PROJ1_BSIT_32xx_ShoeShop/
├── src/
│   └── ShoeShop.Web.API/              # ASP.NET Core Web API (Student D)
│       ├── Controllers/
│       │   ├── ShoesApiController.cs
│       │   └── AuthController.cs
│       ├── Middleware/
│       ├── Program.cs
│       └── appsettings.json
├── docs/
│   └── web-api-layer-docs.md
└── ...
```

**Testing Approach:**
- **MVC**: Built-in testing via ASP.NET Core development server
- **API**: Swagger/OpenAPI for API testing, Postman collection

---

## 🔄 Integration & Collaboration Strategy

### **Phase 1: Individual Development (Weeks 1-2)**
Each student works on their branch independently:

1. **Repository Student (A)**: 
   - Create entity models and DbContext
   - Set up database migrations
   - Test with console application
   - Create PR for initial repository layer

2. **Service Student (B)**: 
   - Create DTOs and service interfaces
   - Implement business logic with mock data
   - Test with console application
   - Create PR for initial service layer

3. **Web MVC Student (C)**: 
   - Create MVC controllers and views
   - Test with mock services
   - Create PR for initial MVC layer

4. **Web API Student (D)**: 
   - Create API controllers
   - Set up authentication framework
   - Test with Swagger/Postman
   - Create PR for initial API layer

### **Phase 2: Integration (Week 3)**
Students integrate their layers through Pull Requests:

1. **Repository Manager** merges approved repository layer PR
2. **Service Student** updates branch, references repository, creates integration PR
3. **Web Students** update branches, reference service layer, create integration PRs
4. Test the complete application flow through both MVC and API

### **Phase 3: Final Testing & Documentation (Week 4)**
- Complete end-to-end testing
- Update documentation
- Prepare final presentation

---

## 📋 Deliverables & Submission

### **Individual Submissions (Each Student)**

#### **Repository Layer Student (A)**
- [ ] Feature branch with complete data access layer
- [ ] Working console application demonstrating all CRUD operations
- [ ] Database migration scripts
- [ ] Documentation in `docs/repository-layer-docs.md`
- [ ] At least 2 approved Pull Requests

#### **Service Layer Student (B)**
- [ ] Feature branch with business logic and DTOs
- [ ] Working console application demonstrating all business rules
- [ ] Exception handling examples
- [ ] Documentation in `docs/service-layer-docs.md`
- [ ] At least 2 approved Pull Requests

#### **Web Layer (MVC) Student (C)**
- [ ] Feature branch with complete MVC application
- [ ] Working web application with views and forms
- [ ] User-friendly interface implementation
- [ ] Documentation in `docs/web-mvc-layer-docs.md`
- [ ] At least 2 approved Pull Requests

#### **Web Layer (API) Student (D)**
- [ ] Feature branch with complete API implementation
- [ ] Working API with all endpoints
- [ ] Authentication/authorization implementation
- [ ] Swagger/OpenAPI documentation
- [ ] Documentation in `docs/web-api-layer-docs.md`
- [ ] At least 2 approved Pull Requests

### **Group Submission**
- [ ] **Integration document** showing how the three layers work together
- [ ] **Final presentation** (10 minutes) demonstrating the complete application
- [ ] **Collaboration report** highlighting how GitHub was used for teamwork

---

## 🛠️ Technical Requirements

### **All Students Must:**
1. **Use .NET 8** or later
2. **Follow naming conventions** (PascalCase for classes, camelCase for variables)
3. **Work only on their assigned `dev-[firstname-lastname]` branch**
4. **Use meaningful commit messages** (format: `[Layer] Description`)
5. **Create at least 10 commits** showing development progress
6. **Create at least 2 Pull Requests** to main/master branch
7. **⚠️ NO ZIPPED FILES ALLOWED** - all work must be in Git branches
8. **Follow PR review process** - cannot merge own PRs

### **Repository Layer Specific:**
- Entity Framework Core 8.x
- SQLite for development, SQL Server for production
- Code-first migrations
- Proper entity relationships

### **Service Layer Specific:**
- Data annotation validation for DTOs
- Custom exception classes
- Configuration-based logic (country-specific rules)
- Business rule validation

### **Web Layer (MVC) Specific:**
- ASP.NET Core MVC with Razor views
- User-friendly forms and interfaces
- Client-side validation
- Bootstrap or similar CSS framework

### **Web Layer (API) Specific:**
- ASP.NET Core Web API
- JWT authentication or ASP.NET Core Identity
- Proper HTTP status codes
- Swagger/OpenAPI documentation
- Input validation with model binding

---

## 🎯 Grading Criteria (100 points total)

### **Individual Work (70 points)**
- **Code Quality** (20 points): Clean, readable, well-structured code
- **Functionality** (25 points): All required features working correctly
- **Testing** (15 points): Comprehensive console testing or web testing
- **Documentation** (10 points): Clear README and code comments

### **Collaboration** (20 points)**
- **GitHub Usage** (8 points): Regular commits, meaningful messages, proper branching
- **Pull Request Quality** (7 points): Well-documented PRs, code reviews
- **Integration** (5 points): Successfully working with team members' code

### **Presentation** (10 points)**
- **Demo** (5 points): Successfully demonstrate the complete application
- **Explanation** (5 points): Clearly explain your layer and its role

---

## 📚 Resources & Support

### **Getting Started:**
1. **Repository Manager** creates the shared repository with naming: `PF_PROJ1_BSIT_32xx_ShoeShop`
2. **All team members** clone the repository
3. **Each student** creates their developer branch: `git checkout -b dev-[firstname-lastname]`
4. **Repository Manager** sets up branch protection rules for main/master
5. Review your assigned layer lesson plan thoroughly
6. Start development on your developer branch
7. **All 4 members** submit the **SAME repository URL** in MS Teams

### **Weekly Check-ins:**
- **Week 1**: Developer branches created, basic functionality, first PR
- **Week 2**: Console/web application testing, second PR
- **Week 3**: Integration testing through PR merges
- **Week 4**: Final testing, documentation, and presentation prep

### **Need Help?**
- **Create GitHub Issues** for bugs and feature requests
- **Use PR comments** for code-specific discussions
- **GitHub Discussions** for general team coordination
- **Attend office hours** for technical support

---

## 🚀 Success Tips

1. **Start Early**: Don't wait until the last minute
2. **Branch Management**: Always work on your `dev-[firstname-lastname]` branch, never on main/master
3. **Commit Often**: Small, frequent commits with clear messages
4. **PR Best Practices**: Detailed descriptions, request specific reviewers
5. **Test Before PR**: Ensure your code works before creating Pull Request
6. **Review Others**: Participate in code reviews for team members
7. **Communicate**: Use GitHub tools for all project communication
8. **No Zip Files**: Everything must be in Git - no exceptions!

---

## ⚠️ CRITICAL REMINDERS

- **🚫 NO ZIPPED FILES ALLOWED** - All work must be committed to Git branches
- **🔒 Main/Master branch is PROTECTED** - Only Repository Manager can merge
- **📝 Pull Requests are MANDATORY** - No direct pushes to main/master
- **👥 Code Reviews are REQUIRED** - Cannot approve your own PRs
- **📂 Follow folder structure** - Keep your layer files organized

Good luck building your Shoe Shop application! 🎉👟
