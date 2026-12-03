# Proposal

## Why

`product-management-specs` is the central OpenSpec repo for the whole project, but it has no commits yet: no `.gitignore`, no `README.md`, and nothing pushed to its GitHub repository. Every later change is planned here, so the repo needs a clean, shareable first commit before any service work starts.

## What Changes

- Add a complete `.gitignore`: OS files, IDE and editor files, build output, secrets and local config, logs, and tool output (`graphify-out/`, `.claude/settings.local.json`).
- Add a minimal `README.md`: what this repo is for, how changes flow through `/opsx:*` commands, and the one-time `graphify hook install` step after cloning.
- Commit the existing setup that is already on disk: OpenSpec files from `openspec init --tools claude`, Graphify's Claude hook config and `CLAUDE.md` section, and the project `context` in `openspec/config.yaml`.
- Push the first commit to `origin main` (GitHub repository `product-management-specs`, already created).

No service folders, code, or capability specs are added.

## Capabilities

### New Capabilities

None. This change sets up the repository only; no system behavior is specified.

### Modified Capabilities

None. `skip_specs: true` is set in `.openspec.yaml`.

## Impact

- Repository: first commit and first push of `product-management-specs`.
- No code, APIs, dependencies, or services are affected.
