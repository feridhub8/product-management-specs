# infrastructure-postgresql Specification

## Purpose

Defines the shared PostgreSQL server that holds the service databases, so every container on the project network can reach it by name and only clients with the configured credentials get in.

## Requirements

### Requirement: Server is reachable on the shared network

The PostgreSQL server SHALL accept connections on port 5432 from containers on `product-management_network` at the host name `postgres`. It SHALL authenticate clients with the user and password configured in its `.env` file.

#### Scenario: Client connects with the configured credentials
- **WHEN** a container on `product-management_network` connects to `postgres:5432` with the configured user and password and runs `SELECT 1`
- **THEN** the query returns `1`

#### Scenario: Client connects with a wrong password
- **WHEN** a container on `product-management_network` connects to `postgres:5432` with the configured user and a different password
- **THEN** the server rejects the connection with a password authentication failure

### Requirement: Server runs PostgreSQL 18

The server SHALL run PostgreSQL major version 18.

#### Scenario: Client reads the server version
- **WHEN** a connected client runs `SHOW server_version_num`
- **THEN** the value is at least `180000` and below `190000`
