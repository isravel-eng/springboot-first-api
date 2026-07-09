# Spring Boot First API

A RESTful API built using Spring Boot that demonstrates CRUD operations, layered architecture, and communication between microservices using `RestTemplate`.

## Features

- CRUD operations for **Orders**
- CRUD operations for **Items**
- Retrieve Product information from an external **Products API**
- RESTful API design
- Layered architecture following Spring Boot best practices
- Database integration using Spring Data JPA
- Dependency Injection using Spring Framework

## Project Architecture

```
Controller
     │
     ▼
Service
     │
     ▼
Repository
     │
     ▼
Database
```

### Modules

### Order Module
- Create Order
- Get All Orders
- Get Order by ID
- Update Order
- Delete Order

### Item Module
- Create Item
- Get All Items
- Get Item by ID
- Update Item
- Delete Item

### Product Integration
- Retrieves Product details from a separate Spring Boot Product API
- Uses `RestTemplate` for inter-service communication

## Technologies Used

- Java
- Spring Boot
- Spring Web
- Spring Data JPA
- Hibernate
- Maven
- REST API
- H2/MySQL (depending on configuration)
- IntelliJ IDEA
- Postman

## Project Structure

```
src
 ├── Controller
 ├── Services
 ├── Repository
 ├── Entity
 ├── DTO
 ├── Config
 └── resources
```

## API Endpoints

### Orders

| Method | Endpoint |
|---------|----------|
| GET | /api/v1/orders |
| GET | /api/v1/orders/{id} |
| POST | /api/v1/orders |
| PUT | /api/v1/orders/{id} |
| DELETE | /api/v1/orders/{id} |

### Items

| Method | Endpoint |
|---------|----------|
| GET | /api/v1/items |
| GET | /api/v1/items/{id} |
| POST | /api/v1/items |
| PUT | /api/v1/items/{id} |
| DELETE | /api/v1/items/{id} |

### Product API Integration

| Method | Endpoint |
|---------|----------|
| GET | /api/v1/product/{id} |

This endpoint internally calls the external Products API using `RestTemplate`.

## Learning Objectives

This project helped me understand:

- Spring Boot project structure
- REST API development
- CRUD operations
- Layered Architecture
- Spring Data JPA
- Dependency Injection
- DTO usage
- Configuration classes
- Inter-service communication using RestTemplate
