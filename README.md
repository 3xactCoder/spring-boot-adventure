<div align="center">

# 📚 Spring Boot Adventure

**A REST API for an online bookstore: catalog, categories, shopping cart and orders, secured with JWT.**

![Java 17](https://img.shields.io/badge/Java-17-orange)
![Spring Boot 3.2.5](https://img.shields.io/badge/Spring%20Boot-3.2.5-6DB33F?logo=springboot&logoColor=white)
![MySQL 8](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
[![Build](https://github.com/3xactCoder/spring-boot-adventure/actions/workflows/main.yml/badge.svg)](https://github.com/3xactCoder/spring-boot-adventure/actions/workflows/main.yml)

[Features](#-features) · [Data model](#-data-model) · [Getting started](#-getting-started) · [Postman](#-postman-collection) · [Challenges](#-challenges)

</div>

## 👋 About

This is a learning project and my first Spring Boot application. I built it step by step during my course at Mate Academy. Each topic got its own branch and pull request: first a single `Book` entity, then the web layer, validation, security, the cart, orders, Docker and tests.

A bookstore is a good subject for this. The idea is familiar, but it still needs the things real backends need: users with different permissions, related data, search and safe database changes.

## 🛠 Tech stack

- **Core:** Java 17, Spring Boot 3.2.5, Spring Web, Maven
- **Security:** Spring Security, JWT (jjwt), BCrypt
- **Data:** Spring Data JPA, Hibernate, MySQL 8, Liquibase
- **Mapping and validation:** MapStruct, Lombok, Jakarta Validation
- **API docs:** Swagger UI (springdoc-openapi)
- **Tests:** JUnit 5, Mockito, MockMvc, H2
- **Delivery:** Docker, Docker Compose, GitHub Actions, Checkstyle

## ✨ Features

All paths start with `/api`. Every endpoint except registration and login needs a token.

**🔑 Authentication** `/auth`
- Register with a repeated password check. A new user gets the `USER` role and an empty cart.
- Log in and receive a JWT that is valid for 5 minutes.

**📖 Books** `/books`
- Users browse books page by page, sort them, open one by id, and search by one or more titles and authors.
- Admins create, update and delete books.

**🏷 Categories** `/categories`
- Users view categories and the books in each one.
- Admins create, update and delete categories.

**🛒 Shopping cart** `/cart`
- View the cart, add a book, change its quantity, remove it. *Adding a book does not work yet, see [Known issues](#-known-issues).*

**📦 Orders** `/orders`
- Turn the cart into an order, view order history and items. Admins change the order status. *In progress, see [Known issues](#-known-issues).*

Deleting a book or category is a **soft delete**: the row is marked as deleted and stays in the database.

<div align="center">
  <img src="docs/images/swagger-ui.png" alt="Swagger UI with all bookstore endpoints" width="720">
</div>

## 🗂 Data model

```mermaid
erDiagram
    USERS }o--o{ ROLES : "has"
    USERS ||--o| SHOPPING_CARTS : "owns"
    USERS ||--o{ ORDERS : "places"
    SHOPPING_CARTS ||--o{ CART_ITEMS : "contains"
    ORDERS ||--o{ ORDER_ITEMS : "contains"
    BOOKS ||--o{ CART_ITEMS : "added as"
    BOOKS ||--o{ ORDER_ITEMS : "sold as"
    BOOKS }o--o{ CATEGORIES : "belongs to"

    USERS {
        bigint id PK
        varchar email UK
        varchar password
        varchar first_name
        varchar last_name
        varchar shipping_address
    }
    ROLES {
        bigint id PK
        enum name UK
    }
    BOOKS {
        bigint id PK
        varchar title
        varchar author
        varchar isbn UK
        decimal price
    }
    CATEGORIES {
        bigint id PK
        varchar name
        varchar description
    }
    SHOPPING_CARTS {
        bigint id PK
        bigint user_id FK
    }
    CART_ITEMS {
        bigint id PK
        bigint shopping_cart_id FK
        bigint book_id FK
        int quantity
    }
    ORDERS {
        bigint id PK
        bigint user_id FK
        enum status
        decimal total
        datetime order_date
        varchar shipping_address
    }
    ORDER_ITEMS {
        bigint id PK
        bigint order_id FK
        bigint book_id FK
        int quantity
        decimal price
    }
```

An order item keeps its own `price`, so changing a book's price later does not change old orders. The schema is created by Liquibase migrations when the application starts.

## 🚀 Getting started

You need **JDK 17 or newer** and **Docker** with Docker Compose.

**1. Clone the repository**

```bash
git clone https://github.com/3xactCoder/spring-boot-adventure.git
cd spring-boot-adventure
```

**2. Create the `.env` file**

```bash
cp .env.template .env
```

Open `.env` and fill in the empty values. The user must be `root`, because Docker Compose only sets the root password:

```properties
MYSQLDB_USER=root
MYSQLDB_ROOT_PASSWORD=choose_a_password
MYSQLDB_DATABASE=online_book_store
```

The ports are already set. If port 3307 or 8088 is busy on your machine, change `MYSQLDB_LOCAL_PORT` or `SPRING_LOCAL_PORT`.

**3. Build the application**

The Docker image copies a ready JAR, so build it first. This also runs the tests, which use an in-memory database.

```bash
# Linux and macOS
bash mvnw clean package

# Windows
.\mvnw.cmd clean package
```

**4. Start everything**

```bash
docker compose up --build
```

On the first start the application may restart a few times while MySQL is getting ready.

**5. Open Swagger UI**

http://localhost:8088/api/swagger-ui/index.html

### Getting admin rights

Register a user first, for example with the Postman collection. Then open the database console and enter your root password:

```bash
docker exec -it mysqldb mysql -uroot -p online_book_store
```

Give that user the `ADMIN` role:

```sql
INSERT INTO users_roles (user_id, role_id)
SELECT u.id, r.id FROM users u JOIN roles r ON r.name = 'ROLE_ADMIN'
WHERE u.email = 'reader@example.com';
```

## 📮 Postman collection

The collection covers every endpoint: [`postman/spring-boot-adventure.postman_collection.json`](postman/spring-boot-adventure.postman_collection.json)

1. In Postman, click **Import** and choose the file.
2. Run **Register**, then **Login**. The token is saved and added to all other requests automatically.
3. Give the user admin rights as shown above. There is no need to log in again.
4. Go through the folders from top to bottom. Ids of new books and categories are saved too.

The token lives for 5 minutes. If requests start to fail, run **Login** again.

Here is what the API answers when a book is not valid:

```json
{
  "timestamp": "2026-12-23T22:46:52.3723226",
  "errors": [
    "price Price must be greater than or equal to 0",
    "isbn Must be a valid ISBN-13"
  ]
}
```

## 🧗 Challenges

**JWT authentication** was the hardest part. The server keeps no session, so every request has to prove who the user is. It became clearer once the work was split into three small pieces:

- `AuthenticationService` checks the email and password at login.
- `JwtUtil` creates the token and later checks its signature and expiry date.
- `JwtAuthenticationFilter` runs before each request, reads the `Authorization` header and tells Spring Security who the user is.

```mermaid
sequenceDiagram
    actor Client
    participant Filter as JwtAuthenticationFilter
    participant Auth as AuthenticationService
    participant API as Controller

    Client->>Auth: POST /auth/login (email, password)
    Auth-->>Client: JWT
    Client->>Filter: GET /books + Bearer token
    Filter->>Filter: Check token, load user and roles
    Filter->>API: Authenticated request
    API-->>Client: 200 OK
```

It took several rounds of fixes. For example, the first version did not validate the login request, and I added that later.

**A part worth looking at** is the book search. Each filter is a separate class built on Spring Data `Specification`, and a builder combines only the filters the user sent. A new filter, such as price, needs a new class and a few lines in the builder.

## 🔎 Known issues

- **Cart:** adding a book returns `500`, because the new cart item is not linked to its cart before saving.
- **Orders:** placing an order returns `400`, because the shipping address is not read from the request. Order history and status updates also need fixing.
- **Books:** categories are not saved when a book is created. Updating the book attaches them.
- **Admin account:** the password of the admin created by the migration does not work, so use the SQL above.
- **Swagger UI:** it has no field for the token yet, so use Postman for protected endpoints.

**What I would do differently:** test the cart and orders as early as books and categories, because tests would have caught these problems. I would also keep all secrets in environment variables from the first commit.

## 👤 Author

[3xactCoder](https://github.com/3xactCoder)
