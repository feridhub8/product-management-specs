# Design

## Context

`product-management-infrastructure` currently holds only `.gitignore`, `README.md` and the Graphify setup. Docker Compose v5.3 is installed. The external network `product-management_network` exists. Host port 5432 is free. It was earlier held by another project's PostgreSQL, which the user stopped. Docker Hub's newest PostgreSQL release is `18.7`. No service uses a database yet. For the motivation, see proposal.md (Why). For the required behavior, see specs/infrastructure-postgresql.

## Goals / Non-Goals

**Goals:**
- `docker compose up -d` from the repo root starts PostgreSQL, the same way on every OS.
- No secret is committed. The server refuses to start without configured credentials.
- One command runs the spec tests in a container: `docker compose -f tests/docker-compose.yml run --rm postgres-tests`.

**Non-Goals:**
- Service databases and users, Liquibase, backups and performance tuning.
- Testing the host port from the host. Tests run only inside containers.

## Decisions

- **Image `postgres:18.7`.** It is the newest exact release, on Debian. Alternatives:
  - `18.7-alpine` is smaller, but its musl-based locales sort text differently from production-style Debian images. Rejected.
  - `latest` and `18` are forbidden, because tags must be exact.
- **Volume mounts `/var/lib/postgresql`.** PostgreSQL 18 images keep data in `/var/lib/postgresql/18/docker` and declare the volume at `/var/lib/postgresql`. The older `/var/lib/postgresql/data` mount would make the container refuse to start. The named volume is `postgres_data`, so Compose creates `product-management_postgres_data`.
- **Credentials from `postgres/.env`.** The service loads them with `env_file: .env`. Compose fails fast when `.env` is missing, and the image refuses to start without `POSTGRES_PASSWORD`. `.env.example` lists `POSTGRES_USER=` and `POSTGRES_PASSWORD=` with empty values, as the repo rules require. The `.gitignore` from change 005 already ignores `.env` and keeps `.env.example`.
- **Port `5432:5432`.** Local runs outside Docker and reaches `localhost:5432`. Dev and prod containers reach `postgres:5432` over the network. 5432 does not collide with the `9<env>0<service>` scheme.
- **Healthcheck.** `pg_isready -U "$${POSTGRES_USER}"` runs every 5 s, with 10 retries. The test service waits for `service_healthy`.
- **Compose layout.**
  - Every compose file sets `name: product-management`.
  - Services join the external `product-management_network`. No file sets `container_name`.
  - The root `docker-compose.yml` has only `include: [postgres/docker-compose.yml]`.
- **Tests run as a container.** `tests/docker-compose.yml` includes `../docker-compose.yml`, so running the tests also starts PostgreSQL when it is down, with no orphan warnings. It adds the service `postgres-tests`:
  - it uses the same `postgres:18.7` image for `psql`;
  - it reads credentials from `../postgres/.env`;
  - it waits with `depends_on: postgres: condition: service_healthy`;
  - its entrypoint is `sh /tests/test.sh`, mounted read-only from `tests/postgres/`.

  The script runs one check per spec scenario, prints `PASS`/`FAIL` lines and exits non-zero on any failure. A shell script is allowed here because it runs inside a container. Alternative: Testcontainers from a JVM project. Rejected, because the repo rules call for compose-run tests and this repo holds no Java code.
- **Wrong-password check.** The script runs `psql` with a password that differs from the configured one: it appends a suffix to the real password. It asserts that the command fails and that stderr contains `password authentication failed`. When `POSTGRES_PASSWORD` is set, the image configures `scram-sha-256` for host connections, so network clients must authenticate.
- **Project context.** `config.yaml` gains two notes:
  - Liquibase manages database schemas in each service.
  - The infrastructure repo runs PostgreSQL 18 on host port 5432, and each service's databases are created there by its own change.

## Risks / Trade-offs

- [Another project's PostgreSQL may take 5432 again] -> Only one can run at a time. If this becomes a problem, changing the host port is a one-line edit.
- [The data volume survives `docker compose down`] -> This is intended, so data persists. `docker compose down -v` wipes it, and the README says so.
- [Changing `POSTGRES_USER`/`POSTGRES_PASSWORD` after the first start has no effect, because the image only applies them on an empty volume] -> The README notes this, and that the fix is `down -v` while the server holds no service data.
