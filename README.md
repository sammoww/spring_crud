# Spring Boot CRUD API

A minimal REST API covering the standard Spring Boot layered architecture: controller → service → JPA repository → MySQL. It manages a `User` resource (id, name, address).

## Tech stack

Java 22 · Spring Boot 3.3 · Spring Web · Spring Data JPA · MySQL · Maven

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/entities` | List all users |
| GET | `/api/entities/{id}` | Get one user |
| POST | `/api/entities` | Create a user |
| PUT | `/api/entities/{id}` | Update a user |
| DELETE | `/api/entities/{id}` | Delete a user |

## Running locally

Requirements: Java 22+, MySQL 8, with a database called `crud`.

```bash
export DB_USERNAME=root
export DB_PASSWORD=your_password
./mvnw spring-boot:run
```
