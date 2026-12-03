# Design

## Context

- **PostgreSQL server (change 006):** `postgres:18.7` runs from `product-management-infrastructure` on `postgres:5432` and on host port 5432. Only the superuser from `postgres/.env` exists on it. Container tests are in `tests/postgres/test.sh`.
- **ms-catalog:**
  - Spring Boot 4.2.0 with webmvc and springdoc. It has no datasource.
  - Profiles: `local` (bootRun, port 9001), `dev` (compose, 9101), and none for prod (compose, 9201).
  - There are six `@SpringBootTest` tests, and none of them needs a database.
- **Versions in the Spring Boot 4.2.0 BOM:** Liquibase 5.0.4, PostgreSQL JDBC 42.7.14, Testcontainers 2.0.5. The starters `spring-boot-starter-liquibase` and `spring-boot-testcontainers` exist.

For the motivation, see proposal.md. For the required behavior, see specs/catalog-database and specs/infrastructure-postgresql.

## Goals / Non-Goals

**Goals:**
- `docker compose up -d` in infrastructure makes both databases ready. Running it again changes nothing and loses nothing.
- ms-catalog starts in all three environments against the correct database with one command, as before.
- Dev credentials cannot open the prod database.
- Tests prove the environment-to-database mapping against a real PostgreSQL.

**Non-Goals:**
- JPA, entities, tables and `ddl-auto: validate`. These come with the first entity.
- Connection pool tuning, read replicas and backups.

## Decisions

- **Provisioning container.** `postgres/docker-compose.yml` gains `postgres-init`:
  - image `postgres:18.7`, `env_file: .env`, `restart: "no"`;
  - `depends_on: postgres: condition: service_healthy`;
  - `./init` mounted read-only at `/init`, and the command `sh /init/create-databases.sh`.

  The script connects as the superuser to the `postgres` database. For each pair (`catalog`, `CATALOG_DB_PASSWORD`) and (`catalogDev`, `CATALOG_DEV_DB_PASSWORD`) it does four things:
  - it creates the role with `LOGIN` if it is missing;
  - it runs `ALTER ROLE ... PASSWORD`, so the role always matches `.env`;
  - it creates the database `OWNER` that role if it is missing, using `SELECT 'CREATE DATABASE ...' WHERE NOT EXISTS ... \gexec`, because `CREATE DATABASE` cannot run inside a `DO` block;
  - it runs `REVOKE CONNECT ON DATABASE ... FROM PUBLIC`.

  Passwords reach SQL as psql variables (`-v pw=...` and `:'pw'`), so special characters are safe. The script fails fast on any error with `ON_ERROR_STOP=1`.
  - Alternative: `/docker-entrypoint-initdb.d`. Rejected, because it runs only on an empty volume.
- **Why `REVOKE CONNECT FROM PUBLIC`.** PostgreSQL grants `CONNECT` on every new database to `PUBLIC`. Without the revoke, `catalogDev` could open `catalog`. Owners keep `CONNECT` through ownership.
- **Names.** The database and role are `catalogDev` with a capital D. The script always double-quotes identifiers, and JDBC URLs and usernames use the exact name. This follows the project's `Dev` suffix rule. Alternative: `catalog_dev`. Rejected, because it breaks the naming rule.
- **ms-catalog dependencies.**
  - `implementation 'org.springframework.boot:spring-boot-starter-liquibase'`. It brings JDBC and HikariCP.
  - `runtimeOnly 'org.postgresql:postgresql'`.
  - Test dependencies: `org.springframework.boot:spring-boot-testcontainers`, `org.testcontainers:testcontainers-postgresql` and `org.testcontainers:testcontainers-junit-jupiter`.

  All versions come from the Boot BOM.
- **Datasource config.**
  - `application.yml` (prod default): `url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/catalog`, `username: catalog`, `password: ${DB_PASSWORD}`.
  - `application-local.yml` and `application-dev.yml` override `url` (`.../catalogDev`) and `username: catalogDev`.

  Usernames are not secret and live in YAML. Only the password is external. Liquibase uses Boot's default changelog path `classpath:db/changelog/db.changelog-master.yaml`, which contains only `databaseChangeLog: []`.
- **Env files.** The two environments need different passwords, so there are two untracked files with the same key:
  - `.env` is read by `docker-compose.yml` through `env_file: .env` and holds the `catalog` password;
  - `.env.dev` is read by `docker-compose.dev.yml` through `env_file: .env.dev`, and by `bootRun` through `spring.config.import: optional:file:.env.dev[.properties]` in `application-local.yml`.

  One `.env.example` lists `DB_PASSWORD=`, and the README says to copy it to both files. The existing `.gitignore` already ignores `.env` and `.env.*` and keeps `.env.example`. Both compose files set `DB_HOST: postgres`.
- **Tests.** Add an abstract base class `PostgresTestSupport`:
  - It starts one static `PostgreSQLContainer("postgres:18.7")` per JVM.
  - It copies `src/test/resources/db/init-test-databases.sql` into `/docker-entrypoint-initdb.d/`. That script creates roles `catalog` and `catalogDev` with password `test` and their databases.
  - It uses `@DynamicPropertySource` to set `DB_HOST`, `DB_PORT` (the mapped port) and `DB_PASSWORD=test`.

  All `@SpringBootTest` classes extend it, including the existing four. Because the profile YAML still chooses the database and user, the tests exercise the real mapping. New tests `DatabaseDefaultProfileTests`, `DatabaseLocalProfileTests` and `DatabaseDevProfileTests` assert `current_database()` and `current_user`, and that `databasechangelog` and `databasechangeloglock` exist.
  - Alternative: `@ServiceConnection`. Rejected, because it replaces the URL and username and would hide the profile mapping.
  - `DynamicPropertySource` outranks the `.env.dev` import, so a developer's local file cannot leak into the tests.
- **Infrastructure tests.** `tests/docker-compose.yml` makes `postgres-tests` depend on `postgres-init` with `condition: service_completed_successfully`. `test.sh` gains these checks:
  - `catalog_role_connects_to_catalog`
  - `catalog_dev_role_connects_to_catalog_dev`
  - `catalog_dev_role_refused_by_catalog`, which expects `permission denied for database "catalog"`
  - `provisioning_is_idempotent`. The test service mounts `postgres/init`, runs `create-databases.sh` a second time, and asserts exit 0 and that both databases still exist.
- **Project context.** `config.yaml` records the naming rule: each service has databases `<service>` and `<service>Dev`, each owned by a login role of the same name, created by `postgres-init` in infrastructure.

## Risks / Trade-offs

- [Existing local `postgres/.env` files lack the new passwords] -> `postgres-init` fails fast with a clear psql error. The README lists the new keys. The assistant adds them to its local `.env` during apply.
- [The same password must be kept in two repos (infrastructure `postgres/.env` and ms-catalog `.env`/`.env.dev`)] -> This is accepted for a local learning project. `ALTER ROLE` on every `up` keeps infrastructure authoritative, so changing a password needs only an edit in both files and `docker compose up -d`.
- [ms-catalog no longer starts without PostgreSQL] -> This is intended. The README states that infrastructure must be running first.
- [`./gradlew test` needs a running Docker] -> Same as the integration-test rule. The README states it.
- [Liquibase 5.x is released under the Functional Source License] -> It is free for this use. It is pinned by the Boot BOM.
