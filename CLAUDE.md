# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Snowman is a demonstration enterprise employee management system (EMS) that showcases traditional enterprise Java application patterns. It uses **Hexagonal Architecture** (Ports and Adapters) where the core domain contains business logic and infrastructure components (database, messaging, REST endpoints) are in outer layers.

## Technology Stack

- **Java**: JDK 7
- **Build Tool**: Maven
- **Framework**: Spring Framework (Spring Core, Context, ORM, JMS)
- **Database**: MySQL with support for H2, HSQLDB, Derby
- **ORM**: Hibernate/JPA with C3P0 connection pooling
- **Messaging**: JMS with Apache ActiveMQ
- **Caching**: EhCache
- **Scheduling**: Quartz Scheduler
- **Web Server**: Embedded Jetty (no external container required)
- **Database Migration**: Liquibase
- **Testing**: JUnit, Mockito, PowerMock

## Project Structure

```
com.mycompany.entapp.snowman/
├── domain/                    # Core business logic (inner hexagon)
│   ├── model/                # Entity models (Employee, Project, Client, User)
│   ├── service/              # Domain services and implementations
│   ├── repository/           # Repository interfaces and implementations
│   └── exception/            # Domain exceptions
├── infrastructure/           # Infrastructure adapters (outer hexagon)
│   ├── rest/                # REST endpoints, resources, and mappers
│   ├── db/                  # Database DAOs and health checks
│   ├── messaging/           # JMS messaging adapters and DTOs
│   ├── cache/               # Cache implementations
│   ├── scheduling/          # Quartz scheduling setup
│   └── management/          # Management/monitoring resources
└── application/             # Application-level concerns
    ├── cache/               # Application cache services
    ├── schedule/            # Scheduled tasks (reporting snapshots)
    └── healthcheck/         # Health check implementations
```

## Key Architecture Patterns

### Hexagonal Architecture
- **Domain Layer**: Contains repositories, services, models, and business logic
- **Infrastructure Layer**: Contains REST endpoints, database DAOs, messaging adapters
- **Application Layer**: Contains cross-cutting concerns like caching and scheduling

### Data Access Strategies
Three different data access approaches are demonstrated:
1. **Raw JDBC**: See `ApplicationInfoDaoImpl.java` for low-level JDBC
2. **Spring JdbcTemplate**: See `UserDaoImpl.java` for Spring's template abstraction
3. **Hibernate/JPA**: Primary approach used in repository implementations

### REST Endpoints
REST services follow this pattern:
- Endpoints in `infrastructure/rest/endpoint/`
- DTOs/Resources in `infrastructure/rest/resources/`
- Mappers in `infrastructure/rest/mappers/` to convert between domain models and REST resources

## Common Development Commands

### Build and Package
```bash
mvn clean package
```
This creates an uber jar at `target/Snowman.jar` using Maven Shade Plugin.

### Run Application
```bash
# Using default port (8090)
java -jar target/Snowman.jar

# Using custom port
java -jar -Dport=8080 target/Snowman.jar

# With JVM tuning
java -jar -Xms256m -Xmx2048m target/Snowman.jar

# Using provided script (runs snapshot jar)
./run.sh
```

### Database Migration with Liquibase
```bash
# Apply database patches
mvn liquibase:update

# Rollback last changeset
mvn liquibase:rollback -Dliquibase.rollbackCount=1
```

Liquibase configuration is in `src/main/resources/db/liquibase.properties` and changelogs are in `src/main/resources/db/changelog/`.

### Testing
```bash
# Run unit tests
mvn test

# Run integration tests
mvn integration-test
```

Test classes follow naming convention:
- Unit tests: `*UTest.java`
- Integration tests: `*ITest.java`

## Configuration

### Database Configuration
Edit `src/main/resources/application.properties`:
- JDBC connection details (URL, username, password)
- Hibernate settings (dialect, show_sql, hbm2ddl.auto)
- JMS broker URL for ActiveMQ

Default database: MySQL at `localhost:3306/snowman`

### Spring Configuration
Spring context files are in `src/main/resources/META-INF/`:
- `application-context.xml` - Main configuration
- `application-context-db.xml` - Database and Hibernate setup
- `application-context-rest.xml` - REST endpoint configuration
- `application-context-messaging.xml` - JMS/ActiveMQ setup
- `application-context-cache.xml` - EhCache configuration
- `application-context-scheduling.xml` - Quartz scheduler setup

### Web Application
Web application descriptor is at `src/main/resources/webapp/WEB-INF/web.xml`. The application uses embedded Jetty configured in `EnterpriseApplication.java`.

## Prerequisites

1. **Java JDK 7** must be installed
2. **Maven** must be installed
3. **MySQL Server** must be running on localhost:3306
   - Database `snowman` will be created automatically
   - Default credentials: username/password (change in application.properties)
4. **Apache ActiveMQ** should be running on localhost:61616 for messaging features

## Database Schema

The application manages:
- Employees and their roles
- Projects
- Clients
- Users
- Employee-Project relationships (many-to-many)

Schema is managed through Liquibase changesets in `src/main/resources/db/changelog/`.

## Deployment

The application is packaged as an executable uber jar containing all dependencies. No external application server is required due to embedded Jetty. This enables:
- Simple deployment: copy jar and run
- Horizontal scaling: run multiple instances on different ports
- Container-friendly: easy to dockerize