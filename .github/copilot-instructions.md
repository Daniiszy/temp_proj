## Purpose

This file gives focused, actionable guidance for AI coding assistants working in this repository. It is intentionally concise — read this first and then inspect the referenced files.

## Quick status (discovery)
- At time of generation there is no top-level `README.md` or existing agent instructions in the repo. Use this file as the canonical starting point.

## What to look at first
- Root files to open immediately: `README.md`, `package.json`, `pyproject.toml`, `requirements.txt`, `Dockerfile`, `Makefile`, and any `src/`, `app/` or `server/` directories.
- CI/workflow cues: check `.github/workflows/` for build/test steps and branching rules.

## Architecture and big-picture guidance
- If you see a `package.json`: treat the project as Node/JS — look for `scripts` (start/build/test). Example: prefer `npm run build` then `npm test`.
- If you see `pyproject.toml` or `requirements.txt`: treat as Python — look for entry points in `src/` or `app/` and tests under `tests/`.
- If there is `Dockerfile` or `docker-compose.yml`: services are containerized; follow the Dockerfile as the canonical runtime shape.

When multiple languages are present, preserve the boundary: changes to one service should not modify other service configs unless the change is required for integration tests or build orchestration.

## Project-specific conventions
- Follow directory-first patterns: prefer adding new code under `src/` (or the existing language-specific source dir) rather than root-level modules.
- Tests live under `tests/` or `<service>/tests/`. Run them with the project's test script (see `package.json` or `pyproject.toml`).

## Developer workflows (commands an agent may suggest or run)
- Node (PowerShell):
  - Install: `npm install`
  - Test: `npm test` or `npm run test`
  - Build: `npm run build`
- Python (PowerShell):
  - Create venv: `python -m venv .venv; .\.venv\Scripts\Activate.ps1`
  - Install: `pip install -r requirements.txt`
  - Test: `pytest`

If any of the above files are missing in this repository, call that out in a short status report and ask the project owner which runtime (Node/Python/other) is intended.

## Integration points & external dependencies
- Check `package.json` / `pyproject.toml` for external services (databases, queues, APIs). If there are environment variable names (`.env` or sample env files), use them to infer integration points.
- If `.github/workflows/*` references secret names or deployment targets, do not expose or change secrets — only suggest config changes.

## Editing style & safety rules for AI agents
- Keep changes minimal and local: change only files necessary for the task. Avoid large refactors unless the issue explicitly requests them.
- Preserve existing style and linting config. If a linter config exists (ESLint/flake8), run or follow it before changing broad formatting.
- If unsure about intended behavior, add TODO comments and short tests rather than guessing runtime values.

## Example actionable checklist for a small task
1. Open `README.md` (if present). If missing, ask the maintainer for the project's runtime and purpose.  
2. Run the appropriate install and test commands. Report failures and the failing tests.  
3. Make minimal code changes to fix the test or implement the requested feature, add one or two unit tests covering the change.  
4. Run tests again and update `CHANGELOG`/`README` if behavior changed.

## When to ask the maintainer
- If repository intent is unclear (no README, no package/config files).  
- When changes require secrets, credentials, or deployment access.  
- Before changing CI workflows or build pipelines.

## Where to document findings
- Add short notes to `README.md` or create `docs/` files. If you create new run scripts, add a one-line usage example to `README.md`.

---
If any part of this file is unclear or you want more project-specific rules (commit style, branching model, or coding standards), tell me what additional context exists (example files or intended runtime) and I will update this file.
