# Proposal

## Why

Products in the catalog cannot be grouped yet, so a client cannot show "all phones" or "all desks". Categories are the basic way a catalog is browsed. Products and the database are still empty, so adding a required category to products now costs no data migration.

## What Changes

- New REST API under `/categories`:
  - `POST /categories` creates a category and returns 201 with it;
  - `GET /categories` lists active categories page by page, by name A to Z (`page`, `size`, with `size` at most 100);
  - `GET /categories/{id}` returns one category;
  - `PUT /categories/{id}` replaces its name and description;
  - `DELETE /categories/{id}` soft-deletes it and returns 204.
- A category has these fields:
  - `id`: a UUID the server generates;
  - `name`: required, at most 100 characters, unique among active categories regardless of letter case;
  - `description`: optional;
  - `createdAt` and `updatedAt`: set by the server.
- A second category with the same name (ignoring case) is rejected with 409. The name of a deleted category can be used again.
- A category that still has active products cannot be deleted: 409.
- **BREAKING** for clients of `/products`: every product belongs to exactly one category.
  - `POST` and `PUT /products` require `categoryId`. A missing, unknown or deleted category is rejected with 400.
  - Product responses contain `category: { id, name }`.
  - `GET /products` accepts an optional `categoryId` to list only that category's products.

Not included:
- Category hierarchies (subcategories) and products in several categories.
- Moving products in bulk, restoring deleted categories.
- Kafka events, authentication.

## Capabilities

### New Capabilities

- `catalog-categories`: create, read, list, update and soft-delete categories through the catalog HTTP API, with unique names and protection against deleting a category that still has products.

### Modified Capabilities

- `catalog-products`: a product requires a category; responses carry the category; the list can be filtered by category.

## Impact

- **ms-catalog:**
  - new `Category` entity, repository, DTOs, mapper, service, controller and exceptions;
  - `Product` gains a many-to-one `category`; `ProductRequest`, `ProductResponse`, `ProductMapper`, `ProductService`, `ProductRepository` and `ProductController` change;
  - new Liquibase changesets for the `category` table and the `product.category_id` column;
  - product tests change, category tests are added, `README.md` changes.
- **API:** `/products` request and response bodies change (breaking, no clients yet).
- **Database:** a new `category` table and a required `product.category_id` in `catalog` and `catalogDev`. Applying it needs an empty `product` table; both databases have no products today.
- **specs:** a new main spec `catalog-categories`; `catalog-products` is updated after the archive.
