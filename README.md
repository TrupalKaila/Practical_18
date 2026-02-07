# Practical 18 - Student CRUD with ASP.NET Core MVC + Web API

## Overview
This project implements a **Student** CRUD workflow using **ASP.NET Core MVC**, **Entity Framework Core**, and a companion **Web API**. The MVC UI talks to the API using `HttpClient`, and the API uses a repository + EF Core data context for persistence. AutoMapper bridges domain models and dedicated ViewModels for each screen.

## Features
- **Student CRUD Web API** (`/api/StudentAPI`) with proper HTTP status codes.  
- **MVC Views** for **Index**, **Create**, **Edit**, **Details**, and **Delete** (confirmation screen).  
- **AutoMapper** profile for mapping domain models ↔ view models.  
- **Repository pattern** for student data access.  
- **Authentication/Authorization** with seeded **Admin** and **NormalUser** roles.

## Tech Stack
- ASP.NET Core MVC + Web API
- Entity Framework Core (SQL Server)
- AutoMapper
- Razor Views + Bootstrap

## Project Structure
```
Practical_17/
├─ Controllers/
│  ├─ API/StudentAPIController.cs
│  ├─ StudentController.cs
│  └─ AccountsController.cs
├─ Data/AppDbContext.cs
├─ Mapping/AutoMapperProfile.cs
├─ Models/Students.cs
├─ Repositories/IStudentRepository.cs
├─ Repositories/StudentRepository.cs
├─ ViewModels/
│  ├─ StudentCreateViewModel.cs
│  ├─ StudentEditViewModel.cs
│  ├─ StudentDetailsViewModel.cs
│  ├─ StudentDeleteViewModel.cs
│  └─ StudentListViewModel.cs
└─ Views/Student/
   ├─ Index.cshtml
   ├─ Create.cshtml
   ├─ Edit.cshtml
   ├─ Details.cshtml
   └─ Delete.cshtml
```

## Data Model
**Students** table uses the following fields:
- `StudentId` (Key)
- `FirstName`
- `LastName`
- `Email`
- `Gender`

## ViewModels & AutoMapper
Each view has a purpose-specific ViewModel:
- **List** and **Details** models expose a **FullName** field.
- **Create/Edit** models map directly to editable fields.

AutoMapper configuration lives in `Mapping/AutoMapperProfile.cs` and composes `FirstName + LastName` into `FullName` for list/detail/delete views.

## API Endpoints
Base route: `/api/StudentAPI`

| Method | Route                | Description                      | Status Codes |
|--------|----------------------|----------------------------------|--------------|
| GET    | `/api/StudentAPI`     | Get all students                 | 200 OK       |
| GET    | `/api/StudentAPI/{id}`| Get student by ID                | 200 OK, 404  |
| POST   | `/api/StudentAPI`     | Create student                   | 201 Created  |
| PUT    | `/api/StudentAPI/{id}`| Update student                   | 204, 400, 404|
| DELETE | `/api/StudentAPI/{id}`| Delete student                   | 204, 404     |

The API uses **model binding** for request bodies, and returns JSON with standard **HTTP status codes** for success/failure.

## MVC Views (UI)
The MVC UI uses `HttpClient` to call the API. Routes map to the following Razor views:
- `Student/Index` – list of students with Edit/Details/Delete actions.
- `Student/Create` – form to add a student.
- `Student/Edit` – form to update a student.
- `Student/Details` – read-only view of a student.
- `Student/Delete` – delete confirmation screen.

## Authentication & Roles
Two roles are seeded in the database via `AppDbContext`:
- **Admin**: full CRUD access
- **NormalUser**: read-only access (Index/Details)

Seeded users:
- **Admin** – `admin@test.com` / `Admin@123`
- **NormalUser** – `user@test.com` / `User@123`

## Setup & Run
### Prerequisites
- .NET SDK (6/7/8 works; match your environment)
- SQL Server LocalDB (or update connection string)

### Configure Database
Connection string is in `appsettings.json`:
```
Server=(LocalDB)\MSSQLLocalDB;Database=Practical17;Trusted_Connection=True;TrustServerCertificate=True;
```

Apply migrations:
```bash
dotnet ef database update --project Practical_17
```

### Run the App
```bash
dotnet run --project Practical_17
```
The app runs at `http://localhost:5221` (see `launchSettings.json`).

## Notes
- Swagger is enabled in **Development** for API testing.
- Default route starts at `Student/Index`.
