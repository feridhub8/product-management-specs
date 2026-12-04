# Design

## Context

- ms-catalog has product CRUD: `Product extends BaseEntity` (UUID id, `isDeleted`, `deletedAt`, audited `createdAt`/`updatedAt`), `@SQLRestriction("is_deleted = false")`, `BaseRepository.softDelete`, MapStruct mappers, `ProblemDetail` errors from `GlobalExceptionHandler`, and paged lists returned as `PagedModel`.
- Liquibase has one changeset, `001-create-product-table`. `catalogDev` has no products and `catalog` has no `product` table yet.
- Tests: `ProductApiTests` (one test per scenario over HTTP against Testcontainers PostgreSQL), `ProductMapperTests`, `ProductServiceTests`, API-docs tests.
- Swagger rules from the last change: `@ParameterObject` on every `Pageable`, the `bearerAuth` scheme comes from `OpenApiConfig` for all endpoints.

For the motivation, see proposal.md. For the required behavior, see specs/catalog-categories and specs/catalog-products.

## Goals / Non-Goals

**Goals:**
- Category CRUD with the same structure and conventions as products.
- Every product belongs to exactly one active category; the API returns it and can filter by it.
- Unique active names and the "no delete while in use" rule are enforced in the service and backed by the database where possible.

**Non-Goals:**
- Category hierarchies, products in several categories, bulk moves, restoring deleted categories.

## Decisions

- **New classes** under `com.productmanagement.ms.catalog`:
  - `entity.Category` (`extends BaseEntity`, `@Table(name = "category")`, `@SQLRestriction("is_deleted = false")`, `name` length 100, `description` text);
  - `repository.CategoryRepository extends BaseRepository<Category>` with `existsByNameIgnoreCase(String)` and `existsByNameIgnoreCaseAndIdNot(String, UUID)`;
  - `dto.CategoryRequest` (`@NotBlank @Size(max = 100) name`, `description`), `dto.CategoryResponse` (`id`, `name`, `description`, `createdAt`, `updatedAt`) and `dto.CategorySummaryResponse` (`id`, `name`);
  - `mapper.CategoryMapper` (same shape as `ProductMapper`, plus `toSummary`);
  - `service.CategoryService` and `controller.CategoryController` for `/categories`;
  - `exception.CategoryNotFoundException` (404), `exception.CategoryNameTakenException` (409), `exception.CategoryInUseException` (409) and `exception.InvalidCategoryException` (400).
- **Product to category.** `Product` gains `@ManyToOne(fetch = FetchType.LAZY, optional = false) @JoinColumn(name = "category_id", nullable = false) Category category`.
  - `ProductRequest` gains `@NotNull UUID categoryId`. `ProductResponse` gains `CategorySummaryResponse category`.
  - `ProductMapper` ignores `category` when mapping from a request and uses `CategoryMapper` for the response (`uses = CategoryMapper.class`, `injectionStrategy = CONSTRUCTOR`, so the generated mapper follows the constructor-injection rule; `ProductMapperTests` builds it with `new ProductMapperImpl(...)`).
  - `ProductService.create` and `update` load the category with `categoryRepository.findById`; when it is empty they throw `InvalidCategoryException` ("Category <id> not found"), which the handler turns into 400. A 400, not a 404, because the URL is fine and the body is wrong.
- **Fetching.** `ProductRepository` overrides `findAll(Pageable)` and adds `findByCategoryId(UUID, Pageable)`, both with `@EntityGraph(attributePaths = "category")`, so a page of products loads its categories in the same query instead of one query per product. Single reads load the category lazily inside the service transaction.
- **Product list filter.** `ProductController.list` takes `@RequestParam(required = false) UUID categoryId`. With it, the service calls `findByCategoryId`; without it, `findAll`. An unknown `categoryId` returns an empty page; it is a filter, not a reference.
- **Unique names.**
  - The service checks `existsByNameIgnoreCase` on create and `existsByNameIgnoreCaseAndIdNot` on update and throws `CategoryNameTakenException`. Because of `@SQLRestriction`, these derived queries only see active categories, so a deleted name can be reused.
  - The database backs this up with a partial unique index `uq_category_name_active` on `lower(name)` where `is_deleted = false`.
- **Delete rule.** `CategoryService.delete` loads the category (404 if missing), then checks `productRepository.existsByCategoryId(id)`, which only sees active products, and throws `CategoryInUseException` when it is true. Otherwise it calls `categoryRepository.softDelete`.
- **Category list.** `@ParameterObject @PageableDefault(size = 20, sort = "name", direction = ASC)`, returned as `PagedModel<CategoryResponse>`. The global `max-page-size: 100` applies.
- **Schema.**
  - `002-create-category-table.yaml`: table `category` with `id uuid` primary key, `name varchar(100) not null`, `description text`, `created_at timestamptz not null`, `updated_at timestamptz`, `is_deleted boolean not null default false`, `deleted_at timestamptz`; plus a `sql` change that creates `uq_category_name_active` (Liquibase's `createIndex` cannot express `lower(name)` or a `WHERE`), with an explicit rollback.
  - `003-add-product-category.yaml`: `product.category_id uuid not null`, foreign key `fk_product_category` to `category(id)`, and index `idx_product_category_id`.
- **Errors.** `GlobalExceptionHandler` gains handlers for the four new exceptions, each returning a `ProblemDetail` with the exception message as detail.
- **Tests:**
  - `CategoryApiTests` extends `PostgresTestSupport`, one test per `catalog-categories` scenario, named after the scenario.
  - `ProductApiTests` creates a category over HTTP in its helpers and gains tests for the new scenarios: `missingCategoryRejected`, `unknownCategoryRejected`, `productsFilteredByCategory`, `updateToUnknownCategoryRejected`. `validProductCreated` and `productUpdated` also check `category`.
  - Both API test classes clear `product` and then `category` in `@BeforeEach`, in that order because of the foreign key.
  - `CategoryMapperTests`, `CategoryServiceTests` (not-found, name taken and in-use paths with Mockito), and `ProductServiceTests` gains the invalid-category path. `ProductMapperTests` checks the nested `category`.

## Risks / Trade-offs

- [Two requests create the same name at the same moment: both pass the service check] -> The partial unique index rejects the second insert. That request gets a 500 instead of a 409; acceptable for now, and a later change can map the constraint violation to 409.
- [`003-add-product-category` adds a `NOT NULL` column and fails if `product` has rows] -> Both databases have no products today. If rows appear before the change runs, they must be removed first; this is noted in the task.
- [A product's category is loaded through the association, which does not apply `@SQLRestriction`] -> Not a problem in practice, because a category with active products cannot be deleted.
- [Breaking change of the `/products` body] -> There are no clients yet.
