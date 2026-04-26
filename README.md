# api-gateway

Single entry point for the **ENSIT — Microservices Architecture** course.

Routes external traffic to the right microservice using service discovery
(Eureka). Configuration is pulled from the centralized config server.

## Source monolith

The reference monolith you are splitting from:

- Repository: <https://github.com/alabenkhlifa/SOA>
- Branch: [`split_by_domain`](https://github.com/alabenkhlifa/SOA/tree/split_by_domain)

## Tech stack

- Java 17
- Spring Boot 3.4
- Spring Cloud Gateway 2024.0
- Spring Cloud Config & Netflix Eureka client
- Gradle (Kotlin DSL)

## Prerequisites

- JDK 17

## Run

```bash
./gradlew bootRun
```

Default port: `8080`

## Build & test

```bash
./gradlew build
```

---

> Work the problem yourself. The point of the course is the design — not the code.
