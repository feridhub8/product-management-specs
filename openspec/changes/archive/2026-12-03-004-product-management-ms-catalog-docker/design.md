# Design

## Context

ms-catalog is a Spring Boot 4.2.0 / Java 21 skeleton with only `spring-boot-starter`, so it exits after start. Docker 29 and Compose v5 are installed; the network `product-management_network` does not exist yet. The local network blocks archive downloads from start.spring.io, but Maven Central, services.gradle.org, and Docker Hub are reachable. Motivation: see proposal.md - Why; behavior: see specs/catalog-api-docs.

## Goals / Non-Goals

**Goals:**
- One command per environment: `./gradlew bootRun` (local), `docker compose -f docker-compose.dev.yml up --build` (dev), `docker compose up --build` (prod).
- The image builds without a JDK on the host, identically on every OS.
- Production is the safe default: no profile means no API docs.

**Non-Goals:**
- Database or Kafka configuration (later changes; local and dev will both use the Dev database).
- Health checks, actuator, resource limits, or image publishing.

## Decisions

- **Environments and profiles.** `local` runs outside Docker with profile `local`; `dev` runs `docker-compose.dev.yml` with `SPRING_PROFILES_ACTIVE=dev`; `prod` runs `docker-compose.yml` with no profile. Alternative: an explicit `prod` profile - rejected, forgetting to set it would make the unsafe settings the fallback.
- **Port scheme `9<env>0<service>`.** env 0 local, 1 dev, 2 prod; service 0 gateway, 1 catalog, 2 inventory, 3 order, 4 auth. ms-catalog: local 9001 (`server.port` in `application-local.yml`), dev `9101:8080`, prod `9201:8080`; inside containers the app keeps the default 8080. Recorded in `config.yaml` for all services. Alternatives `808x`/`908x` (908x approaches Kafka's 9092), `5xxx` (macOS AirPlay takes 5000), `7xxx` (AirPlay takes 7000) - rejected. Tools added later that default to 9000, 9100, or 9200 (MinIO, node-exporter, Elasticsearch) get a different host port.
- **API docs toggled by configuration, not code.** `application.yml` sets `springdoc.api-docs.enabled: false` and `springdoc.swagger-ui.enabled: false`; `application-local.yml` and `application-dev.yml` set both to `true`. With docs disabled, both paths fall through to Spring MVC's 404.
- **Dependencies.** `spring-boot-starter-webmvc` (Boot 4 name of the web starter) and `org.springdoc:springdoc-openapi-starter-webmvc-ui:3.2.1` (latest release, the line built for Boot 4). Alternative: springdoc 2.x - rejected, it targets Boot 3.
- **`bootRun` uses `local`.** `build.gradle` sets `systemProperty 'spring.profiles.active', 'local'` on `bootRun` only; `bootJar` and tests are unaffected. IntelliJ runs need "Active profiles: local" in the run configuration (personal, not committed).
- **Multi-stage Dockerfile.** Build stage `eclipse-temurin:21.0.9_10-jdk-noble` runs `./gradlew bootJar` with BuildKit cache mounts for `~/.gradle`; runtime stage `eclipse-temurin:21.0.9_10-jre-noble` copies the jar and runs it as a non-root user. Tags are exact, matching the local JDK 21.0.9. Alternative: copy a host-built jar - rejected, it needs a host JDK and two commands.
- **Compose files.** Both set `name: product-management`, no `container_name`, and join the external network `product-management_network`. Prod service `ms-catalog`, dev service `ms-catalog-dev`.
- **Tests.** `@SpringBootTest(webEnvironment = RANDOM_PORT)` tests per profile (default, `local`, `dev`) call the endpoints over HTTP and assert the status codes from the spec. The skeleton's `contextLoads` test stays.

## Risks / Trade-offs

- [First image build downloads Gradle and all dependencies inside the container] -> BuildKit cache mounts make later builds fast; the network allows these downloads.
- [springdoc 3.2.1 may lag a Boot 4.2 change] -> The build and the profile tests catch an incompatibility at apply time; then pin a compatible springdoc version.
- [`docker compose up` fails when the external network is missing] -> The assistant creates it before running Docker; README documents `docker network create product-management_network`.
