<div align="center">

# Learnova — E-Learning Platform

**A collaborative e-learning application for course discovery, teaching, assessments, and student progress tracking.**

[Repository](https://github.com/saadpy111/Learnova)

</div>

---

## Overview

Learnova is a team-based training and graduation project that brings students, instructors, and administrators together in one web application. Students can discover courses, enroll, access lessons, complete quizzes, and follow their learning progress. Instructors can manage the courses and learning material they own, while administrators manage users, roles, and course administration.

The application is implemented as an ASP.NET Core MVC solution with a three-tier structure separating the presentation layer, business logic, and data access.

> **Project context:** Learnova was developed collaboratively as part of a training/graduation project. It is not an individually developed product; the repository's Contributors section credits the team.

## Product Features

### Accounts, Authentication & Roles

- Student and instructor registration flows.
- Sign-in and sign-out using ASP.NET Core Identity.
- Role-based access for **Admin**, **Teacher/Instructor**, and **Student**.
- Role-specific dashboards and protected areas.
- Profile viewing and editing, including personal details.
- Authenticated password change flow.

### Course Discovery & Management

- Browse active courses from the home page and course catalog.
- Filter the catalog by course category.
- View course details, descriptions, pricing, ratings, and available lesson information.
- Create courses as an instructor, including a course image.
- Edit or deactivate courses, with instructor ownership checks and administrator access.
- Manage course categories and category images through the category management layer.

### Lessons & Learning Content

- Organize lessons under courses.
- Store lesson title, description, video URI, duration, and display order.
- Instructor workflows for adding lessons to courses they own.
- Student access to course content after enrollment.
- Record lesson completion and calculate course-level and overall learning progress.

### Quizzes & Assessments

- Attach quizzes to lessons.
- Configure quiz title, instructions, and passing score.
- Create and manage questions with multiple answer options and a correct answer.
- Allow enrolled students to access and submit quizzes.
- Calculate scores from question weights and determine pass/fail status against the quiz passing score.
- Store quiz submissions and surface quiz activity in student progress views.

### Student Dashboard

- View enrolled courses and enrollment dates.
- Track completed lessons and course progress.
- See overall learning progress across enrolled courses.
- Review recent learning activity and quiz submissions.
- See upcoming quiz tasks associated with enrolled courses.

### Instructor Dashboard

- View instructor-owned courses.
- Review enrollment counts and quiz information for those courses.
- Create and maintain courses, lessons, quizzes, and questions within instructor-owned learning content.

### Administration

- View and search users with paginated results.
- Review and update user roles.
- Create and list application roles.
- Review user associations before deletion and prevent deletion of the currently signed-in administrator.
- Access course and category administration workflows.

### Cart, Orders & Checkout

- Add courses to a shopping cart and remove them.
- Persist the cart in ASP.NET Core session state.
- Create an order from the cart and retain its line items.
- Process checkout through the **Stripe** integration.
- On a successful charge, update the order status, create course enrollments, and generate/send an invoice through Stripe.
- View a user's order history and individual order details.

**Payment scope:** The current implementation uses Stripe's charge and invoice APIs and specifies USD as the transaction currency. Treat this as a project integration, not as evidence of a production-ready payment deployment.

---

## Technology Stack

The technologies below are taken from the solution project files and the checked-in frontend assets.

| Area | Technologies |
|---|---|
| Language & Runtime | C#, .NET 8 |
| Web Application | ASP.NET Core MVC, Controllers, Razor Views |
| Authentication & Authorization | ASP.NET Core Identity, role-based authorization, application cookies |
| ORM & Database | Entity Framework Core 8, SQL Server provider, Microsoft SQL Server |
| Data Access | EF Core migrations, Fluent entity configurations, Generic Repository, Unit of Work |
| Business Layer | Application managers/services, DTOs, AutoMapper |
| Payment Integration | Stripe.net |
| Serialization & Session | Newtonsoft.Json, ASP.NET Core Session |
| Frontend | HTML, CSS, JavaScript, Razor |
| UI & Validation Libraries | Bootstrap, jQuery, jQuery Validation, jQuery Validation Unobtrusive |

### NuGet Packages

Key package references declared in the project files include:

- \x60Microsoft.EntityFrameworkCore\x60 — 8.0.13
- \x60Microsoft.EntityFrameworkCore.SqlServer\x60 — 8.0.13
- \x60Microsoft.AspNetCore.Identity.EntityFrameworkCore\x60 — 8.0.13
- \x60Microsoft.EntityFrameworkCore.Tools\x60 — 8.0.13
- \x60AutoMapper.Extensions.Microsoft.DependencyInjection\x60 — 12.0.1
- \x60Newtonsoft.Json\x60 — 13.0.3
- \x60Stripe.net\x60 — 48.0.2

The frontend also includes Bootstrap, jQuery, jQuery Validation, and unobtrusive validation assets under \x60PresentationLayer/wwwroot/lib\x60.

---

## Architecture

Learnova follows a **three-tier architecture**. The Presentation Layer handles HTTP requests and renders the MVC views; the Business Logic Layer coordinates application workflows; and the Data Access Layer owns persistence concerns.

\x60\x60\x60mermaid
flowchart TD
    Browser["Browser"]
    subgraph Presentation["Presentation Layer — ASP.NET Core MVC"]
        Controllers["Controllers"]
        Views["Razor Views / ViewModels"]
        Static["Static assets — CSS, JavaScript, Bootstrap"]
    end

    subgraph Business["Business Logic Layer"]
        Managers["Feature Managers"]
        Services["Account, Role & Student Services"]
        DTOs["DTOs, Mapping & Helpers"]
    end

    subgraph Data["Data Access Layer"]
        Repositories["Generic Repository"]
        UOW["Unit of Work"]
        Context["Entity Framework Core DbContext"]
        Migrations["EF Core Migrations & Entity Configurations"]
    end

    SQL[("Microsoft SQL Server")]
    Identity["ASP.NET Core Identity"]
    Stripe["Stripe API"]

    Browser --> Controllers
    Controllers <--> Views
    Browser --> Static
    Controllers --> Managers
    Controllers --> Services
    Managers --> DTOs
    Managers --> Repositories
    Services --> UOW
    Repositories --> Context
    UOW --> Context
    Context --> SQL
    Context --- Identity
    Controllers -->|"Checkout / invoices"| Stripe
    Migrations --> Context
\x60\x60\x60

### Layer Responsibilities

| Layer | Responsibility | Main contents |
|---|---|---|
| **PresentationLayer** | Web entry point, authorization, request handling, and UI rendering | MVC controllers, Razor views, view models, action requests, static assets, application startup |
| **BusinessLogicLayer** | Application workflows and business operations | Course, category, lesson, quiz, question, and order managers; account, role, and student services; DTOs; mapping and helper classes |
| **DataAccessLayer** | Entity persistence and database access | Entities, Identity DbContext, EF Core configurations and migrations, generic repository, Unit of Work |

### Design & Implementation Patterns

- **Three-tier separation:** presentation, business logic, and data access are represented by separate projects.
- **Repository pattern:** a generic repository provides common query and persistence operations.
- **Unit of Work:** coordinates repositories and EF Core save/transaction operations.
- **Dependency Injection:** application managers, services, repositories, and the DbContext are registered through the ASP.NET Core container.
- **DTOs and AutoMapper:** transfer data between application workflows and presentation models.
- **ASP.NET Core Identity:** manages users, passwords, sign-in, and role membership.
- **EF Core Fluent configurations and migrations:** configure entity mappings and evolve the SQL Server schema.

This documentation describes the architecture visible in the code; it does not characterize the project as Domain-Driven Design (DDD) or as a microservices system.

---

## Repository Structure

The solution is organized into three main projects:

\x60\x60\x60text
Learnova/
├── E-LearningProject.sln
│
├── PresentationLayer/
│   ├── Controllers/
│   ├── ActionRequests/
│   ├── Models/
│   ├── VMs/
│   ├── Views/
│   ├── Extensions/
│   ├── Properties/
│   ├── wwwroot/
│   │   ├── assets/
│   │   ├── categories/
│   │   ├── CourseImages/
│   │   ├── css/
│   │   ├── js/
│   │   └── lib/
│   ├── Program.cs
│   └── PresentationLayer.csproj
│
├── BusinessLogicLayer/
│   ├── DTOs/
│   ├── Helpers/
│   ├── Manager/
│   │   ├── CategoryManager/
│   │   ├── CourseManager/
│   │   ├── LessonManager/
│   │   ├── OrderManager/
│   │   ├── QuestionManager/
│   │   ├── QuizManager/
│   │   └── ShoppingCartManager/
│   ├── Services/
│   │   ├── AccountServices/
│   │   ├── RoleServices/
│   │   ├── StudentServices/
│   │   └── UserRoleServices/
│   ├── Validators/
│   └── BusinessLogicLayer.csproj
│
└── DataAccessLayer/
    ├── Configurations/
    ├── Data/
    ├── Entities/
    ├── Migrations/
    ├── Repositories/
    └── DataAccessLayer.csproj
\x60\x60\x60

---

## Getting Started

### Prerequisites

- .NET 8 SDK
- Microsoft SQL Server (LocalDB, SQL Server Express, or a local/development SQL Server instance)
- A SQL Server client such as SQL Server Management Studio or Azure Data Studio (optional, but useful)
- Stripe test-mode API keys if you want to exercise the checkout integration

### 1. Clone the Repository

\x60\x60\x60bash
git clone https://github.com/saadpy111/Learnova.git
cd Learnova
\x60\x60\x60

### 2. Restore Dependencies

\x60\x60\x60bash
dotnet restore E-LearningProject.sln
\x60\x60\x60

### 3. Configure Application Settings

The web project reads its database connection string from \x60ConnectionStrings:DefaultConnection\x60 and Stripe credentials from \x60Stripe:SecretKey\x60 and \x60Stripe:PublishableKey\x60.

Use .NET User Secrets for local development rather than placing credentials in tracked JSON files:

\x60\x60\x60bash
dotnet user-secrets init --project PresentationLayer/PresentationLayer.csproj

dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your-sql-server-connection-string>" --project PresentationLayer/PresentationLayer.csproj

dotnet user-secrets set "Stripe:SecretKey" "<your-stripe-test-secret-key>" --project PresentationLayer/PresentationLayer.csproj

dotnet user-secrets set "Stripe:PublishableKey" "<your-stripe-test-publishable-key>" --project PresentationLayer/PresentationLayer.csproj
\x60\x60\x60

Alternatively, provide the same settings through environment variables:

| Setting | Environment variable |
|---|---|
| \x60ConnectionStrings:DefaultConnection\x60 | \x60ConnectionStrings__DefaultConnection\x60 |
| \x60Stripe:SecretKey\x60 | \x60Stripe__SecretKey\x60 |
| \x60Stripe:PublishableKey\x60 | \x60Stripe__PublishableKey\x60 |

Create a SQL Server database and ensure the configured SQL Server instance is reachable by the application.

> **Credential safety:** Do not reuse credentials found in tracked configuration files. Use your own Stripe test keys and keep all secret values out of Git. The current repository history includes Stripe test credentials in \x60PresentationLayer/appsettings.json\x60; those credentials should be revoked/rotated by the repository maintainers.

### 4. Apply Database Migrations

The repository includes Entity Framework Core migrations in the Data Access Layer. If the EF Core CLI is not installed, install a .NET 8-compatible version of the tool:

\x60\x60\x60bash
dotnet tool install --global dotnet-ef --version 8.*
\x60\x60\x60

Then, after confirming the current solution builds and the DbContext can be resolved, apply migrations:

\x60\x60\x60bash
dotnet ef database update --project DataAccessLayer/DataAccessLayer.csproj --startup-project PresentationLayer/PresentationLayer.csproj
\x60\x60\x60

### 5. Run the Application

\x60\x60\x60bash
dotnet run --project PresentationLayer/PresentationLayer.csproj
\x60\x60\x60

The checked-in launch profiles configure local development URLs:

- HTTP: \x60http://localhost:5144\x60
- HTTPS: \x60https://localhost:7082\x60

The application is an ASP.NET Core MVC web application; no Swagger/OpenAPI endpoint is configured in the current source.

---

## Testing, Containers & CI

- **Automated tests:** no dedicated test project or test suite is present in the repository tree.
- **Docker:** no Dockerfile or Docker Compose configuration is currently included.
- **CI/CD:** no GitHub Actions workflow is currently included.

These are not documented as existing capabilities. The solution can be built with the .NET CLI once the repository's current source-level issues are resolved.

---

## Current Repository Notes

The README documents the implementation as it exists in the repository. A few items need attention before treating the application as ready for a fresh local setup or deployment:

1. **Duplicate DbContext declaration:** both \x60DataAccessLayer/Data/ELearningDbContext.cs\x60 and \x60DataAccessLayer/Data/ElearningDbContext.cs\x60 declare a class named \x60ELearningDbContext\x60 in the global namespace. This appears to be a compile-time naming conflict and should be reconciled in a separate code change.
2. **Machine-specific configuration:** the committed \x60DefaultConnection\x60 value in \x60PresentationLayer/appsettings.json\x60 points to a developer-specific SQL Server instance. Override it with your own local connection string.
3. **Stripe credentials in tracked configuration:** test credentials are present in the committed appsettings file. Rotate/revoke them and use User Secrets or environment variables for future configuration.
4. **Development administrator seed:** \x60PresentationLayer/Program.cs\x60 creates an initial administrator account using hard-coded credentials. Replace or remove this development seed before deploying the application.

No application code or configuration has been changed as part of this documentation update.

---

## Contributors

Learnova was built as a collaborative training/graduation project. The existing project credits the following contributors:

- [Sara Elazb](https://linkedin.com/in/sara-elazb-3336a524b)
- [Mohamed Rabie](https://www.linkedin.com/in/muhammad-rabie/)
- [Hager Essam](https://www.linkedin.com/in/hager-essam-7758652ab)
- [Eman Ashraf](https://www.linkedin.com/in/eman-ashraf-7343352b0)
- [Ahmed Shawki](https://www.linkedin.com/in/ahmed-shawki26)
- Saad Ahmed

## Acknowledgements

Thanks to our instructor [Karim Ali](https://www.linkedin.com/in/kariimalii), [EYouth](https://www.linkedin.com/company/eyouth/), and the [Digital Egypt Pioneers Initiative (DEPI)](https://www.linkedin.com/company/digital-egypt-pioneers-initiative-depi/) for their support and guidance during the training project.

---

<p align="center">
  Built collaboratively as a learning project. Explore the source code to see the implementation details.
</p>
