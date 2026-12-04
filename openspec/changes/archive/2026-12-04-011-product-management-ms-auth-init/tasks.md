# Tasks

## 1. Repository

- [x] 1.1 Create `~/Desktop/ProductManagement/product-management-ms-auth/` and run `git init -b main`; verify `git -C product-management-ms-auth status` reports branch `main` and the folder holds no `openspec/` directory
- [x] 1.2 Create `.gitignore` with the same sections as ms-catalog's: OS files, IDE and editor files (`.idea/`, `*.iml`, `.vscode/`, swap files), build output (`build/`, `.gradle/`, `out/`, `bin/`, while keeping `gradle/wrapper/gradle-wrapper.jar` tracked), secrets and local config (`.env`, `.env.*` except `.env.example`, keys and keystores such as `*.pem` and `*.key`, `.claude/settings.local.json`), logs, and tool output (`graphify-out/`); verify with `git check-ignore -v` on a sample path from each section
- [x] 1.3 Create a minimal English `README.md`: one-line description of the authentication microservice and a pointer that specs and changes live in `product-management-specs`; verify it has no absolute paths, user names, or stack details

## 2. Graphify

- [x] 2.1 Run `graphify claude install` and `graphify hook install` in the repo, then replace any absolute graphify path in `.claude/settings.json` with bare `graphify` and remove the `graphify-out/graph.json` rule from `.gitattributes` (delete the file if empty); verify `graphify hook status` lists the hooks and `grep -rn "/Users/" .claude CLAUDE.md` returns nothing
- [x] 2.2 Build the first graph with `/graphify`; verify `ls graphify-out` shows `graph.json` and `git status` does not list `graphify-out/`

## 3. GitHub and first commit

- [x] 3.1 After approval, create the public repo with `gh repo create product-management-ms-auth --public` and add `https://github.com/feridhub8/product-management-ms-auth.git` as `origin`; verify `git remote -v`
- [x] 3.2 Propose the file list and a one-line Conventional Commits message (no trailer) for approval, commit, and after push approval push to `origin main`; verify `git status -sb` shows `main...origin/main` with nothing ahead

## Workflow follow-up

- Archive the change with `/opsx:archive`.
- After archive, propose the commit of this change's artifacts in `product-management-specs` for approval, then push.
