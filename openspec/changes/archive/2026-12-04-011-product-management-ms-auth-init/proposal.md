# Proposal

## Why

The project needs its own authentication service, ms-auth, which issues the JWTs that the other services and Swagger UI already expect. Like every service, it starts with its own code repository. Following the project's step-by-step flow, this change creates only the empty repository, so the next change (the buildable skeleton) has a clean place to land.

## What Changes

- Create the local repository `product-management-ms-auth` next to `product-management-specs` and initialize git (branch `main`).
- Add a complete `.gitignore` with the same sections as ms-catalog: OS files, IDE and editor files, Java/Gradle build output, secrets and local config (including private keys and keystores), logs, and tool output (`graphify-out/`, `.claude/settings.local.json`).
- Add a minimal `README.md`: what the repo is and that its specs and changes live in `product-management-specs`.
- Set up Graphify for Claude Code: `graphify claude install`, `graphify hook install`, the first graph build, and the portability fixes (bare `graphify` command, no `.gitattributes` merge rule).
- Create the public GitHub repository `product-management-ms-auth` (after approval), add it as `origin` over HTTPS, then commit and push the first commit (each after approval).

Not included: OpenSpec files in the code repo (specs live only in `product-management-specs`), Gradle, Spring Boot, Docker, a database, or any authentication logic. Token format, roles, registration and refresh tokens are decided in later changes.

## Capabilities

### New Capabilities

None. This change creates an empty repository; no system behavior is specified.

### Modified Capabilities

None. `skip_specs: true` is set in `.openspec.yaml`.

## Impact

- New sibling repository `product-management-ms-auth` (local and on GitHub).
- `product-management-specs`: this change's artifacts only, committed after archive.
- No code, APIs, or dependencies.
