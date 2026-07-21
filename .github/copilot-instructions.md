# Copilot instructions for this repository

Summary
-------
This repo currently contains only README.md. These instructions tell future Copilot sessions where to look and what to expect; update this file whenever you add build/test/lint configs or a clear architecture.

1) Build / test / lint commands (detected)
----------------------------------------
- None detected in the repository.

When you add tooling, document exact commands here. Useful example snippets (replace with real project commands):
- Node.js (package.json scripts):
  - Install: `npm install`
  - Full tests: `npm test`
  - Single test: `npm test -- --testNamePattern="<test name>"` or `node -e "require('./node_modules/jest/bin/jest');" <path/to/test>`
- Python (pytest):
  - Install: `pip install -r requirements.txt`
  - Full tests: `pytest`
  - Single test: `pytest tests/test_module.py::test_name`
- R (Shiny / package):
  - Run app: in R: `shiny::runApp('.')` or `R -e "shiny::runApp('.')"`
  - Package tests (testthat): `devtools::test()` or `R -e "devtools::test()"`
  - Single testthat test file: `R -e "testthat::test_file('tests/testthat/test_file.R')"`
- .NET:
  - Full tests: `dotnet test`
  - Single test: `dotnet test --filter FullyQualifiedName~Namespace.Class.TestName`

Add exact commands here when a real toolchain is added.

2) High-level architecture (how Copilot should infer it)
-------------------------------------------------------
- First look: `README.md`, then look for manifest files that indicate language/framework:
  - Node: `package.json`
  - Python: `pyproject.toml`, `requirements.txt`, `setup.py`
  - R: `DESCRIPTION`, `app.R`, `server.R`, `ui.R`, `*.Rproj`, `renv.lock`
  - .NET: `*.csproj`, `global.json`
  - Java: `pom.xml`, `build.gradle`
  - Containerized apps: `Dockerfile`, `docker-compose.yml`
  - CI: `.github/workflows/*.yml`
- If manifests are present, identify entrypoints (`app.js`, `index.js`, `main.py`, `app.R`, `src/`), then locate tests in `tests/`, `test/`, or `__tests__/`.
- For web apps, check `public/`, `static/`, `src/` for frontend vs backend split.

3) Key conventions specific to this workspace
-------------------------------------------
- Branch/worktree handling: this session is a worktree-backed session. Always operate under the session workspace (worktree) path, not the main checkout. Use the repo workspace path shown by the environment when making file edits.
- Branch renames: use the repository tools or the workspace `rename_branch` flow (do not use raw `git branch -m` in scripts run by Copilot sessions).
- Commit trailer: when creating commits using the session tools, include the Co-authored-by trailer specified by the project tooling unless explicitly told not to.
- Where to record commands: put canonical build/test/lint commands in this file and also in README.md and/or in CI workflow files for discoverability.

4) AI assistant / agent config files checked
-------------------------------------------
- Looked for: `CLAUDE.md`, `.cursorrules`, `AGENTS.md`, `.windsurfrules`, `CONVENTIONS.md`, `AIDER_CONVENTIONS.md`, `.clinerules` — none were found. If you rely on a specific assistant, add its config file at repo root and update this document with instructions.

5) Quick checklist for a new Copilot session
--------------------------------------------
- Read README.md
- Search for manifests listed above
- If no manifests, ask maintainer for project language/stack before making code edits
- If adding tests or CI, update this file with the exact commands and how to run a single test

Updating this file
------------------
- Keep this file minimal but up-to-date with concrete commands. When adding a language or framework, replace the example snippets with exact commands.

(README.md contents: "Not much")
