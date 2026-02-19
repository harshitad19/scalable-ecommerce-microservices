# E-Commerce Backend (Microservices Architecture)

## Overview

This project is a backend system for an E-Commerce platform built using Spring Boot and a microservices architecture.

The application is divided into multiple independent services, each responsible for a specific business functionality. This modular approach improves maintainability and allows services to evolve independently.

---

## Services

### API Gateway
Acts as the single entry point for client requests.  
Routes incoming requests to the appropriate service.

### Auth Service
Handles user authentication and JWT token generation.

### User Service
Manages user profiles and user-related operations.

### Product Service
Manages product catalogue and product-related APIs.

### Inventory Service
Maintains product stock information.

### Order Service
Handles order placement and order status management.

### Payment Service
Processes payment-related operations.

### Notification Service
Handles system notifications related to orders and payments.

---

## Key Features

- Microservices-based architecture
- RESTful API design
- Secure authentication using Spring Security and JWT
- Role-Based Access Control (RBAC)
- Separate database per service
- Docker-based containerisation
- Clean layered architecture (Controller → Service → Repository)

---

## Tech Stack

- Java
- Spring Boot
- Spring Security
- JWT Authentication
- PostgreSQL
- Maven
- Docker

---

## Security

- Stateless authentication using JWT
- Custom JWT filter for request validation
- Secure password encryption
- Role-based access control

---

## How to Run

1. Configure database settings for each service.
2. Start the required databases.
3. Run each Spring Boot service individually.
4. Use Postman or any API client to test the endpoints.

---

## Project Status

This project demonstrates a modular microservices backend suitable for scalable E-Commerce applications.
