# Student Management System – Backend

## Project Overview
The Student Management System is a REST API application developed using Spring Boot. It allows users to manage student records with CRUD operations and stores the data permanently in a PostgreSQL database.

## Technologies Used
- Java
- Spring Boot
- Spring Web
- Spring Data JPA
- Hibernate
- PostgreSQL
- Maven
- REST API

## Project Architecture

Angular Frontend → REST API → Controller → Service → Repository → PostgreSQL Database

## Features
- Add new students
- View all students
- View student details by ID
- Update student information
- Delete student records
- Input validation
- Error handling
- PostgreSQL database persistence
- CORS configuration for Angular frontend

## Student Details
Each student contains:
- ID
- Full Name
- Email
- Course
- Age

## Database Configuration

Create a PostgreSQL database named:

`student_management`

Configure the database connection in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/student_management
spring.datasource.username=postgres
spring.datasource.password=YOUR_POSTGRES_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
server.port=8081
```

Replace `YOUR_POSTGRES_PASSWORD` with your local PostgreSQL password. Never commit your actual password to GitHub.

## REST API Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/api/students` | Add a student |
| GET | `/api/students` | Get all students |
| GET | `/api/students/{id}` | Get student by ID |
| PUT | `/api/students/{id}` | Update student |
| DELETE | `/api/students/{id}` | Delete student |

## How to Run the Project

1. Install Java and Maven.
2. Install PostgreSQL.
3. Create the `student_management` database.
4. Configure database credentials in `application.properties`.
5. Import the project into Eclipse as an existing Maven project.
6. Run `StudentManagementApiApplication.java` as a Spring Boot application.

Backend URL:

`http://localhost:8081`

API URL:

`http://localhost:8081/api/students`

## Frontend Integration

The backend is connected to the Angular Student Management System frontend running at:

`http://localhost:4200`

## Project Status

Completed:
- REST API development
- CRUD operations
- PostgreSQL integration
- Input validation
- Frontend integration
- Data persistence testing

## Author
Anupriya Dodla