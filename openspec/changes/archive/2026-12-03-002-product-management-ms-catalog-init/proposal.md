# Proposal

## Why

ms-catalog is the first service to be built, and it needs its own code repository before any Spring Boot code can be added. Following the project's step-by-step flow, this change creates only the empty repository, so the next change (the buildable skeleton) has a clean place to land.

## What Changes

- Create the local repository `product-management-ms-catalog` next to `product-management-specs` and initialize git (branch `main`).
- Add a complete `.gitignore`: OS files, IDE and editor files, Java/Gradle build output, secrets and local config, logs, and tool output (`graphify-out/`, `.claude/settings.local.json`).
- Add a minimal `README.md`: what the repo is and that its specs and changes live in `product-management-specs`.
- Set up Graphify for Claude Code: `graphify claude install`, `graphify hook install`, the first graph build, and the portability fixes (bare `graphify` command, no `.gitattributes` merge rule).
- Create the public GitHub repository `product-management-ms-catalog` (after approval), add it as `origin` over HTTPS, then commit and push the first commit (each after approval).

Not included: OpenSpec files in the code repo (specs live only in `product-management-specs`), Gradle, Spring Boot, Docker, or any code.

## Capabilities

### New Capabilities

None. This change creates an empty repository; no system behavior is specified.

### Modified Capabilities

None. `skip_specs: true` is set in `.openspec.yaml`.

## Impact

- New sibling repository `product-management-ms-catalog` (local and on GitHub).
- `product-management-specs`: this change's artifacts only, committed after archive.
- No code, APIs, or dependencies.
