# Tasks

## 1. Web server and API docs

- [x] 1.1 Add `spring-boot-starter-webmvc` and `org.springdoc:springdoc-openapi-starter-webmvc-ui:3.2.1` to `build.gradle` (replacing `spring-boot-starter`); verify `./gradlew compileJava` succeeds
- [x] 1.2 In `application.yml` turn off `springdoc.api-docs.enabled` and `springdoc.swagger-ui.enabled`; add `application-local.yml` (`server.port: 9001`, both on) and `application-dev.yml` (both on); add test `ApiDocsDefaultProfileTests` (no profile: `/v3/api-docs` and `/swagger-ui.html` return 404); verify it passes
- [x] 1.3 Add tests `ApiDocsLocalProfileTests` (`local`: `/v3/api-docs` returns 200 with a JSON OpenAPI document) and `ApiDocsDevProfileTests` (`dev`: `/v3/api-docs` returns 200 with JSON; `/swagger-ui.html` reaches the Swagger UI page); verify `./gradlew test` passes with all spec scenarios covered
- [x] 1.4 Make `bootRun` use the `local` profile in `build.gradle`; verify `./gradlew bootRun` logs `The following 1 profile is active: "local"` and `Tomcat started on port 9001`, then stop it

## 2. Docker

- [x] 2.1 Add a multi-stage `Dockerfile` (build `eclipse-temurin:21.0.9_10-jdk-noble` with `./gradlew bootJar` and a Gradle cache mount; runtime `eclipse-temurin:21.0.9_10-jre-noble`, non-root user, `java -jar`) and a `.dockerignore` (`build/`, `.gradle/`, `.git/`, `.idea/`, `graphify-out/`, `.claude/`); verify `docker build .` succeeds
- [x] 2.2 Add `docker-compose.yml` (`name: product-management`, service `ms-catalog`, build `.`, ports `9201:8080`, external network `product-management_network`, no `container_name`, no profile) and `docker-compose.dev.yml` (same, service `ms-catalog-dev`, ports `9101:8080`, `SPRING_PROFILES_ACTIVE=dev`); verify `docker compose config` and `docker compose -f docker-compose.dev.yml config` are valid
- [x] 2.3 Create `product-management_network` if missing, start dev and prod with compose, and verify both containers stay `Up` and the container logs show `Tomcat started on port 8080` with the expected profile (`dev` / none); then stop both with `docker compose down`

## 3. Documentation and project context

- [x] 3.1 Update `README.md` with the required network (`docker network create product-management_network`, needed on every machine that runs the containers) and how to run local (`./gradlew bootRun`, port 9001), dev (port 9101), and prod (port 9201); verify the commands in it are the ones used in 1.4 and 2.3
- [x] 3.2 Add the environments (local outside Docker with profile `local`; dev and prod in Docker; local and dev use the Dev database; prod has no profile) and the port scheme to the `context` in `product-management-specs/openspec/config.yaml`; verify `openspec validate 004-product-management-ms-catalog-docker` still passes

## 4. Pre-commit checks

- [x] 4.1 Verify `grep -rn "/Users/"` over the ms-catalog repo (excluding `.git`, `build`, `.gradle`, `graphify-out`, `.idea`) returns nothing and `git status` lists only intended files; run `graphify update .`; then stop for review. After approval propose the file list and a one-line Conventional Commits message (no trailer), commit, and push to `origin main` after push approval

## Workflow follow-up

- Archive the change with `/opsx:archive` (syncs `catalog-api-docs` into the main specs).
- After archive, propose the commit of this change's artifacts, the new main spec, and `config.yaml` in `product-management-specs` for approval, then push.
