# Library Management API

A RESTful backend API built with Java and Spring Boot to manage a library's book inventory, supporting full CRUD operations.

## Tech Stack
- Java 17
- Spring Boot 3.5.16
- Spring Data JPA
- H2 Database (in-memory)
- Maven

## Features
- Create one or multiple books in a single request
- Read, update, and delete books
- Input validation (title and author required)
- RESTful API design
- Layered architecture (Controller → Service → Repository)

## API Endpoints
| Method | Endpoint          | Description         |
|--------|-------------------|----------------------|
| GET    | /api/books        | Get all books         |
| GET    | /api/books/{id}   | Get a book by ID      |
| POST   | /api/books        | Create one or more books |
| PUT    | /api/books/{id}   | Update a book          |
| DELETE | /api/books/{id}   | Delete a book          |

## How to Run
1. Clone the repo
2. Open in IntelliJ IDEA
3. Run `LibraryApplication.java`
4. App runs on `http://localhost:8080`

## Sample Request (POST /api/books)
```json
[
    { "title": "The Alchemist", "author": "Paulo Coelho", "genre": "Fiction" }
]
```