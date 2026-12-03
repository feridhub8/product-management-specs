# catalog-database Specification

## Purpose

Defines which database the catalog service uses in each environment and that Liquibase owns that database's schema, so production data and development data never mix.

## Requirements

### Requirement: Service uses the database of its environment

The catalog service SHALL connect at startup to database `catalog` as role `catalog` when it runs without a profile, which is how it runs in production. It SHALL connect to database `catalogDev` as role `catalogDev` when it runs with the `local` or the `dev` profile.

#### Scenario: Service starts without a profile
- **WHEN** the service starts with no active profile and runs `SELECT current_database(), current_user` on its datasource
- **THEN** the result is `catalog`, `catalog`

#### Scenario: Service starts in local
- **WHEN** the service starts with the `local` profile and runs `SELECT current_database(), current_user` on its datasource
- **THEN** the result is `catalogDev`, `catalogDev`

#### Scenario: Service starts in dev
- **WHEN** the service starts with the `dev` profile and runs `SELECT current_database(), current_user` on its datasource
- **THEN** the result is `catalogDev`, `catalogDev`

### Requirement: Liquibase manages the schema

The catalog service SHALL apply its Liquibase changelog to its database at startup, before it serves requests.

#### Scenario: Changelog applied at startup
- **WHEN** the service has started against its database
- **THEN** the tables `databasechangelog` and `databasechangeloglock` exist in that database's `public` schema
