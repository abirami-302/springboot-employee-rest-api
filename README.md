# Employee Management- Spring Boot

A simple RESTful API built with **Spring Boot** that performs CRUD (Create, Read, Update, Delete) operations for managing employee records.

This project is designed to demonstrate the fundamentals of REST APIs, Spring Boot controllers, service layers, HTTP methods, and appropriate HTTP status codes.

---

## Features

- Create a new employee
- Retrieve all employees
- Retrieve an employee by ID
- Update employee details
- Delete an employee
- Proper HTTP status code handling
- Layered architecture (Controller → Service → Entity)

---

## Tech Stack

- Java 17
- Spring Boot 4.1.0
- Maven
- REST API
- Postman (API Testing)

---

## Project Structure

```
src
 ├── controller
 │      EmployeeController.java
 │
 ├── entity
 │      Employee.java
 │
 ├── service
 │      EmployeeService.java
 │
 └── EmployeeSpringApplication.java
```

---

## Employee Model

```java
Long id
String name
String email
String department
BigDecimal salary
LocalDate joinDate
```

---

## API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | /api/employees | Get all employees |
| GET | /api/employees/{id} | Get employee by ID |
| POST | /api/employees | Create employee |
| PUT | /api/employees/{id} | Update employee |
| DELETE | /api/employees/{id} | Delete employee |

---

## Sample JSON

```json
{
    "name": "Abirami",
    "email": "abirami@gmail.com",
    "department": "Software Development",
    "salary": 65000,
    "joinDate": "2026-07-14"
}
```

---

## HTTP Status Codes Used

| Status Code | Meaning |
|-------------|---------|
| 200 OK | Successful GET or UPDATE |
| 201 Created | Employee created successfully |
| 204 No Content | Employee deleted successfully |
| 404 Not Found | Employee not found |

---

## Testing

The API can be tested using **Postman**.

Supported operations include:

- Create Employee
- Get All Employees
- Get Employee by ID
- Update Employee
- Delete Employee

---

## Notes

This project currently uses an **in-memory data store (`ConcurrentHashMap`)**, meaning all employee records are cleared whenever the application restarts.

It is intended as a beginner-friendly project for learning Spring Boot REST APIs.
