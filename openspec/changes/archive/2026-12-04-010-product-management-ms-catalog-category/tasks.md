# Tasks

## 1. Schema

- [x] 1.1 Check that `product` in `catalogDev` has no rows. Add `db/changelog/changes/002-create-category-table.yaml` and `003-add-product-category.yaml` as described in design.md, and include both from `db.changelog-master.yaml`.

## 2. Category feature

- [x] 2.1 Add `Category`, `CategoryRepository`, `CategoryRequest`, `CategoryResponse`, `CategorySummaryResponse` and `CategoryMapper`. Add `CategoryMapperTests` (request to entity, entity to response, update keeps `id` and `createdAt`, entity to summary) and verify that they pass.
- [x] 2.2 Add `CategoryNotFoundException`, `CategoryNameTakenException`, `CategoryInUseException`, their handlers in `GlobalExceptionHandler`, and `CategoryService` (create, get, list, update, delete with the name and in-use checks). Add `CategoryServiceTests` for the not-found, name-taken and in-use paths. Verify that they pass.
- [x] 2.3 Add `CategoryController` for `/categories`: 201 with `Location` on POST, 200 on GET and PUT, 204 on DELETE, `@ParameterObject @PageableDefault(size = 20, sort = "name", direction = ASC)`, returning `PagedModel<CategoryResponse>`.

## 3. Product changes

- [x] 3.1 Add `category` to `Product`, `categoryId` to `ProductRequest`, `category` to `ProductResponse`, and update `ProductMapper` and `ProductMapperTests`.
- [x] 3.2 Add `InvalidCategoryException` (400) and its handler. In `ProductService`, load the category on create and update; add the `categoryId` filter to `list`. In `ProductRepository`, add `@EntityGraph` to `findAll(Pageable)`, add `findByCategoryId(UUID, Pageable)` and `existsByCategoryId(UUID)`. In `ProductController.list`, add the optional `categoryId` parameter. Add the invalid-category path to `ProductServiceTests`.

## 4. API tests

- [x] 4.1 Add `CategoryApiTests`, one test per `catalog-categories` scenario:
  - `validCategoryCreated`, `blankCategoryNameRejected`, `duplicateCategoryNameRejected`
  - `existingCategoryRead`, `unknownCategoryRequested`
  - `categoriesListedByName`, `categoryPageSizeCapped`
  - `categoryUpdated`, `unknownCategoryUpdated`, `updateToTakenNameRejected`
  - `categoryDeleted`, `deletedCategoryHidden`, `categoryWithProductsNotDeleted`, `nameOfDeletedCategoryReused`
- [x] 4.2 Update `ProductApiTests`: create a category in the helpers, clear `product` then `category` in `@BeforeEach`, check `category` in `validProductCreated` and `productUpdated`, and add `missingCategoryRejected`, `unknownCategoryRejected`, `productsFilteredByCategory` and `updateToUnknownCategoryRejected`. Verify that `./gradlew test` passes.
- [x] 4.3 Prove that the tests can fail, restoring the code and confirming the suite passes after each step:
  - remove the in-use check from `CategoryService.delete`: `categoryWithProductsNotDeleted` fails;
  - remove the name check from `CategoryService.create`: `duplicateCategoryNameRejected` fails (the index makes it a 500, not a 409);
  - remove the `categoryId` filter in `ProductService.list`: `productsFilteredByCategory` fails.

## 5. Running service and docs

- [x] 5.1 Check the running service, with infrastructure running: start `./gradlew bootRun`, verify that Liquibase applies `002` and `003` to `catalogDev`, and that `/v3/api-docs` lists the five `/categories` operations and the `categoryId` parameter on `GET /products`. Stop the service and leave infrastructure running.
- [x] 5.2 Update the ms-catalog `README.md` with the category endpoints, the unique-name and in-use rules, and the new product fields. Verify that `openspec validate 010-product-management-ms-catalog-category` passes.

## 6. Pre-commit checks

- [x] 6.1 Run the pre-commit checks in ms-catalog:
  - `grep -rn "/Users/"` (excluding `.git`, `build`, `.gradle`, `graphify-out`, `.idea`) returns nothing;
  - `git status` lists only the intended files;
  - run `graphify update .`.

  Then stop for review. After approval, propose the file list and a one-line Conventional Commits message, with no trailer. Commit, and after push approval push to `origin main`.

## Workflow follow-up

- Archive the change with `/opsx:archive`. This syncs `catalog-categories` and `catalog-products` into the main specs.
- After the archive, propose the commit of this change's artifacts and the main specs in `product-management-specs` for approval, then push.
