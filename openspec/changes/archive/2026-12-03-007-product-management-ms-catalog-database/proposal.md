# Proposal

## Why

ms-catalog will store products, and it needs a database to do that. The PostgreSQL server from change 006 still holds no service databases, and ms-catalog has no datasource. This change connects the two: the server gets the `catalog` and `catalogDev` databases, and ms-catalog connects to the right one in each environment, with Liquibase in charge of its schema. The first table comes with the first feature that uses it.

## What Changes

**product-management-infrastructure**
- Add a `postgres-init` one-shot container. It runs after `postgres` is healthy on every `docker compose up` and is idempotent:
  - It creates the login roles `catalog` and `catalogDev` and sets their passwords from `.env`.
  - It creates the databases `catalog` and `"catalogDev"`, each owned by the role of the same name.
  - It revokes `CONNECT` from `PUBLIC` on both databases, so each role can open only its own database.
- Add `CATALOG_DB_PASSWORD=` and `CATALOG_DEV_DB_PASSWORD=` to `postgres/.env.example`.
- Extend `tests/postgres/test.sh` with checks for the new spec scenarios. The test service waits for `postgres-init` to finish.
- Update `README.md`.

**product-management-ms-catalog**
- Add `spring-boot-starter-liquibase` and the PostgreSQL JDBC driver. JPA is not added; it comes with the first entity.
- Add an empty Liquibase master changelog at `db/changelog/db.changelog-master.yaml`.
- Configure the datasource by profile:
  - no profile (prod) uses database and user `catalog`;
  - `local` and `dev` use `catalogDev`.

  The host and port come from `DB_HOST` and `DB_PORT` (defaults `localhost` and `5432`). The password comes from `DB_PASSWORD`.
- Passwords live in untracked env files:
  - `.env` for prod compose;
  - `.env.dev` for dev compose and for `bootRun`, which imports it.

  `.env.example` lists `DB_PASSWORD=`. Both compose files set `DB_HOST=postgres`.
- Tests: add a shared Testcontainers PostgreSQL (`postgres:18.7`) that has both databases and roles. Every `@SpringBootTest` uses it, including the existing six tests. New tests cover the `catalog-database` spec.
- Update `README.md`: the env files, and the requirements that infrastructure must be running and that Docker is needed for tests.

**product-management-specs**
- In `openspec/config.yaml`, record the naming rule for service databases and roles.

Not included: JPA, entities, tables, connection pool tuning, and any other service's database.

## Capabilities

### New Capabilities

- `catalog-database`: ms-catalog connects to the database of its environment at startup, and Liquibase manages that database's schema.

### Modified Capabilities

- `infrastructure-postgresql`: adds the requirement that the server provides the catalog service databases and roles, each role limited to its own database.

## Impact

- **infrastructure:**
  - `postgres/docker-compose.yml` gains a new service;
  - new files `postgres/init/create-databases.sh`, `postgres/.env.example`, `tests/docker-compose.yml`, `tests/postgres/test.sh` and `README.md`;
  - existing local `postgres/.env` files need the two new passwords.
- **ms-catalog:**
  - `build.gradle`, `application*.yml`, both compose files, the tests and `README.md` change;
  - new files `.env.example` and `db/changelog/db.changelog-master.yaml`;
  - the service no longer starts without a reachable database;
  - `./gradlew test` needs Docker.
- **specs:**
  - `config.yaml`;
  - after archive, a new main spec `catalog-database` and an updated `infrastructure-postgresql`.
