# TripMate

TripMate is a web app for organizing personal trips. Create trips, keep track of destinations and activities, manage expenses and packing checklists, and view your trips from an authenticated dashboard.

## Features

- Register and sign in to a personal account
- Create and delete trips with dates, descriptions, and budgets
- View trip details
- Organize trip destinations, activities, expenses, and checklist items
- Keep trip data associated with its owner

## Technology

- Java 17
- Spring Boot 4.0.3
- Spring MVC and Thymeleaf
- Spring Security with BCrypt password hashing
- Spring Data JPA and Hibernate
- PostgreSQL
- Bean Validation
- Bootstrap 5
- Maven Wrapper

## Project structure

```text
TripMate/
├── src/main/java/com/example/tripmate/
│   ├── config/       # Spring Security configuration
│   ├── controller/   # Authentication, dashboard, and trip web routes
│   ├── dto/          # Registration request model
│   ├── model/        # User, trip, destination, activity, expense, checklist entities
│   ├── repository/   # Spring Data JPA repositories
│   └── service/      # Authentication and trip-planning business logic
├── src/main/resources/
│   ├── application.properties
│   └── templates/    # Thymeleaf login, registration, dashboard, and trip pages
├── src/test/java/    # Spring application context test
├── .mvn/             # Maven Wrapper configuration
├── mvnw / mvnw.cmd   # Maven Wrapper scripts
└── pom.xml
```

## Getting started

### Prerequisites

- Java 17 or later
- PostgreSQL

### Configure PostgreSQL

The application connects to a PostgreSQL database named `tripmate` on `localhost:5432` by default. Create the database before starting the application:

```sql
CREATE DATABASE tripmate;
```

The datasource is configured in `src/main/resources/application.properties`. Set the database URL, username, and password for your environment. For local or shared development, avoid committing credentials; supply them through environment-specific configuration or environment variables instead.

Hibernate is configured with `ddl-auto=update`, so it updates the database schema as the application starts.

### Run the application

```bash
git clone https://github.com/ghitaferosu/TripMate.git
cd TripMate

# macOS or Linux
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
```

The app listens on port `8081`. Open <http://localhost:8081>.

### Run tests

```bash
./mvnw test
```

The included Spring Boot test checks that the application context loads. A reachable PostgreSQL database with valid settings is needed for the application context to initialize.

## Using TripMate

1. Open `/register` to create an account.
2. Sign in at `/login`.
3. Use `/dashboard` to create and view your trips.
4. Open a trip to manage its details, destinations, expenses, activities, and checklist items.

Trip data is scoped to the signed-in user. The trip service checks ownership when retrieving or deleting a trip.

## Configuration

The main settings are in `src/main/resources/application.properties`:

| Setting | Default |
|---|---|
| Application port | `8081` |
| Database | PostgreSQL at `localhost:5432/tripmate` |
| Hibernate schema management | `update` |
| Thymeleaf template cache | Disabled |

## Testing and development notes

- The application uses server-rendered Thymeleaf pages; the inspected controllers expose web routes rather than a documented public REST API.
- Registration passwords are encoded with BCrypt.
- Thymeleaf caching is disabled in the current configuration, which is convenient during development.
