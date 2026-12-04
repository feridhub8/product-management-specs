# catalog-categories Specification

## Purpose

Defines how clients manage catalog categories over HTTP: which fields a category has, that active category names are unique regardless of letter case, how categories are listed, and that a category with active products cannot be deleted.

## Requirements

### Requirement: Create a category

The catalog service SHALL create a category from a `POST /categories` request with a `name` (required, not blank, at most 100 characters) and an optional `description`. It SHALL generate the `id` and the `createdAt` timestamp; `updatedAt` stays empty until the category is first updated. The name SHALL be unique among active categories, compared without regard to letter case.

#### Scenario: Valid category created
- **WHEN** a client sends `POST /categories` with name `Phones` and description `Mobile phones`
- **THEN** the service responds with HTTP 201, a `Location` header `/categories/{id}` and a body with a generated `id`, the given name and description, `createdAt` set and `updatedAt` null

#### Scenario: Blank category name rejected
- **WHEN** a client sends `POST /categories` with a blank name
- **THEN** the service responds with HTTP 400 and a `ProblemDetail` body, and no category is created

#### Scenario: Duplicate category name rejected
- **WHEN** a category named `Phones` exists and a client sends `POST /categories` with name `phones`
- **THEN** the service responds with HTTP 409 and a `ProblemDetail` body, and no category is created

### Requirement: Read a category

The catalog service SHALL return an active category by its id from `GET /categories/{id}`.

#### Scenario: Existing category read
- **WHEN** a client requests `GET /categories/{id}` for an existing category
- **THEN** the service responds with HTTP 200 and the category

#### Scenario: Unknown category requested
- **WHEN** a client requests `GET /categories/{id}` with an id that no category has
- **THEN** the service responds with HTTP 404 and a `ProblemDetail` body

### Requirement: List categories

The catalog service SHALL list active categories from `GET /categories` one page at a time, sorted by name from A to Z. It SHALL accept `page` (zero-based, default 0) and `size` (default 20, at most 100). The response SHALL contain the page content and the page metadata: size, number, total elements and total pages.

#### Scenario: Categories listed by name
- **WHEN** categories `Tables`, `Chairs` and `Lamps` exist and a client requests `GET /categories`
- **THEN** the response lists `Chairs`, `Lamps`, `Tables` in that order and reports `totalElements` 3

#### Scenario: Category page size capped
- **WHEN** a client requests `GET /categories?size=500`
- **THEN** the response reports page size 100

### Requirement: Update a category

The catalog service SHALL replace the name and description of an active category from `PUT /categories/{id}`, with the same validation and name uniqueness as on create, and SHALL set `updatedAt` to the time of the update. Keeping the category's own name is not a conflict.

#### Scenario: Category updated
- **WHEN** a client sends `PUT /categories/{id}` for an existing category with name `Smartphones`
- **THEN** the service responds with HTTP 200 with the new values, the same `id` and `createdAt`, and an `updatedAt` later than `createdAt`

#### Scenario: Unknown category updated
- **WHEN** a client sends a valid `PUT /categories/{id}` with an id that no category has
- **THEN** the service responds with HTTP 404 and a `ProblemDetail` body

#### Scenario: Update to a taken name rejected
- **WHEN** categories `Phones` and `Tablets` exist and a client renames `Tablets` to `PHONES`
- **THEN** the service responds with HTTP 409 and the stored category is unchanged

### Requirement: Soft-delete a category

The catalog service SHALL soft-delete an active category that has no active products on `DELETE /categories/{id}`: the row stays in the database with `is_deleted` set to true, and from then on the API treats the category as not existing. A category with at least one active product SHALL NOT be deleted.

#### Scenario: Category deleted
- **WHEN** a client sends `DELETE /categories/{id}` for an existing category without products
- **THEN** the service responds with HTTP 204, and the category's row is still in the `category` table with `is_deleted` true

#### Scenario: Deleted category hidden
- **WHEN** a category was deleted
- **THEN** `GET /categories/{id}`, `PUT /categories/{id}` and `DELETE /categories/{id}` respond with HTTP 404, and `GET /categories` does not list it

#### Scenario: Category with products not deleted
- **WHEN** a category has an active product and a client sends `DELETE /categories/{id}`
- **THEN** the service responds with HTTP 409 and a `ProblemDetail` body, and the category stays active

#### Scenario: Name of a deleted category reused
- **WHEN** a category named `Phones` was deleted and a client sends `POST /categories` with name `Phones`
- **THEN** the service responds with HTTP 201
