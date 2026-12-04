# Tasks

## 1. Web server and API docs

- [x] 1.1 In `build.gradle` replace `spring-boot-starter` with `spring-boot-starter-webmvc`, add `org.springdoc:springdoc-openapi-starter-webmvc-ui:3.2.1`, and make `bootRun` use the `local` profile; verify `./gradlew compileJava` succeeds
- [x] 1.2 Add tests `ApiDocsDefaultProfileTests` (no profile: `/v3/api-docs` and `/swagger-ui.html` return 404), `ApiDocsLocalProfileTests` (`local`: JSON OpenAPI document; `bearerSchemeDeclared`, `bearerSchemeAppliedToEveryOperation`, `tokenKeptAcrossReloads`) and `ApiDocsDevProfileTests` (`dev`: JSON OpenAPI document; Swagger UI page); run `./gradlew test` and confirm the new tests fail before the configuration exists
- [x] 1.3 In `application.yml` turn off `springdoc.api-docs.enabled` and `springdoc.swagger-ui.enabled` and set `springdoc.swagger-ui.persist-authorization: true`; add `application-local.yml` (`server.port: 9004`, docs on) and `application-dev.yml` (docs on); add `config.OpenApiConfig`; verify `./gradlew test` passes with every `auth-api-docs` scenario covered
- [x] 1.4 Verify `./gradlew bootRun` logs `The following 1 profile is active: "local"` and `Tomcat started on port 9004`, and that `/v3/api-docs` shows `bearerAuth`; then stop it

## 2. Docker

- [x] 2.1 Add the multi-stage `Dockerfile` (as ms-catalog's, jar `ms-auth-*.jar`) and the `.dockerignore`; verify `docker build .` succeeds
- [x] 2.2 Add `docker-compose.yml` (`name: product-management`, service `ms-auth`, build `.`, ports `9204:8080`, external network `product-management_network`, no `container_name`, no profile) and `docker-compose.dev.yml` (service `ms-auth-dev`, ports `9104:8080`, `SPRING_PROFILES_ACTIVE: dev`); verify both with `docker compose config`
- [x] 2.3 Check that host ports 9104 and 9204 are free, start dev and prod with compose, and verify both containers stay `Up`, the logs show `Tomcat started on port 8080` with the expected profile (`dev` / none), and `http://localhost:9104/v3/api-docs` returns 200 while `http://localhost:9204/v3/api-docs` returns 404; then stop both ms-auth compose projects and leave infrastructure running

## 3. Documentation

- [x] 3.1 Update `README.md`: environments table (local 9004, dev 9104, prod 9204), the required network (`docker network create product-management_network`), how to run local, dev and prod, that IntelliJ runs need "Active profiles: local", and that Swagger UI has an Authorize button although tokens are not issued or checked yet; verify the commands are the ones used in 1.4 and 2.3

## 4. Pre-commit checks

- [x] 4.1 Verify `grep -rn "/Users/"` over the ms-auth repo (excluding `.git`, `build`, `.gradle`, `graphify-out`, `.idea`) returns nothing and `git status` lists only intended files; run `graphify update .`; then stop for review. After approval propose the file list and a one-line Conventional Commits message (no trailer), commit, and push to `origin main` after push approval

## Workflow follow-up

- Archive the change with `/opsx:archive` (syncs `auth-api-docs` into the main specs).
- After archive, propose the commit of this change's artifacts and the new main spec in `product-management-specs` for approval, then push.
