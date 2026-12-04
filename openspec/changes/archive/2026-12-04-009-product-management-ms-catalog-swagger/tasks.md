# Tasks

## 1. ms-catalog

- [x] 1.1 Add tests to `ApiDocsLocalProfileTests`, one per `catalog-api-docs` scenario added by this change:
  - `bearerSchemeDeclared`, `bearerSchemeAppliedToEveryOperation`, `tokenKeptAcrossReloads`, `pagingParametersDocumented`.

  Run `./gradlew test` and confirm these four fail before the implementation.
- [x] 1.2 Add `config.OpenApiConfig` with `@SecurityScheme` (`bearerAuth`, HTTP, bearer, JWT) and `@OpenAPIDefinition(security = @SecurityRequirement(name = "bearerAuth"))`. Add `springdoc.swagger-ui.persist-authorization: true` to `application.yml`. Mark the `Pageable` in `ProductController.list` with `@ParameterObject`.
- [x] 1.3 Run `./gradlew test` and confirm the whole suite passes.
- [x] 1.4 Check the running service: start `./gradlew bootRun`, open `/swagger-ui.html` and confirm the Authorize button and the `page`, `size`, `sort` fields on `GET /products`. Stop the service and leave infrastructure running.
- [x] 1.5 Update `README.md`: Swagger UI has an Authorize button for a bearer token, and tokens are not checked until ms-auth exists.

## 2. Rules and project context

- [x] 2.1 In `product-management-specs/openspec/config.yaml`, make the API-docs paragraph precise: no `@Operation` or `@ApiResponse`; a global security-scheme configuration and `@ParameterObject` are allowed. Verify that `openspec validate 009-product-management-ms-catalog-swagger` passes.
- [x] 2.2 In `~/Desktop/sdd-global-rules-java/java.md`, add the two "API docs" bullets from design.md. Propose the commit right away (one-line Conventional Commits message, no trailer), and push after approval.

## 3. Pre-commit checks

- [x] 3.1 Run the pre-commit checks in ms-catalog:
  - `grep -rn "/Users/"` (excluding `.git`, `build`, `.gradle`, `graphify-out`, `.idea`) returns nothing;
  - `git status` lists only the intended files;
  - run `graphify update .`.

  Then stop for review. After approval, propose the file list and a one-line Conventional Commits message, with no trailer. Commit, and after push approval push to `origin main`.

## Workflow follow-up

- Archive the change with `/opsx:archive`. This syncs `catalog-api-docs` into the main specs.
- After the archive, propose the commit of this change's artifacts, the updated main spec and `config.yaml` in `product-management-specs` for approval, then push.
