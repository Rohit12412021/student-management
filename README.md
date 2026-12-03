# Student Management System

A RESTful API built with **Spring Boot** for managing students and their enrolled courses. Developed as part of the Enterprise Java practical.

**Author:** Rohit Yadav  
**Email:** rakffffsh9467543090@gmail.com  
**Course:** Enterprise Java (UIT067)

---

## Tech Stack

| Technology | Version |
|---|---|
| Java | 21 |
| Spring Boot | 3.4.1 |
| Spring Data JPA | (via Boot) |
| Spring Security | (via Boot) |
| MySQL | 8.x |
| Maven | 3.x |

---

## Features

- **CRUD** operations on Students (Create, Read, Update, Delete)
- **Course management** — assign courses to students
- **Search** students by name, name keyword, or email
- **Pagination and sorting** support
- **Input validation** with proper error responses
- **HTTP Basic Authentication** to protect write endpoints
- **Global exception handling** for validation errors

---

## Project Structure

```
src/main/java/com/example/uit067/studentmanagement/
├── StudentManagementApplication.java   # Main entry point
├── Student.java                        # Student entity
├── Course.java                         # Course entity
├── controller/
│   └── HelloController.java            # REST endpoints
├── repository/
│   ├── StudentRepository.java          # Student DB operations
│   └── CourseRepository.java           # Course DB operations
├── config/
│   └── SecurityConfig.java             # Spring Security config
└── exception/
    └── GlobalExceptionHandler.java     # Validation error handler
```

---

## Prerequisites

- Java 21 installed
- MySQL 8.x running locally
- Maven 3.x installed

---

## Database Setup

Open MySQL and run:

```sql
CREATE DATABASE studentdb;
```

That's it. JPA will auto-create the tables on first run.

---

## Configuration

Edit `src/main/resources/application.properties` if needed:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=          # set your MySQL root password here

spring.security.user.name=admin
spring.security.user.password=admin123
```

---

## Running the Application

```bash
./mvnw spring-boot:run
```

The server starts on **http://localhost:8081**

---

## API Endpoints

### Public (no auth needed)

| Method | URL | Description |
|--------|-----|-------------|
| GET | `/hello` | Health check |

### Protected (use HTTP Basic: `admin` / `admin123`)

#### Students

| Method | URL | Description |
|--------|-----|-------------|
| GET | `/students` | Get all students |
| GET | `/students/{id}` | Get student by ID |
| POST | `/students` | Add a new student |
| PUT | `/students/{id}` | Update a student |
| DELETE | `/students/{id}` | Delete a student |
| GET | `/students/search/name/{name}` | Search by exact name |
| GET | `/students/search/name/contains/{keyword}` | Search by name keyword |
| GET | `/students/search/email/{email}` | Search by email |
| GET | `/students/page?page=0&size=5` | Paginated students |
| GET | `/students/sort/name` | Students sorted by name |

#### Courses

| Method | URL | Description |
|--------|-----|-------------|
| GET | `/courses` | Get all courses |
| POST | `/students/{studentId}/courses` | Add course to a student |

---

## Sample Requests

### Add a Student
```bash
curl -X POST http://localhost:8081/students \
  -u admin:admin123 \
  -H "Content-Type: application/json" \
  -d '{"name": "Rohit Yadav", "email": "rohit@example.com"}'
```

### Add a Course to Student (ID = 1)
```bash
curl -X POST http://localhost:8081/students/1/courses \
  -u admin:admin123 \
  -H "Content-Type: application/json" \
  -d '{"courseName": "Enterprise Java", "credits": 4}'
```

### Get All Students
```bash
curl http://localhost:8081/students -u admin:admin123
```

### Update a Student
```bash
curl -X PUT http://localhost:8081/students/1 \
  -u admin:admin123 \
  -H "Content-Type: application/json" \
  -d '{"name": "Rohit Yadav", "email": "rohit.updated@example.com"}'
```

### Delete a Student
```bash
curl -X DELETE http://localhost:8081/students/1 -u admin:admin123
```

---

## Validation

POST and PUT requests validate the request body. Sending invalid data returns `400 Bad Request`:

```json
{
  "name": "must not be blank",
  "email": "must be a well-formed email address"
}
```

---

## Running Tests

```bash
./mvnw test
```

Tests cover:
- Application context loads
- `/hello` endpoint returns correct message
- Invalid student data returns `400 Bad Request`

---

## Entity Relationships

```
Student (1) ──────── (many) Course
```

- One student can have many courses
- Deleting a student also deletes their courses (cascade)
