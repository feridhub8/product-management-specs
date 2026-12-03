# Proposal

## Why

ms-catalog builds, but it can only run from a developer's JDK and it exits right after start because it has no HTTP server. The service needs to run as a long-lived container in dev and prod, the same way on every OS, before catalog features are added. This is the "dockerize" step of the service's build-up, and it also settles how the project's three environments (local, dev, prod) and their ports work.

## What Changes

- Add an HTTP server (Spring Web MVC) so the service stays up, and OpenAPI docs (springdoc), which every HTTP service must expose outside production.
- API docs (`/v3/api-docs`, `/swagger-ui.html`) are off by default and on only in the `local` and `dev` profiles; production runs with no profile.
- Add `application-local.yml` (port 9001) and `application-dev.yml`; `./gradlew bootRun` starts the service with the `local` profile.
- Add a multi-stage `Dockerfile` (JDK 21 build stage, JRE 21 runtime stage, non-root user, pinned image tags) and a `.dockerignore`.
- Add `docker-compose.yml` (prod, service `ms-catalog`, host port 9201) and `docker-compose.dev.yml` (dev, service `ms-catalog-dev`, host port 9101, `dev` profile), both on the external `product-management_network`.
- Update `README.md`: the required Docker network and how to run local, dev, and prod.
- Record the environments and the project-wide port scheme in `product-management-specs/openspec/config.yaml`.

Not included: database, Kafka, actuator/health checks, or any catalog endpoint.

## Capabilities

### New Capabilities

- `catalog-api-docs`: availability of the catalog service's OpenAPI document and Swagger UI per environment.

### Modified Capabilities

None.

## Impact

- `product-management-ms-catalog`: new dependencies (Spring Web MVC, springdoc-openapi), profile configuration, Docker and Compose files, README.
- `product-management-specs`: `openspec/config.yaml` context gains environments and the port scheme; this change's artifacts, committed after archive.
- Local machine: Docker network `product-management_network` is created if missing.
