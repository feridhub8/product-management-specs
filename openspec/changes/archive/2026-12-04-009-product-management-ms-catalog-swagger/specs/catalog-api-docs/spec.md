# Spec Delta

## ADDED Requirements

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
