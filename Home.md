# SHOE SHOP! 👟

Welcome to the **Shoe Shop** project - a comprehensive ASP.NET Core MVC application demonstrating modern three-tier architecture with clean separation of concerns.

## 🏗️ Project Architecture

This project demonstrates professional software development practices using a layered architecture pattern that separates data access, business logic, and presentation concerns.

---

## 📚 Learning Modules

### 🌐 [Shoe Shop! MVC Web Layer](https://github.com/Lycevm-3Alabang/PF_LAB2/wiki/MVC-WEB-LAYER)

The **presentation layer** that handles user interactions and HTTP requests/responses.

**Key Topics:**
- ASP.NET Core MVC Controllers and Actions
- RESTful API design with proper HTTP status codes
- Routing, model binding, and input validation
- Authentication & authorization with role-based security
- Dependency injection and middleware pipeline
- Error handling and testing strategies

**What You'll Build:** Controllers that expose shoe data through clean APIs, handle user authentication, validate input using DTOs, and provide consistent error responses.

---

### ⚙️ [Shoe Shop! Service Layer](https://github.com/Lycevm-3Alabang/PF_LAB2/wiki/SHOE-SHOP-Service-Layer)

The **business logic layer** where all the smart decisions happen.

**Key Topics:**
- Business logic encapsulation and validation rules
- Data Transfer Objects (DTOs) for API contracts
- Service orchestration and complex workflows
- Configuration-driven behavior (country-specific logic)
- Exception handling and custom business exceptions
- Service polymorphism and decorator patterns

**What You'll Build:** Services that enforce business rules (like pricing validation), coordinate multiple data operations, transform data between layers, and provide clean interfaces for controllers to use.

---

### 🗄️ [Shoe Shop! Repository Layer](https://github.com/Lycevm-3Alabang/PF_LAB2/wiki/Shoe-Shop!-Repository-Layer)

The **data access layer** that manages all database interactions.

**Key Topics:**
- Entity Framework Core and domain modeling
- **Modern Approach:** Using DbContext directly (no unnecessary repository abstraction)
- Database relationships and migrations
- **Annotation Distinction:** EF Core annotations vs. validation annotations
- Design-time factory pattern for development workflow
- Performance optimization and async patterns

**What You'll Build:** Entity models with proper relationships, database context configuration, migration scripts, and efficient data access patterns using EF Core's built-in repository capabilities.

---

## 🎯 Learning Outcomes

After completing all three modules, you'll understand:

- **Clean Architecture:** How to separate concerns across layers
- **Modern .NET Patterns:** Direct DbContext usage, proper DTO design, thin controllers
- **Annotation Mastery:** When to use EF Core vs. validation annotations
- **Real-World Skills:** Authentication, error handling, testing, configuration management
- **Best Practices:** RESTful APIs, dependency injection, async patterns

---

## 🚀 Getting Started

1. **Start with Repository Layer** - Learn data modeling fundamentals
2. **Move to Service Layer** - Build business logic and DTOs  
3. **Finish with Web Layer** - Create controllers and APIs

Each module includes theory, practical examples, discussion questions, and hands-on activities to reinforce learning.

---

## 💡 Key Architecture Decisions

- **DbContext over Repository Pattern** - EF Core already implements repository pattern
- **DTOs for API Contracts** - Separate internal models from external APIs
- **Validation at the Right Layer** - Input validation in DTOs, business rules in services
- **Configuration-Driven Logic** - Support multiple environments (PH vs US)
- **Thin Controllers** - Controllers coordinate, services contain logic

Ready to build professional-grade web applications? Let's start coding! 🎉
