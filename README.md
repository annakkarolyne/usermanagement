# 🔐 User Management API

> Authentication and user management REST API with **Spring Boot, Spring Security and JWT**, featuring role-based access control.

![Java](https://img.shields.io/badge/Java-25-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.0-6DB33F?logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-JWT-6DB33F?logo=springsecurity&logoColor=white)
![H2](https://img.shields.io/badge/Database-H2-1021FF)

---

## 📌 About

This API handles **user registration, login and authorization**. On login, it issues a **JWT valid for 24 hours**. Protected endpoints validate the token through a custom Spring Security filter, and admin-only operations are restricted with `@PreAuthorize`.

## ✨ Features

- User registration with input validation
- Password hashing with BCrypt
- Stateless authentication with JWT
- Role-based authorization (`USER` / `ADMIN`)
- In-memory H2 database for quick local testing

## 🛠️ Tech Stack

Java · Spring Boot · Spring Security · JWT (jjwt) · Spring Data JPA · Bean Validation · H2 · Lombok · Maven

## 🏗️ Architecture

```
com.seuprojeto.usermanagement
├── controller   # AuthController, UserController
├── dto          # Request/Response DTOs
├── entity       # User entity
├── repository   # Spring Data JPA
├── security     # JWT filter and security configuration
└── service      # Business rules
```

## 🔌 Endpoints

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/auth/register` | Public | Register a new user |
| `POST` | `/api/auth/login` | Public | Log in and receive a JWT |
| `GET` | `/api/users/me` | Authenticated | Get the logged-in user |
| `GET` | `/api/users/{id}` | Authenticated | Get a user by ID |
| `GET` | `/api/users` | ADMIN | List all users |
| `DELETE` | `/api/users/{id}` | ADMIN | Delete a user |

Protected endpoints require:

```
Authorization: Bearer <your_jwt_token>
```

## ▶️ Running Locally

```bash
git clone https://github.com/annakkarolyne/usermanagement.git
cd usermanagement/usermanagement
./mvnw spring-boot:run
```

- API: http://localhost:8080
- H2 Console: http://localhost:8080/h2-console (JDBC URL `jdbc:h2:mem:testdb`, user `sa`, no password)

## 👩‍💻 Author

**Ana Caroline Bugatto**
[LinkedIn](https://www.linkedin.com/in/ana-caroline-bugatto-580336299/) · [GitHub](https://github.com/annakkarolyne)
