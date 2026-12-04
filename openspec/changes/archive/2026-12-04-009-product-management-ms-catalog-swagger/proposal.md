# Proposal

## Why

Swagger UI in ms-catalog has two gaps. It has no Authorize button, so once ms-auth issues JWTs there is no way to send a token from Swagger. It also shows the `GET /products` paging input as one required `pageable` JSON object instead of the `page`, `size` and `sort` query parameters the endpoint really reads. Every future service will hit the same two gaps, so the fix also goes into the global rules.

## What Changes

- The OpenAPI document declares an HTTP bearer (JWT) security scheme named `bearerAuth` and applies it to every operation. Swagger UI then shows an Authorize button and sends `Authorization: Bearer <token>` with each request.
- Swagger UI keeps the entered token across page reloads (`persistAuthorization`).
- `GET /products` is documented with separate, optional query parameters `page`, `size` and `sort`.
- The service itself does not check tokens yet. This change is about the docs only; authentication comes with ms-auth and the gateway.
- Global rules (`sdd-global-rules-java/java.md`, API docs section) gain two rules for every service:
  - Swagger UI always offers an Authorize button (bearer JWT scheme, applied to every endpoint, token kept across reloads);
  - `Pageable` parameters are documented as separate query parameters.
- `config.yaml` makes the project's API-docs decision precise: `@Operation` and `@ApiResponse` stay forbidden, while a global security-scheme configuration and `@ParameterObject` are allowed.

Not included:
- Token validation, Spring Security, ms-auth.
- Aggregating all services' Swagger UIs in the gateway.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `catalog-api-docs`: the API docs offer bearer authorization and describe paging as query parameters.

## Impact

- **ms-catalog:**
  - a new `config.OpenApiConfig` class;
  - `ProductController` marks its `Pageable` with `@ParameterObject`;
  - `application.yml` gains `springdoc.swagger-ui.persist-authorization: true`;
  - API-docs tests and `README.md` change.
- **API behavior:** none. Requests and responses stay the same.
- **Global rules repo:** `java.md` changes and is committed separately.
- **specs:** `config.yaml` changes; after the archive, `catalog-api-docs` gains two requirements.
