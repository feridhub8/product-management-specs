# Tasks

## 1. Repository

- [x] 1.1 Create `~/Desktop/ProductManagement/product-management-infrastructure/` and run `git init -b main`. Verify that `git -C product-management-infrastructure status` reports branch `main` and that the folder holds no `openspec/` directory.
- [x] 1.2 Create `.gitignore` with these sections:
  - OS files
  - IDE and editor files (`.idea/`, `*.iml`, `.vscode/`, swap files)
  - secrets and local config (`.env`, `.env.*` except `.env.example`, keys and keystores, `.claude/settings.local.json`)
  - logs
  - tool output (`graphify-out/`)

  Verify with `git check-ignore -v` on a sample path from each section. Also verify that `.env.example` is not ignored.
- [x] 1.3 Create a minimal English `README.md`: a one-line description of the shared infrastructure repo and a note that specs and changes live in `product-management-specs`. Verify that it contains no absolute paths, user names or links to a personal account.

## 2. Graphify

- [x] 2.1 Install the Graphify hooks:
  - Run `graphify claude install` and `graphify hook install` in the repo.
  - In `.claude/settings.json`, replace any absolute graphify path with the bare `graphify` command.
  - Remove the `graphify-out/graph.json` rule from `.gitattributes`. Delete the file if it is then empty.

  Verify that `graphify hook status` lists the hooks and that `grep -rn "/Users/" .claude CLAUDE.md` returns nothing.
- [x] 2.2 Build the first graph with `/graphify`. Verify that `ls graphify-out` shows `graph.json` and that `git status` does not list `graphify-out/`.

## 3. GitHub and first commit

- [x] 3.1 After approval, create the public repo with `gh repo create product-management-infrastructure --public` and add `https://github.com/feridhub8/product-management-infrastructure.git` as `origin`. Verify with `git remote -v`.
- [x] 3.2 Propose the file list and a one-line Conventional Commits message, with no trailer, for approval. Commit. After push approval, push to `origin main`. Verify that `git status -sb` shows `main...origin/main` with nothing ahead.

## Workflow follow-up

- Archive the change with `/opsx:archive`.
- After the archive, propose the commit of this change's artifacts in `product-management-specs` for approval, then push.
