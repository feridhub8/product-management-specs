# Proposal

## Why

Every service gets its own PostgreSQL database, and one server holds the databases for both dev and prod. The infrastructure repository is still empty, so no service can get a database yet. This change adds the PostgreSQL server itself. Later changes then only have to create databases and apply schema changes.

## What Changes

- Add `postgres/` to `product-management-infrastructure`:
  - a `docker-compose.yml` with service `postgres`, image `postgres:18.7`, host port `5432`, a named data volume, a `pg_isready` healthcheck and the external network `product-management_network`;
  - a `.env.example` that lists `POSTGRES_USER` and `POSTGRES_PASSWORD` with empty values. The real values live in an untracked `.env`.
- Add a root `docker-compose.yml` that includes `postgres/docker-compose.yml`, so `docker compose up -d` from the repo root starts every tool.
- Add `tests/`: a compose file and a test script that run in a container on the shared network and check the server against this change's spec.
- Update `README.md`:
  - the network requirement;
  - how to create `.env` from `.env.example`;
  - how to start and stop the tools and run the tests.
- Record two decisions in `product-management-specs/openspec/config.yaml`:
  - Liquibase manages database schemas;
  - the list of infrastructure tools, starting with PostgreSQL on host port 5432.

Not included:
- Databases, users or schemas for any service. The `catalog` and `catalogDev` databases come with ms-catalog's database change, together with an idempotent init container.
- Liquibase itself. It lives in each service repo.
- Kafka and any other tool.
- Backups and tuning.

## Capabilities

### New Capabilities

- `infrastructure-postgresql`: the shared PostgreSQL server that runs PostgreSQL 18. Services reach it on the shared Docker network, and it accepts only the credentials configured for it.

### Modified Capabilities

None.

## Impact

- `product-management-infrastructure`: new files `docker-compose.yml`, `postgres/docker-compose.yml`, `postgres/.env.example`, `tests/docker-compose.yml` and `tests/postgres/test.sh`, plus an updated `README.md`.
- `product-management-specs`: `openspec/config.yaml` context. After archive, a new main spec `infrastructure-postgresql`.
- Host port 5432 becomes taken while the tools run. Another local PostgreSQL on 5432 must be stopped first.
- New external image: `postgres:18.7` from Docker Hub.
