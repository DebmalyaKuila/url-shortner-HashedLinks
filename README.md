# URL Shortener - HashedLinks
A full-stack URL Shortener web application built using **React+Vite**, **Spring Boot (Java 21)**, and **PostgreSQL**.  
This application allows users to:
- Enter a long/original URL and get a shortened version.
- Provide a short URL and retrieve the original long URL.
- Keep track of how many times each shortened URL is accessed.

## Tech Stack

| Layer         | Technology              |
|--------------|--------------------------|
| Backend      | Spring Boot       |
| Database     | PostgreSQL                |
| Build Tools  | Maven (for backend)|
| Logging      | SLF4J  |


## Backend Setup (Spring Boot)

1. Navigate to the `backend/` directory:
```bash
cd backend
```

2. Configure PostgreSQL in `application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/your_database_name
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
```

3. Run the application:

```bash
mvn spring-boot:run
```

## Frontend Setup (React+Vite)



## Features

* Shorten any long URL.
* Retrieve original URL using short code.
* Track and display hit count per short URL.
* Centralized API response format with timestamp, status, and messages.
* Exception-safe and debug/error logs.

## Sample API Endpoints

| Method | Endpoint                 | Description               |
| ------ | -------------------------| ------------------------- |
| POST   | `/api/shorten`           | Create short URL          |
| POST   | `/api/expand`            | Retrieve original URL     |
| GET    | `/api/getAllURLMappings` | Retrive all original URL  |

## TODO LIST

* Create & add user authentication.
* Scale application for more stress
* Add messaging queue to update hit count.
* Dockerize the application.

