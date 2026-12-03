# Design

## Context

- ms-catalog runs Spring Boot 4.2.0 on Java 21, with webmvc, springdoc 3.2.1, Liquibase and the PostgreSQL driver. The Liquibase changelog is empty, and there is no JPA, no entity and no Lombok or MapStruct yet.
- Its tests extend `PostgresTestSupport`, a shared Testcontainers `postgres:18.7` that holds the `catalog` and `catalogDev` databases. Tests call the app over HTTP with the JDK `HttpClient`.
- Versions in the Boot 4.2.0 BOM: Hibernate 7.4.15 and Lombok 1.18.48. MapStruct is not in the BOM. Its newest final release is 1.6.3, and `lombok-mapstruct-binding` is 0.2.0.

For the motivation, see proposal.md. For the required behavior, see specs/catalog-products.

## Goals / Non-Goals

**Goals:**
- Full product CRUD through Controller → Service → Repository, with layer-based packages.
- Deletion is soft and cannot be bypassed by accident: queries never return deleted rows.
- The schema is owned by Liquibase and checked by Hibernate at startup.

**Non-Goals:**
- SKU, categories, currency, stock, search and restoring deleted products.
- Events to other services, authentication, optimistic locking and HTTP caching.
- Hand-written OpenAPI annotations.

## Decisions

- **Packages** under `com.productmanagement.ms.catalog`:
  - `controller.ProductController`
  - `service.ProductService`
  - `repository.BaseRepository<T extends BaseEntity>` (`@NoRepositoryBean`, extends `JpaRepository<T, UUID>`) and `repository.ProductRepository` (`BaseRepository<Product>`)
  - `entity.BaseEntity` and `entity.Product`
  - `dto.ProductRequest` and `dto.ProductResponse`
  - `mapper.ProductMapper`
  - `exception.ProductNotFoundException` and `exception.GlobalExceptionHandler`
- **Base entity.** `BaseEntity` is an abstract `@MappedSuperclass` with `@EntityListeners(AuditingEntityListener.class)` and Lombok `@Getter`/`@Setter`. It holds the columns every entity shares:
  - `id`, a `UUID` generated with `@GeneratedValue(strategy = GenerationType.UUID)`;
  - `isDeleted` (`boolean`, column `is_deleted`) and `deletedAt` (`Instant`, column `deleted_at`);
  - `createdAt` (`@CreatedDate`, not updatable) and `updatedAt` (`@LastModifiedDate`), both `Instant`.

  Spring Data auditing is enabled with `@EnableJpaAuditing(modifyOnCreate = false)` on the application class, so `updatedAt` stays null after insert and is set on every update.
- **Entity.** `Product extends BaseEntity` and uses Lombok `@Getter`/`@Setter`/`@NoArgsConstructor`, `@Table(name = "product")` and `@SQLRestriction("is_deleted = false")`. `name`, `description` and `price` (`BigDecimal`) are plain columns.
- **Soft delete in the repository.**
  - `BaseRepository.softDelete(T)` is a default method: it sets `isDeleted = true` and `deletedAt = Instant.now()`, then calls `save`. Because it saves, `updatedAt` is also set.
  - The service calls `softDelete`, never the inherited `delete` methods, which would remove the row. The javadoc of `BaseRepository` says so.
  - `@SQLRestriction("is_deleted = false")` on each entity makes Hibernate add the filter to every load and query, including `findById`, derived and paged queries.
  - `isDeleted` and `deletedAt` are not in the DTOs.
  - Alternatives: Hibernate's `@SoftDelete` (rejected, it cannot also keep the deletion time as an entity attribute) and `@SQLDelete` on the entity (rejected, the soft-delete logic belongs in the repository layer).
- **Schema.** The first changeset is `db/changelog/changes/001-create-product-table.yaml`, included from the master changelog. It creates table `product` with these columns:
  - `id uuid` primary key;
  - `name varchar(200) not null`;
  - `description text`;
  - `price numeric(12,2) not null`;
  - `created_at timestamptz not null`;
  - `updated_at timestamptz` (nullable);
  - `is_deleted boolean not null default false`;
  - `deleted_at timestamptz`.

  `spring.jpa.hibernate.ddl-auto: validate`, so a mismatch between the entity and the table stops startup. `spring.jpa.open-in-view: false`.
- **DTOs** are regular classes with Lombok `@Getter`/`@Setter`.
  - `ProductRequest` has `@NotBlank @Size(max = 200) name`, `description`, and `@NotNull @Positive @Digits(integer = 10, fraction = 2) price`.
  - `ProductResponse` has `id`, `name`, `description`, `price`, `createdAt` and `updatedAt`.

  `PUT` replaces all three editable fields, so a missing `description` clears it.
- **Mapping.** `ProductMapper` is a MapStruct `@Mapper(componentModel = "spring")` with three methods: `toEntity(ProductRequest)`, `toResponse(Product)` and `updateEntity(ProductRequest, @MappingTarget Product)`. `id`, the timestamps, `deleted` and `deletedAt` are ignored when mapping from a request. Gradle runs annotation processors for Lombok, MapStruct and `lombok-mapstruct-binding` 0.2.0, so MapStruct sees the Lombok accessors.
- **Service.** `ProductService` is `@Transactional`, and its reads are `readOnly`. It has `create`, `get`, `list(Pageable)`, `update` and `delete`. `get`, `update` and `delete` load with `findById` and throw `ProductNotFoundException(id)` when it is empty; `delete` then calls `productRepository.softDelete`. Because `@SQLRestriction` hides deleted rows from `findById`, deleted products follow the same 404 path.
- **Paging.** `GET /products` takes a `Pageable` with `@PageableDefault(size = 20, sort = "createdAt", direction = DESC)`. `spring.data.web.pageable.max-page-size: 100` caps the size. The controller returns `PagedModel<ProductResponse>` (built from the service's `Page`), a stable JSON shape: `content` plus `page: {size, number, totalElements, totalPages}`. Returning it explicitly also lets springdoc show the exact response type. Alternatives: serializing `PageImpl` directly (rejected, Spring Data warns its JSON shape is not stable) and `@EnableSpringDataWebSupport(pageSerializationMode = VIA_DTO)` (same JSON, but the documented return type would stay `Page`).
- **Errors.** `GlobalExceptionHandler extends ResponseEntityExceptionHandler` and is a `@RestControllerAdvice`.
  - The base class turns validation and type errors, such as a malformed UUID, into a 400 `ProblemDetail`.
  - `@ExceptionHandler(ProductNotFoundException)` returns a 404 `ProblemDetail` with detail `Product <id> not found`.
- **Status codes.**
  - `POST` returns 201 with a `Location: /products/{id}` header and the body.
  - `GET` and `PUT` return 200.
  - `DELETE` returns 204.
- **API docs.** There are no `@Operation` or `@ApiResponse` annotations. springdoc derives paths, parameters, request and response schemas and validation constraints from the code, and adds the advice's error responses. This decision is recorded in `config.yaml` for this project. It overrides the global rule only here.
- **Tests:**
  - `ProductApiTests` extends `PostgresTestSupport` and uses the default profile with the JDK `HttpClient`. It has one test per spec scenario, named after the scenario. It parses JSON with Jackson and checks soft delete in the table with `JdbcTemplate`. Each test starts from an empty `product` table, cleared with `DELETE FROM product` in `@BeforeEach`.
  - `ProductMapperTests` is a unit test (`Mappers.getMapper`) for request-to-entity, entity-to-response and update mapping.
  - `ProductServiceTests` is a unit test with Mockito, covering the not-found path for `get`, `update` and `delete` (nothing is saved or soft-deleted).
- **Project context.** `config.yaml` records that API docs use only what springdoc derives from code, with no `@Operation` or `@ApiResponse`.

## Risks / Trade-offs

- [`@SQLRestriction` hides rows from every query, so an admin "show deleted" feature would need native SQL] -> Restoring is out of scope, and a later change can add a native query.
- [The inherited `JpaRepository.delete` methods still hard-delete] -> The service only calls `softDelete`; `BaseRepository`'s javadoc warns against `delete`, and `productDeleted` fails if the row is removed.
- [Each new entity must repeat `@SQLRestriction("is_deleted = false")`] -> The `BaseEntity` javadoc says so; the `deletedProductHidden` test pattern catches a missing one.
- [MapStruct 1.6.3 with Lombok 1.18.48 needs the binding on the annotation processor path] -> The build and `ProductMapperTests` catch a wrong setup at compile and test time.
- [`updatedAt` resolution: two quick updates in one test could share a timestamp] -> The update test compares against the `updatedAt` from the create response, taken before the update, and asserts it is strictly later. PostgreSQL stores microseconds, so this is reliable.
- [The `product` table appears in the shared `catalog` and `catalogDev` databases on the next start] -> This is intended. Liquibase applies the changeset once per database.
