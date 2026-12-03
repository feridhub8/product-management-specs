# Tasks

## 1. Build and schema

- [x] 1.1 Add to `build.gradle`:
  - `spring-boot-starter-data-jpa` and `spring-boot-starter-validation`;
  - `org.mapstruct:mapstruct:1.6.3`;
  - Lombok as `compileOnly` and `annotationProcessor` (also for tests);
  - the annotation processors `org.mapstruct:mapstruct-processor:1.6.3` and `org.projectlombok:lombok-mapstruct-binding:0.2.0`.

  Verify that `./gradlew compileJava` succeeds.
- [x] 1.2 Add `db/changelog/changes/001-create-product-table.yaml`, which creates table `product` with the columns from design.md, and include it from `db.changelog-master.yaml`. In `application.yml` set `spring.jpa.hibernate.ddl-auto: validate`, `spring.jpa.open-in-view: false` and `spring.data.web.pageable.max-page-size: 100`.

## 2. Product feature

- [x] 2.1 Add the domain and persistence classes:
  - abstract `BaseEntity` (`@MappedSuperclass`: UUID id, `isDeleted`, `deletedAt`, `createdAt`, `updatedAt` with Spring Data auditing) and `@EnableJpaAuditing(modifyOnCreate = false)` on the application class;
  - entity `Product extends BaseEntity` with `@SQLRestriction("is_deleted = false")`;
  - `BaseRepository` with the default method `softDelete`, and `ProductRepository extends BaseRepository<Product>`;
  - the DTOs `ProductRequest` (with validation) and `ProductResponse`.

  Verify that `./gradlew test` still passes, which proves `ddl-auto: validate` accepts the table.
- [x] 2.2 Add `ProductMapper` (MapStruct). Add the unit tests `ProductMapperTests`: request to entity, entity to response, and update into an existing entity keeps `id` and `createdAt`. Verify that they pass.
- [x] 2.3 Add `ProductNotFoundException` and `ProductService` (create, get, list, update, delete). Add the unit tests `ProductServiceTests`, covering the not-found path for get, update and delete. Verify that they pass.
- [x] 2.4 Add the web layer:
  - `ProductController` for `/products`: 201 with `Location` on POST, 200 on GET and PUT, 204 on DELETE, and `@PageableDefault(size = 20, sort = "createdAt", direction = DESC)`;
  - `GET /products` returns `PagedModel<ProductResponse>`;
  - `GlobalExceptionHandler`, which returns `ProblemDetail` 400 and 404.

## 3. API tests

- [x] 3.1 Add `ProductApiTests`. It extends `PostgresTestSupport` and clears `product` in `@BeforeEach`. It has one test per `catalog-products` scenario:
  - `validProductCreated`, `blankNameRejected`, `nonPositivePriceRejected`
  - `existingProductRead`, `unknownProductRequested`
  - `productsListedNewestFirst`, `pageSizeApplied`, `pageSizeCapped`
  - `productUpdated`, `unknownProductUpdated`, `invalidUpdateRejected`
  - `productDeleted`, `deletedProductHidden`, `deletedProductDeletedAgain`

  Verify that `./gradlew test` passes with every scenario covered.
- [x] 3.2 Prove that the tests can fail, restoring the code and confirming the suite passes after each step:
  - make the service call `delete` instead of `softDelete`: `productDeleted` fails, because the row is hard-deleted;
  - remove `@SQLRestriction` from `Product`: `deletedProductHidden` and `deletedProductDeletedAgain` fail;
  - remove `modifyOnCreate = false`: `validProductCreated` fails, because `updatedAt` is set on create.

## 4. Running service, docs and context

- [x] 4.1 Check the running service, with infrastructure running:
  - Start `./gradlew bootRun` and verify that the log shows Liquibase applying `001-create-product-table` to `catalogDev`.
  - Verify that `/v3/api-docs` lists the five `/products` operations with `ProductRequest` and `ProductResponse` schemas.
  - Stop the service and leave infrastructure running.
- [x] 4.2 Update the ms-catalog `README.md` with the product endpoints and the soft-delete behavior. Add the API-docs decision (springdoc-derived only, no `@Operation`/`@ApiResponse`) to the `context` in `product-management-specs/openspec/config.yaml`. Verify that `openspec validate 008-product-management-ms-catalog-product-crud` passes.

## 5. Pre-commit checks

- [x] 5.1 Run the pre-commit checks in ms-catalog:
  - `grep -rn "/Users/"` (excluding `.git`, `build`, `.gradle`, `graphify-out`, `.idea`) returns nothing;
  - `git status` lists only the intended files;
  - run `graphify update .`.

  Then stop for review. After approval, propose the file list and a one-line Conventional Commits message, with no trailer. Commit, and after push approval push to `origin main`.

## Workflow follow-up

- Archive the change with `/opsx:archive`. This syncs `catalog-products` into the main specs.
- After the archive, propose the commit of this change's artifacts, the new main spec and `config.yaml` in `product-management-specs` for approval, then push.
