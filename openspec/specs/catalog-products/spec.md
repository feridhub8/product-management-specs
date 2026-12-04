# catalog-products Specification

## Purpose

Defines how clients manage catalog products over HTTP: which fields a product has, how input is validated, how products are listed, and that deleting a product hides it from the API while keeping it in the database.

## Requirements

### Requirement: Create a product

The catalog service SHALL create a product from a `POST /products` request with a `name` (required, not blank, at most 200 characters), an optional `description`, a `price` (required, greater than 0, at most two decimal places) and a `categoryId` (required, the id of an active category). It SHALL generate the `id` and the `createdAt` timestamp; `updatedAt` stays empty until the product is first updated. Every product response SHALL contain the product's category as `category` with its `id` and `name`.

#### Scenario: Valid product created
- **WHEN** a client sends `POST /products` with name `Desk`, description `Oak desk`, price `199.90` and the id of the active category `Furniture`
- **THEN** the service responds with HTTP 201 and a body with a generated `id`, the given name, description and price, `category` with the id and name `Furniture`, `createdAt` set and `updatedAt` null

#### Scenario: Blank name rejected
- **WHEN** a client sends `POST /products` with a blank name
- **THEN** the service responds with HTTP 400 and a `ProblemDetail` body, and no product is created

#### Scenario: Non-positive price rejected
- **WHEN** a client sends `POST /products` with price `0`
- **THEN** the service responds with HTTP 400 and a `ProblemDetail` body, and no product is created

#### Scenario: Missing category rejected
- **WHEN** a client sends `POST /products` without `categoryId`
- **THEN** the service responds with HTTP 400 and a `ProblemDetail` body, and no product is created

#### Scenario: Unknown category rejected
- **WHEN** a client sends `POST /products` with a `categoryId` that no active category has, including a deleted category
- **THEN** the service responds with HTTP 400 and a `ProblemDetail` body, and no product is created

### Requirement: Read a product

The catalog service SHALL return an active product by its id from `GET /products/{id}`.

#### Scenario: Existing product read
- **WHEN** a client requests `GET /products/{id}` for an existing product
- **THEN** the service responds with HTTP 200 and the product

#### Scenario: Unknown product requested
- **WHEN** a client requests `GET /products/{id}` with an id that no product has
- **THEN** the service responds with HTTP 404 and a `ProblemDetail` body

### Requirement: List products

The catalog service SHALL list active products from `GET /products` one page at a time, newest first. It SHALL accept `page` (zero-based, default 0) and `size` (default 20, at most 100), and an optional `categoryId` that limits the list to that category's products. The response SHALL contain the page content and the page metadata: size, number, total elements and total pages.

#### Scenario: Products listed newest first
- **WHEN** three products were created one after another and a client requests `GET /products`
- **THEN** the response lists them with the most recently created first and reports `totalElements` 3

#### Scenario: Page size applied
- **WHEN** three products exist and a client requests `GET /products?page=1&size=2`
- **THEN** the response contains one product and reports page number 1, size 2 and `totalPages` 2

#### Scenario: Page size capped
- **WHEN** a client requests `GET /products?size=500`
- **THEN** the response reports page size 100

#### Scenario: Products filtered by category
- **WHEN** two products are in category `Furniture`, one is in category `Lighting`, and a client requests `GET /products?categoryId=<Furniture id>`
- **THEN** the response lists only the two `Furniture` products and reports `totalElements` 2

### Requirement: Update a product

The catalog service SHALL replace the name, description, price and category of an active product from `PUT /products/{id}`, with the same validation as on create, and SHALL set `updatedAt` to the time of the update.

#### Scenario: Product updated
- **WHEN** a client sends `PUT /products/{id}` for an existing product with name `Standing desk`, price `249.00` and the id of another active category
- **THEN** the service responds with HTTP 200 with the new values and the new category, the same `id` and `createdAt`, and an `updatedAt` later than `createdAt`

#### Scenario: Unknown product updated
- **WHEN** a client sends a valid `PUT /products/{id}` with an id that no product has
- **THEN** the service responds with HTTP 404 and a `ProblemDetail` body

#### Scenario: Invalid update rejected
- **WHEN** a client sends `PUT /products/{id}` for an existing product with a negative price
- **THEN** the service responds with HTTP 400 and the stored product is unchanged

#### Scenario: Update to an unknown category rejected
- **WHEN** a client sends `PUT /products/{id}` for an existing product with a `categoryId` that no active category has
- **THEN** the service responds with HTTP 400 and the stored product is unchanged

### Requirement: Soft-delete a product

The catalog service SHALL soft-delete an active product on `DELETE /products/{id}`: the row stays in the database with `is_deleted` set to true, and from then on the API treats the product as not existing.

#### Scenario: Product deleted
- **WHEN** a client sends `DELETE /products/{id}` for an existing product
- **THEN** the service responds with HTTP 204, and the product's row is still in the `product` table with `is_deleted` true

#### Scenario: Deleted product hidden
- **WHEN** a product was deleted
- **THEN** `GET /products/{id}` and `PUT /products/{id}` respond with HTTP 404, and `GET /products` does not list it

#### Scenario: Deleted product deleted again
- **WHEN** a client sends `DELETE /products/{id}` for a product that was already deleted
- **THEN** the service responds with HTTP 404
