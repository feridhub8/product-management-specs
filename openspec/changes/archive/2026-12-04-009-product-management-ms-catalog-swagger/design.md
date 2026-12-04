# Design

## Context

- ms-catalog uses springdoc 3.2.1 (`springdoc-openapi-starter-webmvc-ui`). API docs are off by default and on in the `local` and `dev` profiles (`catalog-api-docs`).
- The generated document has no security schemes, and `GET /products` shows one required query parameter `pageable` typed as an object. The endpoint already reads `page`, `size` and `sort` as plain query parameters, so only the documentation is wrong.
- The project forbids `@Operation` and `@ApiResponse` (`config.yaml`). The global rules in `sdd-global-rules-java/java.md` say nothing about authorization in Swagger or about `Pageable`.

For the motivation, see proposal.md. For the required behavior, see specs/catalog-api-docs.

## Goals / Non-Goals

**Goals:**
- An Authorize button in Swagger UI that sends a bearer token with every request, and keeps the token across reloads.
- Paging documented as `page`, `size` and `sort` query parameters.
- Global rules so every new service gets both from the start.

**Non-Goals:**
- Validating tokens, adding Spring Security, per-endpoint security rules.
- A combined Swagger UI in the gateway.

## Decisions

- **Security scheme with annotations on one config class.** `config.OpenApiConfig` is a `@Configuration` class annotated with:
  - `@SecurityScheme(name = "bearerAuth", type = SecuritySchemeType.HTTP, scheme = "bearer", bearerFormat = "JWT")`;
  - `@OpenAPIDefinition(security = @SecurityRequirement(name = "bearerAuth"))`, which applies the scheme to every operation at the document's top level.

  It has no methods. springdoc cannot define security schemes from YAML, so a class is needed. Alternative: an `OpenAPI` `@Bean` built in code. Rejected because it needs more code for the same result. The class carries no endpoint documentation, so the `@Operation`/`@ApiResponse` ban is kept.
- **Package `config`.** A new layer-based package `com.productmanagement.ms.catalog.config` for framework configuration.
- **Token kept across reloads.** `springdoc.swagger-ui.persist-authorization: true` goes into `application.yml`. Swagger UI is disabled there anyway, so it only has an effect where Swagger UI is on (`local`, `dev`), and the setting is written once instead of per profile.
- **Paging.** `ProductController.list` marks its `Pageable` with springdoc's `@ParameterObject`. springdoc then documents `page`, `size` and `sort` as separate optional query parameters. Defaults and the size cap stay as they are.
- **Project context.** The API-docs paragraph in `config.yaml` is made precise: no `@Operation` or `@ApiResponse`; a global security-scheme configuration and `@ParameterObject` are allowed.
- **Global rules.** Two bullets are added to the "API docs" section of `sdd-global-rules-java/java.md`:
  - Swagger UI always offers an Authorize button: each service declares an HTTP bearer (JWT) security scheme named `bearerAuth`, applies it to every endpoint, and sets `springdoc.swagger-ui.persist-authorization: true`.
  - `Pageable` parameters are documented as separate query parameters with `@ParameterObject`.

  The global rules repo is committed and pushed separately, after approval.
- **Tests.** `ApiDocsLocalProfileTests` gains one test per scenario. It parses `/v3/api-docs` and `/v3/api-docs/swagger-config` with Jackson and checks the security scheme, the top-level security requirement, `persistAuthorization` and the `GET /products` parameters.

## Risks / Trade-offs

- [The Authorize button suggests the API is protected when it is not] -> The proposal, the spec and `README.md` say that tokens are not checked until ms-auth and the gateway exist.
- [Every operation shows the lock icon, even ones that may stay public later] -> When ms-auth decides public endpoints, those operations can opt out; nothing is public yet.
- [`persistAuthorization` stores the token in the browser's local storage] -> Only in local and dev, where Swagger UI is enabled.
