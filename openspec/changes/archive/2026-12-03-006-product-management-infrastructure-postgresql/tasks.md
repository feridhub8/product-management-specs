# Tasks

## 1. PostgreSQL setup

- [x] 1.1 Add `postgres/docker-compose.yml`:
  - `name: product-management`;
  - service `postgres` on image `postgres:18.7`, with `env_file: .env` and ports `5432:5432`;
  - named volume `postgres_data` mounted at `/var/lib/postgresql`;
  - healthcheck `pg_isready -U "$${POSTGRES_USER}"` (interval 5s, retries 10);
  - external network `product-management_network`, and no `container_name`.

  Also add `postgres/.env.example` with `POSTGRES_USER=` and `POSTGRES_PASSWORD=`, both with empty values. Verify that `git check-ignore postgres/.env` matches and that `postgres/.env.example` is not ignored.
- [x] 1.2 Add the root `docker-compose.yml` with `name: product-management` and `include: [postgres/docker-compose.yml]`. Create a local, untracked `postgres/.env`: user `postgres` and a randomly generated password. Verify that `docker compose config` is valid and shows service `postgres` with image `postgres:18.7`.
- [x] 1.3 Check that `product-management_network` exists and create it if missing. Run `docker compose up -d` from the root. Verify that `docker compose ps` shows `postgres` as `healthy` and that `docker compose port postgres 5432` prints `0.0.0.0:5432`.

## 2. Tests

- [x] 2.1 Add `tests/postgres/test.sh` (POSIX `sh`, runs inside the container) with one check per spec scenario:
  - `connects_with_configured_credentials`: `SELECT 1` on `postgres:5432` returns `1`;
  - `rejects_wrong_password`: a modified password fails with `password authentication failed`;
  - `runs_postgresql_18`: `server_version_num` is in `[180000, 190000)`.

  The script prints `PASS <name>` or `FAIL <name>` for each check and exits non-zero if any check fails.
- [x] 2.2 Add `tests/docker-compose.yml`. It sets `name: product-management` and `include: [../docker-compose.yml]`. It adds service `postgres-tests`:
  - image `postgres:18.7`, `env_file: ../postgres/.env`;
  - `depends_on: postgres: condition: service_healthy`;
  - `tests/postgres` mounted read-only at `/tests`, entrypoint `sh /tests/test.sh`;
  - external network `product-management_network`.

  Verify that `docker compose -f tests/docker-compose.yml run --rm postgres-tests` prints 3 `PASS` lines and exits 0.
- [x] 2.3 Prove that the tests can fail. Temporarily change the expected result of `connects_with_configured_credentials` and confirm that the run exits non-zero with a `FAIL` line, then revert the change.

## 3. Documentation and project context

- [x] 3.1 Update `README.md` with:
  - the required network (`docker network create product-management_network`);
  - creating `postgres/.env` from `postgres/.env.example` and filling in the values;
  - start and stop (`docker compose up -d`, `docker compose down`), and that `docker compose down -v` deletes the data;
  - that credentials apply only on the first start with an empty volume;
  - the connection details: `localhost:5432` from the host and `postgres:5432` from containers;
  - the test command.

  Verify that every command in it was run in 1.3 or 2.2.
- [x] 3.2 Add to the `context` in `product-management-specs/openspec/config.yaml`:
  - Liquibase manages each service's database schema;
  - infrastructure tools live in `product-management-infrastructure`, with PostgreSQL 18 on host port 5432;
  - each service's databases are created by that service's change.

  Verify that `openspec validate 006-product-management-infrastructure-postgresql` passes.

## 4. Pre-commit checks

- [x] 4.1 Run `docker compose down`, keeping the volume.
  - Verify that `grep -rn "/Users/"` over the repo (excluding `.git` and `graphify-out`) returns nothing.
  - Verify that `git status` lists only the intended files, with `postgres/.env` absent.
  - Run `graphify update .`.

  Then stop for review. After approval, propose the file list and a one-line Conventional Commits message, with no trailer. Commit, and after push approval push to `origin main`.

## Workflow follow-up

- Archive the change with `/opsx:archive`. This syncs `infrastructure-postgresql` into the main specs.
- After the archive, propose the commit of this change's artifacts, the new main spec and `config.yaml` in `product-management-specs` for approval, then push.
