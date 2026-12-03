# Tasks

## 1. Infrastructure: catalog databases

- [x] 1.1 Add `postgres/init/create-databases.sh` (POSIX `sh`, runs inside the container). Over psql as the superuser, with `ON_ERROR_STOP=1`, it does the following for `catalog` / `CATALOG_DB_PASSWORD` and `catalogDev` / `CATALOG_DEV_DB_PASSWORD`:
  - creates the role with `LOGIN` if it is missing;
  - runs `ALTER ROLE` with the password, passed as a psql variable;
  - creates the database owned by the role if it is missing;
  - runs `REVOKE CONNECT ... FROM PUBLIC`.

  Add `CATALOG_DB_PASSWORD=` and `CATALOG_DEV_DB_PASSWORD=` to `postgres/.env.example`. Add random values for both keys to the local `postgres/.env`.
- [x] 1.2 Add service `postgres-init` to `postgres/docker-compose.yml`:
  - image `postgres:18.7`, `env_file: .env`, `restart: "no"`;
  - `depends_on: postgres: condition: service_healthy`;
  - `./init:/init:ro`, command `sh /init/create-databases.sh`;
  - the external network.

  Verify:
  - `docker compose up -d` from the root shows `postgres-init` exited 0;
  - running `docker compose up -d` a second time also exits 0;
  - `docker compose logs postgres-init` shows no errors.
- [x] 1.3 Extend the tests:
  - In `tests/docker-compose.yml`, make `postgres-tests` wait for `postgres-init` (`service_completed_successfully`) and mount `../postgres/init` read-only.
  - In `tests/postgres/test.sh`, add the checks `catalog_role_connects_to_catalog`, `catalog_dev_role_connects_to_catalog_dev`, `catalog_dev_role_refused_by_catalog` and `provisioning_is_idempotent`.

  Verify that `docker compose -f tests/docker-compose.yml run --rm postgres-tests` prints 7 `PASS` lines and exits 0. Then temporarily break one new check, confirm it exits non-zero with a `FAIL` line, and revert the change.

## 2. ms-catalog: datasource and Liquibase

- [x] 2.1 Add the dependencies to `build.gradle`:
  - `spring-boot-starter-liquibase`;
  - `runtimeOnly 'org.postgresql:postgresql'`;
  - test dependencies `spring-boot-testcontainers`, `org.testcontainers:testcontainers-postgresql` and `org.testcontainers:testcontainers-junit-jupiter`.

  Also add `src/main/resources/db/changelog/db.changelog-master.yaml` containing `databaseChangeLog: []`. Verify that `./gradlew compileJava compileTestJava` succeeds.
- [x] 2.2 Configure the datasource:
  - `application.yml`: `spring.datasource.url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/catalog`, `username: catalog`, `password: ${DB_PASSWORD}`.
  - `application-local.yml` and `application-dev.yml`: the URL ending in `/catalogDev` and `username: catalogDev`.
  - `application-local.yml` also gets `spring.config.import: optional:file:.env.dev[.properties]`.
- [x] 2.3 Add the test support:
  - `src/test/resources/db/init-test-databases.sql`: roles `catalog` and `catalogDev` with password `test`, each owning a database of the same name.
  - Abstract class `PostgresTestSupport`: a static `PostgreSQLContainer("postgres:18.7")` with that script in `/docker-entrypoint-initdb.d/`, and `@DynamicPropertySource` for `DB_HOST`, `DB_PORT` and `DB_PASSWORD`.

  Make `MsCatalogApplicationTests`, `ApiDocsDefaultProfileTests`, `ApiDocsLocalProfileTests` and `ApiDocsDevProfileTests` extend it. Verify that `./gradlew test` passes all 6 existing tests.
- [x] 2.4 Add `DatabaseDefaultProfileTests`, `DatabaseLocalProfileTests` and `DatabaseDevProfileTests`. Each uses a `JdbcTemplate` to assert two things:
  - `SELECT current_database(), current_user` returns `catalog`/`catalog`, `catalogDev`/`catalogDev` and `catalogDev`/`catalogDev` respectively;
  - `databasechangelog` and `databasechangeloglock` exist in `information_schema.tables` for schema `public`.

  Verify that `./gradlew test` passes with every `catalog-database` scenario covered.

## 3. ms-catalog: environments

- [x] 3.1 Add `.env.example` with `DB_PASSWORD=`. In `docker-compose.yml` add `env_file: .env` and `DB_HOST: postgres`. In `docker-compose.dev.yml` add `env_file: .env.dev` and `DB_HOST: postgres`. Create the local `.env` and `.env.dev` with the passwords from infrastructure's `postgres/.env`.

  Verify:
  - `git check-ignore .env .env.dev` matches both, and `.env.example` is not ignored;
  - both `docker compose config` commands are valid.
- [x] 3.2 With infrastructure running, check all three environments:
  - `./gradlew bootRun` logs the `local` profile, starts on 9001 and shows the Liquibase update without errors. Then stop it.
  - Dev and prod run with `docker compose ... up --build -d`. Verify that both containers stay `Up` and that their logs show Liquibase completing against `catalogDev` and `catalog` respectively.
  - Stop everything with `docker compose down` in ms-catalog and infrastructure, keeping the volumes.

## 4. Documentation and project context

- [x] 4.1 Update both READMEs:
  - infrastructure: the new keys in `postgres/.env` and that `postgres-init` creates the service databases;
  - ms-catalog: `.env` for prod, `.env.dev` for dev and local, infrastructure must be running, and Docker is needed for `./gradlew test`.

  Verify that every command in them was run in 1.2, 1.3, 2.4 or 3.2.
- [x] 4.2 Add to the `context` in `product-management-specs/openspec/config.yaml` the rule that each service has databases `<service>` and `<service>Dev`, each owned by a login role of the same name and created by `postgres-init` in product-management-infrastructure. Verify that `openspec validate 007-product-management-ms-catalog-database` passes.

## 5. Pre-commit checks

- [x] 5.1 Pre-commit checks for both repos:
  - `grep -rn "/Users/"` (excluding `.git`, `build`, `.gradle`, `graphify-out`, `.idea`) returns nothing;
  - `git status` lists only the intended files, with no `.env` files;
  - run `graphify update .` in both repos.

  Then stop for review. After approval, propose a file list and a one-line Conventional Commits message, with no trailer, for each repo. Commit, and after push approval push both to `origin main`.

## Workflow follow-up

- Archive the change with `/opsx:archive`. This syncs `catalog-database` (new) and `infrastructure-postgresql` (added requirement) into the main specs.
- After the archive, propose the commit of this change's artifacts, the main specs and `config.yaml` in `product-management-specs` for approval, then push.
