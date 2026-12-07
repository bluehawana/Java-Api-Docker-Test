# Notes API with JWT and Docker

A Spring Boot REST API for creating, reading, updating and deleting notes, with user registration and JWT-based login. Built as a course assignment (Java course, Campus Mölndal, 2024); the assignment brief is in [requirements.md](requirements.md).

## Features

- `POST /auth/signup` and `POST /auth/login` (returns a JWT)
- `/notes`: CRUD endpoints for notes, plus `GET /notes/with-username`
- `/users`: list users and look up a user by email
- Swagger UI via springdoc
- Controller tests with Spring Boot Test and Spring Security Test

## Tech stack

Java 21, Spring Boot 3.3 (Web, Data JPA, Security, Validation), jjwt, MySQL, Maven, Docker.

## Running locally

1. Start a MySQL server with a database named `notes`.
2. Fill in the empty values in `src/main/resources/application.properties`: `DATABASE_USER`, `DATABASE_PASSWORD`, `server.port` and `security.jwt.secret-key`.
3. Run:

```bash
./mvnw spring-boot:run
```

Example requests are in [generated-requests.http](generated-requests.http). Docker notes (in Swedish) are in [docker_instructions.md](docker_instructions.md).

## Status

Course exercise, not maintained. The Dockerfile in this repository is malformed and `docker-compose.yml` is empty, so the Docker setup does not work as committed.

## Licence

See [LICENSE](LICENSE).
