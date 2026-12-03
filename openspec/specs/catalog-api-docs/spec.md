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
