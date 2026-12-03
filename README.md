# Book Store Management

Web app for managing a book store's catalogue: register new books, browse available books, edit or delete them,
and keep a personal "my books" list.

**Stack:** Java 17 · Spring Boot 3.1 · Spring MVC + Thymeleaf · Spring Data JPA · MySQL

## Features

- Add, edit and delete books (`/book_register`, `/editBook/{id}`, `/deleteBook/{id}`)
- Browse the available catalogue (`/available_book`)
- Personal reading list: add a book to "my books" and remove it again (`/my_books`)
- Layered design: controllers, services, JPA repositories and entities

## Run locally

Requires Java 17+ and MySQL.

```bash
cd bookStore
export DB_PASSWORD=your-mysql-password
./mvnw spring-boot:run
```

The app connects to `jdbc:mysql://localhost:3306/book` as `root` by default; change it in
`src/main/resources/application.properties`. Then open <http://localhost:8080>.
