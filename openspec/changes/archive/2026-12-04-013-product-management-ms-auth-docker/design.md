# Design

## Context

- ms-auth has the skeleton from the previous change: Boot 4.2.0, Java 21 toolchain, only `spring-boot-starter`, and a `contextLoads` test. It starts and exits.
- ms-catalog solved the same step in its dockerize change; its Dockerfile, compose files, profile files and API-docs tests are the reference. The Swagger authorization setup came later in ms-catalog and is now a global rule.
- `config.yaml` already records the environments (local, dev, prod) and the port scheme; ms-auth is service 4: local 9004, dev 9104, prod 9204.

For the motivation, see proposal.md. For the required behavior, see specs/auth-api-docs.

## Goals / Non-Goals

**Goals:**
- ms-auth runs locally with `./gradlew bootRun` and in dev and prod containers, the same way as ms-catalog.
- API docs only outside production, with the Authorize button from the start.

**Non-Goals:**
- Database, Spring Security, users, tokens. They come in later changes.
- An IntelliJ run configuration in the repo; the profile is set in each developer's own run configuration.

## Decisions

- **Same setup as ms-catalog's dockerize change.** Profiles and environments, `bootRun` with `local`, API docs toggled by configuration (`application.yml` off, `application-local.yml` and `application-dev.yml` on), `spring-boot-starter-webmvc` and springdoc `3.2.1`, the multi-stage Dockerfile with `eclipse-temurin:21.0.9_10-jdk-noble` and `-jre-noble` (local JDK is 21.0.9), the `.dockerignore`, and compose files with `name: product-management`, no `container_name` and the external `product-management_network`. Only names and ports change: services `ms-auth` (`9204:8080`) and `ms-auth-dev` (`9104:8080`), jar `ms-auth-*.jar`, local port 9004.
- **Authorization in the docs from the start.** `config.OpenApiConfig` is the same class as in ms-catalog: `@SecurityScheme(name = "bearerAuth", type = HTTP, scheme = "bearer", bearerFormat = "JWT")` and `@OpenAPIDefinition(security = @SecurityRequirement(name = "bearerAuth"))`. `application.yml` sets `springdoc.swagger-ui.persist-authorization: true`. This follows the global API-docs rule.
- **No `env_file` and no `DB_HOST` in the compose files yet.** There is no database; the database change adds them.
- **No IntelliJ run configuration.** `.run/` would help only IntelliJ, and a default `local` profile would also apply in production, which runs without a profile. `README.md` says to set "Active profiles: local" in IntelliJ.
- **Tests.** `ApiDocsDefaultProfileTests`, `ApiDocsLocalProfileTests` and `ApiDocsDevProfileTests` call the endpoints over HTTP on a random port, one test per spec scenario. They do not need a database.

## Risks / Trade-offs

- [Host ports 9104 or 9204 may be taken] -> Checked before starting the containers.
- [The Authorize button suggests the API is protected] -> ms-auth has no endpoints of its own yet; README says tokens are not issued or checked yet.
- [First image build downloads Gradle and all dependencies inside the container] -> BuildKit cache mounts make later builds fast.
