# Exercise 2.11: Containerized Development Environment

## Project Chosen
**Enterprise Inventory Management System** (`enterprise-inventory-system`), a Java 21 / Spring Boot 3.5.0 / Maven backend using PostgreSQL, Flyway, Spring Data JPA, Spring Security, Spring Boot DevTools, and Springdoc OpenAPI.

Previously, running the project locally required manually installing JDK 21, Maven, and a local PostgreSQL server with an `enterprise_inventory` database.

---

## What Was Done

I added a complete containerized development setup (`Dockerfile.dev` + `docker-compose.yml`) to the project so any developer only needs **Git** and **Docker**:

### 1. Development `Dockerfile.dev`
Uses `maven:3.9-eclipse-temurin-21` and pre-downloads project dependencies into the image layer (`mvn dependency:go-offline -B`) before mounting the live source code:

```dockerfile
FROM maven:3.9-eclipse-temurin-21

WORKDIR /workspace

COPY pom.xml .

RUN mvn dependency:go-offline -B
```

### 2. Development `docker-compose.yml`
Runs PostgreSQL (`postgres:17-alpine`) and the Spring Boot app (`mvn spring-boot:run`) on a shared Docker Compose network:

```yaml
services:
  db:
    image: postgres:17-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: enterprise_inventory
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d enterprise_inventory"]
      interval: 5s
      timeout: 5s
      retries: 10

  app:
    build:
      context: .
      dockerfile: Dockerfile.dev
    command: mvn spring-boot:run
    ports:
      - "8080:8080"
    environment:
      DB_URL: jdbc:postgresql://db:5432/enterprise_inventory
      DB_USERNAME: postgres
      DB_PASSWORD: postgres
    volumes:
      - ./:/workspace
      - maven_repo:/root/.m2
    depends_on:
      db:
        condition: service_healthy

volumes:
  postgres_data:
  maven_repo:
```

---

## Key Containerization Details & Findings

1. **Live Source Bind Mount + Cached Dependency Volume:**
   - `./:/workspace` mounts the host repository into the container so code edits are immediately visible inside the container without rebuilding the image (`spring-boot-devtools` and LiveReload on port `35729` are active).
   - `maven_repo:/root/.m2` persists downloaded Maven artifacts across container restarts instead of re-downloading dependencies on every `docker compose up`.
2. **Service Discovery & Healthcheck Ordering:**
   - The `app` service overrides `DB_URL` to `jdbc:postgresql://db:5432/enterprise_inventory` using Compose DNS and waits for `db` to pass `pg_isready` via `depends_on: condition: service_healthy` before starting Spring Boot.
   - Port `5432:5432` remains exposed in development so local IDE tools or database clients can inspect the containerized database when needed.
3. **Real Compatibility Issue Caught Immediately:**
   - During the first `docker compose up --build`, Flyway `11.7.2` failed with `Unsupported Database: PostgreSQL 17.12` because `pom.xml` only declared `flyway-core`.
   - Adding `org.flywaydb:flyway-database-postgresql` to `pom.xml` fixed startup immediately: HikariCP connected to PostgreSQL `17.12`, Flyway created `public.flyway_schema_history`, Hibernate initialized JPA, Tomcat started on port `8080`, and `http://localhost:8080/login` served HTTP `200`.
