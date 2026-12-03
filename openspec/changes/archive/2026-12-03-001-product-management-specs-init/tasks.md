# Tasks

## 1. Ignore rules

- [x] 1.1 Create `.gitignore` with sections for OS files (`.DS_Store`, `Thumbs.db`), IDE and editor files (`.idea/`, `*.iml`, `.vscode/`, swap files), build output (`build/`, `.gradle/`, `out/`), secrets and local config (`.env`, `.env.*` except `.env.example`, `*.key`, `*.pem`, `.claude/settings.local.json`), logs (`*.log`), and tool output (`graphify-out/`); verify `git status --short` no longer lists `.DS_Store` or `graphify-out/`

## 2. README

- [x] 2.1 Create a minimal English `README.md`: what this repo holds (OpenSpec for all product-management repos), the change flow `/opsx:explore` -> `/opsx:propose` -> `/opsx:apply` -> `/opsx:archive`, and the `graphify hook install` step after cloning; verify it contains no absolute paths or user names and no stack or service list (those live in `openspec/config.yaml`)

## 3. Pre-commit checks

- [x] 3.1 Verify committed Graphify files carry no machine-specific values: `grep -rn "/Users/" .claude CLAUDE.md openspec` returns nothing, and `.gitattributes` does not exist
- [x] 3.2 Verify `git status --short --untracked-files=all` lists only the intended files (`.gitignore`, `README.md`, `CLAUDE.md`, `.claude/commands/**`, `.claude/skills/**`, `.claude/settings.json`, `openspec/**`) and `openspec validate 001-product-management-specs-init` passes

## Workflow follow-up

- Archive the change with `/opsx:archive`.
- After archive, propose the commit message and file list for approval, commit, then push to `origin main` (push already approved).
