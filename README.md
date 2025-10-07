# Library Management System (Web API)

A simple ASP.NET Core 8.0 Web API implementing CRUD operations for books using Entity Framework Core (InMemory).

## Features
- Create, Read, Update, Delete books
- Swagger UI for API testing
- Built using OOP principles

## Endpoints
| Method | Endpoint | Description |
|---------|-----------|-------------|
| GET | /api/books | Get all books |
| GET | /api/books/{id} | Get a book by ID |
| POST | /api/books | Add new book |
| PUT | /api/books/{id} | Update existing book |
| DELETE | /api/books/{id} | Delete a book |

## Run

dotnet restore
dotnet run
