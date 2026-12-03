# Proposal

## Why

The services will need shared infrastructure tools: PostgreSQL first, then Kafka. These tools should live in one place, separate from the service repositories. Following the project's step-by-step flow, this change creates only the empty `product-management-infrastructure` repository. The next change, PostgreSQL, then has a clean place to land.

## What Changes

- Create the local repository `product-management-infrastructure` next to `product-management-specs` and initialize git on branch `main`.
- Add a complete `.gitignore` with these sections:
  - OS files
  - IDE and editor files
  - secrets and local config (`.env` and `.env.*` are ignored, `.env.example` stays tracked)
  - logs
  - tool output (`graphify-out/`, `.claude/settings.local.json`)
- Add a minimal `README.md`. It says what the repo is and that its specs and changes live in `product-management-specs`.
- Set up Graphify for Claude Code:
  - run `graphify claude install` and `graphify hook install`, then build the first graph;
  - apply the portability fixes: a bare `graphify` command and no `.gitattributes` merge rule.
- After approval, create the public GitHub repository `product-management-infrastructure` and add it as `origin` over HTTPS. Commit and push the first commit, each step after its own approval.

Not included:
- OpenSpec files in the code repo. Specs live only in `product-management-specs`.
- Any tool folder, `docker-compose.yml` or `.env.example`. The root compose file with `include:` arrives with the first tool.
- Tests, or changes to the shared Docker network. The network stays external and is created once by hand.

## Capabilities

### New Capabilities

None. This change creates an empty repository and specifies no system behavior.

### Modified Capabilities

None. `skip_specs: true` is set in `.openspec.yaml`.

## Impact

- New sibling repository `product-management-infrastructure`, both local and on GitHub.
- `product-management-specs`: only this change's artifacts, committed after archive.
- No code, containers, APIs or dependencies.
