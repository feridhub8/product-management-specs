# Proposal

## Why

The ms-auth skeleton starts and exits; it has no web server, no environments and no container. Before users, login and tokens can be added, ms-auth must run like ms-catalog: locally, in dev and in prod containers, with API docs outside production. Doing it now, with the Swagger authorization rule from the start, keeps both services alike.

## What Changes

- Add an HTTP server (Spring Web MVC) and OpenAPI docs (springdoc 3.2.1).
- API docs (`/v3/api-docs`, `/swagger-ui.html`) are off by default and on only in the `local` and `dev` profiles; production runs with no profile.
- Swagger UI offers an Authorize button from the start: a `bearerAuth` (HTTP bearer, JWT) scheme applied to every endpoint, and the token is kept across page reloads. ms-auth does not issue or check tokens yet.
- Add `application-local.yml` (port 9004) and `application-dev.yml`; `./gradlew bootRun` starts the service with the `local` profile.
- Add a multi-stage `Dockerfile` (JDK 21 build stage, JRE 21 runtime stage, non-root user, pinned image tags) and a `.dockerignore`.
- Add `docker-compose.yml` (prod, service `ms-auth`, host port 9204) and `docker-compose.dev.yml` (dev, service `ms-auth-dev`, host port 9104, `dev` profile), both on the external `product-management_network`.
- Update `README.md`: the required Docker network, how to run local, dev and prod, and that IntelliJ runs need the `local` profile.

Not included: database, Spring Security, users, login or JWT handling, actuator/health checks, an IntelliJ run configuration in the repo.

## Capabilities

### New Capabilities

- `auth-api-docs`: where ms-auth publishes its OpenAPI document and Swagger UI per environment, and that the docs offer bearer authorization.

### Modified Capabilities

None.

## Impact

- `product-management-ms-auth`: `build.gradle`, `application*.yml`, a new `config.OpenApiConfig`, `Dockerfile`, `.dockerignore`, two compose files, API-docs tests and `README.md`.
- Docker: two new services in the `product-management` compose project, on host ports 9104 and 9204.
- `product-management-specs`: after the archive, a new main spec `auth-api-docs`. `config.yaml` already holds the environments and the port scheme, so it does not change.
