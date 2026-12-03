# Spec Delta

## ADDED Requirements

### Requirement: Server provides the catalog service databases

The server SHALL provide the database `catalog` owned by the login role `catalog`, and the database `catalogDev` owned by the login role `catalogDev`. The role passwords come from `.env`. Each role SHALL be able to connect only to its own database. Provisioning SHALL be idempotent: restarting the tools keeps existing databases and their data.

#### Scenario: Prod role connects to the prod database
- **WHEN** a client on `product-management_network` connects to database `catalog` as role `catalog` with the configured password and runs `SELECT current_database()`
- **THEN** the query returns `catalog`

#### Scenario: Dev role connects to the dev database
- **WHEN** a client on `product-management_network` connects to database `catalogDev` as role `catalogDev` with the configured password and runs `SELECT current_database()`
- **THEN** the query returns `catalogDev`

#### Scenario: Dev role is refused by the prod database
- **WHEN** a client connects to database `catalog` as role `catalogDev` with that role's correct password
- **THEN** the server rejects the connection with a permission error for database `catalog`

#### Scenario: Provisioning runs again
- **WHEN** the provisioning step runs while both databases and roles already exist
- **THEN** it completes successfully and both databases still exist
