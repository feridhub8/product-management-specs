# Proposal

## Why

ms-catalog can reach its database, but it cannot store or serve anything yet. Products are the core of the catalog, and the other services (inventory, order) will refer to them. This change adds the first real feature: managing products over HTTP. It also brings the first table, JPA and the mapping layer that later features reuse.

## What Changes

- New REST API under `/products`:
  - `POST /products` creates a product and returns 201 with it;
  - `GET /products` lists active products page by page, newest first (`page`, `size`, with `size` at most 100);
  - `GET /products/{id}` returns one product;
  - `PUT /products/{id}` replaces its name, description and price;
  - `DELETE /products/{id}` soft-deletes it and returns 204.
- A product has these fields:
  - `id`: a UUID the server generates;
  - `name`: required, at most 200 characters;
  - `description`: optional;
  - `price`: required, greater than 0, two decimal places;
  - `createdAt` and `updatedAt`: set by the server.
- Soft delete. A deleted product stays in the database with `is_deleted = true`, so deleted rows are easy to spot in a database client. For the API it no longer exists: reading, updating and deleting it return 404, and it disappears from the list.
- Errors are returned as `ProblemDetail` (RFC 9457): 400 for invalid input and 404 for unknown or deleted products.
- The first Liquibase changeset creates the `product` table. Hibernate runs with `ddl-auto: validate`.
- Code follows the layer-based packages `controller`, `service`, `repository`, `entity`, `dto`, `mapper` and `exception`, with MapStruct mappers and Lombok.
- API docs rely on what springdoc derives from the code. No `@Operation` or `@ApiResponse` annotations are written. This is recorded for the project in `config.yaml`.

Not included:
- SKU, categories, currencies and stock. Stock belongs to ms-inventory.
- Restoring deleted products.
- Search and filtering.
- Kafka events.
- Authentication.

## Capabilities

### New Capabilities

- `catalog-products`: create, read, list, update and soft-delete products through the catalog HTTP API, with validation and error responses.

### Modified Capabilities

None. `catalog-api-docs` and `catalog-database` keep their requirements. The new endpoints appear in the existing API docs automatically.

## Impact

- **ms-catalog:**
  - `build.gradle` gains data-jpa, validation, MapStruct 1.6.3, Lombok and `lombok-mapstruct-binding`;
  - `application.yml` gains JPA settings;
  - a new changeset is added under `db/changelog/changes/`;
  - new main code goes into seven packages, plus new tests;
  - `README.md` changes.
- **Database:** a new `product` table in `catalog` and in `catalogDev`, created by Liquibase on the next start.
- **specs:**
  - `config.yaml` records the API-docs decision;
  - after the archive, a new main spec `catalog-products`.
