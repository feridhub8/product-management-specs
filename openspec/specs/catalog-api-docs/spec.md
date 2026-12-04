# catalog-api-docs Specification

## Purpose

Defines where the catalog service publishes its OpenAPI document and Swagger UI, so developers can explore the API in local and dev while production never exposes it.

## Requirements

### Requirement: API docs are hidden by default

The catalog service SHALL NOT serve its OpenAPI document or Swagger UI when it runs without an environment profile, which is how it runs in production.

#### Scenario: OpenAPI document requested without a profile
- **WHEN** a client requests `/v3/api-docs` from the service running with no active profile
- **THEN** the service responds with HTTP 404

#### Scenario: Swagger UI requested without a profile
- **WHEN** a client requests `/swagger-ui.html` from the service running with no active profile
- **THEN** the service responds with HTTP 404

### Requirement: API docs are available in local and dev

The catalog service SHALL serve its OpenAPI document at `/v3/api-docs` and Swagger UI at `/swagger-ui.html` when it runs with the `local` or the `dev` profile.

#### Scenario: OpenAPI document requested in local
- **WHEN** a client requests `/v3/api-docs` from the service running with the `local` profile
- **THEN** the service responds with HTTP 200 and a JSON OpenAPI document

#### Scenario: OpenAPI document requested in dev
- **WHEN** a client requests `/v3/api-docs` from the service running with the `dev` profile
- **THEN** the service responds with HTTP 200 and a JSON OpenAPI document

#### Scenario: Swagger UI requested in dev
- **WHEN** a client requests `/swagger-ui.html` from the service running with the `dev` profile
- **THEN** the service responds with the Swagger UI page, directly or through a redirect

### Requirement: API docs offer bearer authorization

The catalog service's OpenAPI document SHALL declare an HTTP bearer security scheme named `bearerAuth` with bearer format `JWT` and SHALL apply it to every operation, so that Swagger UI offers an Authorize button. Swagger UI SHALL keep an entered token across page reloads. This requirement covers the API docs only; it does not make the service validate tokens.

#### Scenario: Bearer scheme declared
- **WHEN** a client requests `/v3/api-docs` from the service running with the `local` profile
- **THEN** the document's security schemes contain `bearerAuth` of type `http`, scheme `bearer` and bearer format `JWT`

#### Scenario: Bearer scheme applied to every operation
- **WHEN** a client requests `/v3/api-docs` from the service running with the `local` profile
- **THEN** the document's top-level security requirement lists `bearerAuth`

#### Scenario: Token kept across reloads
- **WHEN** a client requests `/v3/api-docs/swagger-config` from the service running with the `local` profile
- **THEN** the configuration has `persistAuthorization` set to true

### Requirement: API docs describe paging as query parameters

The catalog service's OpenAPI document SHALL describe the paging input of `GET /products` as separate, optional query parameters `page`, `size` and `sort`, not as a single object parameter.

#### Scenario: Paging parameters documented
- **WHEN** a client requests `/v3/api-docs` from the service running with the `local` profile
- **THEN** the `GET /products` operation lists the optional query parameters `page`, `size` and `sort`, and no parameter named `pageable`
